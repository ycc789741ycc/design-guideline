# Versioning and Backward Compatibility

> **Applies to:** backend services that expose an HTTP API

How an API changes without breaking the clients already calling it: one versioning strategy, a new version for breaking changes, and a deprecation period before anything is removed.

## Rules

### Versioning
- **MUST** version in the URL path (`/v1/orders`) or in a header: pick one and apply it everywhere. **MUST NOT** mix strategies across services.
- **MUST** release breaking changes as a new version. Additive changes (new optional fields) do not need one.
- **MUST** publish a sunset date for a deprecated version before removing it.

### Backward compatibility
- **MUST NOT** remove or repurpose a field without a deprecation period.
- **MUST** treat adding a required field to a request as a breaking change.
- Introducing an `_id` field for a concept that was previously referenced by `_key` is a contract change too (see [rest-style.md](rest-style.md) "`_id` means a resource of this service").

## Examples
```text
✅ GET /v1/orders → add optional "notes" to the response in v1
✅ make "customer_ref" required → ship it as /v2/orders; /v1 gets a published sunset date
❌ rename "total" to "amount" in /v1 responses     # repurposes a field with no deprecation period
❌ /v1/orders next to an "API-Version: 2" header on another service
```

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [rest-style.md](rest-style.md)
- [payload.md](payload.md)
- [inter-service.md](inter-service.md)
