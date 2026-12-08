# agent-code-review

**Type:** model-invoked (the agent loads it; you can also type `/agent-code-review`). **Workflow role:** the last step of both implement skills. **Source:** [SKILL.md](../../skills/agent-code-review/SKILL.md).

## What it does

Reviews the changes since a fixed point (a commit, branch, tag or `main`) on **two axes**, each in its own subagent with a fresh context:

- **Spec**: does the diff do what the cycle's `spec.md` and tickets asked for? It looks for missing or partial requirements, scope creep, and requirements implemented wrongly, quoting the spec line for each finding.
- **Standards**: does the diff follow the repo's documented conventions (`CLAUDE.md`, `AGENTS.md`, Copilot instructions, `CONTRIBUTING.md`, ...)? It also reads the design doc of each area the diff touches, and flags code that contradicts a numbered decision, or that changes behaviour a decision explains without updating the doc. And it checks a baseline of twelve Fowler code smells, which are always judgement calls and are overridden by any documented repo standard.

Both reports are shown side by side, never merged or reranked, because a change can pass one axis and fail the other. In a cycle, the report also goes to `.scratch/<cycle-slug>/review.md`.

## When to use it

The implement skills call it automatically. Ask for it yourself to review a branch, a PR or work in progress against a spec ("review since main against the silver-cleaning spec").

## Reads and writes

| Reads | Writes |
|---|---|
| `git diff --merge-base <fixed-point>`, untracked files, the commit list, `.scratch/<cycle>/spec.md` + `tickets/`, the repo's standards files, the design docs of the areas touched | `.scratch/<cycle>/review.md` (when the spec came from a cycle) |

## How it works

1. **Pin the fixed point**, and fail early on a bad ref or an empty diff.
2. **Find the spec**: a path or slug that was passed in, else a cycle matching the branch name or the tickets named in commits, else ask. With no spec, the Spec axis is skipped.
3. **Find the standards files** and the touched areas' design docs, and attach the smell baseline.
4. **Run both subagents in parallel**, each with only the diff commands, its sources and a brief of under 400 words.
5. **Aggregate** under `## Spec` and `## Standards`, with one summary line naming the worst issue on each axis.

## Origin

Adapted from [`code-review`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/engineering/code-review) in [mattpocock/skills](https://github.com/mattpocock/skills) v1.3.2, used under the MIT License (see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)).

Upstream `code-review`, renamed because Claude Code and Copilot CLI both ship a built-in `code-review` that a bare name would hit. The new name says what it is: a code review run by agents, on two axes. It now finds the spec in the local cycle folder instead of an issue tracker, and writes `review.md`.
