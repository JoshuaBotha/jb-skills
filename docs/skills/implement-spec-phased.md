# implement-spec-phased

**Type:** user-invoked, `/implement-spec-phased <cycle-slug> [phase size, default 5]`. **Workflow role:** step 4 (implement), multi-session. **Source:** [SKILL.md](../../skills/implement-spec-phased/SKILL.md), [PHASES.md](../../skills/implement-spec-phased/PHASES.md), [BUILD-LOG.md](../../skills/implement-spec-phased/BUILD-LOG.md).

## What it does

Builds a whole cycle on one **integration branch**, a **phase** of N tickets at a time. Each ticket gets its own git worktree and its own implementer subagent, started at the model and effort its tier maps to in the harness you run it in. A merger subagent lands tickets one at a time. Progress lives in a **build log** on disk, so each phase can run in a fresh session and a killed run resumes where it stopped.

## When to use it

Many tickets; tiers that differ enough that different models or effort levels are worth it (in Claude Code, sonnet for S tickets and opus for L); or work that should pause at checkpoints. For a handful of tickets, [implement](./implement.md) is simpler.

## Reads and writes

| Reads | Writes |
|---|---|
| `.scratch/<cycle-slug>/spec.md`, `tickets/*.md` (including their `Tier` lines), `build.md` | `.scratch/<cycle-slug>/build.md`; worktrees at `<repo>-worktrees/<NN>` on branches `<cycle>/<NN>`; the integration branch (`feat/<cycle>` or the repo's convention); ticket `Status: resolved`; `review.md`; optionally a draft PR |

## How it works

1. **Load state** from the build log, or start a new one.
2. **Plan**: take each ticket's tier from its `Tier` line (missing means M, flagged), then group the ticket graph into phases of at most N, in dependency order. Review is always the last phase.
3. **Approval gate**: shows the ticket table and phase plan, and stops. You can override tiers and phases, by telling it or by editing `build.md`. The log on disk wins.
4. **Resume**: creates or reuses the integration branch, named by the repo's convention, and recovers in-progress tickets from their worktrees.
5. **Implement the phase**: up to 3 implementers in parallel. Each builds test-first with `tdd`, commits after each green cycle, revises the area's design doc when the ticket changes a decision it explains, runs the full suite, and merges the integration tip. A stuck ticket is retried once a tier higher, then marked `blocked`.
6. **Merge** one ticket at a time, and set its ticket file to `resolved`.
7. **Phase gate**: reports what merged, what's blocked, and the exact command to continue (`/clear`, then the same command). The session ends there.
8. **Review phase**: `agent-code-review` on the integration branch, fixes in one implementer (opus in Claude Code), then worktrees are removed and any draft PR is marked ready.

## Ticket states in the build log

`queued`, `in-progress`, `implemented`, `merged`, `blocked`, and `human` for a `ready-for-human` ticket, which counts as done once its file says `resolved`.

## Harness notes

Tickets name no model. At the plan step the skill fills each build-log row's Model for the harness it runs in: `sonnet` or `opus` in Claude Code, and `session` in Copilot. A `session` subagent gets no model, so it runs at the session's model; the skill never picks one by name, even though Copilot offers Claude models. You can name a model per ticket at the approval gate. Tiers still set effort, where the harness supports it.

To run on Copilot Fusion, pick **Copilot Fusion** in the model picker before starting: Fusion Standard for cycles of S and M tickets, High or Max when L tickets dominate. GitHub documents that Fusion "doesn't start" subagents and gives no Fusion identifier for a subagent's model, so whether the implementers inherit Fusion isn't documented. Hover over the effort-level label under a response to see which models ran.

## Origin

Starts from [`implement-spec`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/engineering/implement-spec) in [mattpocock/skills](https://github.com/mattpocock/skills) v1.3.2, used under the MIT License (see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)).

A personal skill built on upstream `implement-spec`. In moving it here, triage scoring moved out to `to-tickets` (it now reads tiers rather than scoring), and the build log moved into the cycle folder.
