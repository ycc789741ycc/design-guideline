# Example: Good Service Pattern

Illustrates package by component (see [../backend-service.md](../backend-service.md)),
layering and domain naming (see [../layers.md](../layers.md) "Layers" and "Naming in the domain layer"),
repository interfaces (see [../../data/repositories.md](../../data/repositories.md)), and
error handling (see [../../coding/error-handling.md](../../coding/error-handling.md)).

```typescript
// src/orders/entities/order.ts — private; no framework/DB dependency
export class Order {
  constructor(private items: OrderItem[]) {}

  getTotal(): Money {
    return this.items.reduce((sum, i) => sum.add(i.price), Money.zero());
  }
}

// src/orders/repositories.ts — private; every repository
// interface + its filter, defined with the domain model, domain types only
export interface OrderRepository {
  create(order: Order): Promise<Order>;
  get(id: OrderId): Promise<Order | null>;
  getList(filter: OrderFilter, page?: number, pageSize?: number | null): Promise<Order[]>;
  getCount(filter: OrderFilter): Promise<number>;
  update(order: Order): Promise<Result<Order, OrderNotFoundError>>;
  delete(id: OrderId): Promise<Result<void, OrderNotFoundError>>;
}

export class OrderFilter {
  constructor(readonly fields: {
    customerId?: CustomerId;
    status?: OrderStatus;
    createdAfter?: Date;
  } = {}) {}
}

// src/orders/schemas.ts — private module; the use-case DTOs the public API
// takes and returns, so Order itself never leaves the component
export type OrderSummary = { id: string; status: OrderStatus; total: string };
export const toOrderSummary = (o: Order): OrderSummary =>
  ({ id: o.id, status: o.status, total: o.getTotal().toString() });

// src/orders/order-service.ts — private; the use cases acting on an
// Order. Orchestration only; depends on the interface, never on the ORM
type OrderDeps = { orders: OrderRepository; payments: PaymentGateway };

export async function executeCancelOrder(
  deps: OrderDeps,
  orderId: OrderId,
): Promise<Result<void, CancelOrderError>> {
  const order = await deps.orders.get(orderId);
  if (!order) return Result.err(new OrderNotFoundError(orderId));
  if (!order.isCancellable()) {
    return Result.err(new OrderNotCancellableError(orderId, order.status));
  }

  await deps.payments.createRefund(order.paymentId);
  order.updateStatus(OrderStatus.Cancelled);
  const updated = await deps.orders.update(order);
  if (updated.isErr()) return updated;

  return Result.ok();
}

export async function getOrderHistory(
  deps: OrderDeps, customerId: CustomerId,
): Promise<OrderSummary[]> {
  return (await deps.orders.getList(new OrderFilter({ customerId }))).map(toOrderSummary);
}

// src/orders/persistence/postgres-order-repository.ts — private; the only
// file that knows the ORM. Maps rows ↔ domain; ORM types never leave it.
export class PostgresOrderRepository implements OrderRepository {
  constructor(private db: Kysely<Database>) {}

  async get(id: OrderId): Promise<Order | null> {
    const row = await this.db.selectFrom("orders").selectAll()
      .where("id", "=", id).executeTakeFirst();
    return row ? toDomain(row) : null;
  }

  async getList(
    filter: OrderFilter, page = 1, pageSize: number | null = null,
  ): Promise<Order[]> {
    assertPagination(page, pageSize);          // < 1, or page > 1 without a size → typed error
    let query = this.applyFilter(this.db.selectFrom("orders"), filter).selectAll()
      .orderBy("created_at", "desc").orderBy("id", "desc");   // newest first, stable
    if (pageSize !== null) query = query.limit(pageSize).offset((page - 1) * pageSize);
    return (await query.execute()).map(toDomain);
  }

  async getCount(filter: OrderFilter): Promise<number> {
    const { total } = await this.applyFilter(this.db.selectFrom("orders"), filter)
      .select((eb) => eb.fn.countAll<number>().as("total"))
      .executeTakeFirstOrThrow();               // same filter, no ordering or paging
    return total;
  }

  // create, update, delete: map with toRow/toDomain the same way; update and
  // delete return Result.err(new OrderNotFoundError(id)) when no row matched.

  private applyFilter(q: SelectQueryBuilder<Database, "orders", {}>, { fields: f }: OrderFilter) {
    if (f.customerId !== undefined) q = q.where("customer_id", "=", f.customerId);
    if (f.status !== undefined) q = q.where("status", "=", f.status);
    if (f.createdAfter !== undefined) q = q.where("created_at", ">", f.createdAfter);
    return q;                                   // unset fields don't filter; set ones AND
  }
}

// src/orders/index.ts — the component's public API: use cases, their
// DTOs and error types, and a factory that takes infrastructure handles
export type { CancelOrderError } from "./order-service";
export type { OrderSummary } from "./schemas";
export function createOrders(deps: { db: Kysely<Database>; payments: PaymentGateway }) {
  const ctx = { orders: new PostgresOrderRepository(deps.db), payments: deps.payments };
  return {
    executeCancelOrder: (id: OrderId) => executeCancelOrder(ctx, id),
    getOrderHistory: (id: CustomerId) => getOrderHistory(ctx, id),
  };
}

// src/api/main.ts — composition root: builds infrastructure, wires components
const orders = createOrders({ db: createDb(config.databaseUrl), payments });
app.use(orderRoutes(orders));

// src/api/routes/orders.ts — delivery mechanism: maps to HTTP, no business logic
import type { createOrders } from "../../orders"; // entry point only

export const orderRoutes = ({ executeCancelOrder }: ReturnType<typeof createOrders>) =>
  Router().post("/orders/:id/cancel", async (req, res) => {
    const result = await executeCancelOrder(OrderId.parse(req.params.id));
    if (result.isErr()) return res.status(toHttpStatus(result.error)).json({ error: result.error.toResponse() });
    return res.status(204).send();
  });
```

Why this is good:
- Domain (`Order`) has zero framework dependencies — testable in isolation.
- `order-service.ts` holds every use case acting on an `Order`; each is one
  function named for its action. `executeCancelOrder` orchestrates without
  containing business rules itself.
- `OrderRepository` has the standard six methods. `getList` takes an
  `OrderFilter` and returns one page, newest first, as a plain list;
  `getCount` takes the same filter and is called only when a total is
  needed, so a list doesn't pay for a COUNT it won't use. It is
  defined with the domain model and speaks only domain types; the use cases depend on it, not on the ORM. The Postgres
  implementation is the only file that imports the ORM, and it maps rows to
  `Order` so no ORM type crosses the boundary. A unit test can pass an
  in-memory fake instead.
- Every domain and use-case name says whether it changes state: `getTotal`
  `isCancellable` and `getOrderHistory` only read; `createRefund`,
  `updateStatus`, `update` and `executeCancelOrder` change something — no `calculateTotal`, `refund`, or
  `markCancelled` hiding which is which.
- The composition root (`api/main.ts`) supplies the database handle; the
  component's factory picks the implementation, so it stays private.
- The route imports only the `orders` component's entry point, and the use
  cases return `OrderSummary` DTOs, so `Order` and the repository stay
  private and can change without touching `api/`.
- Errors are typed and mapped to stable HTTP responses at the boundary, per
  the shared error-handling contract — no raw exceptions leaking out.
