# Frontend Structure

> **Applies to:** frontends

Components are layered atomic → composite → feature → page, and dependencies flow downward only, so
reusable pieces stay reusable and business logic has one home. This guideline prescribes structure
and behaviour only, not a visual language (colour, typography, spacing): a design system or branding
belongs to the adopting project's own guideline.

## Rules

### Levels
- **Atomic**: the smallest reusable units with no business logic (buttons, inputs, icons). Atomic
  components **MUST** be purely presentational and receive everything via props.
- **Composite**: combinations of atomic components that form a recognizable unit (a form, a card, a
  modal). A composite **MAY** hold local UI state (open/closed, focus) and **MUST NOT** hold
  business or domain state.
- **Feature**: a self-contained slice of the product (checkout flow, user settings page). A feature
  owns its own data fetching and business logic, composed from composite and atomic components.
- **Page/route**: wires features together for a given URL. A page **MUST** keep minimal logic of
  its own.

### Dependencies and placement
- **MUST** let dependencies flow downward only (page → feature → composite → atomic), never
  sideways or up. Atomic components **MUST NOT** import from `features/`.
- **MUST** put shared/library components (used by more than one feature) in a common
  `components/` directory; feature-specific components **MUST** stay inside that feature's folder.
- **MUST** pass data into atomic and composite components only through props. A
  supposedly-reusable component **MUST NOT** reach into global state.

### Naming and co-location
- **MUST** name component files after the component in PascalCase: `UserAvatar.tsx` exports
  `UserAvatar`.
- **MUST** co-locate a component's styles, tests, and stories with the component itself rather
  than in parallel mirrored directories.

## Examples
✅ `components/Button.tsx` (atomic, purely presentational) →
`components/ConfirmDialog.tsx` (composite, local UI state only) →
`features/orders/CancelOrderButton.tsx` (feature, owns `useCancelOrder` and the API call).
Full code: [../ui/examples/good-component.md](../ui/examples/good-component.md).

❌ A "reusable" `Button` that takes an `orderId` and calls `useCancelOrder` itself: see
[../ui/examples/anti-patterns.md](../ui/examples/anti-patterns.md) "Business logic in an
"atomic" component".

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [../ui/state-management.md](../ui/state-management.md)
- [../ui/accessibility.md](../ui/accessibility.md)
- [../ui/interaction-patterns.md](../ui/interaction-patterns.md)
- [../coding/naming.md](../coding/naming.md)
- [../command/containers.md](../command/containers.md) and [../command/targets.md](../command/targets.md)
  "Local ports": how a frontend is built, tested, and served locally
- [../coding/configuration-delivery.md](../coding/configuration-delivery.md): client-exposed and build-time configuration
