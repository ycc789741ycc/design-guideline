# API Design

_Default assumes REST over HTTP. An overrides using gRPC, GraphQL, or
another protocol should override this file — see
[`overrides/README.md`](../../overrides/README.md)._

## Endpoint naming

- Resources are nouns, plural: `/orders`, `/users/{id}/invoices`.
- Actions that don't map to CRUD are verbs on a sub-path:
  `/orders/{id}/cancel`, not a `PATCH` with a magic `status` field.
- Consistent pluralization and casing across every service — no
  `/getUser` next to `/orders`.

## Resources are domain entities

The URL is a view onto the service's domain model, so every noun in it
must be something the domain actually defines.

- Every resource segment in a path names an entity the service defines in
  its domain (an entity in one of its components), using that entity's own
  name, pluralized: `GET /v1/chats/{chat_id}` exists because the service
  has a `Chat` entity.
- Don't invent URL-only nouns, rename an entity for the API (a domain
  `Conversation` served as `/threads`), or expose a storage or integration
  detail (`/chat-rows`, `/slack-payloads`) as a resource. If an endpoint
  needs a noun the domain doesn't have, either the domain is missing that
  concept — add it there first — or the endpoint belongs to another
  service.
- Nesting follows real ownership in the domain:
  `/chats/{chat_id}/messages` only if a `Message` belongs to a `Chat`.
- Path parameters are named like any other id
  ([Identifier names](../shared/naming-conventions.md#identifier-names)):
  `{chat_id}`, never a shortened `{cid}`.

## `_id` means a resource of this service

A field ending in `_id` (`Id` in camelCase) — in a request or response
body, a query parameter, or a path parameter — promises the reader that
the value identifies a resource this service defines, which they can
fetch from its own resource path.

| Field | Correct when | Otherwise |
|---|---|---|
| `chat_id` | the service defines `Chat` (`/v1/chats/{chat_id}`) | — |
| `tenant_id` | the service defines `Tenant` as a resource | `tenant_key` |
| `stripe_customer_id` | never — Stripe's customer isn't this service's resource | `stripe_customer_key` |

- A reference to anything the service does not define as a resource — a
  tenant, account, or workspace owned elsewhere; an external system's
  identifier; an opaque correlation value — uses the `_key` suffix
  (`tenant_key`, `tenantKey`), never `_id`.
- The rest of the identifier rule still applies to a `_key`: the full,
  unshortened name of the thing it identifies, with a role prefix when one
  payload references it twice.
- When the service later starts defining that concept as its own resource,
  introducing `tenant_id` alongside or instead of `tenant_key` is a
  contract change — follow [Backward compatibility](#backward-compatibility).

## Versioning

- Version in the URL path (`/v1/orders`) or a header — pick one and apply it
  everywhere; do not mix strategies across services.
- Breaking changes require a new version; additive changes (new optional
  fields) do not.
- Deprecated versions have a published sunset date before removal.

## Request/response shape

- Consistent envelope across all endpoints (e.g. `{ data, error, meta }`) —
  don't let each endpoint invent its own shape.
- Errors follow the shared error-handling contract
  (see [`shared/error-handling.md`](../shared/error-handling.md)): stable
  error codes, human-readable message, no internal details leaked.
- Pagination, filtering, and sorting use the same query parameter names
  across every list endpoint (`page`, `limit`, `sort`, `filter[...]`).

## Backward compatibility

- Never remove or repurpose a field without a deprecation period.
- Adding required fields to a request is a breaking change — treat it as
  such.
