# Error Handling

> **Applies to:** all repositories

How code raises, carries, maps and retries errors. Errors that are swallowed or stripped of
context turn a quick fix into a reproduction hunt, and internals leaked to clients are both a
contract and a security problem.

## Rules

### Principles
- **MUST** fail loudly in development and gracefully in production.
- **MUST NOT** silently swallow errors anywhere: either handle them meaningfully or let them
  propagate to a layer that can.
- **SHOULD** make an error crossing a boundary (function → function, service → service) carry
  enough context to debug it without reproducing it locally.
- **SHOULD** distinguish expected failures from bugs: a validation failure is not the same class of
  problem as a null pointer, so model and handle them differently.

### Patterns
- **MUST** use typed/structured errors (custom error classes, `Result`/`Either` types, or your
  language's idiomatic equivalent) rather than throwing raw strings or generic `Error`.
- **MUST**, at service/API boundaries, map internal errors to a stable, documented set of external
  error codes.
- **MUST NOT** leak internal stack traces or implementation details to clients.
- **MUST** put retries at the layer that knows whether an operation is safe to retry (idempotency
  matters); **MUST NOT** retry blindly at every layer.

## Examples
Anti-patterns:

- ❌ `catch (e) { }`: swallowing an exception with no logging, no re-throw, no handling.
- ❌ Catching an error only to immediately re-throw a less specific one, losing the original
  context/stack trace.
- ❌ Using exceptions for expected control flow (e.g. throwing to signal "not found" when a nullable
  return or explicit result type would be clearer).

Concrete code: [../structure/examples/backend-anti-patterns.md](../structure/examples/backend-anti-patterns.md).

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [logging-and-observability.md](logging-and-observability.md)
- [../api/inter-service.md](../api/inter-service.md)
- [../api/payload.md](../api/payload.md)
- [../security/baseline.md](../security/baseline.md)
