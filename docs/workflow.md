# The workflow

One **cycle** takes a feature from an idea to reviewed code. Each step is a skill you type, and each step leaves a file behind, so the next step (or a fresh session) picks up from disk instead of from chat history.

```
/grill-me or /grill-with-docs  ->  /to-spec  ->  /to-tickets  ->  /implement or /implement-spec-phased
        (conversation)            spec.md     tickets/*.md        code + build.md + review.md
```

## Before the first cycle in a repo

Run `/jb-skills-setup-claude` (Claude Code) or `/jb-skills-setup-copilot` (Copilot), once per repo. Setup writes the workflow guide where that agent reads instructions, git-ignores `.scratch/`, and offers to move a misplaced glossary into `docs/`. In a client's repo, choose `.git/info/exclude`, and nothing gets committed.

The skills work without setup. They create `.scratch/<cycle>/` themselves and warn if it isn't ignored.

## The steps

| Step | Skill | Input | Output |
|---|---|---|---|
| 1. Grill | `/grill-me` | Your plan, in chat | A shared understanding, in the conversation |
| | `/grill-with-docs` | Your plan, in chat | The same, plus `docs/glossary.md` terms and `docs/adr/` decisions |
| 2. Spec | `/to-spec [slug]` | The grilling conversation | `.scratch/<slug>/spec.md` |
| 3. Tickets | `/to-tickets <slug>` | `spec.md` | `.scratch/<slug>/tickets/NN-<slug>.md` |
| 4. Implement | `/implement <slug>` | spec + tickets | Commits on the current branch, tickets `resolved`, review fixes |
| | `/implement-spec-phased <slug> [N]` | spec + tickets | An integration branch, `build.md`, `review.md` |

Steps 2 and 3 run in the same session as the grilling, because `to-spec` synthesises the conversation without interviewing you again. Step 4 can run in a fresh session: everything it needs is in `.scratch/<slug>/`.

## Choosing between the variants

- **grill-me vs grill-with-docs**: use `grill-with-docs` when the discussion will name or rename domain concepts, or make decisions a future reader would question. Otherwise `grill-me` is lighter.
- **implement vs implement-spec-phased**: use `implement` when the tickets fit one context window and one model is fine. Use `implement-spec-phased` when there are many tickets, when tiers differ (a cheap model for S tickets, opus for L), or when the work should stop and resume across sessions.

## Tickets, tiers and status

Every ticket file starts with three lines:

```
**Status:** ready-for-agent
**Blocked by:** 01, 03
**Tier:** M (sonnet / medium): extends the envelope seam
```

- **Status**: `ready-for-agent`, `ready-for-human` (needs a person: credentials, a console, a decision) or `resolved`. The implement skills set `resolved`.
- **Blocked by**: the ticket graph. Implementers work the **frontier**, meaning the tickets whose blockers are all resolved.
- **Tier**: S, M or L, scored by `to-tickets` from the ticket's signals (see [to-tickets](./skills/to-tickets.md)). `implement-spec-phased` spawns each ticket's subagent at that model. For `implement`, the tier is a hint about which model this session should run on.

## The review

Both implement skills finish with `agent-code-review`. It reviews the diff in two independent subagents, **Spec** (does it do what the spec and tickets asked?) and **Standards** (does it follow the repo's documented conventions, plus a code-smell baseline?), and reports them side by side in `.scratch/<slug>/review.md`. The implement skill then fixes what it found.

## Files at a glance

```
README.md                 the only doc at the repo root
docs/glossary.md          domain terms (grill-with-docs)
docs/adr/NNNN-<slug>.md   decisions (grill-with-docs)
.scratch/<slug>/          one cycle, git-ignored
  spec.md                 to-spec
  tickets/NN-<slug>.md    to-tickets
  build.md                implement-spec-phased
  review.md               agent-code-review
```
