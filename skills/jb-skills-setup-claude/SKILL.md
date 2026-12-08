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
- `docs/`: does `docs/glossary.md` or `docs/adr/` exist?
- A glossary in the wrong place: `GLOSSARY.md`, `CONTEXT.md` or `GLOSSARY-MAP.md` at the root, or an `adr/` folder outside `docs/`.

## 2. Present and ask

Summarise what's present and missing. Then ask, leading each with the recommended answer:

1. **Where to ignore files.** `.gitignore` (recommended for your own repos: the entries are shared) or `.git/info/exclude` (recommended in a client's repo: nothing is committed). Skip if both entries are already ignored.
2. **Move a misplaced glossary or ADR folder** to `docs/glossary.md` / `docs/adr/` with `git mv`? Only ask if exploration found one. If the user agrees, also fix references to the old path in `CLAUDE.md` and `README.md`.

## 3. Confirm

Show the user the `## jb-skills workflow` section you will write (from [WORKFLOW.md](WORKFLOW.md)) and the ignore entries. Let them edit before writing.

## 4. Write

- **`CLAUDE.local.md`**: add the section from [WORKFLOW.md](WORKFLOW.md), with any edits the user made. If the file doesn't exist, create it. If the section already exists, replace that section only and leave the rest of the file alone.
- **Ignore entries**: add `.scratch/` and `CLAUDE.local.md` to the chosen ignore file, unless already ignored (check with `git check-ignore -q <path>`). Put them under a `# jb-skills (local workflow files)` comment.
- **`.scratch/`**: create the directory.
- Don't create `docs/`, `docs/glossary.md` or `docs/adr/` now. The skills create them when there is something to write.

Done when `git check-ignore -q .scratch/ && git check-ignore -q CLAUDE.local.md` succeeds and `CLAUDE.local.md` holds the section.

## 5. Report

Tell the user what was written and where. Name the first step of the workflow: `/grill-me` or `/grill-with-docs`. If they also use Copilot in this repo, point them at `/jb-skills-setup-copilot`.
