# grill-with-docs

**Type:** user-invoked, `/grill-with-docs`. **Workflow role:** step 1 (grill). **Source:** [SKILL.md](../../skills/grill-with-docs/SKILL.md), [GLOSSARY-FORMAT.md](../../skills/grill-with-docs/GLOSSARY-FORMAT.md), [DESIGN-DOC-FORMAT.md](../../skills/grill-with-docs/DESIGN-DOC-FORMAT.md).

## What it does

Everything [grill-me](./grill-me.md) does, plus **domain modelling**: it sharpens the project's language as the plan is discussed, and writes it down the moment it settles. Resolved terms go into `docs/glossary.md`. Decisions that clear the bar go into the design doc of the area they belong to (`docs/<area>/design.md`, or `docs/design.md` in a single-area repo), numbered with the area's prefix (`S1`, `S2`, ...) so specs, tickets and code can cite them.

## When to use it

The plan introduces or changes domain concepts, the team's words for things are fuzzy, or the discussion will make decisions a future reader would question. For a plan where the language is already clear, `grill-me` is lighter.

## Reads and writes

| Reads | Writes |
|---|---|
| `docs/glossary.md`, the area's design doc, the code under discussion | `docs/glossary.md` (created on the first resolved term), `docs/<area>/design.md` (only when you agree to a decision; created on the first one, with the area name confirmed) |

## How it works

The grilling rounds run as in `grill-me`, including [how questions are asked](./grill-me.md#how-questions-are-asked) through the question tools in Claude Code and Copilot. Alongside them it:

- **Challenges terms** that conflict with the glossary ("the glossary says X, you seem to mean Y").
- **Sharpens fuzzy words** into one canonical term, listing the rejected synonyms under `_Avoid_`.
- **Tests boundaries with concrete scenarios** and edge cases.
- **Checks claims against the code**, and surfaces contradictions.
- **Writes glossary entries inline**, as soon as they're resolved, never in a batch at the end. The glossary holds definitions only, never implementation detail.
- **Challenges the plan against numbered decisions** in the design doc, and asks whether a contradiction means revising the decision or changing the plan.
- **Offers a design-doc entry sparingly**: only when a decision is hard to reverse, surprising without context, **and** the result of a real trade-off. An entry is the decision, the options considered (including dropped ones) and its evidence, labelled honestly (*researched*, *prototyped*, *measured*, *verified in integration*, or the user's *decision*). A changed decision is revised in place, never superseded by a new file.

**Voice mode** (`/grill-with-docs voice`, or when you are clearly speaking) works as in [grill-me](./grill-me.md), and also says each new term or design decision aloud and waits for your yes before writing it, because speech recognition mangles names.

### Why design docs, not ADRs

An ADR folder spreads one area's reasoning across many small files, and superseded ADRs pile up or vanish. A design doc per area keeps every decision for that area, its alternatives and its evidence in one place a reader (or agent) can load before touching the code, and revising in place keeps it true to the code. Numbered decisions still give ADRs' main benefit: a stable thing to cite.

## Origin

Adapted from [`grill-with-docs`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/engineering/grill-with-docs), [`grilling`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/productivity/grilling) and [`domain-modeling`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/engineering/domain-modeling) in [mattpocock/skills](https://github.com/mattpocock/skills) v1.3.2, used under the MIT License (see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)).

Upstream it was a wrapper calling two shared skills, `grilling` and `domain-modeling`. Both are inlined here. The glossary moved from the repo root (`GLOSSARY.md`, with multi-context `GLOSSARY-MAP.md` support) to a single `docs/glossary.md`. Upstream's ADRs (`docs/adr/NNNN-<slug>.md`, from `ADR-FORMAT.md`) were replaced by per-area design docs: `DESIGN-DOC-FORMAT.md` keeps upstream's three-part bar and its "What qualifies" list, and adds areas, numbering, evidence labels and revising in place. Voice mode and the question-tool guidance are additions of this repo.
