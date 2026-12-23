---
name: grill-me
description: A relentless interview to sharpen a plan or design, one round of questions at a time.
argument-hint: "[voice]"
disable-model-invocation: true
license: "MIT. Adapted from mattpocock/skills (Copyright (c) 2026 Matt Pocock); see THIRD_PARTY_NOTICES.md at the jb-skills repo root."
---

Interview the user relentlessly about their plan, decision or idea until you reach a shared understanding. Map it as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (the codebase, files, tools, docs), look it up, delegating to a subagent when the search is broad. Don't ask the user for anything you could find yourself. The _decisions_ are the user's: put each to them and wait.

## Voice mode

Use voice mode when the user is talking rather than typing: they passed `voice` (`$ARGUMENTS`, or in their message if that placeholder wasn't filled in), said so, or the harness marks their messages as spoken. Switch when they switch. The tree, the frontier and the rule about facts and decisions stay the same; only the delivery changes, and these rules replace the round format above:

- **Ask one question at a time**, then wait. Take the frontier question that the most other decisions hang off first. Don't read out the rest of the frontier; at most say roughly how much is left.
- **Make it speakable**: two or three short sentences holding the question, your recommendation and its main reason, worded so "yes" accepts it. No numbering, emoji, tables, code or file paths. With several options, say your pick and the strongest alternative, and offer the others if asked.
- **Check what you heard.** Speech recognition mangles names, numbers and negations. When an answer is ambiguous, doesn't fit the question, or would settle something hard to reverse, say back what you understood and get a yes before treating it as settled.
- **Recap every four or five decisions**, and when a branch closes: one or two spoken sentences on what is now settled, then the next question.
- **Keep a decision log in writing.** With each recap, and at the end, post the full log below the spoken part: one line per decision, with the choice and the reason. `/to-spec` works from it, so correct it when the user does.

## Done

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Don't act on it until the user confirms you have reached a shared understanding.

Then tell the user the next step: `/to-spec` turns this conversation into a spec.
