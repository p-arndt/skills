---
name: commit
description: 'Commit the changes this session made, and nothing else: the files you created, edited, or deleted. Split them into logical Conventional Commits on the current branch, with no questions, no new branches, and no push unless asked. Use whenever the user says "commit", "commit your changes", "commit this", "commit das", "committe", "mach einen commit", or runs /commit (optionally /commit push).'
argument-hint: '[push]'
---

# commit

Commit **your own** changes on the **current branch**. No questions, no options, no summary afterward.

```
/commit          commit this session's changes
/commit push     same, then push the current branch
```

## Rules

- **Only this session's files:** what you created, edited, moved or deleted, by tool call or by a command you ran (generators and formatters included). Everyone else's changes stay as they are: don't stage, stash, reset or revert them.
- **Stage explicit paths.** Never `git add -A`, `git add .` or `git commit -a`.
- **Stay on the current branch**, even `main`.
- **Never override git identity** (`-c user.*`, `GIT_AUTHOR_*`, `GIT_COMMITTER_*`, config). If git reports none, stop and say so in one line.
- **Push only when the args say `push`.** Never force.
- No `--no-verify`, and no `--amend` or rebase unless asked. Don't run the test suite.
- **No secrets:** leave out `.env*` (except `.example`/`.sample`), private keys, keystores, credential files, and any diff with a live token.

## Steps

1. **Collect your files** and group them by repo (`git -C <dir> rev-parse --show-toplevel`). Run the rest once per repo. Nothing changed → print `Nothing to commit.` and stop.
2. **Look for foreign hunks** in `git diff -- <file>`. If a file has some, stage only yours with a patch and `git apply --cached`. If they overlap yours, commit the whole file and report it.
3. **Group by concern**, in an order where each commit builds on the last. Five files for one feature are one commit.
4. **Write messages.** Follow the repo's convention if `git log --oneline -20` shows a clear one. Otherwise `type(scope): lowercase imperative subject`, in English, at most 72 characters. Add a body only when the *why* isn't obvious from the diff. No AI attribution unless the history already has it.
5. **Commit.** `git commit` takes the whole index, so check `git diff --cached --name-only` first. If something foreign is staged:
   - Whole files: `git commit -m "…" -- <your paths>` leaves the foreign entries staged.
   - Single hunks: a pathspec would take the whole file. Save the foreign staged state with `git diff --cached --binary -- <foreign paths>` to a temp file, `git restore --staged` those paths, commit, then `git apply --cached` the temp file.
6. **Check** `git show --stat HEAD`: only your paths. If not, and it isn't pushed, `git reset --soft HEAD~1` and redo it.
7. **Push** if asked (`-u origin <branch>` without an upstream). If it is rejected, report that; don't pull, rebase or force.

**Hook failed?** Fix the cause in your files, restage, and commit again. If the cause is outside your changes, stop and report it in one line.

## Output

Only this, per repo:

```
a1b2c3d feat(auth): add refresh token rotation
e4f5a6b docs: document token lifetime settings
left uncommitted: src/foo.ts, README.md
```

Add a line only when it applies: `skipped (secret): <path>`, `committed whole file (mixed changes): <path>`, the push result.
