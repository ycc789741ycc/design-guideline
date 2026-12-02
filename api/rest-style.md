# REST Style

> **Applies to:** backend services that expose an HTTP API

How endpoint paths are named, and what the nouns and `_id` fields in them promise. The URL is a view onto the service's domain model, so a reader can trust that every noun and every `_id` names something the service actually defines.

## Rules

### Endpoint naming
- **MUST** name resources as plural nouns: `/orders`, `/users/{id}/invoices`.
- **MUST** model an action that doesn't map to CRUD as a verb on a sub-path: `/orders/{id}/cancel`, not a `PATCH` with a magic `status` field.
- **MUST** use consistent pluralization and casing across every service: no `/getUser` next to `/orders`.

### Resources are domain entities
- **MUST** name every resource segment in a path after an entity the service defines in its domain (an entity in one of its components), using that entity's own name, pluralized: `GET /v1/chats/{chat_id}` exists because the service has a `Chat` entity.
- **MUST NOT** invent URL-only nouns, rename an entity for the API (a domain `Conversation` served as `/threads`), or expose a storage or integration detail (`/chat-rows`, `/slack-payloads`) as a resource. If an endpoint needs a noun the domain doesn't have, either the domain is missing that concept (add it there first) or the endpoint belongs to another service.
- **MUST** nest only along real ownership in the domain: `/chats/{chat_id}/messages` only if a `Message` belongs to a `Chat`.
- **MUST** name path parameters like any other id (see [../coding/naming.md](../coding/naming.md) "Identifier names"): `{chat_id}`, never a shortened `{cid}`.

### `_id` means a resource of this service
A field ending in `_id` (`Id` in camelCase), in a request or response body, a query parameter or a path parameter, promises the reader that the value identifies a resource this service defines, which they can fetch from its own resource path.

| Field | Correct when | Otherwise |
|---|---|---|
| `chat_id` | the service defines `Chat` (`/v1/chats/{chat_id}`) | — |
| `tenant_id` | the service defines `Tenant` as a resource | `tenant_key` |
| `stripe_customer_id` | never: Stripe's customer isn't this service's resource | `stripe_customer_key` |

- **MUST** use the `_key` suffix (`tenant_key`, `tenantKey`), never `_id`, for a reference to anything the service does not define as a resource: a tenant, account or workspace owned elsewhere; an external system's identifier; an opaque correlation value.
- **MUST** still apply the rest of the identifier rule to a `_key`: the full, unshortened name of the thing it identifies, with a role prefix when one payload references it twice.
- When the service later starts defining that concept as its own resource, introducing `tenant_id` alongside or instead of `tenant_key` is a contract change: **MUST** follow [versioning.md](versioning.md) "Backward compatibility".

## Examples
```text
✅ GET  /v1/chats/{chat_id}/messages     # Chat and Message are domain entities; Message belongs to Chat
✅ POST /orders/{id}/cancel              # non-CRUD action as a verb sub-path
✅ {"chat_id": "…", "tenant_key": "…"}   # Chat is ours; the tenant is owned elsewhere
❌ PATCH /orders/{id} {"status": "cancelled"}   # magic status field instead of an action
❌ GET  /getUser                          # verb path next to /orders
❌ GET  /threads/{cid}                    # renamed entity, shortened parameter
❌ {"stripe_customer_id": "…"}            # not this service's resource; use stripe_customer_key
```

## How it's checked
Review.

## Exceptions
This document assumes REST over HTTP. A service that uses another protocol (gRPC, GraphQL), or deviates otherwise, records it in a nearer guideline ([../documentation/subdirectory-guidelines.md](../documentation/subdirectory-guidelines.md)) or an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [payload.md](payload.md)
- [versioning.md](versioning.md)
- [../coding/naming.md](../coding/naming.md)
- [../structure/backend-service.md](../structure/backend-service.md)
