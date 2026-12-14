# 0011. Use only absolute imports in Python

- **Status:** Accepted
- **Date:** 2026-12-14
- **Deciders:** Design guideline maintainers

## Context

The guideline said nothing about how Python modules import each other, so
repositories mixed `from bookstore.orders.order import Order` with
`from .order import Order` and `from ..customers import Customer`. A relative
import says where a module is only relative to the file it sits in: the same
line means different things in different files, a search for a module's
importers misses the dotted forms, and moving a file can leave its relative
imports resolving to the wrong module or failing only at runtime. The import
rules in `make lint` that guard a component's public API
([`structure/backend-service.md`](../../structure/backend-service.md)
"Package by component") match on module paths, which relative imports obscure.

## Decision

We use absolute imports, written from the top-level package, for every
package import in Python, and no relative imports, including inside
`__init__.py` and in tests. `make lint` bans relative imports (Ruff `TID252`
with `ban-relative-imports = "all"`, or the linter's equivalent). The rule
lives in [`coding/imports.md`](../../coding/imports.md).

## Consequences

**Easier**

- Every import names the module it reaches, the same way from every file.
- Searching for a module's importers finds all of them.
- Path-based import rules check what they see, with nothing to resolve.

**Harder**

- Imports are longer, most of all deep inside a large component.
- Renaming the application package touches every import in it; the change
  is mechanical.
- Existing repositories with relative imports drift from the rule until they
  convert them; Ruff's autofix does most of it.

## Alternatives considered

- **Allow relative imports within a package, absolute across packages.**
  Shorter local imports, but two styles to remember and review, and the line
  between them is the component boundary the lint rules already guard.
- **Leave it to each repository.** No rule to follow, but the inconsistency
  that prompted this stays, and agents keep guessing per file.
