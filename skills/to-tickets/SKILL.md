---
name: to-tickets
description: "Break a spec (or the current conversation) into tracer-bullet tickets under .scratch/<cycle>/tickets/, each with its blocking edges and a complexity tier."
argument-hint: "[cycle slug or spec path]"
disable-model-invocation: true
license: "MIT. Adapted from mattpocock/skills (Copyright (c) 2026 Matt Pocock); see THIRD_PARTY_NOTICES.md at the jb-skills repo root."
---

# To Tickets

Break a spec, plan or conversation into **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it and the **tier** that says how hard it is and how much effort to spend on it.

## Process

### 1. Gather context

Find the cycle. If the user passed a cycle slug or spec path (`$ARGUMENTS`, or in their message if that placeholder wasn't filled in), read `.scratch/<cycle-slug>/spec.md` in full. With no argument, use the spec written earlier in this conversation. Failing that, ask which `.scratch/` cycle to use. If there is no spec at all, work from the conversation and propose a cycle slug.

If `.scratch/<cycle-slug>/tickets/` already holds tickets, ask whether to replace them or add to them (continuing the numbering).

### 2. Explore the codebase

If you haven't already, explore the code the spec touches. Use the vocabulary in `docs/glossary.md` in ticket titles and descriptions, and read and respect the decisions in the design doc of each area the spec touches (`docs/<area>/design.md`, or `docs/design.md`). When a ticket must follow a decision, cite it by doc and number (`docs/silver/design.md S4`) in the ticket. If either is missing, carry on.

Look for chances to prefactor the code so the implementation is easier: "make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests): vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Any prefactoring comes first

</vertical-slice-rules>

Give each ticket its **blocking edges**: the other tickets that must be resolved before it can start. A ticket with no blockers can start immediately.

Mark each ticket `ready-for-agent`, or `ready-for-human` when it needs a person (credentials, a console click-through, a decision only they can make).

Give each `ready-for-agent` ticket a **tier** (S, M or L) with its effort and a few-word reason, following [TIERS.md](TIERS.md). Tiers name no model: the implement skills map them to one per harness.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so one edit breaks many call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand, migrate, contract**:

1. Expand: add the new form beside the old, so nothing breaks.
2. Migrate the call sites in batches sized by blast radius (per package, per directory). Each batch is its own ticket, blocked by the expand, and CI stays green because the old form still exists.
3. Contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch.

When even the batches can't stay green alone, keep the sequence but have them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 4. Quiz the user

Present the breakdown as a numbered list. For each ticket show:

- **Title**: short and descriptive
- **Blocked by**: which tickets (if any) must be resolved first
- **Status**: `ready-for-agent` or `ready-for-human`
- **Tier**: tier, effort, and the reason
- **What it delivers**: the end-to-end behaviour this ticket makes work

Ask:

- Does the granularity feel right (too coarse, too fine)?
- Are the blocking edges right: does each ticket depend only on tickets that really gate it?
- Do the tiers look right?
- Should any tickets be merged or split?

Iterate until the user approves the breakdown.

### 5. Write the tickets

Write one file per ticket at `.scratch/<cycle-slug>/tickets/<NN>-<slug>.md`, numbered from `01` in dependency order (blockers first), using the template below. Never put several tickets in one file.

Avoid specific file paths and code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note that it came from a prototype. Trim it to the decision-rich parts.

Then report the tickets written and name the next step: `/implement <cycle-slug>` when the tickets fit one session, or `/implement-spec-phased <cycle-slug>` for larger work.

<ticket-template>

# <NN>: <Ticket title>

**Status:** ready-for-agent

**Blocked by:** <ticket numbers, or "None (can start immediately)">

**Tier:** <S|M|L> (<effort>): <reason>

**Spec:** `.scratch/<cycle-slug>/spec.md` <sections or user-story numbers this ticket covers>

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective, not a layer-by-layer implementation list.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

</ticket-template>

For a `ready-for-human` ticket, omit the `Tier` line and say in **What to build** what the person has to do.
