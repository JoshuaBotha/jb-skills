# tdd

**Type:** model-invoked (the agent loads it; you can also type `/tdd`). **Workflow role:** used by both implement skills to build each ticket. **Source:** [SKILL.md](../../skills/tdd/SKILL.md), [tests.md](../../skills/tdd/tests.md), [mocking.md](../../skills/tdd/mocking.md).

## What it does

The reference for the red-green loop: what makes a test worth keeping, where tests go, what to avoid, and the rules of the loop. It also fires on its own when you ask to build or fix something test-first.

## How it works

- **Tests verify behaviour through public interfaces**, so they survive refactors. A good test name reads like a capability ("user can checkout with valid cart").
- **Seams**: tests live only at agreed public boundaries. In a cycle, the spec's Testing Decisions name the seams. Outside a cycle, it proposes seams and confirms them with you first.
- **Anti-patterns** it avoids:
  - implementation-coupled tests (mocking internals, testing private methods, verifying through the database);
  - tautological tests (the expected value recomputed the way the code computes it);
  - horizontal slicing (all the tests first, then all the code).
- **The loop**: red before green, one seam, one test, one minimal implementation per cycle. Refactoring belongs to review, not the loop.
- **Mock only at system boundaries** (external APIs, time, sometimes the database or file system), and design those boundaries for injection. See `mocking.md`.

## Origin

Adapted from [`tdd`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/engineering/tdd) in [mattpocock/skills](https://github.com/mattpocock/skills) v1.3.2, used under the MIT License (see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)).

Upstream `tdd`, almost unchanged. The glossary path became `docs/glossary.md`, the area's design doc is read alongside it, seams are taken from the cycle's spec when there is one, and the pointer to upstream's `codebase-design` skill was dropped.
