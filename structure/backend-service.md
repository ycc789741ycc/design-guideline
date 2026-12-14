# Backend Service Layout

> **Applies to:** backend services

How a backend repository is laid out: delivery mechanisms and business components side by side under `src/`, a fixed set of modules inside each component, and the run-once code (migrations, scripts) beside `src/`. Read [../coding/principles.md](../coding/principles.md) first.

## Rules

### Package by component
```
src/
├── api/          → delivery mechanism (HTTP)
├── worker/       → delivery mechanism (background jobs)
├── orders/       → component ≈ a subdomain / business capability
└── customers/    → component ≈ a subdomain / business capability
```
- **`src/` MUST hold only delivery mechanisms and components**, as sibling top-level packages: no package wrapping the components, no loose module.
- **A component** is one subdomain or business capability (`orders/`, `billing/`). It owns its domain model, use cases and data access. It is named for the capability in snake_case (kebab-case in TypeScript), and **MUST NOT** take a technical name (`app`, `core`, `common`, `shared`, `utils`, `domain`, `models`) or the name of a standard-library or installed package (`email`, `queue`, `logging`), because it is imported as a top-level package.
- **A component MUST NOT contain framework code.** The web framework and the job queue stay in the delivery mechanisms, the ORM stays in the component's `persistence/`, and pydantic is allowed for the DTOs in `schemas.py`.
- **A component's public API is its package entry point**: `__init__.py` (`index.ts` in TypeScript). What it imports and lists in `__all__` (or re-exports) is public; every other module is private and keeps a plain name (`order.py`, not `_order.py`). Code outside the component **MUST NOT** import anything but the entry point; `make lint` enforces it. Every import is absolute ([../coding/imports.md](../coding/imports.md)).
- **Use cases on the public API MUST take and return the DTOs in `schemas.py`** (or primitives), never entities, so the domain model can change without touching a delivery mechanism. The entry point also exports the errors those use cases return.
- **MUST NOT** have a catch-all package (`common/`, `shared/`, `utils/`). A concept several components use, such as a value object like `Money`, becomes its own component (`money/`) that the others depend on.

### Delivery mechanisms
- **Each delivery mechanism MUST be its own top-level package** with its own composition root, `main.py`: the one place it wires components to infrastructure (database sessions, clients, config) by calling each component's factory.
- **`api/`** (FastAPI): `routes/<component>.py` takes the request parameters, calls that component's public API and returns the response; `schemas/<component>.py` holds its request/response DTOs; `auth.py` holds authentication. HTTP DTOs stay separate from a component's `schemas.py`, because the API contract and the use-case contract change for different reasons ([../api/payload.md](../api/payload.md)).
- **`worker/`** (Procrastinate): `jobs/<job_name>.py`, one job per file, parses the payload and calls a component's public API.
- Routes and jobs **MUST NOT** contain business rules; they translate between their framework and a public API. A further delivery mechanism (a CLI) is another sibling package built the same way.

### Inside a component
| Module | Holds |
|---|---|
| `__init__.py` | The public API, and the factory the composition roots call. |
| `entities/<concept>.py` | The domain: the models, enums, errors and rules of one concept. |
| `repositories.py` | Every repository interface with its filter, and the unit-of-work interface if there is one ([../data/repositories.md](../data/repositories.md)). |
| `events.py` | Every domain event: the component's outgoing contract. |
| `constants.py` | Every public named value with a literal value (`MAX_LINES_PER_ORDER`, `REFUND_WINDOW = timedelta(days=30)`). Absent when there are none. |
| `schemas.py` | The use-case input/output DTOs (pydantic). |
| `<entity>_service.py` | The use cases acting on one entity, a function each (`order_service.py`; [layers.md](layers.md) "Use cases"). |
| `persistence/` | Private: SQLAlchemy tables and repository implementations, mapping rows ↔ domain. The only code in the component that imports the ORM. |

- **Each job in the table MUST live in the module named for it.** TypeScript uses the same names in kebab-case (`order-service.ts`, `repositories.ts`). Code that fits none of them (an adapter for a port such as `PaymentGateway`) **SHOULD** sit beside `persistence/` as a private subpackage named for what it talks to (`payment_gateway/`), with the reason in the PR.
- **`repositories.py`, `events.py`, `constants.py` and `schemas.py` are the only modules split by kind of code**; each is read as one contract.
- **An entity module MUST hold everything about one concept**: its entities, value objects, enums, errors and the rules that read or change them, together. It is named for the concept in the domain's own words (`order.py`, `refund.py`, `build_run.py`), never for a kind of code (`models.py`, `value_objects.py`, `rules.py`, `types.py`, `helpers.py`), which grows into a mix of unrelated aggregates.
- **`entities/__init__.py` MUST re-export the names the rest of the component uses**, so moving a class between concept modules changes no import outside `entities/`.
- A concept that outgrows one module **MUST** become a subpackage named for it (`entities/order/`), split by concept again, never into `order/models.py` and `order/rules.py`.
- **`constants.py` MUST be a leaf.** It imports the standard library and nothing else, so any module can import it without a cycle. Private values (compiled patterns, lookup indexes), catalogues built from the domain's own types (a tuple of `Country`) and values computed by a domain function stay beside the code that owns them.

### Outside `src/`
- **`migrations/`** (Alembic): each migration **MUST** touch the tables of exactly one component, the one whose `persistence/` maps them. A change spanning two components is two migrations. How migrations run: [../command/migrations.md](../command/migrations.md).
- **`scripts/`**: run-once operational and incident scripts, run by a person, never by a pipeline or a schedule (recurring work is a worker job). Each script **MUST** offer a dry run that writes nothing, and **SHOULD** default to it, writing only with an explicit flag (`--apply`). Scripts import only components' entry points, like a delivery mechanism.
- `pyproject.toml` and the `Makefile` ([../command/targets.md](../command/targets.md)) sit at the repository root.

### Tests split by tier, then mirror `src/`
- `tests/unit/` and `tests/integration/` **MUST** stay the top level (what `make test-unit` and `make test-integration` run), and each mirrors `src/` beneath it: `tests/<tier>/api/`, `tests/<tier>/worker/`, `tests/<tier>/<component>/`.
- A test's tier is decided by what it needs; its path under the tier by the code it covers.
- Component tests **SHOULD** go through the public API wherever practical, so internals stay free to change.

### Granularity
- **Atomic**: a single-responsibility function, validator or utility.
- **Composite**: a use case built from atomic pieces, in its entity's service module ([layers.md](layers.md) "Use cases").
- **Component**: a subdomain / business capability behind one public API (`orders`, `billing`).
- **System/service**: an independently deployable unit ([../api/inter-service.md](../api/inter-service.md)).

## Examples
```
pyproject.toml
Makefile
src/
├── api/
│   ├── main.py                composition root and app entry point
│   ├── routes/orders.py       take parameters, call orders' public API, return
│   ├── schemas/orders.py      request/response DTOs
│   └── auth.py
├── worker/
│   ├── main.py                composition root
│   └── jobs/send_order_confirmation.py
└── orders/                    no framework code
    ├── __init__.py            public API: the only module others import
    ├── entities/
    │   ├── __init__.py        re-exports what the rest of the component uses
    │   ├── order.py           Order, OrderLine, OrderStatus, OrderError, their rules
    │   └── refund.py          Refund, RefundReason, is_refundable(...)
    ├── repositories.py
    ├── events.py
    ├── constants.py
    ├── schemas.py
    ├── order_service.py       the use cases acting on an Order
    ├── refund_service.py
    └── persistence/           SQLAlchemy tables, repositories, row ↔ domain mapping
migrations/
scripts/
tests/
├── unit/                      make test-unit: api/, worker/, orders/
└── integration/               make test-integration: api/, worker/, orders/
```
Worked code: [examples/good-service.md](examples/good-service.md).

## How it's checked
- `make lint` (import-linter, `no-restricted-imports`): nothing outside a component imports past its entry point; no component imports the web framework or the job queue; only `persistence/` imports the ORM.
- `make lint` or a unit test that walks the components: no entity module named for a kind, and no `constants.py` that imports beyond the standard library.
- Review, including one component per migration and a dry run in every script.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [layers.md](layers.md)
- [../data/repositories.md](../data/repositories.md)
- [../command/migrations.md](../command/migrations.md)
- [../testing/strategy.md](../testing/strategy.md)
- [examples/good-service.md](examples/good-service.md) · [examples/backend-anti-patterns.md](examples/backend-anti-patterns.md)
- Why this layout: [ADR 0012](../docs/decisions/0012-lay-out-components-at-the-src-root-with-a-fixed-module-set.md)
