# State Management

> **Applies to:** frontends

Each kind of state has one place to live: local UI state in the component, server data in a
data-fetching layer, and only genuinely global client concerns in a global store. Mixing them
causes stale-cache bugs and makes it impossible to tell what invalidates what.

## Rules

### Categories of state
- **Local UI state** (is a dropdown open, form input values before submit): **MUST** be kept in
  component state; **MUST NOT** be lifted to global stores.
- **Server/remote state** (data fetched from an API): **MUST** be managed with a dedicated
  data-fetching layer (cache, refetch, invalidation), not plain global state. Treat it as a cache
  of the server, not a second source of truth.
- **Global client state** (theme, current user, feature flags): **MUST** hold only things that
  are genuinely needed in many unrelated places.

### Placement and effects
- **MUST NOT** put server data into global state management as a general habit, because it leads
  to stale-cache bugs. Use a data-fetching library's cache instead, and let global state hold
  only client-only concerns.
- **MUST** compute derived state, not store it: do not `useState` a value that can be calculated
  from existing state/props.
- **MUST** isolate side effects (network calls, subscriptions) to well-known points
  (data-fetching hooks, dedicated effect hooks), not scatter them through render logic.

### Anti-patterns
- **MUST NOT** prop-drill more than 2–3 levels; use composition or a scoped context instead.
- **MUST NOT** use a single global store holding everything (UI state, server cache, and domain
  state undifferentiated), because it makes it impossible to reason about what invalidates what.

## Examples
```tsx
// ❌ Bad — manual global store duplicating the server as source of truth
const useOrdersStore = create((set) => ({
  orders: [],
  fetchOrders: async () => set({ orders: await api.getOrders() }),
}));
```

```tsx
// ✅ Good — a data-fetching layer with built-in caching/invalidation
function useOrders() {
  return useQuery(["orders"], () => api.getOrders());
}
```
More: [examples/anti-patterns.md](examples/anti-patterns.md),
[examples/good-component.md](examples/good-component.md).

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [../structure/frontend.md](../structure/frontend.md)
- [interaction-patterns.md](interaction-patterns.md)
