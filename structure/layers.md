# Layers, Domain Naming and Module Boundaries

> **Applies to:** backend services

Which way dependencies point inside a backend service, how domain and use-case functions are named, and how components stay sealed from each other. Together they let a reader tell from a name whether a call is safe to repeat, and let persistence change without touching the domain.

## Rules

### Layers
Dependencies point inward only: from the delivery mechanisms into the components, and within a component toward the domain. The domain sits at the center and depends on nothing; persistence depends on the domain by implementing the repository interfaces it declares.
```
delivery mechanisms (api/, worker/: routes, jobs,     ← outside the components
                     schemas, main.py composition roots)
        │  public API only
        ▼
use cases (orchestration)                          ┐
        │  uses entities + repository interfaces   │
        ▼                                          │ inside each
domain (entities, rules, repository interfaces)    │ component
        ▲                                          │
        │  implements repository interfaces        │
data access (ORM/ODM repositories, mapping)        ┘
```
- **Domain logic MUST NOT** depend on frameworks, databases or HTTP; it **SHOULD** be testable in complete isolation.
- **Use cases** orchestrate domain logic to fulfil one action and **MUST NOT** contain business rules themselves. They **MUST** reach persistence only through repository interfaces.
- **Data access MUST** be the only code that knows about SQL/ORM/ODM/DB specifics. It implements the domain's repository interfaces, naming each as an explicit base class rather than conforming only by shape, maps records to domain models, and is private to its component: swapping databases should not require touching domain logic or any other component. Rules: [../data/repositories.md](../data/repositories.md).
- Each composition root (`api/main.py`, `worker/main.py`) supplies infrastructure handles to each component's factory, which builds the concrete repositories; domain and use cases **MUST NOT** construct them.
- These layers are kept inside a component by its fixed modules (`entities/`, `<entity>_service.py`, `persistence/`; see [backend-service.md](backend-service.md) "Inside a component"), review and the import rules in `make lint`, not by separate top-level folders.

### Use cases / application services
- **MUST** make each use case do one thing and name it after its action. **MUST NOT** route several actions through one entry point that switches on an argument (`OrderService.handleAction(type)`).
- **MUST** group a component's use cases into service modules by the entity they act on: `order_service.py` (`order-service.ts`) holds every use case whose subject is an `Order`, `refund_service.py` every one whose subject is a `Refund`. A use case that touches two entities goes in the service of the entity whose state it changes. A use case is a function in that module (or a method of the module's one service class), not a file of its own.
- **MUST** name each use case with a prefix from "Naming in the domain layer" below, so the call site shows whether it changes state: `execute_cancel_order(order_id)` changes state, `get_order_history(customer_id)` only reads.
- Helpers shared by the use cases of one service module stay private in that module. A service module that passes 500 lines splits by sub-concept (`order_service.py`, `order_return_service.py`), never by kind of code.
- Orchestration logic (calling multiple domain objects/repositories in sequence) **MUST** live in the use case, not in controllers and not in domain entities.

### Naming in the domain layer
Inside a component's domain and use-case code (entities, value objects, domain services, repository interfaces, ports to other systems such as `PaymentGateway`, and use cases), every function and method name **MUST** start with one of these prefixes, or be the bare verb itself (`get`, `update`, `execute`). Nothing else. This applies the shared read vs. state-changing rule ([../coding/naming.md](../coding/naming.md) "Read vs. state-changing names") strictly: the caller knows from the name alone whether a call is safe to repeat or reorder.

| Kind | Prefix | Use for | Example |
|---|---|---|---|
| Read | `get_` | Return data, including derived values | `get_total`, `get_list` |
| Read | `parse_` | Turn external input into a domain type | `parse_isbn`, `OrderId.parse` |
| Read | `is_` / `has_` / `can_` | Answer a yes/no question | `is_cancellable`, `has_stock` |
| State change | `create_` | Bring a new thing into existence: entity, record, or external resource | `create`, `create_refund` |
| State change | `update_` | Change existing state, in memory or persisted | `update`, `update_status` |
| State change | `delete_` | Remove something | `delete`, `delete_item` |
| State change | `execute_` | Run an action that changes state and is none of the above | `execute`, `execute_payout` |

camelCase in TypeScript (`getTotal`, `updateStatus`, `createRefund`).

- A read-only name **MUST** have no side effects of any kind: no write, no event, no call to a port that changes something. Derived values are `get_` (`get_total`, not `calculate_total`).
- Changing an entity's own state is a state change, even before it is persisted: `order.update_status(OrderStatus.CANCELLED)`, not `order.cancel()` or `order.mark_cancelled()`. The domain rule (can it be cancelled?) still lives in that method and returns a typed error.
- A use case is named after its action, with one of these prefixes (`execute_cancel_order`, `get_order_history`); see "Use cases" above.
- The standard repository methods (`create`, `get`, `get_list`, `get_count`, `update`, `delete`) already follow this list.
- Out of scope: constructors, dunder/language protocol methods, and code outside the domain layer. The delivery mechanism and private persistence modules (`to_domain`, `to_row`) follow only the shared rule.

### Module boundaries
- A component is the module. Its public interface is its package entry point; internal details **MUST NOT** be reachable from outside it.
- Cross-component calls and delivery-to-component calls **MUST** go through the public interface only: never reach into another component's internals because it's "just easier".
- **MUST NOT** have circular dependencies between components. If two components need each other, extract the shared concept into a third component both depend on.
- **MUST** enforce the boundaries mechanically in `make lint`, not only in review: e.g. import-linter contracts in Python (no component may import the web framework or the job queue; a `forbidden` contract per component bans `orders.*` below the entry point from `api`, `worker`, `scripts` and every other component, with `allow_indirect_imports`), or `no-restricted-imports` in TypeScript (no import past a component's `index`).

## Examples
```python
✅ order.update_status(OrderStatus.CANCELLED)   # state change, typed error if not allowed
✅ execute_cancel_order(orders, order_id)       # state-changing use case, in order_service.py
✅ get_order_history(orders, customer_id)       # read-only use case, in order_service.py
✅ order.get_total()
❌ order.cancel() / order.mark_cancelled()
❌ order.calculate_total()
❌ OrderService.handleAction(type)              # one entry point switching on the action
❌ orders/cancel_order.py, orders/get_order_history.py   # one file per use case
❌ from orders.entities.order import Order      # reaches past the orders entry point
```
Worked code: [examples/good-service.md](examples/good-service.md); what to avoid: [examples/backend-anti-patterns.md](examples/backend-anti-patterns.md).

## How it's checked
- `make lint` import rules (import-linter, `no-restricted-imports`) enforce layer and component boundaries.
- Domain naming: review, and `make lint` where the linter can express it (a naming rule scoped to the application package).
- Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [backend-service.md](backend-service.md)
- [../data/repositories.md](../data/repositories.md)
- [../api/inter-service.md](../api/inter-service.md)
- [../coding/naming.md](../coding/naming.md)
- Why use cases are grouped per entity: [ADR 0010](../docs/decisions/0010-group-use-cases-into-one-service-module-per-entity.md)
