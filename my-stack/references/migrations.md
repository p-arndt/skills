# Migration pitfalls


- The shared go-ci enforces gofmt: run `gofmt -l .` first; fix in a separate `style: gofmt` commit.
- Tests or install scripts may grep `release.yml` for asset names (hop's `scripts/install_test.go`, shenv's updater). Keep asset names identical and point the tests at the caller inputs.
- Dependabot often merged into `main` meanwhile: `git pull --ff-only` / rebase before pushing.
- Manual `workflow_dispatch` pre-release buttons are gone; pre-releases go through `stamp prerelease`.
- Before pushing a repo, check how far it is ahead of origin: unrelated unpushed work (orbit, shenv) is the user's call.
