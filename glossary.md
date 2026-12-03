# Glossary

> **Applies to:** all repositories

Shared vocabulary for domain terms and acronyms, so the same concept has the same name across
backend, frontend, docs, and code.

## Rules
- **MUST** keep terms consistent across backend, frontend, docs, and code: the same concept has the
  same name everywhere.
- **MUST** replace the examples below with your organization's actual domain terms as they're
  established.
- **SHOULD** grow this file as ambiguity comes up in review: if two people/AI outputs use different
  words for the same thing, that's the signal to add an entry here.

## Terms

| Term | Definition |
|---|---|
| _Example: Customer_ | _A person or organization with an active account. Not "client" or "user" — use "customer" everywhere._ |
| _Example: Order_ | _A confirmed purchase. A cart that hasn't been checked out is a "cart," not an "order."_ |

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([documentation/adr.md](documentation/adr.md)).

## Related
- [coding/naming.md](coding/naming.md)
