# Decision Records

Architecture decision records for decisions that bind more than one repo.
Each one's settled rule lives in its topic document; the record keeps the
reasoning. Format and lifecycle:
[`documentation/adr.md`](../../documentation/adr.md).

| # | Decision | Status |
|---|---|---|
| [0001](0001-select-app-build-mode-with-make-mode.md) | Select the app's build/run mode with `MODE=dev\|prod` on the app targets | Accepted |
| [0002](0002-group-the-domain-model-in-one-domain-folder-split-by-feature.md) | Group the domain model in one `domain/` folder, split by feature | Superseded by [0003](0003-package-backend-code-by-component.md) |
| [0003](0003-package-backend-code-by-component.md) | Package backend code by component | Superseded by [0004](0004-package-backend-code-by-component-with-tests-split-by-tier.md) |
| [0004](0004-package-backend-code-by-component-with-tests-split-by-tier.md) | Package backend code by component, with tests split by tier | Superseded by [0007](0007-package-backend-code-by-component-with-unprefixed-private-modules.md) |
| [0005](0005-reach-persistence-through-domain-defined-repository-interfaces.md) | Reach persistence through repository interfaces defined with the domain model | Superseded by [0006](0006-give-every-repository-the-same-crud-shape.md) |
| [0006](0006-give-every-repository-the-same-crud-shape.md) | Give every repository the same CRUD shape | Accepted |
| [0007](0007-package-backend-code-by-component-with-unprefixed-private-modules.md) | Package backend code by component, with unprefixed private modules | Superseded by [0012](0012-lay-out-components-at-the-src-root-with-a-fixed-module-set.md) |
| [0008](0008-add-migrate-up-migrate-down-and-logs-to-the-make-targets.md) | Add `migrate-up`, `migrate-down` and `logs` to the required make targets | Accepted |
| [0009](0009-split-every-repository-docs-folder-into-features-decisions-architecture-and-runbooks.md) | Split every repository's `docs/` into features, decisions, architecture and runbooks | Accepted |
| [0010](0010-group-use-cases-into-one-service-module-per-entity.md) | Group use cases into one service module per entity | Accepted |
| [0011](0011-use-only-absolute-imports-in-python.md) | Use only absolute imports in Python | Accepted |
| [0012](0012-lay-out-components-at-the-src-root-with-a-fixed-module-set.md) | Lay out components at the `src/` root, with a fixed module set | Accepted |
| [0013](0013-point-diagram-arrows-in-the-direction-of-the-request.md) | Point diagram arrows in the direction of the request | Accepted |
