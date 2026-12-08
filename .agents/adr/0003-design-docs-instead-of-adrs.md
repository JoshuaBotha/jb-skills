# Record target-repo decisions in per-area design docs, not ADRs

[ADR 0001](./0001-adopt-slim-matt-pocock-skills.md) kept upstream's ADRs: `grill-with-docs` wrote `docs/adr/NNNN-<slug>.md`, and the other skills respected them. In practice, real repos built with the workflow (aws-lakehouse-ingest first) kept their decisions in one design doc per package instead, and needed a "No ADRs" override in every repo to stop the skills writing ADRs beside them.

## Decision

The workflow records decisions in a **design doc per area**: `docs/<area>/design.md`, or `docs/design.md` in a single-area repo. The format is `skills/grill-with-docs/DESIGN-DOC-FORMAT.md`:

- Decisions are numbered within the doc with an area prefix (`S1`, `O14`), so specs, tickets, code and other docs can cite them. A doc's existing numbering is kept.
- Each decision states the options considered (dropped ones included) and labels its evidence honestly (*researched*, *prototyped*, *measured*, *verified in integration*, *decision*).
- A changed decision is revised in place, in the same change as the code, rather than superseded by a new file. Numbers are never reused.
- Upstream's bar for recording a decision (hard to reverse, surprising, a real trade-off) is unchanged.
- Skills read the glossary and the area's design doc before working there. `agent-code-review` flags code that contradicts a decision, or changes behaviour without updating the doc.

The setup skills detect an existing `docs/adr/` (or `adr/` elsewhere) and offer to leave it for the user to fold in, or to keep ADRs through a repo override. They never convert ADRs themselves.

This repo's own decisions stay in `.agents/adr/`: they are few, cross-cutting, and about the plugin rather than an area of code.

## Considered options

- **Keep ADRs, and let repos override them.** Rejected: the override was needed in every real repo, and an ADR folder scatters one area's reasoning across many files that a reader must find and stitch together before changing that area.
- **Read `docs/adr/` as a fallback in every skill.** Rejected: two places to look for decisions, forever. The setup skill's opt-in override covers repos that want to keep ADRs.
- **Supersede decisions with new entries, as ADRs do.** Rejected: the doc would grow a trail of dead entries. Revising in place keeps it true to the code; git and the *Considered* list keep the history.

## Consequences

- Breaking for repos that already have `docs/adr/`: the skills no longer read or write it until setup is re-run and the user picks an option.
- The setup template gains a `### Repo overrides` subsection that re-runs keep, so hand-written overrides survive.
