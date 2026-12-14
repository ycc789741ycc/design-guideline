# Backend Service Layout

> **Applies to:** backend services

How backend code is packaged: a delivery mechanism on the outside, and the application, split into business components, on the inside; and how a component's domain code is split into modules. Read [../coding/principles.md](../coding/principles.md) first.

## Rules

### Package by component
```
src/
├── api/              → delivery mechanism
└── bookstore/        → the application (named after the product/business)
    ├── orders/       → component ≈ a subdomain / business capability
    └── customers/    → component ≈ a subdomain / business capability
```
- **The delivery mechanism** (`api/`) **MUST** hold everything the framework needs: routes, request/response schemas, auth, and the composition root (`main.py`), the one place components are wired to infrastructure (database sessions, clients, config). Routes translate between HTTP and a component's public API and **MUST NOT** contain business rules.
- A second delivery mechanism (queue worker, CLI) **MUST** be a sibling package (`worker/`, `cli/`), never nested inside the application.
- **The application MUST** be one package named after the product or business (`bookstore/`), **MUST NOT** be named `app/`, `core/`, `components/` or `domain/`, and **MUST NOT** contain framework code: no web framework, no HTTP types, nothing that exists only because of the delivery mechanism.
- **A component** is a subfolder of the application, one per subdomain or business capability (`orders/`, `customers/`), named in kebab-case (or snake_case where the language requires it for package names). It owns its domain model, use cases and data access.
- **A component's public API is its package entry point**: `__init__.py` in Python, `index.ts` in TypeScript. What it imports and lists in `__all__` (or re-exports from `index.ts`) is public; every other module in the component is private.
- Private modules **MUST** keep plain names (`order.py`, not `_order.py`), because the entry point already draws the line and a prefix would only mark it twice.
- Code outside the component (another component or the delivery mechanism) **MUST NOT** import anything but the entry point; `make lint` enforces it. Every import is absolute ([../coding/imports.md](../coding/imports.md)).
- **MUST NOT** have a catch-all package (`common/`, `shared/`, `utils/`). A concept several components use, such as a value object like `Money`, becomes its own component (`bookstore/money/`) that the others depend on.
- **MUST NOT** have loose modules in the application package besides its `__init__.py`; business code belongs to a component.
- A large component **MAY** split into subpackages (`orders/domain/`, `orders/persistence/`); they are private like any other module and stay behind the same entry point.

### Tests split by tier, then mirror `src/`
- `tests/unit/` and `tests/integration/` **MUST** stay the top level (the directories `make test-unit` and `make test-integration` run; see [../command/targets.md](../command/targets.md)), and each mirrors `src/` beneath it: `tests/<tier>/api/` for the delivery mechanism, `tests/<tier>/<product>/<component>/` for components.
- A test's tier is decided by what it needs; its path under the tier by the code it covers.
- Component tests **SHOULD** go through the public API wherever practical, so internals stay free to change.

### Modules in the domain: one per concept
A component's domain code is its `domain/` subpackage if it has one, otherwise the domain modules in the component's own folder.
- **A concept module MUST hold everything about one concept**: its entities, value objects, enums, errors and the rules that read or change them, together. State and the rules for it don't live apart.
- **It MUST be named for the concept, in the domain's own words** (`order.py`, `refund.py`, `build_run.py`), never for a kind of code: no `entities.py`, `models.py`, `value_objects.py`, `rules.py`, `types.py` or `helpers.py`. A file named for a kind says what sort of code is inside, not which concept, and it grows into a mix of unrelated aggregates.
- **Exactly three modules are split by kind**, one each per domain (`repositories.ts`, `events.ts` and `constants.ts` in TypeScript):
  - `repositories.py`: every repository interface, with its filter, and the unit-of-work interface if there is one. Together they describe the domain's boundary with persistence, and are read side by side ([../data/repositories.md](../data/repositories.md)).
  - `events.py`: every domain event. Together they are the domain's outgoing contract.
  - `constants.py`: every public named value with a literal value: limits, thresholds, counts, durations and fixed codes (`MAX_LINES_PER_ORDER`, `REFUND_WINDOW = timedelta(days=30)`). A domain with no such value has no `constants.py`.
- **`constants.py` MUST be a leaf.** It imports the standard library and nothing else, least of all its own component, so any module can import it without a cycle. Three kinds of value therefore stay beside the code that owns them:
  - private values, such as compiled patterns and lookup indexes;
  - catalogues built from the domain's own types (a tuple of `Country`);
  - values computed by a domain function.
- **A `domain/` subpackage's entry point MUST keep its names stable.** The rest of the component imports from `domain/__init__.py` (or `domain/index.ts`), not from its modules, so moving a class between concept modules changes no import outside the domain.
- A concept that outgrows one module **MUST** become a subpackage named for it (`orders/domain/order/`), split by concept again, never into `order/entities.py` and `order/rules.py`.

### Granularity
- **Atomic**: a single-responsibility function, validator or utility.
- **Composite**: a use case built from atomic pieces; a component's use cases are grouped into one service module per entity ([layers.md](layers.md) "Use cases").
- **Component**: a subdomain / business capability behind one public API (e.g. `orders`, `billing`).
- **System/service**: an independently deployable unit.

Composite and system-level guidance: [layers.md](layers.md) "Use cases" and [../api/inter-service.md](../api/inter-service.md).

## Examples
A full Python layout:
```
backend/
├── pyproject.toml
├── src/
│   ├── api/                      # delivery mechanism (FastAPI)
│   │   ├── __init__.py
│   │   ├── main.py               # composition root and app entry point
│   │   ├── routes/
│   │   │   └── orders.py
│   │   ├── schemas.py
│   │   └── auth.py
│   │
│   └── bookstore/                # business components, no framework code
│       ├── __init__.py
│       ├── orders/
│       │   ├── __init__.py       # public API — the only module others import
│       │   ├── order.py          # private modules, plain names
│       │   ├── order_service.py  # the use cases acting on an Order
│       │   └── ...
│       └── customers/
└── tests/
    ├── unit/                     # make test-unit
    │   ├── api/
    │   └── bookstore/
    │       └── orders/
    └── integration/              # make test-integration
        ├── api/
        └── bookstore/
            └── orders/
```
A component's domain split by concept:
```
orders/domain/
├── __init__.py       ← re-exports what the rest of the component uses
├── order.py          ← Order, OrderLine, OrderStatus, OrderError, their rules
├── refund.py         ← Refund, RefundReason, is_refundable(...)
├── pricing.py        ← rules with no stored state of their own
├── repositories.py   ← every repository interface + its filter
├── events.py         ← every domain event
└── constants.py      ← every public named value
```
Worked code: [examples/good-service.md](examples/good-service.md).

## How it's checked
- `make lint` enforces that nothing outside a component imports anything but its entry point.
- `make lint` or a unit test that walks the domain packages: no module named for a kind, and no `constants.py` that imports anything outside the standard library.
- Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [layers.md](layers.md)
- [../data/repositories.md](../data/repositories.md)
- [../testing/strategy.md](../testing/strategy.md)
- [examples/good-service.md](examples/good-service.md) · [examples/backend-anti-patterns.md](examples/backend-anti-patterns.md)
- Why components rather than one `domain/` folder with layer folders around it: [ADR 0007](../docs/decisions/0007-package-backend-code-by-component-with-unprefixed-private-modules.md)
