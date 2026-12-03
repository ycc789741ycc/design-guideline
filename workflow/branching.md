# Branching

> **Applies to:** all repositories

Every branch starts from a fresh, known base and carries a name that tooling can parse. This keeps
local work from silently diverging from what has already landed upstream, and keeps conflicts and
duplicated work from surfacing late, at review or merge time.

## Rules

### Before modifying a branch
- **MUST** fetch and pull the latest upstream (`origin`) changes before making any modification to
  a branch, whether continuing work on an existing branch or cutting a new one from it.
- **MUST NOT** commit on top of a stale base.
- **MUST** resolve conflicts or diverging history that the pull surfaces first.
- **MUST NOT** paper over conflicts or diverging history with a force-push.

### Where a branch comes from
- **MUST** cut every branch from exactly one of three bases, decided by the kind of change and
  whether it belongs to an epic:

  | Change kind | Base to branch from |
  |---|---|
  | `feature`, `bugfix`, `docs`, `chore`, `refactor`, `test`, `epic` | The repository's mainline integration branch: `develop` if the repo has one, otherwise `master`/`main`. |
  | `feature`, `bugfix`, `docs`, `chore`, `refactor`, `test` that is part of an epic | That epic's branch (e.g. `origin/epic/PROJ-1200/billing-rewrite`), **not** mainline; see [epic-branches.md](epic-branches.md). |
  | `hotfix` | The existing released version being fixed: that release's branch or tag (e.g. `release/1.4`, `v1.4.2`), **not** mainline; see [hotfixes.md](hotfixes.md). |

- **MUST** branch from the remote-tracking ref you just fetched (e.g. `origin/develop`), not from
  whatever your local checkout happens to point at.
- **MUST** create the branch as a worktree; see [worktrees.md](worktrees.md).
- A repo has exactly one mainline. If both `develop` and `master`/`main` exist, `develop` is the
  mainline and `master`/`main` is release history.
- **MUST NOT** branch day-to-day work off release history.

### Branch naming
- **MUST** name every branch `<change-kind>/<ticket>/<short-description>`: three segments, always
  in that order, always lowercase except the ticket key, because tooling (MR templates, changelog
  generation, tracker integrations, release notes) parses a branch name without guessing.
- **MUST** use one of these change kinds:

  | Change kind | Use for |
  |---|---|
  | `feature` | New behavior or a user-visible capability. |
  | `bugfix` | Correcting broken behavior on mainline. |
  | `hotfix` | Fixing a released version out-of-band (see [hotfixes.md](hotfixes.md)). |
  | `epic` | Integrating a multi-phase change built on several sub-branches (see [epic-branches.md](epic-branches.md)). Never holds direct work. |
  | `refactor` | Restructuring without changing behavior. |
  | `docs` | Documentation only. |
  | `chore` | Build, tooling, dependency bumps, housekeeping. |
  | `test` | Test-only additions or repairs. |

- **MUST** pick the kind by what the change *does*, not by which team asked for it.
- **MUST** split a branch that would honestly need two kinds; it is doing two things.

### The ticket segment
- **MUST** use the tracker key exactly as the tracker renders it (`PROJ-1234`), including its case.
- **MUST NOT** abbreviate the key, strip the project prefix, or invent a number.
- **MUST** start work from a ticket. If there isn't one, open it first: that is where the
  requirement, the reviewer context, and the audit trail live.
- **MAY** use `no-ticket` in that slot for the rare change with genuinely no ticket
  (`chore/no-ticket/pin-ci-image`), so the name still parses. It is an exception, not a default,
  and **SHOULD** be explained in the MR.
- One ticket **MAY** have several branches; a branch **MUST** belong to exactly one ticket.
- An `epic` branch **MUST** carry the epic's own tracker key; each of its sub-branches **MUST**
  carry its own child ticket's key, not the epic's.

### The description segment
- **MUST** be lowercase kebab-case, and **SHOULD** be roughly two to four words: `user-export`,
  `token-refresh-retry`, `drop-legacy-webhook`.
- **MUST** describe the change, not the ticket title verbatim and not the files touched.
- **MUST NOT** contain slashes, because the third segment is the last one and a stray slash breaks
  the parse.
- For a `hotfix`, **MUST** lead with the version being patched: `hotfix/PROJ-1188/1.4.2-token-refresh`.

## Examples
✅
```
feature/PROJ-1234/user-export
bugfix/PROJ-1290/duplicate-invoice-email
hotfix/PROJ-1188/1.4.2-token-refresh
refactor/PROJ-1301/split-billing-service
docs/PROJ-1312/version-control-flow
chore/PROJ-1320/bump-postgres-driver
test/PROJ-1333/checkout-integration-coverage
epic/PROJ-1200/billing-rewrite
```

❌ Counter-examples, and why they fail:
```
feature/user-export              # no ticket segment
PROJ-1234/user-export            # no change kind
feature/1234/user-export         # tracker key stripped of its prefix
feature/PROJ-1234/UserExport     # not kebab-case
feature/PROJ-1234/fix/export     # slash inside the description
```

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [worktrees.md](worktrees.md)
- [epic-branches.md](epic-branches.md)
- [hotfixes.md](hotfixes.md)
