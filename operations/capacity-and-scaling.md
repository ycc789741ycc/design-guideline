# Capacity & Scaling

> **Applies to:** deployable services and their infrastructure

How capacity is decided and verified: from measured load, ahead of known peaks, and with cost in
view, so headroom is intentional rather than guesswork or indefinite over-provisioning.

## Rules

### Principles
- **MUST** drive scaling decisions by measured load, not guesswork: have the metrics before adding
  capacity or complexity.
- **SHOULD** scale stateless components horizontally. Statefulness **MUST** be a deliberate,
  documented exception.

### Practices
- **MUST** review load/capacity ahead of known high-traffic events (launches, sales, marketing
  pushes) rather than reactively.
- **MUST** test auto-scaling policies, not just configure them: verify they actually trigger and
  recover as expected.
- **MUST** review cost and capacity together. Scaling for headroom is intentional, not indefinite
  over-provisioning.

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [monitoring-and-alerting.md](monitoring-and-alerting.md)
- [deployment.md](deployment.md)
