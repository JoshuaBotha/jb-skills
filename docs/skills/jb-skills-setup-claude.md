# jb-skills-setup-claude

**Type:** user-invoked, `/jb-skills-setup-claude`. **Workflow role:** run once per repo, before the first cycle. **Source:** [SKILL.md](../../skills/jb-skills-setup-claude/SKILL.md), [WORKFLOW.md](../../skills/jb-skills-setup-claude/WORKFLOW.md).

## What it does

Prepares a repo for the workflow in Claude Code, without committing anything. It writes the workflow guide (the chain of skills, the `.scratch/` layout, the docs rule, ticket fields) into `CLAUDE.local.md`, which Claude Code loads as project context but which stays out of git. It also git-ignores `.scratch/` and `CLAUDE.local.md`, and creates `.scratch/`.

## When to use it

- The first time you use the workflow in a repo, in Claude Code.
- Again after updating the plugin, to refresh the guide: it replaces its own `## jb-skills workflow` section and leaves the rest of `CLAUDE.local.md` alone.

For Copilot, use [jb-skills-setup-copilot](./jb-skills-setup-copilot.md). In a repo where you use both agents, run both.

## Reads and writes

| Reads | Writes |
|---|---|
| `CLAUDE.local.md`, `CLAUDE.md`, `.gitignore`, `.git/info/exclude`, `.scratch/`, `docs/`, a root `GLOSSARY.md` / `CONTEXT.md` | the `## jb-skills workflow` section of `CLAUDE.local.md`; ignore entries; `.scratch/`; optionally moves a glossary or ADR folder into `docs/` |

## How it works

1. **Explore** what exists, including anything in `CLAUDE.md` that conflicts with the workflow.
2. **Ask** where to put ignore entries: `.gitignore` (your repos) or `.git/info/exclude` (a client's repo, where nothing should be committed). If it found a glossary or ADR folder outside `docs/`, it offers a `git mv`.
3. **Confirm**: shows the section and entries it will write, and lets you edit them.
4. **Write**, then check that `.scratch/` and `CLAUDE.local.md` are really ignored.

It doesn't create `docs/glossary.md` or `docs/adr/`. `grill-with-docs` creates those when there is something to write.

## Origin

Adapted from [`setup-matt-pocock-skills`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/engineering/setup-matt-pocock-skills) in [mattpocock/skills](https://github.com/mattpocock/skills) v1.3.2, used under the MIT License (see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)).

Upstream, that skill configured a pluggable issue tracker, triage labels and a domain-doc layout into `docs/agents/*.md`, and picked `CLAUDE.md` or `AGENTS.md`. Here the conventions are fixed and built into the skills, so setup only writes the guide and the ignore entries, into a file that is never committed.
