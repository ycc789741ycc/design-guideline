# Design Guideline

The default for how software is designed, built, reviewed and run: architecture, code
conventions, and operational practice.

It is written for two readers: engineers, and the code agents (Claude Code and others) that work
in the projects that adopt it. Agents enter through [AGENTS.md](AGENTS.md) (also loaded by
[CLAUDE.md](CLAUDE.md)), which maps each task to the few documents it needs.

## How to read a guideline

Every document has the same shape:

| Section | Meaning |
|---|---|
| Scope line | `> **Applies to:** …`: which kinds of repository the document applies to |
| Rules | **MUST** / **MUST NOT**: no exceptions unless the document names one. **SHOULD**: the default; deviate only with a written reason in the PR. **MAY**: allowed, not required. |
| Examples | ✅ / ❌ where they help; longer worked examples live in the topic's `examples/` folder |
| How it's checked | The make target, lint, test tier or review step that enforces the rule |
| Exceptions | How a repository records a deviation |
| Related | Links to neighbouring documents |

When a case isn't covered, ask; don't guess.

## Contents

| Topic | Documents |
|---|---|
| Terms | [glossary.md](glossary.md) |
| API contract | [api/rest-style.md](api/rest-style.md), [api/payload.md](api/payload.md), [api/versioning.md](api/versioning.md), [api/inter-service.md](api/inter-service.md) |
| Coding | [coding/principles.md](coding/principles.md), [coding/naming.md](coding/naming.md), [coding/error-handling.md](coding/error-handling.md), [coding/configuration.md](coding/configuration.md), [coding/configuration-delivery.md](coding/configuration-delivery.md), [coding/logging-and-observability.md](coding/logging-and-observability.md), [coding/dependencies.md](coding/dependencies.md) |
| Folder structure | [structure/backend-service.md](structure/backend-service.md), [structure/layers.md](structure/layers.md), [structure/frontend.md](structure/frontend.md), [structure/examples/](structure/examples/) |
| Data | [data/repositories.md](data/repositories.md), [data/schema-and-caching.md](data/schema-and-caching.md) |
| Command contract | [command/targets.md](command/targets.md), [command/containers.md](command/containers.md), [command/modes.md](command/modes.md), [command/migrations.md](command/migrations.md), [command/examples/](command/examples/) |
| Testing | [testing/strategy.md](testing/strategy.md) |
| UI | [ui/state-management.md](ui/state-management.md), [ui/accessibility.md](ui/accessibility.md), [ui/interaction-patterns.md](ui/interaction-patterns.md), [ui/examples/](ui/examples/) |
| Operations | [operations/deployment.md](operations/deployment.md), [operations/infrastructure-as-code.md](operations/infrastructure-as-code.md), [operations/monitoring-and-alerting.md](operations/monitoring-and-alerting.md), [operations/incident-response.md](operations/incident-response.md), [operations/capacity-and-scaling.md](operations/capacity-and-scaling.md) |
| Workflow | [workflow/branching.md](workflow/branching.md), [workflow/worktrees.md](workflow/worktrees.md), [workflow/epic-branches.md](workflow/epic-branches.md), [workflow/hotfixes.md](workflow/hotfixes.md) |
| Documentation | [documentation/adr.md](documentation/adr.md), [documentation/subdirectory-guidelines.md](documentation/subdirectory-guidelines.md) |
| Security | [security/baseline.md](security/baseline.md) |
| Decisions about this guideline | [docs/decisions/](docs/decisions/) |

## Set up

Point your agent at [AGENTS.md](AGENTS.md) with a plain path, not an `@`-import, so it is read only
when you work on code. In `~/.claude/CLAUDE.md`, for example:

```text
Before writing or reviewing code, read <path-to>/design-guideline/AGENTS.md, then only the
documents its table names for the task at hand.
```

## How projects use this guideline

- It is the **default**. A project's own guideline, and below that a subdirectory's, overrides it
  for its subtree; nearest wins, and only the rules it redefines are replaced
  ([documentation/subdirectory-guidelines.md](documentation/subdirectory-guidelines.md)).
- A costly or non-obvious deviation is recorded as an ADR in the project
  ([documentation/adr.md](documentation/adr.md)).

## Changing the guideline

1. Branch and open a PR, as for any change ([workflow/](workflow/)).
2. Edit the one document that owns the rule; link to it from elsewhere instead of copying it.
3. A decision that binds more than one repository keeps its reasoning in
   [docs/decisions/](docs/decisions/), added in the same PR; the settled rule lives in the topic
   document.
