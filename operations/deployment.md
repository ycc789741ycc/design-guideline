# Deployment

> **Applies to:** deployable services and their infrastructure

How a change travels from a merge to production: one artifact promoted through identical
environments by one automated pipeline, always able to roll back. This keeps "passes in CI",
"works in staging", and "runs in production" the same statement.

## Rules

### Environments
- **MUST** follow the promotion path `dev → staging → production`. No environment is skipped for
  production-bound changes.
- **MUST** configure environments identically apart from scale and secrets. Configuration drift
  between staging and production is treated as a bug.
- Every environment **MUST** supply the *same* variable names, declared in the service's
  `.env.example`; only the values differ. **MUST NOT** hardcode anything environment-specific in
  the application, `Dockerfile`, `Makefile`, or pipeline definition (see
  [../coding/configuration.md](../coding/configuration.md) "Per-environment values" and
  [../coding/configuration-delivery.md](../coding/configuration-delivery.md)).
- **MUST** promote one build artifact through all environments unchanged. If an image has to be
  rebuilt per environment, configuration has leaked into the build.
- That artifact **MUST** be the `MODE=prod` image. Every pipeline and deployed environment,
  including the environment named *dev*, builds and runs with `MODE=prod`. `MODE=dev` (source
  bind-mounted, dev tooling, hot reload) is for a developer's machine only; its image **MUST NOT**
  be pushed or deployed (see [../command/modes.md](../command/modes.md)).
- Adding a required variable is a deploy-contract change: **MUST** land it in `.env.example` and
  in every environment's configuration in the same change, before the deploy that needs it.

### CI/CD
- Every change to a shared branch **MUST** run the full test suite, linter, and security scan
  before merge is allowed.
- **MUST** invoke the suite as `make test-unit` and `make test-integration`, the same targets a
  developer runs locally, never a CI-only test command. `test-unit` runs first as the fast gate;
  `test-integration` runs after the pipeline has brought infra up (`make start-infra`) and applied
  migrations.
- Deployments **MUST** be automated (no manual server access to deploy) and triggered from a
  single, auditable pipeline.
- The pipeline **MUST** build, test, and start the system through the standard `make` targets
  (`build-infra`, `build-app`, `start-infra`, `start-app`, `test-unit`, `test-integration`,
  `migrate-up`, `logs`, `lint`, `typecheck`, `scan`, and the `stop-` counterparts), not a parallel set of
  pipeline-only scripts (see [../command/targets.md](../command/targets.md)). Infra and
  application steps **MUST** stay separate, in that order.
- Those targets run in containers, so a runner needs only a container runtime and `make`.
  **MUST NOT** add a per-language setup step or a globally installed linter, scanner, or migration
  CLI, because a pipeline that installs a toolchain before running a target re-introduces the drift
  between "passes in CI" and "passes locally" that the containerized targets exist to remove (see
  [../command/containers.md](../command/containers.md)).
- Test stages **MUST** run against infra the pipeline started for that run, never against a shared
  or production datastore, and **MUST NOT** invoke destructive targets (`reset-infra`, `clean`,
  `migrate-down`) against anything they did not create. A deploy **MUST NOT** run `migrate-down`
  at all: production schema is forward-only.
- Pending migrations **MUST** run to completion, as their own step, before any new application
  instance serves traffic. **MUST NOT** run them at first request, or as a race between replicas at
  boot (see [../command/migrations.md](../command/migrations.md)).
- Deployments **SHOULD** be small and frequent rather than large and infrequent, because smaller
  changes are easier to attribute if something breaks.

### Rollback
- Every deployment **MUST** be able to roll back to the previous known-good version without a
  manual, bespoke procedure. Rollback is a tested, first-class pipeline action, not an emergency
  improvisation.
- Database migrations that accompany a deploy **MUST** be backward-compatible with the previous
  version of the application code, so a rollback doesn't require an immediate matching migration
  rollback.

### Feature flags
- Risky or incomplete changes **MUST** ship behind a flag, decoupling deploy from release.
- Every flag **MUST** have an owner and an expected removal date; flags are not meant to live
  forever.

## How it's checked
- The pipeline gates every merge to a shared branch on `make test-unit`, `make test-integration`,
  the linter, and the security scan.
- Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [infrastructure-as-code.md](infrastructure-as-code.md)
- [monitoring-and-alerting.md](monitoring-and-alerting.md)
- [../command/targets.md](../command/targets.md), [../command/modes.md](../command/modes.md),
  [../command/migrations.md](../command/migrations.md)
- [../coding/configuration-delivery.md](../coding/configuration-delivery.md)
- [../coding/configuration.md](../coding/configuration.md)
