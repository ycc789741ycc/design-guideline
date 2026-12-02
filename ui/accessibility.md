# Accessibility

> **Applies to:** frontends

The accessibility baseline every component meets, so that the product is usable by keyboard,
screen reader, and users who cannot rely on colour.

## Rules

### Baseline (every component)
- **MUST** make all interactive elements reachable and operable via keyboard alone.
- **MUST NOT** use colour as the only signal (e.g. errors are marked with an icon/text, not red
  colour alone).
- **MUST** meet WCAG AA text contrast at minimum: 4.5:1 for normal text, 3:1 for large text.
- **MUST** give images meaningful `alt` text; decorative images **MUST** have empty `alt=""`.
- **MUST** give form inputs associated, visible labels. Placeholder text is not a substitute for a
  label.

### Semantic markup
- **MUST** use native HTML elements (`<button>`, `<nav>`, `<label>`) over `<div onClick>`, because
  native elements carry accessibility behaviour for free.
- **MUST** use heading levels (`h1`–`h6`) in order, reflecting the actual document structure, not
  chosen for visual size.

### Interaction
- **MUST** manage focus explicitly for modals/dialogs: trap focus while open, return focus on
  close.
- **MUST** announce loading and error states to screen readers (e.g. via `aria-live` regions), not
  just show them visually.

### Verification
- **MUST** check new composite/feature components with an automated a11y linter/scanner as part
  of CI.
- **MUST** do a manual keyboard-only pass before merging anything with new interactive elements.

## Examples
```tsx
// ❌ Bad — no keyboard access, no semantics
<div onClick={handleClick}>Submit</div>
```

```tsx
// ✅ Good
<button onClick={handleClick}>Submit</button>
```
More: [examples/anti-patterns.md](examples/anti-patterns.md).

## How it's checked
- An automated a11y linter/scanner in CI for new composite/feature components.
- A manual keyboard-only pass in review before merging new interactive elements.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [interaction-patterns.md](interaction-patterns.md)
- [../structure/frontend.md](../structure/frontend.md)
