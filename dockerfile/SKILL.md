---
name: dockerfile
description: 'Write or fix a production Dockerfile: pick the smallest correct base (scratch for static Go/Rust, distroless nonroot for Node/Python/JVM), split build from runtime, order layers so the dependency cache actually holds, and run as a non-root user. Use when adding a Dockerfile to a repo, shrinking or hardening an existing one, or debugging slow rebuilds and fat images.'
argument-hint: '[path] [--fix]'
---

# dockerfile

The final stage holds the artifact, its runtime and nothing else.

```
/dockerfile [path]     write one for that repo, default the current one
/dockerfile --fix      audit an existing Dockerfile and rewrite it
```

## Pick the base

| Runtime | Final stage | Recipe |
|---|---|---|
| Go, Rust (static) | `scratch` | `references/go.md`, `references/rust.md` |
| …needs a writable `/tmp` or `/etc/passwd` | `gcr.io/distroless/static-debian13:nonroot` | same |
| Go with cgo | `gcr.io/distroless/base-debian13:nonroot` | `references/go.md` |
| Rust/C/C++ on glibc | `gcr.io/distroless/cc-debian13:nonroot` | `references/rust.md` |
| Node, SvelteKit | `gcr.io/distroless/nodejs24-debian13:nonroot` | `references/node.md` |
| Python | `gcr.io/distroless/python3-debian13:nonroot` (CPython 3.13) | `references/python.md` |
| JVM | `gcr.io/distroless/java25-debian13:nonroot` | `references/jvm.md` |
| Needs a shell or apt at runtime | `debian:trixie-slim` + explicit `USER` | |

Read the matching recipe and `references/hardening.md` before writing. Missing certs or tzdata are no
reason to leave `scratch`: both are one `COPY`.

Distroless has no shell: `RUN`, shell-form `CMD` and `docker exec … sh` all fail. To look inside, use
the `:debug-nonroot` tag and never ship it. The language images set their own `ENTRYPOINT`, so `CMD`
is only its arguments.

## Steps

1. **Read the repo:** toolchain version, lockfile, entrypoint, and every file the app opens at runtime
   (templates, migrations, static assets). Forgetting to copy those is the usual reason a minimal image
   dies on first boot.
2. **Check versions.** Match what the repo pins and prefer LTS. The recipes were current in August 2026,
   so confirm every tag with `docker manifest inspect <image>` instead of trusting them or your memory.
3. **Write the stages**, named (`AS build`), following the cache order and rules below.
4. **Write `.dockerignore`** in the same change (template in `references/hardening.md`).
5. **Build and run it.** Hit a real endpoint; a successful build proves nothing.

## Cache order

A changed line rebuilds every layer below it, so put what changes least first: manifests and lockfile,
dependency install, source, build. `COPY . .` before the install throws the cache away on every edit.

- `RUN --mount=type=cache,target=<store>` keeps the package manager's store warm across rebuilds. It is
  not part of the layer, so never put anything the image needs in it.
- `RUN --mount=type=secret,id=…` for registry tokens. A secret in `ARG`, `ENV` or a copied file stays
  in the image history forever.

## Rules

- Multi-stage always. No compiler or package manager in the final stage.
- Non-root with a numeric `USER 65532:65532`. Names don't resolve on `scratch` or under Kubernetes
  `runAsNonRoot`.
- Pin the base to a version you checked today, never `latest`. Add the digest when rebuilds must be
  identical.
- Exec-form `ENTRYPOINT`/`CMD`, one process, no `supervisord`.
- No shell-form `HEALTHCHECK` on distroless; probe from the orchestrator.
- `WORKDIR`, never `RUN cd`.
- `apt-get update`, `install --no-install-recommends` and `rm -rf /var/lib/apt/lists/*` in one `RUN`.

## Report

The base and why, what the image contains, and its measured size. Say plainly if you couldn't verify a
tag or run the container.
