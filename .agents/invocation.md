# User-invoked vs model-invoked

Every `SKILL.md` is one of two kinds:

- **User-invoked**: reachable only by the human typing its name (`/to-spec`, or `/jb-skills:to-spec` when names collide). Set `disable-model-invocation: true`. The `description` is human-facing: a one-line summary for someone browsing slash commands, with no trigger phrases.
- **Model-invoked**: reachable by the model or the user. Omit `disable-model-invocation`. The `description` is model-facing and keeps trigger phrasing ("Use when the user wants...") so auto-invocation fires. Keep a skill model-invoked only if the model could usefully reach for it on its own.

Current split:

| User-invoked | Model-invoked |
|---|---|
| jb-skills-init-repo, jb-skills-setup-claude, jb-skills-setup-copilot, grill-me, grill-with-docs, to-spec, to-tickets, implement, implement-spec-phased | tdd, agent-code-review |

## Calling one skill from another

Only a **model-invoked** skill can be called from another skill. Phrase the call as an instruction to load the skill, naming the plugin-qualified form for Claude Code:

> Load the `tdd` skill (in Claude Code: call the Skill tool with `jb-skills:tdd`).

The qualified name matters: `tdd` and `code-review` also exist in other plugins and as built-ins, and a bare name can resolve to the wrong one. That collision is why the review skill is called `agent-code-review`.

A user-invoked skill can never be called this way. When one is a prerequisite, tell the human to run it ("run `/jb-skills-setup-claude`").

Prefer inlining over a call when the called content is short and has only one or two users. Matt Pocock's original `grill-me` and `grill-with-docs` just called the shared `grilling` and `domain-modeling` skills. Here that content is inlined, which removes two skills and the cross-harness naming problem with them.

## Harness notes

- `argument-hint` and `$ARGUMENTS` are Claude Code extensions. A skill that uses `$ARGUMENTS` also says to take the arguments from the user's message when the placeholder wasn't substituted (Copilot).
- Skills never name a model outside a Claude Code parenthetical. Tiers name an effort; Claude Code maps them to `sonnet` or `opus`, and every other harness runs subagents at the session's model (see [ADR 0004](./adr/0004-model-neutral-tiers.md)).
