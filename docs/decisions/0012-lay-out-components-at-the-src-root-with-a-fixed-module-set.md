# 0012. Lay out components at the `src/` root, with a fixed module set

- **Status:** Accepted
- **Date:** 2026-12-14
- **Deciders:** Design guideline maintainers
- **Supersedes:** [0007](0007-package-backend-code-by-component-with-unprefixed-private-modules.md)

## Context

[ADR 0007](0007-package-backend-code-by-component-with-unprefixed-private-modules.md)
packages backend code by component, but nests every component in one
application package named after the product (`src/bookstore/orders/`), and
leaves the inside of a component open: domain modules sit loose in the
component folder or in an optional `domain/` subpackage, persistence code has
no fixed home, and the guideline says nothing about where use-case DTOs,
background jobs, migrations or operational scripts go.

In practice the product package added a level to every path and import
(`bookstore.orders.order`) and held nothing but components. The open
component layout meant two components in the same repository could look
different, so a reader had to learn each one, and the lint checks that rely
on a path (only persistence imports the ORM) had to be written per
component.

## Decision

Components sit directly under `src/`, beside the delivery mechanisms, and
every component has the same modules:

```
src/
├── api/        main.py, routes/<component>.py, schemas/<component>.py, auth.py
├── worker/     main.py, jobs/<job_name>.py
└── <component>/
    ├── __init__.py, entities/<concept>.py, repositories.py, events.py,
    ├── constants.py, schemas.py, <entity>_service.py
    └── persistence/
migrations/     one component's tables per migration
scripts/        run-once, run by a person, dry run first
tests/<tier>/   mirrors src/
```

- No product package. A component's name must not clash with a technical
  bucket or with a standard-library or installed package, since it is now a
  top-level import.
- The domain lives in `entities/`, one module per concept, behind
  `entities/__init__.py`. The one-module-per-concept rule and its ban on
  kind names are unchanged.
- `schemas.py` joins `repositories.py`, `events.py` and `constants.py` as a
  module split by kind. Public use cases take and return its DTOs, never
  entities.
- `persistence/` is the one private home of the ORM.
- Each delivery mechanism has its own composition root; `worker/` holds one
  job per file.
- Every migration touches one component's tables; scripts offer a dry run.
- Everything else in ADR 0007 stands: public API at the entry point,
  unprefixed private modules, no catch-all package, tests split by tier then
  mirroring `src/`.

The rule itself lives in
[`structure/backend-service.md`](../../structure/backend-service.md).

## Consequences

**Easier**

- Imports and paths are one level shorter (`orders.order_service`).
- Every component reads the same way; lint rules can name paths once
  (`*.persistence`) instead of per component.
- The domain model stays private behind DTOs, so it can change without
  touching routes or jobs.
- Owning tables per component keeps a component extractable with its
  migrations.

**Harder**

- Component names share the top-level namespace with every dependency, so a
  clash has to be avoided by choice of name.
- "No framework code in the application" can no longer be checked against
  one folder; the lint contract lists the components, or every top-level
  package except the delivery mechanisms.
- Public use cases need DTOs and mapping even where an entity would have
  served.
- Repositories on ADR 0007 move: drop the product package, move domain
  modules into `entities/`, persistence into `persistence/`, and rewrite
  imports. The move is mechanical.

## Alternatives considered

- **Keep the product package (ADR 0007).** One folder to check for framework
  imports, and no namespace clash. Lost because it adds a level everywhere
  and holds nothing but components.
- **Keep the component's inner layout open.** Less ceremony for a small
  component. Lost because components in one repository drift apart, and
  path-based lint rules can't be written once.
- **Return entities from public use cases.** No DTO mapping. Lost because it
  makes the domain model part of every caller's contract.
