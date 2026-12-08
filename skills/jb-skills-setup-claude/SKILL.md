---
name: jb-skills-setup-claude
description: "Set up this repo for the jb-skills workflow in Claude Code: a workflow guide in CLAUDE.local.md, a git-ignored .scratch/ folder, and the docs/ layout."
disable-model-invocation: true
license: "MIT. Adapted from mattpocock/skills (Copyright (c) 2026 Matt Pocock); see THIRD_PARTY_NOTICES.md at the jb-skills repo root."
---

# Setup for Claude Code

Prepare the current repo for the jb-skills workflow (grill, spec, tickets, implement). Nothing this skill writes needs committing, which makes it safe in a client's repo.

It is prompt-driven, not a script: explore, present what you found, confirm, then write. Re-running it updates what it wrote before instead of duplicating it.

## 1. Explore

Read what exists; don't assume:

- Is this a git repo (`git rev-parse --show-toplevel`)? Work from its root.
- `CLAUDE.local.md`: does it exist? Does it already have a `## jb-skills workflow` section?
- `CLAUDE.md`: note anything it says about docs layout or scratch folders that would conflict with the workflow.
- `.gitignore` and `.git/info/exclude`: are `.scratch/` and `CLAUDE.local.md` already ignored?
- `.scratch/`: does it exist, and does it hold earlier cycles?
- `docs/`: does `docs/glossary.md` exist? Which design docs exist (`docs/design.md`, `docs/*/design.md`)?
- A glossary in the wrong place: `GLOSSARY.md`, `CONTEXT.md` or `GLOSSARY-MAP.md` at the root.
- ADRs from an older workflow: `docs/adr/`, or an `adr/` folder anywhere else (`git ls-files | grep -iE '(^|/)adr/'`).
- If the section exists: its **repo overrides**, meaning its `### Repo overrides` subsection plus any hand edit elsewhere that isn't in the current [WORKFLOW.md](WORKFLOW.md) (an older section has no such subsection). Note any the current template already covers, such as a "No ADRs" rule mapping ADRs to design docs.

## 2. Present and ask

Summarise what's present and missing. Then ask, leading each with the recommended answer:

1. **Where to ignore files.** `.gitignore` (recommended for your own repos: the entries are shared) or `.git/info/exclude` (recommended in a client's repo: nothing is committed). Skip if both entries are already ignored.
2. **Move a misplaced glossary** to `docs/glossary.md` with `git mv`? Only ask if exploration found one. If the user agrees, also fix references to the old path in `CLAUDE.md` and `README.md`.
3. **What to do with existing ADRs.** Only ask if exploration found an `adr/` folder. The workflow records decisions in per-area design docs, not ADRs. Either leave the ADRs for the user to fold into design docs (recommended: nothing is written, and the report names the folder), or keep ADRs for this repo by adding a repo override: "**ADRs kept.** This repo records decisions as ADRs in `<path>/NNNN-<slug>.md`. Wherever a skill reads, respects or writes an area's design doc, use the ADRs there instead, and cite them as `ADR NNNN`." Never convert, move or delete ADRs yourself.
4. **Drop redundant overrides.** Only ask if exploration found overrides the template now covers. Name each one and recommend removing it.

## 3. Confirm

Show the user the `## jb-skills workflow` section you will write (from [WORKFLOW.md](WORKFLOW.md)) and the ignore entries. Let them edit before writing.

## 4. Write

- **`CLAUDE.local.md`**: add the section from [WORKFLOW.md](WORKFLOW.md), with any edits the user made. If the file doesn't exist, create it. If the section already exists, replace that section only and leave the rest of the file alone. Carry its repo overrides into `### Repo overrides` unchanged, apart from the ones the user agreed to drop or add.
- **Ignore entries**: add `.scratch/` and `CLAUDE.local.md` to the chosen ignore file, unless already ignored (check with `git check-ignore -q <path>`). Put them under a `# jb-skills (local workflow files)` comment.
- **`.scratch/`**: create the directory.
- Don't create `docs/`, `docs/glossary.md` or any design doc now. The skills create them when there is something to write.

Done when `git check-ignore -q .scratch/ && git check-ignore -q CLAUDE.local.md` succeeds and `CLAUDE.local.md` holds the section.

## 5. Report

Tell the user what was written and where. If ADRs were left in place, name the folder and say the skills won't read it until its decisions are folded into design docs. Name the first step of the workflow: `/grill-me` or `/grill-with-docs`. If they also use Copilot in this repo, point them at `/jb-skills-setup-copilot`.
