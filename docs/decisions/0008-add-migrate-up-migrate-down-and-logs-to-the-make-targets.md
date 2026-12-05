# 0008. Add `migrate-up`, `migrate-down` and `logs` to the required make targets

- **Status:** Accepted
- **Date:** 2026-12-05
- **Deciders:** Design guideline maintainers

## Context

The required `make` interface had eight targets. Migrations ran through a
`migrate` target that `start-app` depended on, but it sat outside the
table, so it was required in practice without being named in the
contract. Two everyday jobs had no target at all:

- Undoing a migration while writing it. Without a target, each repo
  either grew its own script or told developers to exec the migration
  CLI by hand, which is the host-installed tooling the guideline rules
  out.
- Reading what the running services print. Developers had to know the
  compose project and service names, and CI had no standard way to dump
  the logs of a failed stage.

## Decision

The required targets are now eleven: the original eight plus
`migrate-up`, `migrate-down` and `logs`.

- `migrate` is renamed `migrate-up`, so the pair reads as one thing. It
  keeps its rules: a one-off container from the app image, assuming
  infra is up, and the first step of `start-app`.
- `migrate-down` rolls back one migration by default (`STEPS=n` for
  more). It is destructive, local and ephemeral only, never a dependency
  of another target, and never a pipeline step. Every migration ships a
  down step, or fails it loudly when the change can't be reversed.
- `logs` shows the app and infra logs through `docker compose logs`,
  following by default, narrowed with `SERVICE=`, and printing once with
  `FOLLOW=no`. It starts nothing and is not mode-switched.

The rules live in [`command/targets.md`](../../command/targets.md) and
[`command/migrations.md`](../../command/migrations.md).

## Consequences

**Easier**

- Every repo undoes a migration and reads its logs the same way, through
  the same containers CI uses.
- CI can dump logs after a failed stage with one target name.

**Harder**

- Every repo renames `migrate` to `migrate-up` and updates whatever
  calls it: `start-app`, CI, and the deploy job.
- Every migration needs a working down step, which is more to write and
  review.

**Accepted risks**

- `migrate-down` is a destructive command with an innocent name. The
  guideline keeps it out of every dependency chain and pipeline; nothing
  in the Makefile itself stops a developer pointing it at a shared
  datastore through `.env`.

## Alternatives considered

- **Keep `migrate` and add `rollback`**: shorter, but `rollback` reads as
  a deploy rollback, which in this guideline rolls back code, not schema.
- **No down target; fix forward everywhere**: right for shared
  environments, but makes local iteration on an unmerged migration
  needlessly slow.
- **A `logs-<service>` target per service**: grows with every service
  and drifts from compose; a `SERVICE=` variable follows the pattern
  already used for `PATTERN` and `MODE`.
