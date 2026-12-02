# Subdirectory Guidelines

> **Applies to:** every project that adopts this guideline

This guideline is the **default**. A project, or a subdirectory of it, may define its own guideline
(a `CLAUDE.md`, an `AGENTS.md`, or a guideline doc), and those rules take precedence over the default
for everything under that directory. This is the only override mechanism: there is no separate
override layer inside this repository.

## Rules

### Precedence
- **MUST** apply the nearest definition first: for a given file, the closest guideline in its
  directory ancestry wins, then its parents, then this default. A rule defined deeper overrides the
  same rule defined higher up.
- **MUST** treat a subdirectory guideline as replacing only the rules it states. Every rule it says
  nothing about still comes from its parents and, ultimately, from this default.
- **MUST NOT** apply a subdirectory's rules to its siblings or its parents; its scope stops at its
  subtree.

### Making a deviation visible
- **SHOULD** say, in a subdirectory rule that contradicts the default, which default rule it replaces.
- **MUST** record a costly or non-obvious deviation as an ADR ([adr.md](adr.md)).

## Examples
✅ `services/billing/CLAUDE.md` states "Billing uses gRPC between its own services, replacing
  api/rest-style.md for internal calls". Billing code follows it; every other rule still comes from
  the default, and `services/search/` is unaffected.
❌ A subdirectory `AGENTS.md` that silently contradicts a default rule, with no note of which rule it
  replaces.

## How it's checked
Review.

## Exceptions
None. This document defines how exceptions are made.

## Related
- [adr.md](adr.md)
- [../README.md](../README.md)
