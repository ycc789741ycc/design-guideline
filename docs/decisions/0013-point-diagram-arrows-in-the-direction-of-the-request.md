# 0013. Point diagram arrows in the direction of the request

- **Status:** Accepted
- **Date:** 2026-12-17
- **Deciders:** Design guideline maintainers

## Context

The guideline required diagrams to be kept as text but said nothing about
what an arrow means. Architecture and data-flow diagrams mixed two readings:
some arrows pointed from caller to callee, others followed the data, so a
service reading a database was drawn `db --> service` in one diagram and
`service --> db` in the next, and some drew both. A reader could not tell
who calls whom, which is the question an architecture diagram is mostly
asked: what breaks when B is down, who needs B's credentials, where a
timeout or a retry belongs.

## Decision

In architecture, context, component and data-flow diagrams an arrow points
in the direction of the request: from the side that starts the interaction
to the side that serves it. The response is not drawn as a reversed arrow;
what comes back may go in the arrow's label. Messaging follows who starts
each hop. Sequence diagrams keep drawing both, solid for the request and
dashed for the response. The rule lives in
[`documentation/docs-folder.md`](../../documentation/docs-folder.md)
"Diagrams".

## Consequences

**Easier**

- An arrow always answers "who depends on whom", the same way in every
  repository.
- Call direction matches the code: the arrow's tail holds the client, the
  config and the retry.
- Diagrams have half the arrows when responses are not drawn.

**Harder**

- Where data moves against the request (a read, a pull consumer) the
  arrow no longer shows the data's path; the label has to say what comes
  back.
- Existing diagrams that follow the data drift from the rule until they are
  redrawn.

## Alternatives considered

- **Arrows follow the data.** Natural for pipelines, but a read and a write
  between the same two boxes point opposite ways, and the dependency is
  lost.
- **Draw both request and response.** Complete, but doubles the arrows and
  is what sequence diagrams already do better.
- **Leave it to each diagram, with a legend.** Keeps the inconsistency
  across documents that prompted this.
