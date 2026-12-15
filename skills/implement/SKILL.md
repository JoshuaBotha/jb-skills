---
name: implement
description: "Implement a cycle's spec and tickets (or a single ticket) in this session, test-first, then review the result against the spec."
argument-hint: "<cycle slug, spec path or ticket path>"
disable-model-invocation: true
license: "MIT. Adapted from mattpocock/skills (Copyright (c) 2026 Matt Pocock); see THIRD_PARTY_NOTICES.md at the jb-skills repo root."
---

Implement the work in a `.scratch/` cycle, in this session.

## 1. Load the work

Take the argument (`$ARGUMENTS`, or from the user's message if that placeholder wasn't filled in):

- **A cycle slug or spec path**: read `.scratch/<cycle-slug>/spec.md` and every ticket in `.scratch/<cycle-slug>/tickets/`. The work is every ticket not yet `resolved`.
- **A ticket path or number**: read that ticket and its cycle's spec. The work is that one ticket. State its title before starting.
- **Nothing, or ambiguous**: ask.

If the cycle has no tickets, work from the spec directly, in the order its user stories suggest.

Skip `ready-for-human` tickets, and any ticket blocked by one that isn't `resolved`. List them for the user at the end.

If the tickets are many, or their tiers differ enough to want different models or effort levels (in Claude Code, `opus` for L tickets; in Copilot, a higher Copilot Fusion level), say so before starting: `/implement-spec-phased <cycle-slug>` builds them in phases with one subagent per ticket.

## 2. Build, ticket by ticket

Work the **frontier**: any ticket whose blockers are all `resolved`, lowest number first. For each ticket:

1. Build it test-first at the seams agreed in the spec. Load the `tdd` skill for the loop (in Claude Code: call the Skill tool with `jb-skills:tdd`).
2. Run type checking and the single test files you're working on regularly.
3. If the ticket changes behaviour that a numbered decision in the area's design doc (`docs/<area>/design.md`) explains, or settles a new decision that is hard to reverse, surprising without context and the result of a real trade-off, revise the design doc in the same commit: in place, saying what changed and why, with the dropped option kept under *Considered*.
4. When its acceptance criteria are met, tick them in the ticket file and set `**Status:** resolved`.
5. Commit to the current branch, naming the ticket in the message.

Run the full test suite once all tickets are built, and fix what it finds.

## 3. Review

Load the `agent-code-review` skill (in Claude Code: call the Skill tool with `jb-skills:agent-code-review`). Pass it the commit this session started from as the fixed point and the cycle's spec. Fix what it raises, and commit the fixes on top.

## 4. Report

Summarise: tickets resolved, tickets skipped and why, the review's findings and what was fixed, and anything left for the user.
