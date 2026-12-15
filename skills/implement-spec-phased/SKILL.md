---
name: implement-spec-phased
description: "Implement a cycle's spec and tickets in resumable phases, with one subagent per ticket at the effort its tier sets."
argument-hint: "<cycle slug or spec path> [phase size, default 5]"
disable-model-invocation: true
license: "MIT. Adapted from mattpocock/skills (Copyright (c) 2026 Matt Pocock); see THIRD_PARTY_NOTICES.md at the jb-skills repo root."
---

Arguments: `$ARGUMENTS` (if that placeholder wasn't filled in, take them from the user's message). The first is the cycle slug or spec path; the optional second is the **phase size** N (default 5).

The cycle lives at `.scratch/<cycle-slug>/`: the spec at `spec.md`, one ticket per file in `tickets/`, written by `/to-spec` and `/to-tickets`.

The goal is the entire spec implemented on a single **integration branch**, every ticket set to `**Status:** resolved`, built in **phases** of N tickets so the work can stop cleanly at a phase gate and resume in a fresh session.

The tickets are a **task graph** with blocking relationships, so there is always a **frontier** of tickets ready to grab. Talk to subagents sparsely, through **context pointers** (absolute paths to the spec, tickets, notes, build log, and commit SHAs) rather than restating their content.

## The build log

The **build log** at `.scratch/<cycle-slug>/build.md` (in the main checkout) is the single source of truth for progress. Re-read it at the start of every run and update it after every state change, so a run killed at any moment resumes from disk. Its format and ticket states are in [BUILD-LOG.md](BUILD-LOG.md).

## Steps

1. **Load state.** Read the spec, every ticket, and the build log if one exists. Then branch:
   - No build log: go to step 2.
   - Build log with `Approved: no`: show the plan again (step 3) and wait.
   - Build log with `Approved: yes`: go to step 4.

2. **Plan.** Take each agent ticket's tier and effort from its `**Tier:**` line (set by `/to-tickets`). A ticket with no tier defaults to M (medium) and is flagged at the approval gate. A Tier line from before tiers went model-neutral, such as `M (sonnet / medium)`, gives its tier and effort; ignore the model it names. Fill each row's Model by the harness you're running in:
   - Claude Code: `sonnet` for S and M, `opus` for L.
   - GitHub Copilot, or any other harness: `session`, meaning the subagent runs at the session's model (Copilot Fusion, or whatever the user picked). Never choose a model by name yourself, not even a Claude model the harness offers. Only a model the user names at the approval gate replaces `session`.

   Group the graph into phases following [PHASES.md](PHASES.md). Create the build log from the template in [BUILD-LOG.md](BUILD-LOG.md) with `Approved: no`. Done when every ticket has a row and every agent ticket has a tier and a phase.

3. **Approval gate.** Show the user the ticket table and the phase plan. Flag every ticket that defaulted to M, and every `ready-for-human` ticket that blocks an agent ticket. Stop and wait. Apply any overrides the user gives to the build log. When the user approves, set `Approved: yes` and continue to step 4.

4. **Resume.** Make the integration branch if the log has none, and record it. Name it by the repo's convention, never `<cycle>/integration`: check `git branch -a`, `git log --oneline` and recent PR titles (`gh pr list --state all`, when `gh` works here) first. For the usual `<type>/<slug>` scheme use `feat/<cycle>` (or `fix/`, `refactor/`, `docs/` to match the spec's nature). A PR's head branch can't be renamed later, so get it right here. Ticket branches stay `<cycle>/<NN>`, which doesn't clash with `feat/<cycle>`. For each ticket row in the current phase:
   - `merged`: skip.
   - `in-progress` with its worktree present: spawn an implementer (step 5) at the logged tier into that worktree, told to continue from the existing commits.
   - `in-progress` with its worktree gone: run `git worktree prune`, clear the row's Worktree, and set it back to `queued`. Step 5 recreates it.
   - `implemented`: hand to the merger (step 6).

   If the user asked for a PR, open a draft PR after the first merge, and record its URL. Its title follows the repo's convention (match recent PR titles and merge commits, for example Conventional Commits `feat: ...` in lowercase), never a bare feature name.

5. **Implement the current phase.** Keep up to 3 implementers running in the background at once, drawn from the current phase's frontier. For each ticket:
   - Create its worktree yourself at `<repo>-worktrees/<NN>` (a sibling of the repo) on branch `<cycle>/<NN>`: `git worktree add <path> -b <branch> <integration branch>`, or `git worktree add <path> <branch>` when the branch survives from an earlier run. Log the path and branch with state `in-progress` before spawning.
   - Spawn the implementer as a subagent with a fresh context, setting its model and effort from the ticket's row (in Claude Code: the Agent tool's `model` and `effort`). When the row's Model is `session`, leave the subagent's model unset. Pass the effort only where the harness supports it. Its prompt carries pointers only: absolute paths to the spec, the ticket, the exploration notes if any, and its worktree, plus the integration branch name. `.scratch/` is git-ignored, so it is absent from worktrees: the paths must point into the main checkout.
   - The implementer:
     1. confirms its worktree is based on the integration branch;
     2. builds the ticket test-first by loading the `tdd` skill (in Claude Code: the Skill tool with `jb-skills:tdd`);
     3. makes a WIP commit after each green cycle;
     4. if the ticket changes behaviour that a numbered decision in the area's design doc (`docs/<area>/design.md`) explains, or settles a new decision that is hard to reverse, surprising without context and the result of a real trade-off, revises the design doc in the same branch: in place, saying what changed and why;
     5. runs the full suite;
     6. merges the integration branch tip into its branch;
     7. reports one line: done, or stuck with the reason.
   - On done, set the row to `implemented`. On stuck, re-spawn once into the same worktree one tier higher (S to M to L; L stays L at `effort: max`), with the higher tier's model from step 2 and log the escalation. Stuck twice: set the row to `blocked` with the reason and continue with the rest of the phase.

   (Optional, first run only) Before the first implementer, spawn an exploration subagent for anything the tickets need explored, saving markdown notes in a directory outside the repo. Record that directory in the build log so every later phase reuses it.

6. **Merge.** Merge one implemented ticket at a time with a merger subagent (Claude Code: `model: sonnet`; elsewhere the session's model), so each merge lands on the newest tip. Record the merge SHA, set the row to `merged`, and set the ticket file's `**Status:** resolved` in the main checkout. If the merge widens the frontier inside the current phase, return to step 5.

7. **Phase gate.** The phase is done when every row in it is `merged` or `blocked`. Advance the log's current phase, then stop and report:
   - the tickets merged;
   - any `blocked` tickets, with reasons;
   - any human tickets now blocking the next phase;
   - the exact next command (`/clear`, then `/implement-spec-phased <same arguments>`).

   Each phase runs in a fresh session; this run ends here.

8. **Review phase.** When every agent ticket is `merged`, the final phase is review:
   1. Load the `agent-code-review` skill (in Claude Code: the Skill tool with `jb-skills:agent-code-review`). Run it on the integration branch against its base, with this cycle's spec. Its report goes to `.scratch/<cycle-slug>/review.md`.
   2. Fix every issue it raises in a single implementer (Claude Code: `model: opus`, `effort: high`; elsewhere the session's model).
   3. Mark any draft PR ready for review, or report the integration branch. Before opening or readying a PR, recheck its branch name and title against the repo's convention (step 4).
   4. Remove every worktree in the log with `git worktree remove`.

   Done when the log shows every agent ticket `merged`, the review fixes are merged, and no worktrees remain.
