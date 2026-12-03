# Dependencies

> **Applies to:** backend services

When a new third-party dependency may be added. Every dependency is code the team must keep updated and secure, so it has to earn its place.

## Rules

### Adding a dependency
- A new dependency **MUST** come with a one-line justification in the PR description: what problem it solves, and why the standard library or an existing dependency doesn't already solve it.

## Examples
```text
✅ Adds `python-dateutil`: parses the RFC 5545 recurrence rules in calendar imports; the standard library has no RRULE parser and no current dependency does.
❌ Adds `lodash`.            # no justification
```

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [principles.md](principles.md)
- [../security/baseline.md](../security/baseline.md)
