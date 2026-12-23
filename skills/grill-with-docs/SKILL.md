---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which also keeps docs/glossary.md and the area's design doc (docs/<area>/design.md) up to date as decisions land.
argument-hint: "[voice]"
disable-model-invocation: true
license: "MIT. Adapted from mattpocock/skills (Copyright (c) 2026 Matt Pocock); see THIRD_PARTY_NOTICES.md at the jb-skills repo root."
---

Two disciplines run together for the whole session: **grilling** the plan until there's a shared understanding, and **domain modelling**, which sharpens the project's language and writes it down the moment it crystallises.

## Grilling

Interview the user relentlessly about their plan, decision or idea. Map it as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet.

Ask the whole frontier in one round, with your recommended answer to each question. Then wait for the user's answers before the next round.

### Asking a round

Ask with the harness's question tool whenever it has one, not in chat text. The tool shows **one question at a time on its own card**. By the second card, the first question and anything you wrote in chat may be out of sight, so the user answers from the card alone.

1. **Introduce the round in chat, briefly**: at most a few sentences on what the last answers settled and what this round is about. Don't list or preview the questions, and don't put anything there that a question needs.
2. **Make every card stand alone.** Each question carries its own context: the situation or fact that raises it, in a sentence or two, then one direct question ending in a question mark. Name things in full. Never write "as above", "the second option", "given Q1" or a bare "Which one?". If two questions need the same fact, state it in both. Give only what this decision turns on: the user knows their own plan, so don't open each card by describing it again.
3. **One decision per question.** Split a question that joins two decisions. Leave out question numbers: the tool shows progress itself.
4. **Put the choices in the options, not in the question text.** Give two to four real alternatives. Each label names the choice in a few words, so it makes sense in the answer without its description ("Soft delete", not "Option A" or "Yes"). Each description says what choosing it means and what it costs.
5. **Put your recommendation first**, marked as recommended, with the main reason in its description. Don't add an "Other" option: the tool provides free text.
6. **Allow several answers** only when the options can be combined.

Before sending, reread each question as if it were the only thing on screen. If it can't be answered from that, add what's missing.

Fit the content to the tool you have:

| Tool | Per call | Where things go |
|---|---|---|
| `AskUserQuestion` (Claude Code) | 1 to 4 questions, 2 to 4 options each | Context and question in `question`; a topic tag of at most 12 characters in `header`; the trade-off in each option's `description`; "(Recommended)" at the end of the first label. Use `preview` only to compare something visual, such as code or a layout. |
| `askQuestions` (VS Code) | A few questions | A unique `header` of at most 50 characters; only the question itself in `question`, at most 200 characters; its context in `message`; the trade-off in each option's `description`; `recommended: true` on your pick instead of a label suffix. |
| `ask_user` (Copilot) | One question: call it again for each question in the round | Choices have no separate description, so each choice's own text carries its trade-off: "Soft delete: easy to undo, but the data stays". Put your pick first with "(Recommended)" after its name. If the tool takes a form, use one field per call: context in `message`, the question itself in the field's `title`, your pick as the `default`, and at most one sentence in the field's `description` on why you recommend it. Never describe the choices there. Otherwise, context and question both go in `question`. |

If the tool's own schema differs from this table, follow the schema.

- **More questions than one call takes:** ask in several calls, starting with the questions that most other decisions hang off. Between calls, drop or reword any question the answers have changed.
- **Open questions** with no sensible options ("What is this for?"): use the tool's free-text form if it has one, otherwise ask that question alone in chat.
- **A skipped, dismissed or timed-out question is still open.** Never take silence as accepting your recommendation: ask again, or ask what's unclear.

With no question tool, ask the round in chat. Rules 2 and 3 still apply, but number the questions so the user can answer by number, and word each one so "yes" accepts your recommendation:

```
❓ **Q1** - **<question title>**: <context, then the question, with any choices as a list>

➡️ <your recommended answer, and the main reason>

---

❓ **Q2** - **<question title>**: <context, then the question, with any choices as a list>

➡️ <your recommended answer, and the main reason>
```

### Between rounds

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (the codebase, files, tools, docs), look it up, delegating to a subagent when the search is broad. Don't ask the user for anything you could find yourself. The _decisions_ are the user's: put each to them and wait.

## Domain modelling

Before the first round, read `docs/glossary.md` and the design doc of the area under discussion (`docs/<area>/design.md`, or `docs/design.md` in a single-area repo). If they don't exist, carry on: create them lazily, only when there is something to write.

During the rounds (when one of these needs an answer, ask it as "Asking a round" says, quoting the definition, decision or code it turns on in the question itself):

- **Challenge against the glossary.** When the user uses a term that conflicts with `docs/glossary.md`, call it out at once: "The glossary defines 'cancellation' as X, but you seem to mean Y. Which is it?"
- **Sharpen fuzzy language.** When a term is vague or overloaded, propose a precise canonical one: "You're saying 'account': do you mean the Customer or the User? Those are different things."
- **Discuss concrete scenarios.** Stress-test domain relationships with specific scenarios that probe edge cases and force precise boundaries between concepts.
- **Cross-reference with code.** When the user states how something works, check whether the code agrees, and surface any contradiction: "Your code cancels entire Orders, but you just said partial cancellation is possible. Which is right?"
- **Update `docs/glossary.md` inline.** When a term is resolved, write it right then, not in a batch at the end. Use [GLOSSARY-FORMAT.md](GLOSSARY-FORMAT.md). The glossary holds definitions only: no implementation details, no spec, no scratch notes.
- **Challenge against the design doc.** When the plan contradicts a numbered decision, name it: "`docs/silver/design.md` S4 says X. Are we revising S4, or does the plan change?"
- **Offer design-doc entries sparingly.** Offer one only when a decision is hard to reverse, surprising without context, **and** the result of a real trade-off. If any of the three is missing, skip it, or mention it in the doc's narrative without a number. Write it in the area's design doc using [DESIGN-DOC-FORMAT.md](DESIGN-DOC-FORMAT.md): the decision, the options considered and the evidence, labelled honestly. Add the next number in that doc's style, or revise an existing decision in place.

## Voice mode

Use voice mode when the user is talking rather than typing: they passed `voice` (`$ARGUMENTS`, or in their message if that placeholder wasn't filled in), said so, or the harness marks their messages as spoken. Switch when they switch. The tree, the frontier and the rule about facts and decisions stay the same; only the delivery changes, and these rules replace "Asking a round" above, and you ask in your spoken reply rather than with a question tool:

- **Ask one question at a time**, then wait. Take the frontier question that the most other decisions hang off first. Don't read out the rest of the frontier; at most say roughly how much is left.
- **Make it speakable**: two or three short sentences holding the question, your recommendation and its main reason, worded so "yes" accepts it. No numbering, emoji, tables, code or file paths. With several options, say your pick and the strongest alternative, and offer the others if asked.
- **Check what you heard.** Speech recognition mangles names, numbers and negations. When an answer is ambiguous, doesn't fit the question, or would settle something hard to reverse, say back what you understood and get a yes before treating it as settled.
- **Recap every four or five decisions**, and when a branch closes: one or two spoken sentences on what is now settled, then the next question.
- **Keep a decision log in writing.** With each recap, and at the end, post the full log below the spoken part: one line per decision, with the choice and the reason. `/to-spec` works from it, so correct it when the user does.
- **Say terms and design-doc entries before writing them.** Speak the term, its spelling if that is in doubt, and a one-sentence definition, or the decision in one sentence, and write the file only after a yes. Then say in a few words what you wrote; don't read the file out.

## Done

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed, and every resolved term and agreed decision written. Don't act on the plan until the user confirms you have reached a shared understanding.

Then tell the user the next step: `/to-spec` turns this conversation into a spec.
