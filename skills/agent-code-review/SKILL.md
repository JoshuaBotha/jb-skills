---
name: agent-code-review
description: "Review the changes since a fixed point (commit, branch, tag or merge-base) on two axes, in parallel subagents: Spec (does the code match the .scratch/<cycle>/spec.md and tickets?) and Standards (does it follow this repo's documented standards and a code-smell baseline?). Use when the user wants to review a branch, a PR or work-in-progress changes against a spec, asks to \"review since X\", or when an implement skill finishes."
license: "MIT. Adapted from mattpocock/skills (Copyright (c) 2026 Matt Pocock); see THIRD_PARTY_NOTICES.md at the jb-skills repo root."
---

Two-axis review of the changes since a fixed point:

- **Spec**: does the code faithfully implement the originating spec and tickets?
- **Standards**: does the code conform to this repo's documented coding standards?

Both axes run as **parallel subagents**, each with a fresh context, so they don't pollute each other. This skill then aggregates their findings.

## Process

### 1. Pin the fixed point

Use the fixed point the user or calling skill gave (a commit SHA, branch, tag, `main`, `HEAD~5`, etc.). If none was given, ask for it.

The diff is `git diff --merge-base <fixed-point>` plus the untracked files (`git ls-files --others --exclude-standard`). List the commits with `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff isn't empty. A bad ref or an empty diff should fail here, not inside two parallel subagents.

### 2. Find the spec

Look for it in this order:

1. A spec path or cycle slug the user or calling skill passed.
2. A `.scratch/<cycle>/spec.md` whose cycle slug matches the branch name, or whose tickets are named in the commit messages.
3. If nothing is found, ask the user where the spec is. If there isn't one, skip the **Spec** subagent and report "no spec available".

When found, the spec axis also gets the cycle's `tickets/` folder.

### 3. Find the standards

Search the repo for every file that documents how code should be written: `CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md`, `.github/instructions/`, `CONTRIBUTING.md`, `CODING_STANDARDS.md`, `docs/` pages on conventions, linter configs with comments. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list.

Also collect the **design docs** of every area the diff touches: `docs/<area>/design.md` (or `docs/design.md` in a single-area repo). Their numbered decisions (`S1`, `D4`, ...) bind the code like documented standards. If the repo's agent instructions say it keeps ADRs instead, collect those.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch. 3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins. Where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. As with any standard here, skip anything tooling already enforces.

Each smell reads _what it is_, then _how to fix_. Match it against the diff:

- **Mysterious Name**: a function, variable or type whose name doesn't reveal what it does or holds. Fix: rename it; if no honest name comes, the design is murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. Fix: extract the shared shape and call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. Fix: move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). Fix: bundle them into one type and pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. Fix: give the concept its own small type.
- **Repeated Switches**: the same `switch` or `if` cascade on the same type recurs across the change. Fix: replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. Fix: gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. Fix: split it so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters or hooks added for needs the spec doesn't have. Fix: delete it, inlining back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. Fix: hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. Fix: cut it and call the real target directly.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. Fix: drop the inheritance and use composition.

### 4. Run both subagents in parallel

Start both subagents together, in the foreground, and aggregate the reports they return.

The **Spec subagent** prompt includes:

- Both diff commands and the commit list.
- The absolute paths of the spec and the tickets folder.
- The brief: "Report: (a) requirements the spec or tickets asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec or ticket line for each finding. Under 400 words."

The **Standards subagent** prompt includes:

- Both diff commands and the commit list.
- The standards files and design docs you found in step 3, **plus the smell baseline from step 3** pasted in full (the subagent has no other access to it).
- The brief: "Report, per file or hunk where relevant: (a) every place the diff violates a documented standard, citing the standard (file and rule); (b) code that contradicts a numbered decision in a design doc, citing the doc and number (a hard violation unless the same diff revises that decision); (c) behaviour changed in an area whose design doc the diff doesn't touch, where a numbered decision explains that behaviour (a judgement call: a bug fix may need no doc change); and (d) any baseline smell you spot, naming it and quoting the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, but baseline smells are always judgement calls, and a documented repo standard overrides the baseline. Skip anything tooling enforces. Under 400 words."

### 5. Aggregate

Present the two reports under `## Spec` and `## Standards` headings, verbatim or lightly cleaned. Do **not** merge or rerank findings: the two axes are deliberately separate (see _Why two axes_).

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

When the spec came from a `.scratch/<cycle>/` folder, also write the aggregated report to `.scratch/<cycle>/review.md`, replacing any earlier one.

## Why two axes

A change can pass one axis and fail the other:

- Code that follows every standard but implements the wrong thing: **Standards pass, Spec fail.**
- Code that does exactly what the spec asked but breaks the project's conventions: **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other.
