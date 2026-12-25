# Node (pnpm, SvelteKit)

Final stage is `gcr.io/distroless/nodejs24-debian13:nonroot`. Its `ENTRYPOINT` is already
`/nodejs/bin/node`, so `CMD` is only the script path. Node 24 is LTS and the default.

The recipe is for SvelteKit with `adapter-node`. It needs `packageManager` in package.json.

```dockerfile
# syntax=docker/dockerfile:1

FROM node:24-trixie-slim AS base
# PNPM_HOME also decides the store location (/pnpm/store) that the installs mount.
ENV CI=true PNPM_HOME=/pnpm
RUN corepack enable
WORKDIR /app
# The glob covers pnpm-lock.yaml and, if the repo has one, pnpm-workspace.yaml.
COPY package.json pnpm-*.yaml ./
# Installs exactly the pnpm version from `packageManager`.
RUN corepack install

FROM base AS build
RUN --mount=type=cache,id=pnpm,target=/pnpm/store \
    pnpm install --frozen-lockfile
COPY . .
RUN pnpm build

# From base, not build: a clean node_modules without dev dependencies.
FROM base AS prod-deps
RUN --mount=type=cache,id=pnpm,target=/pnpm/store \
    pnpm install --frozen-lockfile --prod --ignore-scripts

FROM gcr.io/distroless/nodejs24-debian13:nonroot
WORKDIR /app
ENV NODE_ENV=production HOST=0.0.0.0 PORT=3000
# "type": "module" tells Node that build/*.js are ES modules.
COPY package.json ./
COPY --from=prod-deps /app/node_modules ./node_modules
COPY --from=build /app/build ./build
USER 65532:65532
EXPOSE 3000
CMD ["build/index.js"]
```

## Notes

- **Copy `.npmrc` with the manifests** if the repo has one, but never one with a token. For private
  registries use `--mount=type=secret,id=npmrc,target=/root/.npmrc`.
- **What goes in `dependencies`:** adapter-node bundles devDependencies into `build/`. Only packages with
  native parts, wasm or dynamic imports have to be real `dependencies`.
- **Build fails on missing env:** SvelteKit imports server modules during the build. Set placeholders on
  that one line (`RUN POSTGRES_HOST=build … pnpm build`), never with `ENV` in the final stage.
- **Migrations:** no shell and no pnpm at runtime. Bundle the migration script into `build/`, copy
  `drizzle/` into the final stage and run the same image with `build/migrate.js` as its command.
- **Uploads:** adapter-node rejects bodies over 512 KB. Raise `BODY_SIZE_LIMIT` if the app takes files.
- **Native modules** must match the runtime's glibc and CPU. Build on `trixie-slim`, not Alpine, and
  don't pin `prod-deps` to `$BUILDPLATFORM`. `--ignore-scripts` skips install-time compiles, so drop it
  for a package that needs one.
- **Plain Node services:** same stages. Copy the build output (`dist/`) and point `CMD` at its entry.
- **npm repos:** `npm ci` and `npm ci --omit=dev` with a cache mount on `/root/.npm`.
