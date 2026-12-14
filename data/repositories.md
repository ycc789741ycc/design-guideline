# Repositories and Data Access

> **Applies to:** backend services

How the domain reaches persistence: through a repository interface the domain declares, with the same six methods on every repository, implemented by private persistence code. Persistence depends on the domain, not the other way round, so the database can change without touching domain logic.

## Rules

### Principles
- The domain and use cases **MUST** reach persistence only through a repository interface defined with the domain model, never through an ORM, ODM, query builder or driver directly.
- **MUST** wrap any operation that must be atomic in a transaction; partial writes on failure are not acceptable.
- Migrations **MUST** be versioned, forward-only in production (no editing a migration that has already run in any shared environment), and reviewed like any other code change.
- Migrations **MUST** run to completion before the application starts serving, via the `migrate-up` target that `start-app` depends on: never lazily on first request, and never from application startup code racing across replicas. See [../command/migrations.md](../command/migrations.md).
- The migration runner **MUST** be a one-off container started from the application image, attached to the infra network, not a CLI installed on a developer's machine or a CI runner, so the runner, driver and schema history are identical locally, in CI and in the deploy job.
- Because migrations land before the new code does, each one **MUST** be backward-compatible with the currently running version of the application.

### The interface
- **The interface MUST be defined with the domain model.** Each aggregate root (`Order`) has a repository interface (`OrderRepository`). Every one of them lives in the component's `repositories.py` (`repositories.ts`), beside `entities/` ([../structure/backend-service.md](../structure/backend-service.md) "Inside a component"). It is a `typing.Protocol` (or ABC) in Python, an `interface` in TypeScript.
- **It MUST speak only domain types.** Parameters and return values are entities, value objects and primitives, never ORM models, ODM documents, sessions, cursors, query builders or driver types.
- **Every repository MUST have the same six methods**: `create`, `get`, `get_list`, `get_count`, `update`, `delete` (camelCase in TypeScript: `getList`, `getCount`, `pageSize`). See the example below.
  - `create` returns the stored entity with its id and timestamps assigned. `get` returns `None` when nothing matches. `update` and `delete` report a missing entity as a typed not-found error (`BookNotFoundError`), per [../coding/error-handling.md](../coding/error-handling.md).
- **`get_list` and `get_count` MUST take a filter, one per aggregate.** `<Aggregate>Filter` (`UserFilter`, `BookFilter`) is a frozen value type defined next to the interface. Every field is optional and defaults to `None`, meaning "don't filter on this"; set fields combine with AND, and an empty filter matches everything. Fields are named in the domain's language (`customer_id`, `is_overdue`, `created_after`), not column names or operators. A new query is a new filter field, never a new method.
- **`get_list` sorts newest first by default**: `created_at` descending, ties broken by id descending so pages are stable (every table has `created_at`; see [schema-and-caching.md](schema-and-caching.md)).
- **`get_list` paginates by default**: `page=1, page_size=None`. `page` is 1-based; `page_size=None` returns every match, and then `page` must be 1. A `page` or `page_size` below 1 is a typed validation error. It returns just that page's entities, as a plain list.
- **`get_count(filter)` returns the total number of matches**, ignoring pagination: it takes no `page`/`page_size`, because a count limited to one page is only `len(items)`.
  - **SHOULD** call it only when a total is actually needed (page controls, "N results"); a caller that only needs to know whether there is a next page asks `get_list` for `page_size + 1` items instead.
  - When the list and the total must agree exactly under concurrent writes, **MUST** run both calls in one read transaction.
- **MUST** pass `page_size=None` only when the filter keeps the set small (one order's lines, one customer's addresses). User-facing lists and anything over a table that grows without bound pass a `page_size`.
- **No other methods by default.** An extra method **MAY** be added only for an operation the six can't express (an atomic increment, a bulk update, an OR query or a non-default order a use case genuinely needs), and the PR says why.
- **Domain and use cases MUST depend on the interface only.** They never import the ORM/ODM, the driver or a concrete repository.

### The implementation
- **It MUST live in the component's `persistence/`**, named after its technology (`SqlAlchemyOrderRepository`, `MongoOrderRepository`). It is the only code that imports the ORM/ODM, and it maps records to domain models and back: ORM models and documents never leave it. Like the rest of the component, it is private.
- **It MUST name its interface explicitly.** Every class that implements an interface the domain declares (a repository, a unit of work, a port like `PaymentGateway`) lists that interface as a base class (`implements` in TypeScript), and so does every in-memory fake in the tests. Structural conformance alone is not enough, even though a `typing.Protocol` would accept it:
  - Nominal inheritance is what editors follow. "Go to implementations" and the type hierarchy both walk the base-class list; when a class only matches structurally, a reader can't get from the interface to the code that runs.
  - The type checker checks conformance where the class is defined, not only where an instance is passed in. A drifted signature is reported as an incompatible override on the method itself, and a missing member makes the class abstract, so constructing it fails.
- **MUST** list the interface **last** among the bases, because a Protocol's stub methods (`...`) are real functions that return `None`: listed before a base that holds the actual implementation, the interface shadows that base in the method resolution order.
- **The composition root wires it.** The component's entry point exposes a factory that takes infrastructure handles (a session factory, a client) and builds the implementation; each composition root (`api/main.py`, `worker/main.py`) calls that factory. Code other than that factory **MUST NOT** construct a repository.

### Tests and enforcement
- Domain and use-case tests **MUST** pass an in-memory fake of the interface and run in `make test-unit`; the concrete repository is tested against the real datastore in `make test-integration` (see [../testing/strategy.md](../testing/strategy.md)).
- **MUST** enforce the boundary in `make lint` (see "How it's checked").

### Query patterns
- **SHOULD** avoid N+1 queries: batch or join instead of looping with individual queries.
- Long-running or large-result queries **MUST** be paginated. An unpaginated read (`get_list` with `page_size=None`) is only for sets the filter keeps small; **MUST NOT** load a set that grows without bound into memory.
- Indexes **MUST** be added deliberately, with the query pattern that motivates them documented in the migration.

## Examples
```
src/orders/
├── __init__.py                           # public API (+ factory taking infra handles)
├── entities/order.py                     # domain concept: Order and its rules
├── repositories.py                       # repository interfaces + filters (OrderFilter) — domain types only
├── order_service.py                      # use cases on Order — depend on the interface
└── persistence/
    └── sqlalchemy_order_repository.py    # implementation — ORM ↔ domain mapping
```
```python
class BookRepository(Protocol):
    def create(self, book: Book) -> Book: ...
    def get(self, book_id: BookId) -> Book | None: ...
    def get_list(self, filter: BookFilter, page: int = 1,
                 page_size: int | None = None) -> list[Book]: ...
    def get_count(self, filter: BookFilter) -> int: ...
    def update(self, book: Book) -> Book: ...
    def delete(self, book_id: BookId) -> None: ...

@dataclass(frozen=True)
class BookFilter:
    author_id: AuthorId | None = None
    status: BookStatus | None = None
    created_after: datetime | None = None
```
```python
class SqlAlchemyBookRepository(SqlAlchemyRepository[Book, BookRow, BookFilter], BookRepository): ...
class FakeBookRepository(FakeRepository[Book, BookFilter], BookRepository): ...
```
Full example: [../structure/examples/good-service.md](../structure/examples/good-service.md).

## How it's checked
- `make lint`: an import rule forbids ORM/ODM and driver imports outside a component's `persistence/` (e.g. an import-linter contract, or `no-restricted-imports` scoped by file pattern).
- The type checker reports a drifted or missing interface member on the implementing class.
- `make test-unit` (fakes) and `make test-integration` (real datastore).
- Review, including the PR justification for any extra repository method.

## Exceptions
An extra repository method, justified in the PR (see "The interface" above). Any other deviation: record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [schema-and-caching.md](schema-and-caching.md)
- [../structure/layers.md](../structure/layers.md)
- [../command/migrations.md](../command/migrations.md)
- Why: [ADR 0006](../docs/decisions/0006-give-every-repository-the-same-crud-shape.md)
