# Build log

## Template

```markdown
# Build: <cycle>

Spec: <absolute path to .scratch/<cycle>/spec.md>
Integration branch: <name, or "none yet">
Draft PR: <url, or "none">
Exploration notes: <absolute dir, or "none">
Phase size: <N>
Approved: no
Current phase: 1

## Phases

- P1: 01, 02, 03, 04, 05
- P2: ...
- R: agent-code-review + fixes

## Tickets

| # | Title | Tier | Model / effort | Why | Phase | State | Branch | Worktree | Merge SHA |
|---|---|---|---|---|---|---|---|---|---|
| 01 | ... | M | sonnet / medium | extends the envelope seam | P1 | queued | | | |
| 12 | [human] ... | | | | | human | | | |

## Events

- <date> P1 started
- <date> 04 escalated M→L: <reason>
```

## Ticket states

- `queued`: not started.
- `in-progress`: worktree and branch exist; an implementer owns it, or did before the run stopped.
- `implemented`: the implementer reported done; awaiting merge.
- `merged`: on the integration branch; the Merge SHA is filled in.
- `blocked`: stuck after escalation; the reason is in Events.
- `human`: a `ready-for-human` ticket; it changes to `merged` only once its ticket file says `**Status:** resolved`.

The user may edit Tier, Model / effort and Phase directly; the log as it stands on disk wins over the tickets' Tier lines and any earlier plan.
