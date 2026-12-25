---
name: parallel
description: 'Fan a task out across subagents in one shot, then verify and merge their results yourself. Works for search, review and implementation. Use when the user invokes this skill or asks for subagents / parallel agents.'
argument-hint: '[model] <task>'
disable-model-invocation: true
---

# parallel

Split the task, launch one worker (subagent) per part **all at once**, then merge and verify yourself. You are the lead: you split, brief, review and verify. Workers write the code.

Arguments: `[model] <task>`, e.g. `fix issues 1-4` or `<model> review auth, billing and sync`.

## Defaults

- **Model:** workers use the cheapest fast model your tool offers for subagents, or its default if you can't choose. A model named in the args wins. State the model and the split in your first line.
- **Count:** one worker per real part. Under 3 parts, do it yourself.
- **No subagents available:** say so in one line and do the parts yourself, one after another.
- **Dependent parts** (B needs A's output): run them in waves, not all at once.

## Briefing a worker

A worker knows nothing of this conversation. Every prompt has:

1. Absolute paths and its slice: "You cover ONLY `src/api/`."
2. Read-only or write. Writers get disjoint files; if that's impossible, give each its own worktree and merge the diffs yourself. Never touch the user's main checkout's branch.
3. Do **not** run the full CI, lint or format; at most the one targeted test for its slice.
4. Return shape: findings as `file:line — problem`, or for edits a list of changed files plus anything left undone. No preamble.

## While they run

One status line when each worker finishes. A worker that fails or goes silent gets its slice re-run (or you do it), never reported as clean.

## Merge

- Results are input, not output: dedupe, resolve conflicts by checking the code, spot-check the claims that matter.
- Verify once at the end: the repo's check command (`just ci` if it exists), plus a screenshot for UI work.
- Reply with one merged answer ordered by importance, not one section per worker.
