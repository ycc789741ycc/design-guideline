# 0013. Give each diagram kind one arrow direction

- **Status:** Accepted
- **Date:** 2026-12-17
- **Deciders:** Design guideline maintainers

## Context

The guideline required diagrams to be kept as text but said nothing about
what an arrow means. Diagrams mixed two readings: some arrows pointed from
caller to callee, others followed the data, so a service reading a database
was drawn `db --> service` in one diagram and `service --> db` in the next,
and some drew both. A reader could not tell which question a diagram
answered.

Those are two real questions. An architecture diagram is asked who calls
whom: what breaks when B is down, who holds B's credentials, where a timeout
or a retry belongs. A data-flow diagram is asked where data comes from and
where it ends up. One arrow direction cannot serve both: an ETL job that
pulls from a source database calls the source, while the data moves from it.
Forcing the request direction onto a diagram called "data flow" reverses
what its name promises; forcing the data direction onto an architecture
diagram hides the dependency.

## Decision

Each box-and-arrow diagram says which kind it is, and each kind has one
arrow direction. In an architecture diagram an arrow points from caller to
callee, the response is not drawn as a reversed arrow, and messaging follows
who starts each hop. In a data-flow diagram an arrow points from source to
sink, and a label says when the receiving side pulls. Sequence diagrams keep
drawing both, solid for the request and dashed for the response. One diagram
does not mix the meanings; a document that needs both draws two. The rule
lives in [`documentation/docs-folder.md`](../../documentation/docs-folder.md)
"Diagrams".

## Consequences

**Easier**

- An arrow answers one question per diagram, the same way in every
  repository.
- Architecture arrows match the code: the tail holds the client, the config
  and the retry.
- Data-flow arrows match lineage: following them traces where a figure came
  from.

**Harder**

- Authors must name the kind, and sometimes draw two diagrams where they
  drew one.
- Where data moves against the request, one of the two diagrams relies on a
  label to show the other direction.
- Existing diagrams drift from the rule until they are labelled and, where
  needed, redrawn.

## Alternatives considered

- **Arrows always follow the request.** One rule to learn, but data-flow
  and lineage diagrams then point against the data, the opposite of what
  their readers look for.
- **Arrows always follow the data.** Natural for pipelines, but a read and a
  write between the same two boxes point opposite ways, and the dependency
  is lost.
- **Draw both request and response.** Complete, but doubles the arrows and
  is what sequence diagrams already do better.
- **Leave it to each diagram, with a legend.** Keeps the inconsistency
  across documents that prompted this.
