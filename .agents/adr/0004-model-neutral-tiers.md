# Tiers name an effort, not a model

[ADR 0001](./0001-adopt-slim-matt-pocock-skills.md) moved complexity tiers into `to-tickets`, and each tier carried a Claude Code model: `S (sonnet / low)`, `M (sonnet / medium)`, `L (opus / high)`. `implement-spec-phased` then set each subagent's model "from the ticket's row", and fell back to the default only when the harness couldn't set a model.

Copilot can now set a model per subagent, and its model list includes Claude Sonnet and Opus. A ticket that said `sonnet` could therefore steer a Copilot run onto Anthropic models, overriding the model the user picked for the session (GPT, Gemini, or Copilot Fusion).

## Decision

- A ticket's `**Tier:**` line names the tier and its effort only: `**Tier:** M (medium): <reason>`. Tickets never name a model.
- `implement-spec-phased` maps the tier to a model at the plan step, per harness, and records it in the build log's Model column:
  - Claude Code: `sonnet` for S and M, `opus` for L.
  - Copilot or any other harness: `session`. The subagent's model is left unset so it runs at the session's model, and the agent never picks a model by name. The user can name one per ticket at the approval gate.
- The setup template, `docs/workflow.md` and the tier reference explain how to run on Copilot Fusion: pick it in the model picker (Standard for S and M work, High or Max for L). GitHub says Fusion "doesn't start" subagents and documents no Fusion identifier for a subagent's model, so the skills don't try to pin subagents to it.

## Considered options

- **Keep Claude names and add a Copilot mapping (sonnet to a fast GPT model, and so on).** Rejected: Copilot's model list changes often, and naming any model overrides the user's choice of Fusion.
- **Keep Claude names and tell Copilot to ignore them.** Rejected: an agent reading `sonnet` on a ticket in a harness that offers Sonnet will reasonably use it.

## Consequences

- Tickets written before this change still say `(sonnet / medium)`. The implement skills read the tier letter and effort and ignore the model name.
- In Copilot, a cycle's S and L tickets run on the same model; only effort, where supported, and the user's choice at the approval gate tell them apart.
