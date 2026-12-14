# Imports

> **Applies to:** all repositories with Python code

How one module refers to another. An import should name where the code lives, the same way from
every file, so a reader, a search and an import rule in `make lint` all see the full path.

## Rules

### Python
- **MUST** use absolute imports for every package import, written from the top-level package
  (`from bookstore.orders.order import Order`).
- **MUST NOT** use relative imports (`from . import order`, `from .order import Order`,
  `from ..customers import Customer`), not even inside a package's own `__init__.py`.
- The rule holds in tests too: a test imports the code it covers by its absolute path.

## Examples
```python
# bookstore/orders/__init__.py
✅ from bookstore.orders.order import Order, OrderStatus
✅ from bookstore.orders.order_service import execute_cancel_order
❌ from .order import Order, OrderStatus
❌ from . import order_service

# bookstore/orders/order_service.py
✅ from bookstore.customers import Customer
❌ from ..customers import Customer
```

## How it's checked
- `make lint`: Ruff's `TID252` (`flake8-tidy-imports` with `ban-relative-imports = "all"`), or the
  equivalent rule of the repository's linter.
- Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [naming.md](naming.md)
- [../structure/backend-service.md](../structure/backend-service.md)
- Why: [ADR 0011](../docs/decisions/0011-use-only-absolute-imports-in-python.md)
