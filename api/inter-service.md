# Inter-Service Communication and Idempotency

> **Applies to:** backend services

How services talk to each other and survive retries. Coupling and hanging downstream calls are what turn one service's failure into an outage of several.

## Rules

### Inter-service communication
- **SHOULD** use asynchronous messaging for anything that doesn't need an immediate response, because it reduces coupling and improves resilience to downstream failures.
- **MUST** give every synchronous call between services a timeout and a defined fallback/circuit-breaker behaviour: a hanging downstream call must not hang the caller indefinitely.
- **MUST NOT** share a database between services. Cross-service data access goes through the owning service's API.

### Idempotency
- **MUST** make any operation that might be retried (by a client, a queue or a circuit breaker) idempotent, or explicitly document it as unsafe to retry.
- **SHOULD** use idempotency keys for state-changing operations exposed over unreliable transports.

## Examples
```text
✅ orders publishes OrderPlaced; billing consumes it and invoices later
✅ orders → GET payments/v1/payments/{payment_id} with a 2 s timeout and a circuit breaker that returns "payment status unknown"
✅ POST /v1/payments with an Idempotency-Key header; a retry with the same key returns the first result
❌ billing reads the orders table directly
❌ a synchronous call with no timeout
```

## How it's checked
Review.

## Exceptions
An operation that cannot be made idempotent is documented as unsafe to retry (see "Idempotency" above). Any other deviation: record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [versioning.md](versioning.md)
- [../structure/layers.md](../structure/layers.md)
- [../coding/configuration.md](../coding/configuration.md)
