# Migrations run before the app starts

> **Applies to:** all repositories that run schema migrations

When and how schema migrations run relative to the application. Booting against a half-migrated schema is worse than not booting at all, so migrations are a fixed, explicit step in front of `start-app`.

## Rules

### Before the app serves
- Pending migrations **MUST** run to completion **before** any application process begins serving. This is `start-app`'s first step, expressed as a dependency on a `migrate` target.
- **MUST NOT** make migrations a manual step in a runbook, or something the app does lazily on its first request.
- If migrations fail, `start-app` **MUST** fail and the application **MUST NOT** start.

### The `migrate` target
- `migrate` **MUST** also be a standalone target, so it can be run and inspected on its own.
- `migrate` **MUST** assume infra is up rather than depend on `start-infra`; otherwise `start-app` would start infra transitively, which is exactly the coupling the targets exist to avoid (see [targets.md](targets.md) "Ordering").
- Migrations need infra up and healthy, which is why `start-infra` precedes them, not because the app needs a warm-up.
- `migrate` **MUST** run as a one-off container from the app image, attached to the infra network, not a migration CLI installed on the developer's host. That keeps the runner, the driver, and the schema history the same locally, in CI, and in the deploy job.

### One runner, compatible with what's deployed
- Exactly one migration runner **MUST** execute at a time. When the app runs as multiple replicas, migrations **MUST** be a separate step in the deploy (a job or pre-deploy phase), never a race between replicas at boot.
- Because migrations run before the new code does, they **MUST** be backward-compatible with the currently deployed version (see [../operations/deployment.md](../operations/deployment.md) "Rollback" and [../data/repositories.md](../data/repositories.md) "Principles" for migration conventions).

## Examples
```makefile
migrate:                          # one-off container on the infra network;
                                  # assumes infra is up
	$(APP) run --rm --no-deps api ./bin/migrate up

start-app: migrate                # migrations first, then serve
	$(APP) up -d --no-deps api
```
❌ `migrate: start-infra` (starts infra transitively) · running migrations from application startup code in every replica · `alembic upgrade head` on the host.

Full Makefile: [examples/makefile.md](examples/makefile.md).

## How it's checked
Review. `start-app` depends on `migrate`, so a failed migration fails the start.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [targets.md](targets.md)
- [containers.md](containers.md)
- [modes.md](modes.md)
- [../data/repositories.md](../data/repositories.md)
- [../operations/deployment.md](../operations/deployment.md)
