# to-spec

**Type:** user-invoked, `/to-spec [cycle-slug]`. **Workflow role:** step 2 (spec). **Source:** [SKILL.md](../../skills/to-spec/SKILL.md).

## What it does

Turns the current conversation (normally a grilling session) into a spec at `.scratch/<cycle-slug>/spec.md`. It **doesn't interview you again**: it synthesises what has already been discussed and what it learns from the code. The one thing it checks with you is the test seams.

## When to use it

Right after a grilling session reaches a shared understanding, in the same session, so the conversation is still in context.

## Reads and writes

| Reads | Writes |
|---|---|
| the conversation, the code, `docs/glossary.md`, the design docs of the areas it touches | `.scratch/<cycle-slug>/spec.md` |

## How it works

1. **Pick the cycle slug**: yours if you passed one, or a short kebab-case proposal you confirm. It warns if `.scratch/` isn't git-ignored.
2. **Explore** the code, using the glossary's vocabulary and respecting the decisions in each area's design doc. The spec cites the decisions that constrain it by number (`docs/silver/design.md S4`); it never writes design docs.
3. **Sketch the seams**: the public boundaries the feature will be tested at, the highest and fewest possible (ideally one). It confirms them with you, because `tdd` later tests only at these seams.
4. **Write the spec** from its template: Problem Statement, Solution, a long list of User Stories, Implementation Decisions, Testing Decisions, Out of Scope, Further Notes. It includes no file paths or code snippets, which go stale, except a prototype snippet that captures a decision better than prose.
5. **Report** the path and point at `/to-tickets <slug>`.

## Origin

Adapted from [`to-spec`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/engineering/to-spec) in [mattpocock/skills](https://github.com/mattpocock/skills) v1.3.2, used under the MIT License (see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)).

Upstream published the spec to a configured issue tracker and applied a triage label. Here it always writes to the local cycle folder.
