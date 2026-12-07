# 0010. Group use cases into one service module per entity

- **Status:** Accepted
- **Date:** 2026-12-07
- **Deciders:** Design guideline maintainers

## Context

[`structure/layers.md`](../../structure/layers.md) "Use cases" asked for one
class per use case, named for its action (`CancelOrder`), exposing
`execute()` when it changes state and `get()` when it only reads, and the
examples put each one in a file of its own (`cancel_order.py`). The rule
existed to stop the opposite failure, a catch-all
`OrderService.handleAction(type)` whose name says nothing about what a call
does.

Applied to a real aggregate, it scattered one entity's lifecycle across
many small files. One aggregate with create, get, list, approve and draft
use cases became five files of one or two functions each. The helpers they share
(building the entity from computed state, replaying a stored decision) had
nowhere natural to live, so they were duplicated or pushed
into the domain where they didn't belong. Readers had to open every file to
see what can happen to one entity. The `execute()`/`get()` split also
duplicated a job the domain naming table already does: a prefixed name
(`execute_`, `get_`) shows at the call site whether a call changes state.

## Decision

We group a component's use cases into service modules by the entity they
act on: `order_service.py` (`order-service.ts`) holds every use case whose
subject is an `Order`. A use case that touches two entities goes in the
service of the entity whose state it changes.

- Each use case is still one function (or one method of the module's
  service class) that does one thing and is named for its action, with a
  prefix from the domain naming table: `execute_cancel_order`,
  `get_order_history`. That prefix replaces the `execute()`/`get()` rule.
- No entry point may switch on an action argument
  (`OrderService.handleAction(type)` stays forbidden).
- Helpers shared by one module's use cases stay private in it. A module that
  passes 500 lines splits by sub-concept (`order_return_service.py`), never
  by kind of code.
- Service modules are not domain modules: the domain's one-module-per-concept
  rule and its ban on kind names (`models.py`) are unchanged.

## Consequences

**Easier**

- Everything that can happen to one entity reads top to bottom in one file.
- Helpers shared by an entity's use cases have one obvious private home.
- Use cases are plain functions: no class to construct per call, and a test
  passes a fake repository as an argument.

**Harder**

- A service module grows with its entity; the 500-line split has to be
  watched in review.
- "Which entity's state does this change?" has to be answered for a use case
  that touches two; the answer decides where it lives.
- Existing repositories with one file per use case drift from the rule until
  they move. The change is mechanical; public APIs keep their names.

## Alternatives considered

- **Keep one file (and class) per use case.** Clear ownership per action, but
  it scatters each lifecycle and its shared helpers, which was the problem.
- **Group by command vs query (`commands.py`, `queries.py`).** Separates
  reads from writes, which the name prefix already shows, and mixes every
  entity of the component into two files that grow without bound; a use case
  with a read-only call to an external system (generating a draft text) fits
  neither cleanly.
- **One service module per component.** Simplest, but it reaches the size
  limit first and recreates the catch-all the rule was written against.
