# implement

**Type:** user-invoked, `/implement <cycle-slug | spec path | ticket path>`. **Workflow role:** step 4 (implement), single session. **Source:** [SKILL.md](../../skills/implement/SKILL.md).

## What it does

Builds a cycle's tickets in the current session, on the current branch, test-first, one commit per ticket. Then it reviews the result against the spec with `agent-code-review` and fixes what the review finds.

## When to use it

The tickets fit in one context window and one model is good enough for all of them. Pass a single ticket path to build only that ticket. For many tickets, mixed tiers, or work you want to stop and resume, use [implement-spec-phased](./implement-spec-phased.md). `implement` says so itself if the tickets look too big for it.

## Reads and writes

| Reads | Writes |
|---|---|
| `.scratch/<cycle-slug>/spec.md`, `tickets/*.md` | code and commits on the current branch; ticket checkboxes and `**Status:** resolved`; `.scratch/<cycle-slug>/review.md` (through the review) |

## How it works

1. **Load the work**: every unresolved ticket in the cycle, or the one ticket you named. It skips `ready-for-human` tickets and anything blocked by one, and lists them at the end.
2. **Work the frontier**, lowest number first. For each ticket it loads `tdd`, builds at the spec's agreed seams, runs type checks and single tests along the way, revises the area's design doc in the same commit when the ticket changes a decision it explains, ticks the acceptance criteria, sets `resolved`, and commits.
3. **Run the full suite** once at the end.
4. **Review** with `agent-code-review` from the session's starting commit, and commit the fixes.
5. **Report**: resolved, skipped, review findings, leftovers.

## Origin

Adapted from [`implement`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/engineering/implement) in [mattpocock/skills](https://github.com/mattpocock/skills) v1.3.2, used under the MIT License (see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)).

Upstream `implement` fetched work from a configured tracker and committed once at the end. Here it reads the local cycle, commits per ticket (each ticket is a complete slice), and uses the plugin-qualified `jb-skills:tdd` / `jb-skills:agent-code-review` so it never picks up a same-named skill from another plugin.
