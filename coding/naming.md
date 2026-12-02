# Naming Conventions

> **Applies to:** all repositories

How names are chosen for files, types, functions, variables, ids and columns. A name should let a
reader tell what something is, which entity an id points to, and whether a call changes state,
without opening the code behind it.

## Rules

### General
- **SHOULD** name things for *what* they are or do, not *how* they're implemented.
- **SHOULD** avoid abbreviations unless they're domain-standard and in the
  [glossary](../glossary.md) (`id`, `url` are fine; `usrCfg` is not).
- **MUST** name booleans as a yes/no question: `isActive`, `hasPermission`, `canRetry`.
- **MUST** name functions with a verb or verb phrase, and the verb says whether the call changes
  state (see "Read vs. state-changing names" below).
- **MUST** name collections in the plural: `users`, `orderItems`.
- **MUST** name an id after its entity's full name plus `id` (see "Identifier names" below).

### Identifier names
An id carries the complete, unshortened name of the entity it identifies, followed by `id`, so a
reader can go from an id to its entity (and back) without guessing.
- **MUST** keep the full entity name in every casing: column `skill_assessment_id`, variable or
  field `skillAssessmentId`, type `SkillAssessmentId`, route parameter `:skillAssessmentId`.
- **MUST NOT** drop a word of the entity name because the surrounding context seems to make it
  obvious, because `assessment_id` inside a skills module still reads as a different entity
  everywhere it is logged, joined, or passed on.
- **MUST**, when one record references the same entity twice, keep the entity name and put the role
  in front: `author_profile_id` and `reviewer_profile_id`, not `author_id` and `reviewer_id`.
- **MUST** name an entity's own primary key column plain `id`; every reference to it from elsewhere
  uses the full `<entity>_id` form.
- **MUST** reserve the `_id` suffix for entities the service itself defines. An identifier for
  anything it doesn't (a tenant owned by another system, an external provider's record) uses `_key`
  (`tenant_key`), with the same full-name and role-prefix rules. See
  [../api/rest-style.md](../api/rest-style.md) "`_id` means a resource of this service".

### Read vs. state-changing names
A reader must be able to tell from a function's name alone whether calling it changes anything.
- **MUST** keep read-only names (`get…`, `parse…`, `is…`/`has…`/`can…`) free of side effects: they
  don't write, emit, send, or call anything that does. A `getCart()` that creates a cart when none
  exists is a bug, not a naming slip: split it or rename it.
- **MUST** give state-changing functions a verb that says so (`create…`, `update…`, `delete…`,
  `execute…`, or outside the domain another plain action verb such as `send…`, `publish…`).
  Changing an object in memory counts as a state change.
- **MUST NOT** hide a write behind a neutral verb (`calculateTotal()` that also saves, `handle()`,
  `process()`, `check()` that mutates).
- The backend domain layer holds this to a closed prefix list: see
  [../structure/layers.md](../structure/layers.md) "Naming in the domain layer".

### Casing
- **SHOULD** use this casing, adjusted to match your language's ecosystem convention:

| Element | Convention | Example |
|---|---|---|
| Files | kebab-case | `user-profile.ts` |
| Classes / Types | PascalCase | `UserProfile` |
| Functions / variables | camelCase | `getUserProfile` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_RETRY_COUNT` |
| Database tables/columns | snake_case | `user_profile`, `created_at` |

### Domain terms
- **MUST** use terms from the [glossary](../glossary.md) consistently across backend, frontend, and
  docs: a "customer" in the database is called "customer", not "client" in one service and
  "account" in another.

## Examples
```text
✅ getActiveUsers()            ❌ filterUsersByLoopingArray()
✅ isActive, hasPermission     ❌ active, permission, retry
✅ users, orderItems           ❌ userList, orderArr
✅ getTotal()  (only reads)    ❌ calculateTotal()  (also saves)
✅ sendInvoice()  (acts)       ❌ process(), handle()  (hides a write)
```

| Entity | ✅ Correct | ❌ Anti-pattern |
|---|---|---|
| `profile` | `profile_id` | `pid`, `prof_id` |
| `skill_assessment` | `skill_assessment_id` | `assessment_id`, `skill_id` |
| `order_item` | `order_item_id` | `item_id`, `line_id` |

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [../glossary.md](../glossary.md)
- [../structure/layers.md](../structure/layers.md)
- [../api/rest-style.md](../api/rest-style.md)
- [principles.md](principles.md)
