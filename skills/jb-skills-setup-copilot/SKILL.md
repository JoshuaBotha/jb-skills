---
name: jb-skills-setup-copilot
description: "Set up this repo for the jb-skills workflow in GitHub Copilot: a workflow guide in .github/instructions/, a git-ignored .scratch/ folder, and the docs/ layout."
disable-model-invocation: true
license: "MIT. Adapted from mattpocock/skills (Copyright (c) 2026 Matt Pocock); see THIRD_PARTY_NOTICES.md at the jb-skills repo root."
---

# Setup for GitHub Copilot

Prepare the current repo for the jb-skills workflow (grill, spec, tickets, implement) when working in GitHub Copilot (CLI or VS Code). Copilot doesn't read `CLAUDE.local.md`, so the workflow guide goes into a Copilot instructions file instead.

It is prompt-driven, not a script: explore, present what you found, confirm, then write. Re-running it updates what it wrote before instead of duplicating it.

## 1. Explore

Read what exists; don't assume:

- Is this a git repo (`git rev-parse --show-toplevel`)? Work from its root.
- `.github/instructions/jb-skills.instructions.md`: does it exist already?
- `.github/copilot-instructions.md` and `AGENTS.md`: note anything they say about docs layout or scratch folders that would conflict with the workflow.
- `.gitignore` and `.git/info/exclude`: is `.scratch/` already ignored? Is the instructions file ignored?
- `.scratch/`: does it exist, and does it hold earlier cycles?
- `docs/`: does `docs/glossary.md` exist? Which design docs exist (`docs/design.md`, `docs/*/design.md`)?
- A glossary in the wrong place: `GLOSSARY.md`, `CONTEXT.md` or `GLOSSARY-MAP.md` at the root.
- ADRs from an older workflow: `docs/adr/`, or an `adr/` folder anywhere else (`git ls-files | grep -iE '(^|/)adr/'`).
- If the instructions file exists: its **repo overrides**, meaning its `### Repo overrides` subsection plus any hand edit elsewhere that isn't in the current [WORKFLOW.md](WORKFLOW.md) (an older section has no such subsection). Note any the current template already covers, such as a "No ADRs" rule mapping ADRs to design docs.

## 2. Present and ask

Summarise what's present and missing. Then ask, leading each with the recommended answer:

1. **Commit the instructions file, or keep it local?** Local (recommended in a client's repo): ignore it through `.git/info/exclude`, so nothing is committed. Committed (your own repos): the team's Copilot gets the workflow too.
2. **Where to ignore `.scratch/`.** `.gitignore` (your own repos) or `.git/info/exclude` (a client's repo). Default to the same choice as question 1. Skip if `.scratch/` is already ignored.
3. **Move a misplaced glossary** to `docs/glossary.md` with `git mv`? Only ask if exploration found one. If the user agrees, also fix references to the old path in `AGENTS.md`, `.github/copilot-instructions.md` and `README.md`.
4. **What to do with existing ADRs.** Only ask if exploration found an `adr/` folder. The workflow records decisions in per-area design docs, not ADRs. Either leave the ADRs for the user to fold into design docs (recommended: nothing is written, and the report names the folder), or keep ADRs for this repo by adding a repo override: "**ADRs kept.** This repo records decisions as ADRs in `<path>/NNNN-<slug>.md`. Wherever a skill reads, respects or writes an area's design doc, use the ADRs there instead, and cite them as `ADR NNNN`." Never convert, move or delete ADRs yourself.
5. **Drop redundant overrides.** Only ask if exploration found overrides the template now covers. Name each one and recommend removing it.

## 3. Confirm

Show the user the instructions file you will write and the ignore entries. Let them edit before writing.

## 4. Write

- **`.github/instructions/jb-skills.instructions.md`**: frontmatter, then the content of [WORKFLOW.md](WORKFLOW.md) with any edits the user made:

  ```markdown
  ---
  applyTo: "**"
  ---

  <WORKFLOW.md content>
  ```

  If the file exists, replace its content, but carry its repo overrides into `### Repo overrides` unchanged, apart from the ones the user agreed to drop or add.
- **Ignore entries**: add `.scratch/` (and, when local, `.github/instructions/jb-skills.instructions.md`) to the chosen ignore file, unless already ignored (check with `git check-ignore -q <path>`). Put them under a `# jb-skills (local workflow files)` comment.
- **`.scratch/`**: create the directory.
- Don't create `docs/`, `docs/glossary.md` or any design doc now. The skills create them when there is something to write.

Done when `git check-ignore -q .scratch/` succeeds and the instructions file exists, ignored if the user chose local.

## 5. Report

Tell the user what was written and where. If ADRs were left in place, name the folder and say the skills won't read it until its decisions are folded into design docs. Name the first step of the workflow: `/grill-me` or `/grill-with-docs`. If they also use Claude Code in this repo, point them at `/jb-skills-setup-claude`.
