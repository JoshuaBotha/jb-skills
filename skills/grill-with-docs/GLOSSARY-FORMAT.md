# Glossary format

The glossary lives at `docs/glossary.md`. Create it when the first term is resolved.

## Structure

```md
# {Project name} glossary

{One or two sentences on what this project's domain is.}

## Language

**Order**:
{A one or two sentence description of the term}
_Avoid_: Purchase, transaction

**Invoice**:
A request for payment for an **Order**, sent to its **Customer** after delivery.
_Avoid_: Bill, payment request

**Customer**:
A person or organization that places an **Order**.
_Avoid_: Client, buyer, account
```

## Rules

- **Be opinionated.** When several words exist for the same concept, pick the best one and list the others under `_Avoid_`.
- **Keep definitions tight.** One or two sentences at most. Define what it IS, not what it does.
- **Bold other glossary terms inside a definition.** When a definition mentions another term, write it as `**Order**`, and let the sentence say how the two relate.
- **Only include terms specific to this project.** General programming concepts (timeouts, error types, utility patterns) don't belong, even if the project uses them a lot. Before adding a term, ask: is this unique to this domain, or general programming? Only the former belongs.
- **Group terms under subheadings** when natural clusters emerge. If all terms belong to one cohesive area, a flat list is fine.
