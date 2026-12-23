# grill-me

**Type:** user-invoked, `/grill-me`. **Workflow role:** step 1 (grill). **Source:** [SKILL.md](../../skills/grill-me/SKILL.md).

## What it does

Interviews you relentlessly about a plan until you and the agent share one understanding of it. It never acts on the plan; its output is the conversation, which `/to-spec` then turns into a spec.

## When to use it

You have an idea, a plan or a design to stress-test before building. Use [grill-with-docs](./grill-with-docs.md) instead when the discussion will name domain concepts or settle hard-to-reverse decisions that should be written down.

## How it works

- The plan is a **design tree**: each decision branches into the decisions that depend on it.
- The **frontier** is every decision whose prerequisites are settled. Each **round** asks the whole frontier, each question with a recommended answer.
- **Questions go through the harness's question tool** when there is one, so they show up as cards you can click through. See [How questions are asked](#how-questions-are-asked).
- Your answers move the frontier outward; the next round asks what has just become answerable. Questions that depend on another question still open in the same round wait for a later round.
- **Facts are the agent's job, decisions are yours.** Anything it can look up (code, files, docs) it finds itself, using a subagent for broad searches, rather than asking you.
- **Voice mode** (`/grill-me voice`, or when you are clearly speaking) asks one short question at a time instead of a whole round, checks back on anything it may have misheard, recaps every few decisions, and keeps a written decision log on screen for `/to-spec`.
- It's done when the frontier is empty and you confirm the shared understanding. Then it points at `/to-spec`.

### How questions are asked

Claude Code and Copilot both have a tool that shows questions as interactive cards, one at a time. Text in chat, or in an earlier card, isn't reliably visible while you answer. So a round gets a short introduction in chat, and each question then carries its own context, options, trade-offs and recommendation, and can be answered from its card alone.

The tools differ, so the skill says where each piece goes:

| Harness | Tool | What shapes the questions |
|---|---|---|
| Claude Code | `AskUserQuestion` | 1 to 4 questions per call, 2 to 4 options each, a 12-character header. Larger rounds take several calls. |
| VS Code (its own chat harness, which VS Code is retiring in favour of Copilot's) | `askQuestions` | Question text up to 200 characters, with context in a separate `message` field and a `recommended` flag on options. |
| Copilot CLI and Copilot sessions | `ask_user` | One question per call, shown as a form in recent versions. Choices have no separate description, so each one carries its trade-off in its own text. |

The limits come from the [Claude Code docs](https://code.claude.com/docs/en/agent-sdk/user-input) and from the tool definitions shipped in VS Code 1.151.1 and its bundled Copilot runtime, read in December 2026. The skill tells the agent to follow the tool's own schema if it has changed. A harness with no question tool gets numbered questions in chat, worded so "yes" accepts the recommendation.

A very long session usually means the scope is too big for one cycle: split it.

## Origin

Adapted from [`grill-me`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/productivity/grill-me) and [`grilling`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/productivity/grilling) in [mattpocock/skills](https://github.com/mattpocock/skills) v1.3.2, used under the MIT License (see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)).

Upstream `grill-me` was a one-line wrapper that called a shared `grilling` skill. Here the grilling content is inlined, so no cross-skill call is needed. Voice mode and the question-tool guidance are additions of this repo.
