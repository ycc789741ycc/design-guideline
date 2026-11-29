# Backend Context (condensed from base/backend/)

Read `shared-context.md` first — applies here too.

- **Project layout (package by component)**:

  ```
  src/
  ├── api/              → delivery mechanism (routes, schemas, auth,
  │                       main.py = composition root)
  └── bookstore/        → the application (named after the product/business)
      ├── orders/       → component ≈ a subdomain / business capability
      │   ├── __init__.py   ← public API (index.ts in TypeScript)
      │   └── ...           ← private modules (plain names: order.py)
      └── customers/    → component ≈ a subdomain / business capability
  tests/
  ├── unit/             → make test-unit; mirrors src/ (api/, bookstore/orders/)
  └── integration/      → make test-integration; mirrors src/ the same way
  ```

  The delivery mechanism (`api/`; a worker or CLI is a sibling like
  `worker/`) holds all framework code and wires components to
  infrastructure in the composition root. The application package is named
  after the product — never `app/`, `core/`, `components/`, or `domain/` —
  and contains no framework code. Each component owns its domain model,
  use cases, and data access; everything but its entry point is private —
  the entry point defines the public API, so private modules keep plain
  names (`order.py`, never `_order.py`) and are simply not exported from
  `__init__.py`/`index.ts`. No loose
  modules in the application package and no `common/`/`shared/`/`utils/`
  catch-all — a concept several components use becomes its own component
  (`bookstore/money/`). Tests split by tier first (`tests/unit/`,
  `tests/integration/`), then mirror `src/` beneath it
  (`tests/unit/bookstore/orders/`); tier is decided by what the test needs.
- **Layering**: delivery mechanism → component public API; inside a
  component, use case → domain → data access. Dependencies point inward
  only. Domain logic has zero framework/DB dependencies and must be
  unit-testable in isolation; data access depends on the domain (it
  implements the domain's repository interfaces) and is private to its
  component.
- **Modules in the domain, one per concept**: a component's domain code
  (its `domain/` subpackage, or its domain modules) is split by concept.
  Each module holds one concept's entities, value objects, enums, errors
  and rules, and is named for it (`order.py`, `refund.py`). Never use
  `entities.py`, `models.py`, `value_objects.py`, `rules.py`, `types.py`
  or `helpers.py`. Exactly three modules are split by kind, one each per
  domain:
  - `repositories.py`: every repository interface and filter, plus the
    unit of work;
  - `events.py`: every domain event;
  - `constants.py`: every public named value with a literal value
    (limits, thresholds, counts, durations, fixed codes).

  In TypeScript they are `repositories.ts`, `events.ts` and
  `constants.ts`. `constants.py` is a leaf that imports only the standard
  library. Three kinds of value stay with their concept: private values,
  catalogues built from the domain's own types, and values computed by a
  domain function. With a `domain/` subpackage, the rest of the component
  imports from `domain/__init__.py`, so moving a class between modules
  changes nothing outside. A concept too big for one module becomes a
  subpackage named for it, split by concept again.
- **Domain naming (closed list)**: every function/method in domain and
  use-case code (entities, value objects, domain services, repository
  interfaces, ports like `PaymentGateway`, use cases) starts with one of
  these prefixes or is the bare verb — nothing else. Read-only, no side
  effects of any kind: `get_` (data and derived values: `get_total`, not
  `calculate_total`), `parse_` (external input → domain type),
  `is_`/`has_`/`can_` (booleans). State-changing: `create_` (new entity,
  record, or external resource: `create_refund`), `update_` (existing
  state, in memory or persisted: `order.update_status(CANCELLED)`, not
  `order.cancel()`/`mark_cancelled()`), `delete_`, `execute_` (any other
  state-changing action). camelCase in TS. Constructors, language protocol
  methods, the delivery mechanism, and private persistence mappers
  (`to_domain`) are out of scope and follow only the shared rule.
- **Module boundaries**: a component is the module. Only call it through
  its entry point — never import another component's private modules. No
  circular dependencies between components. Enforce with an import rule in
  `make lint` (import-linter, `no-restricted-imports`).
- **API design**: resources are plural nouns (`/orders`); non-CRUD actions
  are verb sub-paths (`/orders/{id}/cancel`). Every resource segment in a
  path is an entity the service defines in its domain, under that
  entity's own name (`GET /v1/chats/{chat_id}` because there is a `Chat`
  entity) — no URL-only nouns, no renamed entities, no storage or
  integration details; a missing noun means the domain lacks the concept
  or the endpoint belongs elsewhere. Nesting follows domain ownership. A
  field or parameter ending in `_id` (`Id`) identifies a resource this
  service defines; a reference to anything else (a tenant owned elsewhere,
  an external system's identifier) uses `_key` (`tenant_key`), never
  `_id`. Version via URL path or
  header, consistently. Consistent response envelope and pagination
  params across all endpoints. See any org override for protocol
  differences (e.g. gRPC instead of REST).
- **Data access**: domain and use cases reach persistence only through a
  repository interface defined with the domain model — never an ORM, ODM,
  query builder, or driver directly. One interface per aggregate root
  (`OrderRepository` for `Order`), all of them in the domain's
  `repositories.py` (`Protocol`/ABC in Python,
  `interface` in TypeScript), speaking only domain types (entities, value
  objects, primitives — never ORM models, documents, sessions, cursors).
  Every repository has exactly these six methods (camelCase in TS:
  `getList`, `getCount`, `pageSize`):

  ```python
  class BookRepository(Protocol):
      def create(self, book: Book) -> Book: ...
      def get(self, book_id: BookId) -> Book | None: ...
      def get_list(self, filter: BookFilter, page: int = 1,
                   page_size: int | None = None) -> list[Book]: ...
      def get_count(self, filter: BookFilter) -> int: ...
      def update(self, book: Book) -> Book: ...       # missing → BookNotFoundError
      def delete(self, book_id: BookId) -> None: ...  # missing → BookNotFoundError

  @dataclass(frozen=True)
  class BookFilter:                         # one per aggregate, next to the interface
      author_id: AuthorId | None = None     # None = don't filter; set fields AND
      status: BookStatus | None = None
      created_after: datetime | None = None
  ```

  `get_list` sorts by `created_at` descending (ties by id descending) and
  paginates by default: `page` is 1-based, `page_size=None` returns every
  match (then `page` must be 1), and values below 1 are a typed validation
  error. It returns a plain list of that page's entities. `get_count(filter)`
  returns the total matches, ignoring pagination (no `page`/`page_size`) —
  call it only when a total is needed; for "is there a next page", fetch
  `page_size + 1` instead; run both in one read transaction when they must
  agree exactly. Pass `page_size=None` only when the
  filter keeps the set small; user-facing lists and tables that grow
  without bound pass a `page_size`. A new query is a new filter field, not
  a new method; extra methods only for what the six can't express (atomic
  increment, bulk update, OR query, non-default order), justified in the
  PR. The implementation is named after its technology
  (`SqlAlchemyBookRepository`), is the only code importing the ORM/ODM,
  maps records ↔ domain models, and stays private. Every implementation of
  a domain-declared interface (repository, unit of work, port), and every
  test fake of one, names it as an explicit base, listed **last**
  (`class SqlAlchemyBookRepository(SqlAlchemyRepository[...], BookRepository)`;
  `implements BookRepository` in TS). Never rely on structural conformance
  alone: editors find implementations only through base classes, and the
  type checker then checks conformance at the definition. Listing it last
  keeps the Protocol's `...` stubs from shadowing a real base method in
  the MRO. The component's factory
  builds it from infra handles the composition root passes in. Unit tests
  use an in-memory fake of the interface; the implementation is tested in
  `make test-integration`. An import rule in `make lint` forbids
  ORM/ODM/driver imports outside persistence modules. Wrap atomic
  operations in transactions. Migrations are forward-only once run in a
  shared environment and run to completion before the app serves (the
  `migrate` step `start-app` depends on) — never lazily on first request
  or from startup code racing across replicas; each is backward-compatible
  with the running version. The migration runner is a one-off container
  from the app image on the infra network, never a host-installed CLI.
  Avoid N+1 queries — batch/join instead.
- **Service patterns**: one use case per class/function, named after the
  action. A state-changing use case exposes `execute()`, a read-only
  one (`GetOrderHistory`) exposes `get()`. Prefer async messaging between services over sync calls where
  possible; sync calls need timeouts + circuit breakers. Any retryable
  operation must be idempotent.
- **Configuration**: externalized as env vars declared in `.env`, never
  hardcoded and never baked into the build artifact. Read once at startup
  into a validated typed config object; required values (environment-
  specific settings, secrets) have no default and fail startup when
  missing.

## Example pattern (see base/backend/examples/good-service.md for full code)

Inside the `orders` component: domain object with pure business logic +
`OrderRepository` interface (`create`/`get`/`get_list`/`get_count`/`update`/`delete`,
`OrderFilter`) in the domain's `repositories.py` → use case that depends on the interface, orchestrates, and returns typed `Result` → Postgres
implementation that alone knows the ORM and maps rows ↔ `Order` → a
factory in the component's entry point that wires them from infra handles
passed in by `api/main`. In `api/`: a route that imports only that entry
point and maps the result to HTTP status/response, no business logic.
