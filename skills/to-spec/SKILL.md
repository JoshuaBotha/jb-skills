---
name: to-spec
description: "Turn the current conversation into a spec at .scratch/<cycle>/spec.md: no interview, just synthesis of what you've already discussed."
argument-hint: "[cycle slug]"
disable-model-invocation: true
license: "MIT. Adapted from mattpocock/skills (Copyright (c) 2026 Matt Pocock); see THIRD_PARTY_NOTICES.md at the jb-skills repo root."
---

This skill takes the current conversation and your understanding of the codebase, and writes a spec. Do NOT interview the user; synthesise what you already know.

## Process

1. **Pick the cycle.** The spec lives at `.scratch/<cycle-slug>/spec.md`. If the user passed a slug (`$ARGUMENTS`, or in their message if that placeholder wasn't filled in), use it. Otherwise propose a short kebab-case slug for the feature and confirm it. If `.scratch/<cycle-slug>/spec.md` already exists, ask whether to replace it or pick another slug. If `.scratch/` isn't git-ignored (`git check-ignore -q .scratch/` fails), warn the user and suggest `/jb-skills-setup-claude` or `/jb-skills-setup-copilot`, but carry on.

2. **Explore** the repo to understand the current state of the code, if you haven't already. Use the vocabulary in `docs/glossary.md` throughout the spec, and read and respect the decisions in the design doc of each area the feature touches (`docs/<area>/design.md`, or `docs/design.md`). Where a decision constrains the spec, cite it by doc and number (`docs/silver/design.md S4`). If either is missing, carry on. Don't write design docs here: that's `/grill-with-docs` before, and the implement skills during.

3. **Sketch the seams** at which the feature will be tested. Prefer existing seams to new ones, and use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the codebase, the better: the ideal is one. Check with the user that the seams match their expectations.

4. **Write** the spec to `.scratch/<cycle-slug>/spec.md` using the template below, creating the folder if needed.

5. **Report** the path, and name the next step: `/to-tickets <cycle-slug>`.

<spec-template>

# <Feature title>

## Problem Statement

The problem the user faces, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A LONG, numbered list of user stories, each in the format:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

The list should be extensive and cover every aspect of the feature.

## Implementation Decisions

The implementation decisions that were made. This can include:

- The modules that will be built or modified
- The interfaces of those modules that will change
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets: they go stale quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note that it came from a prototype. Trim it to the decision-rich parts.

## Testing Decisions

The testing decisions that were made. Include:

- What makes a good test here (test external behaviour, not implementation details)
- The agreed seams, and which modules are tested at each
- Prior art for the tests (similar tests already in the codebase)

## Out of Scope

What this spec deliberately doesn't cover.

## Further Notes

Anything else about the feature.

</spec-template>
