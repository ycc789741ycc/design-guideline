# Hotfixes

> **Applies to:** all repositories

A hotfix exists because a released version is broken in an environment that cannot wait for the
next mainline release. It branches from that released version so the fix ships without dragging
along unreleased mainline work.

## Rules

### Branching
- **MUST** cut a hotfix from the existing released version being fixed: that release's branch or
  tag (e.g. `release/1.4`, `v1.4.2`), **not** mainline.
- **MUST** name it by the normal convention, leading the description with the version being
  patched: `hotfix/PROJ-1188/1.4.2-token-refresh` (see [branching.md](branching.md) "Branch naming").

### Scope
- **MUST** keep a hotfix minimal and scoped to the defect: no refactors, no drive-by cleanups, no
  dependency bumps. Anything beyond the fix belongs on a normal branch off mainline.

### Merging back
- **MUST** merge the hotfix back into mainline (and into any newer release line still supported),
  so the next release doesn't regress the fix. A hotfix is not done when it ships.
- If the merge back is deferred, **MUST** track it as work, not leave it to memory.
- Open epics receive the hotfix on their next merge from mainline (see
  [epic-branches.md](epic-branches.md)).

### Verification
- **MUST** pass the same review, test, and CI gates as any other change. Urgency is a reason to keep
  the change small, not a reason to skip verification.

## Examples
✅ `hotfix/PROJ-1188/1.4.2-token-refresh`, cut from `v1.4.2`, merged back into `develop`.
❌ A hotfix cut from `develop`, or one that also bumps a dependency "while we're in there".

## How it's checked
The same review, test, and CI gates as any other change.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [branching.md](branching.md)
- [epic-branches.md](epic-branches.md)
