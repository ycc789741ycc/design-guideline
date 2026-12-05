# 0009. Split every repository's `docs/` into features, decisions, architecture and runbooks

- **Status:** Accepted
- **Date:** 2026-12-05
- **Deciders:** Design guideline maintainers

## Context

The guideline fixed where one kind of document lives: ADRs in
`docs/decisions/`. Runbooks had to be "version-controlled alongside the
service", with no place named. Feature descriptions and architecture had
no rule at all, so each repository put them somewhere different: the
root README, a `doc/` folder, a wiki, or nowhere. A reader moving between
repositories had to search for them, and an agent had no fixed place to
read before changing code or to update after.

## Decision

Every repository keeps its documentation under one `docs/` tree with
four required folders, each with a `README.md` index:

- `docs/features/`: what the system does, one document per feature.
- `docs/decisions/`: ADRs, unchanged.
- `docs/architecture/`: how the system is put together today.
- `docs/runbooks/`: what to do when it breaks, one per alert or
  procedure.

An empty folder still exists, with a README saying why it is empty.
Docs change in the same PR as the behaviour they describe, and diagrams
are kept as text.

The rule lives in
[`documentation/docs-folder.md`](../../documentation/docs-folder.md).

## Consequences

**Easier**

- Any document has one obvious place in any repository, for people and
  for agents.
- "Why" (decisions) and "what is" (architecture) are kept apart, so ADRs
  stay immutable while architecture tracks the code.

**Harder**

- Existing repositories move their documents into the four folders and
  add four indexes.
- Small repositories carry near-empty folders whose READMEs only say
  there is nothing yet.

**Accepted risks**

- Required folders can be satisfied by placeholders. Review, not
  tooling, decides whether a placeholder is still honest.

## Alternatives considered

- **Only name the folders, don't require them**: keeps small
  repositories tidy, but a missing folder can't be told apart from a
  forgotten one.
- **A single `docs/` with free layout**: what repositories already had;
  it is the reason documents are hard to find.
- **A wiki**: not versioned with the code, not reviewed in the PR that
  changes the behaviour, and invisible to agents working in the
  repository.
