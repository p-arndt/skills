---
name: interview
description: 'Interview the user with structured questions before starting work, so both sides agree on scope, constraints, and done-criteria. Two modes: quick (one sharp round) and deep (rounds that build on each answer until nothing is left that changes the work). Defaults to quick.'
argument-hint: '[quick|deep] [topic]'
disable-model-invocation: true
---

# interview

Ask first, then write down what was agreed. Do not start the work.

Arguments: `[quick|deep] [topic]`.

- `quick` (default): one round, max 3 questions
- `deep`: rounds until nothing open would change the work

Without a topic, use what we were just discussing. If there is nothing, ask "What are we aligning on?".

## Questions

- Up to 4 questions per round. Use your structured question tool if you have one. Otherwise ask in chat with numbered questions and lettered options, so the user can answer "1a 2c", and wait for the reply.
- Read the code, config and history first. Ask only what exists solely in the user's head: intent, priorities, taste, constraints.
- Skip any question whose answers all lead to the same work. Decide small details yourself and list them as assumptions.
- One decision per question, with concrete options. Put your recommendation first, marked `(Recommended)`, with the reason.

## Quick

Ask the three questions that most change the work, usually scope, approach and done-criteria. If an answer contradicts the premise, take one more round of at most 2 and say why.

## Deep

Start with outcome and scope, then constraints, approach, done-criteria and risks. Between rounds, read whatever an answer named, drop what it settled and add what it exposed. Open each round with one line on what you learned.

Follow up when an answer:

- implies an uncosted constraint ("keep the old API working": which clients, for how long?)
- hides a fork ("make it faster": latency, throughput or cost?)
- is free text: your options missed something, so ask what
- conflicts with an earlier one: show both and ask which wins

Stop when nothing open would change the work, not at a round count.

## The agreement

```
**Goal:** <one line>
**Scope:** <in / out>
**Approach:** <one line; deep: the rejected alternative and why>
**Done when:** <observable, checkable conditions>
**Assumptions:** <what you decided instead of asking>
**Open risks:** <deep only>
```

Write it to a file if the work spans sessions, otherwise inline. Ask to proceed and wait for yes. Then build to it. If reality contradicts it mid-work, stop, say which part broke and propose a change.
