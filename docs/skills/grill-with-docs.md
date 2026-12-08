# grill-with-docs

**Type:** user-invoked, `/grill-with-docs`. **Workflow role:** step 1 (grill). **Source:** [SKILL.md](../../skills/grill-with-docs/SKILL.md), [GLOSSARY-FORMAT.md](../../skills/grill-with-docs/GLOSSARY-FORMAT.md), [ADR-FORMAT.md](../../skills/grill-with-docs/ADR-FORMAT.md).

## What it does

Everything [grill-me](./grill-me.md) does, plus **domain modelling**: it sharpens the project's language as the plan is discussed, and writes it down the moment it settles. Resolved terms go into `docs/glossary.md`. Decisions that clear the ADR bar go into `docs/adr/NNNN-<slug>.md`.

## When to use it

The plan introduces or changes domain concepts, the team's words for things are fuzzy, or the discussion will make decisions a future reader would question. For a plan where the language is already clear, `grill-me` is lighter.

## Reads and writes

| Reads | Writes |
|---|---|
| `docs/glossary.md`, `docs/adr/`, the code under discussion | `docs/glossary.md` (created on the first resolved term), `docs/adr/NNNN-<slug>.md` (only when you agree to one) |

## How it works

The grilling rounds run as in `grill-me`. Alongside them it:

- **Challenges terms** that conflict with the glossary ("the glossary says X, you seem to mean Y").
- **Sharpens fuzzy words** into one canonical term, listing the rejected synonyms under `_Avoid_`.
- **Tests boundaries with concrete scenarios** and edge cases.
- **Checks claims against the code**, and surfaces contradictions.
- **Writes glossary entries inline**, as soon as they're resolved, never in a batch at the end. The glossary holds definitions only, never implementation detail.
- **Offers an ADR sparingly**: only when a decision is hard to reverse, surprising without context, **and** the result of a real trade-off. ADRs are a short paragraph by default.

## Origin

Upstream it was a wrapper calling two shared skills, `grilling` and `domain-modeling`. Both are inlined here. The glossary moved from the repo root (`GLOSSARY.md`, with multi-context `GLOSSARY-MAP.md` support) to a single `docs/glossary.md`.
