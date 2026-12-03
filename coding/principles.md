# Coding Principles

> **Applies to:** all repositories

The core values behind every other document in this guideline. When a specific rule doesn't cover
a situation, fall back to these.

## Rules

### Values
- **SHOULD** prefer explicit over clever: code should be understandable by the next person (or AI
  tool) without holding the whole system in their head.
- **SHOULD** prefer consistency over local optimization, because consistency is what makes a
  codebase predictable to both humans and AI: a slightly worse pattern applied consistently beats a
  better pattern applied inconsistently.
- **SHOULD** prefer readability over micro-performance, unless a profiler has shown otherwise.
- **MUST NOT** guess at performance problems.
- **SHOULD** use boring technology by default: reach for a new dependency, pattern, or paradigm only
  when the boring option has a demonstrated, specific shortcoming, not because it's newer.
- **SHOULD** prefer small, reversible changes over big, risky ones, shipped in increments that are
  easy to review and easy to roll back.

### Decided trade-offs
- **SHOULD** write down trade-offs the project has already decided, so they don't get re-litigated
  in every PR.

## Examples
Decided trade-offs, as a project would record them:

- _"We accept slightly higher latency on read paths in exchange for simpler caching logic."_
- _"We prioritize type safety over development speed for anything touching billing or auth."_

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [naming.md](naming.md)
- [error-handling.md](error-handling.md)
- [../documentation/adr.md](../documentation/adr.md)
- [../documentation/subdirectory-guidelines.md](../documentation/subdirectory-guidelines.md)
