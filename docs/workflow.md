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
| | `/grill-with-docs` | Your plan, in chat | The same, plus `docs/glossary.md` terms and numbered decisions in the area's `docs/<area>/design.md` |
| 2. Spec | `/to-spec [slug]` | The grilling conversation | `.scratch/<slug>/spec.md` |
| 3. Tickets | `/to-tickets <slug>` | `spec.md` | `.scratch/<slug>/tickets/NN-<slug>.md` |
| 4. Implement | `/implement <slug>` | spec + tickets | Commits on the current branch, tickets `resolved`, review fixes |
| | `/implement-spec-phased <slug> [N]` | spec + tickets | An integration branch, `build.md`, `review.md` |

Steps 2 and 3 run in the same session as the grilling, because `to-spec` synthesises the conversation without interviewing you again. Step 4 can run in a fresh session: everything it needs is in `.scratch/<slug>/`.

## Choosing between the variants

- **grill-me vs grill-with-docs**: use `grill-with-docs` when the discussion will name or rename domain concepts, or make decisions a future reader would question. Otherwise `grill-me` is lighter.
- **implement vs implement-spec-phased**: use `implement` when the tickets fit one context window and one model is fine. Use `implement-spec-phased` when there are many tickets, when tiers differ (in Claude Code, sonnet for S tickets and opus for L), or when the work should stop and resume across sessions.

## Tickets, tiers and status

Every ticket file starts with three lines:

```
**Status:** ready-for-agent
**Blocked by:** 01, 03
**Tier:** M (medium): extends the envelope seam
```

- **Status**: `ready-for-agent`, `ready-for-human` (needs a person: credentials, a console, a decision) or `resolved`. The implement skills set `resolved`.
- **Blocked by**: the ticket graph. Implementers work the **frontier**, meaning the tickets whose blockers are all resolved.
- **Tier**: S, M or L, scored by `to-tickets` from the ticket's signals (see [to-tickets](./skills/to-tickets.md)). The tier sets effort and names no model, so tickets work in either harness. `implement-spec-phased` maps it to a model per harness: in Claude Code, `sonnet` for S and M and `opus` for L; in Copilot, the session's model for every ticket, unless you name one at the approval gate. To run on Copilot Fusion, pick it in the model picker: Standard for S and M work, High or Max for L. Fusion doesn't pin subagents, and GitHub doesn't document whether they inherit it. For `implement`, the tier is a hint about the model or effort level to run the session at.

## The review

Both implement skills finish with `agent-code-review`. It reviews the diff in two independent subagents, **Spec** (does it do what the spec and tickets asked?) and **Standards** (does it follow the repo's documented conventions, plus a code-smell baseline?), and reports them side by side in `.scratch/<slug>/review.md`. The implement skill then fixes what it found.

## Design docs

Decisions live in one **design doc per area** (package, component or subsystem): `docs/<area>/design.md`, or `docs/design.md` when the repo has one area. Each decision is numbered with the area's prefix (`S1`, `S2`, ... for silver), states the options considered (including dropped ones) and labels its evidence honestly: *researched*, *prototyped*, *measured*, *verified in integration*, or the user's *decision*. Only decisions that are hard to reverse, surprising without context and a real trade-off get a number; smaller ones can sit in the narrative.

- **Read** by every skill before it works in an area, with the glossary.
- **Written** by `grill-with-docs` when a decision lands, and by the implement skills when a ticket changes one.
- **Cited** by number from specs, tickets, code comments and other docs (`docs/silver/design.md S4`).
- **Revised in place** when the code moves on, in the same change as the code: what changed, when and why, with the dropped option kept under *Considered*. Git keeps the history.
- **Checked** by `agent-code-review`, which flags code that contradicts a decision or changes behaviour without updating its doc.

Operator docs (`docs/<area>/configuration.md` and so on) state only what the code accepts; the why stays in the design doc. The full format is in [DESIGN-DOC-FORMAT.md](../skills/grill-with-docs/DESIGN-DOC-FORMAT.md).

## Files at a glance

```
README.md                 the only doc at the repo root
docs/glossary.md          domain terms (grill-with-docs)
docs/<area>/design.md     decisions per area (grill-with-docs, implement skills)
.scratch/<slug>/          one cycle, git-ignored
  spec.md                 to-spec
  tickets/NN-<slug>.md    to-tickets
  build.md                implement-spec-phased
  review.md               agent-code-review
```
