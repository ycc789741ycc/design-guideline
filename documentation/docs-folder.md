# The `docs/` folder

> **Applies to:** every repository

Where a repository's documentation lives. Every repository keeps it in one `docs/` tree at the
root, split into the same four folders, so a reader who knows one repository can find the
architecture, a feature, a decision or a runbook in any other without searching.

## Rules

### The four folders
| Folder | Holds | Answers |
|---|---|---|
| `docs/features/` | One document per user-visible feature or capability: what it does, who uses it, its entry points (endpoints, screens, jobs, flags), and its rules and limits. | *What does the system do?* |
| `docs/decisions/` | Architecture Decision Records, one per costly-to-reverse or non-obvious decision ([adr.md](adr.md)). | *Why is it like this?* |
| `docs/architecture/` | The system's current shape: context (who and what it talks to), components and their boundaries, data flow, data stores, and deployment topology. | *How is it put together?* |
| `docs/runbooks/` | One runbook per alert or operational procedure: symptom → diagnostic steps → mitigation steps → escalation ([../operations/incident-response.md](../operations/incident-response.md) "Runbooks"). | *What do I do when it breaks?* |

- **MUST** have all four folders, each with a `README.md` index. A folder with nothing in it yet
  **MUST** still exist, with a README that says so and when content is expected (*"No runbooks
  yet: this service has no alerts."*), so an empty folder reads as a fact, not an oversight.
- Each `README.md` **MUST** list every document in its folder with a one-line summary, updated in
  the same PR that adds, renames or removes one.
- The repository's root `README.md` **MUST** link to `docs/` and name the four folders.

### What goes where
- Documentation that fits one of the four folders **MUST** go there: not in a wiki, a `doc/` or
  `documentation/` folder, the root `README.md`, or a code comment. The root `README.md` covers
  what the repository is and how to set it up and run it, and links on.
- `architecture/` describes what **is**; `decisions/` explains **why**. An architecture document
  **MUST** link to the ADR behind a non-obvious choice rather than repeat its reasoning; an ADR
  **MUST NOT** be edited to describe today's system (see [adr.md](adr.md) "Status lifecycle").
- `features/` describes behaviour from the outside. It **MUST NOT** restate the API contract an
  OpenAPI or schema file already defines; it links to it.
- A topic that fits none of the four **MAY** get its own top-level folder under `docs/`, named in
  the root `README.md`. **MUST NOT** add one for something that fits an existing folder.

### Keeping it true
- A PR that changes a feature's behaviour, the system's shape, or an operational procedure **MUST**
  update the matching document in the same PR. Documentation that describes last quarter's system
  is worse than none, because it is believed.
- File names **MUST** be kebab-case and name the subject (`order-checkout.md`,
  `database-failover.md`), not a date or a ticket key.

### Diagrams
- Diagrams **MUST** be kept as text in the repository (Mermaid, PlantUML, or D2) next to the prose
  that explains them, so they are reviewed and diffed like code. An exported image **MAY**
  accompany the source, never replace it.
- In an architecture, context, component or data-flow diagram, an arrow **MUST** point in the
  direction of the request: from the caller to the callee, from the side that starts the
  interaction to the side that serves it. `A --> B` reads "A calls B". This holds when the data
  travels the other way: a service that reads from a database points at the database.
- Such a diagram **MUST NOT** draw the response as a second, reversed arrow. What comes back
  **MAY** go in the request arrow's label (`GET /orders → order list`).
- Messaging follows who starts each hop: a producer points at the broker it publishes to; a
  consumer that pulls points at the broker; a broker that pushes (a webhook) points at the
  receiver.
- Each arrow **SHOULD** be labelled with the operation it stands for (an endpoint, a query, a
  topic), so the direction is never the only thing a reader has to go on.
- Sequence diagrams show requests and responses both: a request is a solid arrow from caller to
  callee (Mermaid `->>`), its response a dashed arrow back (`-->>`).

### Monorepos
- A monorepo **MAY** keep one `docs/` at the root for what spans services, plus a `docs/` per
  service for what belongs to it alone. Each `docs/` it has **MUST** follow these rules.

## Examples
✅ Layout:
```
docs/
├── features/
│   ├── README.md
│   ├── order-checkout.md
│   └── refunds.md
├── decisions/
│   ├── README.md
│   └── 0001-use-postgres-for-the-primary-store.md
├── architecture/
│   ├── README.md
│   ├── overview.md          # context and components, with a Mermaid diagram
│   └── data-flow.md
└── runbooks/
    ├── README.md
    ├── database-failover.md
    └── high-error-rate.md
```

❌ `doc/arch/`, `docs/adr/`, `docs/ops/` (renamed folders) · a missing `runbooks/` because "we
have no alerts yet" · `architecture.png` with no source · `docs/2026-11-checkout-notes.md`.

✅ Arrows follow the request; what comes back is in the label:
```mermaid
flowchart LR
  web[Web app] -->|POST /orders| api[Order API]
  api -->|SELECT stock → rows| db[(Postgres)]
  api -->|publish order.placed| bus[[Broker]]
  mailer[Mailer] -->|pull order.placed| bus
```

❌ `db --> api` because "the data flows to the API" · a pair `api --> db` and `db --> api` for one
query · unlabelled arrows that mix both conventions in one diagram.

## How it's checked
Review. A missing folder, a stale index, or a diagram arrow that points against the request is a
blocking review comment.

## Exceptions
Record an ADR in the deviating repository ([adr.md](adr.md)).

## Related
- [adr.md](adr.md)
- [../operations/incident-response.md](../operations/incident-response.md)
- [../operations/monitoring-and-alerting.md](../operations/monitoring-and-alerting.md)
- [subdirectory-guidelines.md](subdirectory-guidelines.md)
