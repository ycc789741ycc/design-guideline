# Schema Conventions and Caching

> **Applies to:** backend services

How tables and columns are named and constrained, and what every cache must state about invalidation and staleness.

## Rules

### Schema conventions
- Table and column names **MUST** follow [../coding/naming.md](../coding/naming.md) (snake_case).
- A table's primary key **MUST** be `id`; a foreign key column **MUST** be the referenced entity's full name plus `_id` (`skill_assessment_id`, not `assessment_id`); see [../coding/naming.md](../coding/naming.md) "Identifier names".
- Every table **SHOULD** have `created_at` / `updated_at` timestamps unless there's a specific reason not to. (`get_list` sorts by `created_at`; see [repositories.md](repositories.md).)
- Foreign keys **MUST** be enforced at the database level, not just in application code.

### Caching
- **MUST** document the cache invalidation strategy alongside the cache itself: don't add a cache without stating how and when it's invalidated.
- Cached data **MAY** be stale only where the domain explicitly tolerates it, documented per use case.

## Examples
```sql
-- ✅
CREATE TABLE skill_assessment_result (
    id                   uuid PRIMARY KEY,
    skill_assessment_id  uuid NOT NULL REFERENCES skill_assessment (id),
    created_at           timestamptz NOT NULL,
    updated_at           timestamptz NOT NULL
);
-- ❌ shortened foreign key name, no database-level foreign key, no timestamps
CREATE TABLE skill_assessment_result (
    result_id      uuid PRIMARY KEY,
    assessment_id  uuid NOT NULL
);
```

## How it's checked
Review.

## Exceptions
A table without `created_at` / `updated_at` states its specific reason. Any other deviation: record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [repositories.md](repositories.md)
- [../coding/naming.md](../coding/naming.md)
- [../command/migrations.md](../command/migrations.md)
