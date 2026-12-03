# Interaction Patterns

> **Applies to:** frontends

How the UI behaves while waiting, failing, empty, and navigating, so users always know what is
happening and never lose work or history by surprise.

## Rules

### Loading states
- **MUST** give every async action (fetch, submit, navigation) a visible loading state, never a
  silent, indefinite wait.
- **MUST** distinguish first load (skeleton/spinner) from background refresh (a subtle indicator
  that does not block the existing content).

### Error feedback
- **MUST** show errors near the point of failure (inline on a form field), not only as a generic
  global toast, unless the error is genuinely global (network down).
- **MUST** write error copy that explains what happened, not just an error code.
- Error copy **SHOULD**, where possible, say what to do next.

### Empty states
- **MUST** give every list/collection view a designed empty state, not a blank screen, explaining
  what would appear there and, where relevant, a call to action.

### Navigation
- **MUST** preserve back/forward browser behaviour; do not break history with client-side routing
  shortcuts.
- **MUST** require confirmation for destructive actions (delete, cancel subscription). The
  confirmation copy **MUST** name the specific thing being affected, not a generic
  "Are you sure?".

## Examples
✅ A confirmation titled "Cancel this order?" with "This can't be undone." (see
[examples/good-component.md](examples/good-component.md))
❌ A generic "Are you sure?"

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [accessibility.md](accessibility.md): announcing loading and error states to screen readers
- [state-management.md](state-management.md)
- [../coding/error-handling.md](../coding/error-handling.md)
