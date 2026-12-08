# Design doc format

A design doc records every design decision for one **area** of the repo and the evidence behind it. The code says _what_ the system does, and stays the source of truth for it. The design doc adds _why_.

## Where design docs live

One design doc per area: `docs/<area>/design.md`. An area is a package, component or subsystem (`docs/api/design.md`, `docs/silver/design.md`). A repo with only one area uses `docs/design.md`.

- **Choosing the area.** A decision goes in the doc of the area that owns the behaviour. A decision that spans areas goes in the owning area's doc, and the other areas' docs link to it.
- **A new area.** The first time a decision lands in an area with no design doc, propose the area name and confirm it with the user, then create the doc. Create docs lazily, only when there is a decision to write.
- **Splitting.** A repo that started with `docs/design.md` can split it into area docs once areas emerge. Keep each decision's number: move it with the prefix it already has.

Design docs are separate from **operator docs** (`docs/<area>/configuration.md` and so on), which state only what the code accepts. Design docs hold the _why_; operator docs don't repeat it.

## Numbering

Decisions are numbered within their doc with a short area prefix: `S1`, `S2`... for silver, `D1`... for db, `O1`... for orchestration. Specs, tickets, code comments and other docs cite them by doc and number: `docs/orchestration/design.md O14`.

- **Pick the prefix** as the area's first letter in capitals. If another design doc in the repo already uses that letter, use two letters. A single-area `docs/design.md` uses `D`.
- **Name the prefix** in the doc's header ("Decisions are numbered S1, S2, ..."), so nobody has to guess.
- **Keep an existing scheme.** If a doc already numbers its decisions another way (headings, a table, numbered sections such as `5.3`), keep it: a new decision takes the next number in that doc's style.
- **Never reuse or renumber.** Citations must keep resolving.

## Template

Only the title, the status line and the Decisions section are required.

```md
# Design: {area}

**Status:** {built / partly built / proposed, and what has and hasn't been verified}. Operator docs: {links, if any}. Decisions are numbered {P}1, {P}2, ...

## Decisions

### {P}1. {Short title of the decision}

{What was decided and why, in a paragraph or two.}

*Considered:* {the alternatives, including approaches that were dropped, and why each lost.}

*Evidence:* *{label}*: {what backs it, with versions, sources or the test that pins it.}
```

A decision can be a single paragraph. Include *Considered* only when there were real alternatives worth remembering. Smaller decisions that don't meet the bar below can sit in the doc's narrative without a number.

### Optional sections

Add these only when they help the reader:

- **Requirement**: what the area must do, and the constraints it works under.
- **Facts that constrain the design**: a table of facts with their evidence labels, which later decisions can lean on.
- **Evidence labels**: when the doc uses labels beyond the defaults below.
- **Spikes / open items**: questions still to be answered, with what would settle them, and the answer once it's in.

## Evidence labels

Label what backs each decision honestly. The defaults:

- *researched*: read from vendor documentation or library source, at the versions named, not executed here.
- *prototyped*: run in a throwaway prototype, not yet covered by this repo's tests.
- *measured*: a number taken from a real run, with what was measured and where.
- *verified in integration*: run against the real thing by this repo's tests, and pinned there by a test.
- *decision*: the user's call, with no external evidence. Say so rather than dressing it up.

A doc can define its own labels in an "Evidence labels" section. When evidence improves (a spike lands, a test now pins it), update the label.

## When a decision changes

Revise the decision **in place**, rather than adding a new entry that supersedes it:

- Rewrite the decision to say what holds now, and add a line saying what changed, when and why: `*Revised 2026-12-08:* ...`.
- Move the dropped approach into its *Considered* ("we did this, and dropped it, because...").
- When a later decision overrides part of an earlier one, give the earlier entry a one-line link forward: `Revised in part by O16.`
- A decision dropped completely stays as a stub (`### O4. Dropped: see O16`) so old citations still resolve.

Git keeps the history. Change the design doc **in the same change** as the code it explains.

## When to record a numbered decision

All three must be true:

1. **Hard to reverse**: changing your mind later has a meaningful cost.
2. **Surprising without context**: a future reader will look at the code and wonder "why on earth did they do it this way?"
3. **The result of a real trade-off**: there were genuine alternatives and one was picked for specific reasons.

If a decision is easy to reverse, skip it: you'll just reverse it. If it's not surprising, nobody will wonder why. If there was no real alternative, there's nothing to record beyond "we did the obvious thing." Delete any numbered decision that fails the bar, leaving a stub.

### What qualifies

- **Architectural shape.** "We're using a monorepo." "The write model is event-sourced; the read model is projected into Postgres."
- **Integration patterns between components.** "Ordering and Billing communicate through domain events, not synchronous HTTP."
- **Technology choices that carry lock-in.** Database, message bus, auth provider, deployment target. Not every library: only the ones that would take a quarter to swap out.
- **Boundary and scope decisions.** "Customer data is owned by the Customer service; others reference it by ID only." The explicit no's are as valuable as the yes's.
- **Deliberate deviations from the obvious path.** "We use manual SQL instead of an ORM because X." Anything where a reasonable reader would assume the opposite. These stop the next engineer from "fixing" something deliberate.
- **Constraints not visible in the code.** "We can't use AWS because of compliance requirements." "Responses must be under 200ms because of the partner API contract."
- **Rejected alternatives when the rejection is non-obvious.** If you considered GraphQL and picked REST for subtle reasons, record it, or someone will suggest GraphQL again in six months.
