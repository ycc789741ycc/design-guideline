# Request and Response Shape

> **Applies to:** backend services that expose an HTTP API

The shape every request and response shares: one envelope, one error contract, one set of list parameters. A client written against one endpoint then works against all of them.

## Rules

### Envelope
- **MUST** use one consistent envelope across all endpoints (e.g. `{ data, error, meta }`). **MUST NOT** let each endpoint invent its own shape.

### Errors
- **MUST** follow the shared error-handling contract ([../coding/error-handling.md](../coding/error-handling.md)): stable error codes, a human-readable message, no internal details leaked.

### Lists
- **MUST** use the same query parameter names for pagination, filtering and sorting across every list endpoint (`page`, `limit`, `sort`, `filter[...]`).

## Examples
```text
✅ GET /orders?page=2&limit=50&sort=-created_at&filter[status]=open
   {"data": [...], "error": null, "meta": {"page": 2, "limit": 50}}
❌ GET /invoices?offset=50&count=50       # different list parameter names from /orders
❌ {"orders": [...], "ok": true}          # endpoint-specific envelope
```

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [rest-style.md](rest-style.md)
- [versioning.md](versioning.md)
- [../coding/error-handling.md](../coding/error-handling.md)
