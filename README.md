# jb-skills

Personal agent skills for **Claude Code** and **GitHub Copilot**. They encode one workflow:

```
/grill-me or /grill-with-docs  ->  /to-spec  ->  /to-tickets  ->  /implement or /implement-spec-phased
```

Each pass through the workflow is a **cycle**, kept in a git-ignored `.scratch/<cycle-slug>/` folder in the target repo:

```
.scratch/<cycle-slug>/
  spec.md               from /to-spec
  tickets/NN-<slug>.md  from /to-tickets (status, blockers, tier + suggested model)
  build.md              /implement-spec-phased build log
  review.md             agent-code-review report
```

Other docs go under `docs/` (`docs/glossary.md`, `docs/adr/`), so only `README.md` sits at the repo root. [docs/workflow.md](./docs/workflow.md) walks through a whole cycle.

Derived from a slimmed-down subset of [mattpocock/skills](https://github.com/mattpocock/skills). [ADR 0001](./.agents/adr/0001-adopt-slim-matt-pocock-skills.md) lists what was kept and what was dropped.

## Skills

Each name links to the skill's docs page. The `SKILL.md` column is what the agent reads.

**User-invoked** (type the name; the agent won't run them on its own):

| Skill | What it does | Source |
|---|---|---|
| [jb-skills-setup-claude](./docs/skills/jb-skills-setup-claude.md) | Run once per repo in Claude Code. Writes the workflow guide to `CLAUDE.local.md`, ignores `.scratch/`, and checks the `docs/` layout. Commits nothing. | [SKILL.md](./skills/jb-skills-setup-claude/SKILL.md) |
| [jb-skills-setup-copilot](./docs/skills/jb-skills-setup-copilot.md) | The same for Copilot. Writes `.github/instructions/jb-skills.instructions.md`, kept local or committed, your choice. | [SKILL.md](./skills/jb-skills-setup-copilot/SKILL.md) |
| [jb-skills-init-repo](./docs/skills/jb-skills-init-repo.md) | Set up or align a repo's tooling: mise tool pins and file tasks, uv for Python, CI that runs `mise run check`, and a Repo conventions section in `CLAUDE.md` or `AGENTS.md`. Then offers the setup skills. Commits nothing. | [SKILL.md](./skills/jb-skills-init-repo/SKILL.md) |
| [grill-me](./docs/skills/grill-me.md) | Relentless interview, one round of numbered questions with recommended answers at a time, until the plan is fully understood. | [SKILL.md](./skills/grill-me/SKILL.md) |
| [grill-with-docs](./docs/skills/grill-with-docs.md) | The same, also sharpening terms into `docs/glossary.md` and recording ADRs in `docs/adr/` as decisions land. | [SKILL.md](./skills/grill-with-docs/SKILL.md) |
| [to-spec](./docs/skills/to-spec.md) | Turns the conversation into `.scratch/<cycle>/spec.md`. Synthesis, no new interview. | [SKILL.md](./skills/to-spec/SKILL.md) |
| [to-tickets](./docs/skills/to-tickets.md) | Splits the spec into vertical-slice tickets with blocking edges and a tier (S/M/L, which suggests a model) per ticket. | [SKILL.md](./skills/to-tickets/SKILL.md) |
| [implement](./docs/skills/implement.md) | Builds the tickets (or one ticket) in this session, test-first, then runs agent-code-review. | [SKILL.md](./skills/implement/SKILL.md) |
| [implement-spec-phased](./docs/skills/implement-spec-phased.md) | Builds in resumable phases of N tickets: one subagent per ticket at its tier's model, merged to an integration branch, then agent-code-review. | [SKILL.md](./skills/implement-spec-phased/SKILL.md) |

**Model-invoked** (the agent loads them when they fit, and the implement skills call them):

| Skill | What it does | Source |
|---|---|---|
| [tdd](./docs/skills/tdd.md) | The red-green loop at agreed seams: good tests, anti-patterns, rules of the loop. | [SKILL.md](./skills/tdd/SKILL.md) |
| [agent-code-review](./docs/skills/agent-code-review.md) | Reviews a diff in two parallel subagents: against the cycle's spec and tickets, and against the repo's standards plus a code-smell baseline. | [SKILL.md](./skills/agent-code-review/SKILL.md) |

In Claude Code, plugin skills can also be typed with their namespace, for example `/jb-skills:to-spec`. That's useful when another plugin has a skill with the same name.

## Install

The repo is public and is its own marketplace, so it installs on any account, such as a client's workspace, with no public listing. If adding a marketplace isn't wanted or allowed, see [Install without the marketplace](#install-without-the-marketplace).

### Claude Code

```bash
claude plugin marketplace add JoshuaBotha/jb-skills
claude plugin install jb-skills@jb-skills
```

Updates: `claude plugin marketplace update jb-skills`, or turn on auto-update for the marketplace in `/plugin`. An update arrives when a release bumps the plugin's version ([CHANGELOG.md](./CHANGELOG.md) lists what changed).

Then, in each repo: `/jb-skills-setup-claude`.

### GitHub Copilot CLI

```bash
copilot plugin marketplace add JoshuaBotha/jb-skills
copilot plugin install jb-skills@jb-skills
```

For automatic updates, add this once to `~/.copilot/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "jb-skills": { "source": { "source": "github", "repo": "JoshuaBotha/jb-skills" }, "autoUpdate": true }
  }
}
```

Then, in each repo: `/jb-skills-setup-copilot`.

### VS Code (Copilot Chat)

Run **Chat: Install Plugin From Source** and enter `https://github.com/JoshuaBotha/jb-skills`. This doesn't use the marketplace. VS Code updates source-installed plugins itself, or on demand with **Chat: Update Plugins**.

Then, in each repo: `/jb-skills-setup-copilot`.

## Install without the marketplace

Use these when a client's machine blocks extra marketplaces, or for a quick try. Each one loads the same plugin from a clone; updating is a `git pull`.

### Claude Code

Clone into your personal skills folder. Claude Code loads a folder there that contains `.claude-plugin/plugin.json` as a plugin (shown as `jb-skills@skills-dir`), in every session:

```bash
git clone https://github.com/JoshuaBotha/jb-skills.git ~/.claude/skills/jb-skills
```

Update with `git -C ~/.claude/skills/jb-skills pull`, then `/reload-plugins` or a new session.

Other options, from any clone location:

```bash
claude --plugin-dir ~/src/jb-skills                       # this session only
export CLAUDE_CODE_PLUGIN_DIRS="$HOME/src/jb-skills"      # every session (put in your shell profile)
```

### GitHub Copilot CLI

Install straight from the repo, with no marketplace:

```bash
copilot plugin install JoshuaBotha/jb-skills
```

This doesn't update itself: run `copilot plugin update jb-skills` to pull the latest. For a local clone, `copilot plugin install ~/src/jb-skills` loads it live from disk.

## Developing

```bash
claude --plugin-dir .   # load the working copy for one session
mise run check          # validate the plugin, frontmatter names, the WORKFLOW.md copies and docs pages
```

[.claude/CLAUDE.md](./.claude/CLAUDE.md) covers how to add or change a skill, and how releases work. Maintainer conventions are in [.agents/](./.agents/).
