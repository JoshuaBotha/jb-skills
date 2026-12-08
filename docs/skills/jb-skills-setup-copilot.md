# jb-skills-setup-copilot

**Type:** user-invoked, `/jb-skills-setup-copilot`. **Workflow role:** run once per repo, before the first cycle. **Source:** [SKILL.md](../../skills/jb-skills-setup-copilot/SKILL.md), [WORKFLOW.md](../../skills/jb-skills-setup-copilot/WORKFLOW.md).

## What it does

The Copilot twin of [jb-skills-setup-claude](./jb-skills-setup-claude.md). Copilot doesn't read `CLAUDE.local.md`, and VS Code's Copilot doesn't read `CLAUDE.md` either, so this skill writes the same workflow guide to `.github/instructions/jb-skills.instructions.md` with `applyTo: "**"`. Copilot CLI and VS Code both apply that file to every request in the repo. It also git-ignores `.scratch/` and creates it.

## When to use it

- The first time you use the workflow in a repo, in Copilot (CLI or VS Code).
- Again after updating the plugin, to refresh the guide (it replaces the file's content).

## Reads and writes

| Reads | Writes |
|---|---|
| `.github/instructions/`, `.github/copilot-instructions.md`, `AGENTS.md`, `.gitignore`, `.git/info/exclude`, `.scratch/`, `docs/` | `.github/instructions/jb-skills.instructions.md`; ignore entries; `.scratch/`; optionally moves a glossary into `docs/`; optionally a repo override that keeps existing ADRs |

## How it works

Same flow as the Claude variant, with one extra question: **commit the instructions file, or keep it local?** Local ignores it through `.git/info/exclude` (right for a client's repo). Committed shares the workflow with the team's Copilot. The `.scratch/` ignore location defaults to the same choice. As there, it offers to leave or keep existing ADRs (never converting them), and keeps the file's repo overrides on a re-run.

## Origin

Adapted from [`setup-matt-pocock-skills`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/engineering/setup-matt-pocock-skills) in [mattpocock/skills](https://github.com/mattpocock/skills) v1.3.2, used under the MIT License (see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)).

Split out of upstream `setup-matt-pocock-skills` so that each agent gets its guide in the file it actually reads. The two setup skills share one `WORKFLOW.md` template, kept byte-identical by `mise run check`.
