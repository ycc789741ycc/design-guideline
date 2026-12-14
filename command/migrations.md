# Migrations run before the app starts

> **Applies to:** all repositories that run schema migrations

When and how schema migrations run relative to the application. Booting against a half-migrated schema is worse than not booting at all, so migrations are a fixed, explicit step in front of `start-app`.

## Rules

### Before the app serves
- Pending migrations **MUST** run to completion **before** any application process begins serving. This is `start-app`'s first step, expressed as a dependency on the `migrate-up` target.
- **MUST NOT** make migrations a manual step in a runbook, or something the app does lazily on its first request.
- If migrations fail, `start-app` **MUST** fail and the application **MUST NOT** start.

### The `migrate-up` target
- `migrate-up` **MUST** also be a standalone target, so it can be run and inspected on its own. It applies every pending migration and is a no-op when there are none.
- `migrate-up` **MUST** assume infra is up rather than depend on `start-infra`; otherwise `start-app` would start infra transitively, which is exactly the coupling the targets exist to avoid (see [targets.md](targets.md) "Ordering").
- Migrations need infra up and healthy, which is why `start-infra` precedes them, not because the app needs a warm-up.
- `migrate-up` **MUST** run as a one-off container from the app image, attached to the infra network, not a migration CLI installed on the developer's host. That keeps the runner, the driver, and the schema history the same locally, in CI, and in the deploy job.

### The `migrate-down` target
Writing a migration means applying it, finding it wrong, and trying again. `migrate-down` is that undo, for a developer's own database.
- `migrate-down` **MUST** roll back exactly one migration, the most recently applied, unless `STEPS=n` asks for more. **MUST NOT** default to rolling back everything; emptying a schema is `reset-infra`'s job.
- It runs the same way as `migrate-up`: a one-off container from the app image, on the infra network, assuming infra is up, through the same compose file set for the requested `MODE`.
- Every migration **MUST** ship its down step. One that genuinely can't be reversed (it discards data) **MUST** fail its down step with a message saying why, never silently succeed.
- `test-integration` **SHOULD** apply every migration up, down, and up again in its own throwaway schema (never the developer's), so a missing or broken down step fails CI instead of surprising the next developer who needs it.
- It is for local and ephemeral environments only. **MUST NOT** be a pipeline step or run against a shared or production datastore: there the schema is forward-only, and a bad migration is fixed by a new one (see [../data/repositories.md](../data/repositories.md) "Principles"). Rolling back a deploy rolls back code, not schema (see [../operations/deployment.md](../operations/deployment.md) "Rollback").
- It is destructive, so it **MUST NOT** be a dependency of any other target (see [targets.md](targets.md) "Destructive operations are separate and named").

### One runner, compatible with what's deployed
- Exactly one migration runner **MUST** execute at a time. When the app runs as multiple replicas, migrations **MUST** be a separate step in the deploy (a job or pre-deploy phase), never a race between replicas at boot.
- Because migrations run before the new code does, they **MUST** be backward-compatible with the currently deployed version (see [../operations/deployment.md](../operations/deployment.md) "Rollback" and [../data/repositories.md](../data/repositories.md) "Principles" for migration conventions).

## Examples
```makefile
migrate-up:                       # one-off container on the infra network;
                                  # assumes infra is up
	$(APP) run --rm --no-deps api ./bin/migrate up

migrate-down:                     # DESTROYS what the rolled-back migrations
                                  # added; local only, never a dependency
	$(APP) run --rm --no-deps api ./bin/migrate down $(or $(STEPS),1)

start-app: migrate-up             # migrations first, then serve
	$(APP) up -d --no-deps api
```
❌ `migrate-up: start-infra` (starts infra transitively) · `migrate-down` as a deploy or CI step · a down step that does nothing · running migrations from application startup code in every replica · `alembic upgrade head` on the host.

Full Makefile: [examples/makefile.md](examples/makefile.md).

## How it's checked
Review. `start-app` depends on `migrate-up`, so a failed migration fails the start. The up-down-up run in `test-integration` catches a missing or broken down step.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [targets.md](targets.md)
- [containers.md](containers.md)
- [modes.md](modes.md)
- [../data/repositories.md](../data/repositories.md)
- [../structure/backend-service.md](../structure/backend-service.md) "Outside `src/`": where migrations live, one component's tables each
- [../operations/deployment.md](../operations/deployment.md)
