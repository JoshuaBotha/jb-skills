# grill-me

**Type:** user-invoked, `/grill-me`. **Workflow role:** step 1 (grill). **Source:** [SKILL.md](../../skills/grill-me/SKILL.md).

## What it does

Interviews you relentlessly about a plan until you and the agent share one understanding of it. It never acts on the plan; its output is the conversation, which `/to-spec` then turns into a spec.

## When to use it

You have an idea, a plan or a design to stress-test before building. Use [grill-with-docs](./grill-with-docs.md) instead when the discussion will name domain concepts or settle hard-to-reverse decisions that should be written down.

## How it works

- The plan is a **design tree**: each decision branches into the decisions that depend on it.
- The **frontier** is every decision whose prerequisites are settled. Each **round** asks the whole frontier at once, numbered, each question with a recommended answer and worded so "yes" accepts it.
- Your answers move the frontier outward; the next round asks what has just become answerable. Questions that depend on another question still open in the same round wait for a later round.
- **Facts are the agent's job, decisions are yours.** Anything it can look up (code, files, docs) it finds itself, using a subagent for broad searches, rather than asking you.
- **Voice mode** (`/grill-me voice`, or when you are clearly speaking) asks one short question at a time instead of a whole round, checks back on anything it may have misheard, recaps every few decisions, and keeps a written decision log on screen for `/to-spec`.
- It's done when the frontier is empty and you confirm the shared understanding. Then it points at `/to-spec`.

A very long session usually means the scope is too big for one cycle: split it.

## Origin

Adapted from [`grill-me`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/productivity/grill-me) and [`grilling`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/productivity/grilling) in [mattpocock/skills](https://github.com/mattpocock/skills) v1.3.2, used under the MIT License (see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)).

Upstream `grill-me` was a one-line wrapper that called a shared `grilling` skill. Here the grilling content is inlined, so no cross-skill call is needed. Voice mode is an addition of this repo.
