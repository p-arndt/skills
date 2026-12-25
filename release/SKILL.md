---
name: release
description: 'Cut a release in one of p-arndt''s repos: preflight, changelog notes, stamp release, then watch the release CI. Use when the user says "release", "neues release", "release 0.3.0", "patch/minor release", "ship it", or invokes this skill. An explicit request to release is the approval to tag and push.'
argument-hint: '[patch|minor|major|x.y.z] [publish]'
---

# release

Versioning is owned by `stamp` (see the `my-stack` skill). Never hand-edit version files, CHANGELOG.md or tags.

## 1. Read the project first

`just --list` and the release section of AGENTS.md/README. Project recipes (`just ship`, `publish-*`, store builds, change fragments) win over the defaults below.

## 2. Preflight

- `git status` clean and `git fetch` shows the branch is not behind its upstream. If not, stop and say why in one line.
- `just ci` green, run once.

## 3. Changelog

- `stamp changelog` (or `just changelog`) shows what is noted since the last tag.
- Compare with `git log <last-tag>..HEAD --oneline`. Add missing **user-facing** changes with `just note <added|changed|fixed> "…"`, or the repo's fragment format. Skip internal-only commits (ci, refactor, chore).
- One short sentence per entry, written for users. No em dashes, no emoji.

## 4. Release

- Bump: the arg if given; otherwise from commits: breaking → major (minor below 1.0), feat → minor, else patch. Say which and why in one line.
- `just release-dry <bump>`, then `just release <bump>`.
- Store or image publishing (`publish-*`, `ship`) only when the arg says `publish` or the project's release recipe always does it.
- Long recipes run in the background with output to a log file; check the log, don't restart. After a timeout, resume (`--resume` if the recipe has it) instead of starting over.

## 5. After the push

`gh run watch <id> --exit-status` on the release workflow. On failure show the failed step from `gh run view <id> --log-failed` and fix or report it.

Report in up to three lines: version and tag, CI result, release URL.

Never force-push, delete or move tags without asking.
