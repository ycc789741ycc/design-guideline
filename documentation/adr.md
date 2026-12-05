# Architecture Decision Records

> **Applies to:** all repositories

Code records *what* a system does, almost never *why* it does it that way, which option was
rejected, or what the team knew at the time. That context decays fastest, and its absence is what
makes teams re-litigate settled questions and "clean up" a constraint that was load-bearing. An
Architecture Decision Record (ADR) is one short Markdown file per decision, committed next to the
code, written once and then frozen.

## Rules

### What gets a record
- **MUST** write an ADR when a decision is **costly to reverse** or **non-obvious to the next
  reader**, for example:
  - choosing or replacing a datastore, broker, queue, or cache;
  - a service boundary: what gets split out, what stays merged;
  - an auth, tenancy, or data-isolation model;
  - a public API or event contract that other teams build against;
  - adopting or dropping a framework, language, or major dependency;
  - deliberately accepting a trade-off: a known limit, a temporary workaround, a deviation from this
    guideline.
- **MUST NOT** write one for a choice that a later PR could simply undo, for formatting or style
  (that is [../coding/naming.md](../coding/naming.md) and the linter), or for something the code
  already states plainly. Rule of thumb: if a competent new joiner would read the code and ask
  *"why on earth is it like this?"*, that question deserves an ADR.

### Where they live
- **MUST** keep ADRs in `docs/decisions/` at the repository root, not `doc/adr/` or `doc/arch/`,
  because it reads as plain language rather than jargon, sits under the same `docs/` tree as
  everything else ([docs-folder.md](docs-folder.md)), and is what current ADR tooling (MADR and friends) expects.
- **MUST** keep a decision scoped to one service in that service's repo, so it versions with the
  code that implements it.
- **MUST** keep a decision binding more than one repo in the guideline repo instead; once it has
  settled it also becomes a rule in this guideline. The rule states what to do; the ADR keeps the
  reasoning that produced it.

### Naming and numbering
- **MUST** name each file `NNNN-short-title-in-kebab-case.md`: four digits, zero-padded, starting
  at `0001`.
- **MUST** take the next free number when you open the PR. If two land at once, the later one to
  merge renumbers; a number **MUST NOT** be reused.
- **MUST NOT** renumber a merged ADR, even when it is superseded: numbers are permanent identifiers
  that links and code comments point at.
- **MUST** title it by the decision, not the topic: `0007-drop-redis-session-store`, not
  `0007-sessions`.

### Status lifecycle
- **MUST** give each ADR one of these statuses:

  | Status | Meaning |
  |---|---|
  | `Proposed` | Open for discussion; the PR is the discussion. |
  | `Accepted` | In force. Build as it says. |
  | `Rejected` | Considered and declined. The file stays. |
  | `Deprecated` | No longer relevant; nothing replaced it. |
  | `Superseded by 0014` | Replaced. Always names the successor. |

- **MUST NOT** rewrite the context, decision, or consequences of an accepted ADR after it merges; an
  accepted ADR is immutable. **MAY** fix a typo, add a link, or update the status line. Documentation
  edited in hindsight loses what was actually known and intended at the time.
- To change a decision, **MUST** write a new ADR that supersedes the old one and edit the old one's
  status to point forward. Both files stay.
- **MUST** keep rejected ADRs: knowing an option was weighed and why it lost prevents someone from
  proposing it again next quarter.

### What goes in one
- **MUST** have six sections, in this order (start from
  [examples/adr-template.md](examples/adr-template.md); see
  [examples/adr-example.md](examples/adr-example.md) for a filled-in one):
  1. **Title**: `# 0004. Use Postgres for the primary store`.
  2. **Status**: one of the values above, plus the date it reached it.
  3. **Context**: the forces in play: constraints, requirements, what you knew, what you didn't.
     No solution yet.
  4. **Decision**: active voice, present tense, as a decision already made: *"We use Postgres…"*,
     not *"We should"* or *"We propose"*.
  5. **Consequences**: what becomes easier **and what becomes harder**. An ADR with only upsides
     here hasn't been thought through; the costs named here are what a future reader needs most.
  6. **Alternatives considered**: each with the reason it lost. A bare list of names is worthless.
- **SHOULD** keep it to one page. If it needs more, the decision is probably several decisions.

### Keeping them honest
- **MUST** ship the ADR in the **same PR** as the change it justifies, not afterwards. A decision
  documented later is documented from memory.
- A reviewer **MAY** ask for an ADR as a review comment, the same as asking for a test. "This needs
  an ADR" is a legitimate blocking comment.
- Where code exists *because of* a decision and that isn't obvious locally, **MUST** link it:
  `// see docs/decisions/0007-drop-redis-session-store.md`.
- **MUST** keep `docs/decisions/README.md` current in the same PR; an index nobody updates is how a
  decision log rots.

## Examples
✅ Layout:
```
docs/
└── decisions/
    ├── README.md     # index: one line per ADR, newest last
    ├── template.md   # copy this to start a new one
    ├── 0001-use-postgres-for-the-primary-store.md
    └── 0002-split-billing-into-its-own-service.md
```

✅ Alternative with its reason: *"MySQL — no native `jsonb`, and our event payloads are schemaless"*.
❌ Alternative as a bare name: *"MySQL"*.

✅ `0007-drop-redis-session-store` ❌ `0007-sessions`

Full documents: [examples/adr-template.md](examples/adr-template.md),
[examples/adr-example.md](examples/adr-example.md).

## How it's checked
Review: "This needs an ADR" is a legitimate blocking review comment.

## Exceptions
Record an ADR in the deviating repository (this document).

## Related
- [docs-folder.md](docs-folder.md)
- [subdirectory-guidelines.md](subdirectory-guidelines.md)
- [../glossary.md](../glossary.md)
