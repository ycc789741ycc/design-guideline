# Agent guide to this guideline

This repository holds the default engineering rules for every project that adopts it. It contains
documents, not code. Read only the documents your task needs, using the table below.

A project's own guideline (its `CLAUDE.md`, `AGENTS.md`, or a guideline doc), and below that a
subdirectory's, overrides these defaults for its subtree: nearest wins, and only the rules it
redefines are replaced ([documentation/subdirectory-guidelines.md](documentation/subdirectory-guidelines.md)).

## Doing X → read Y

| You are about to… | Read |
|---|---|
| Make any change | [coding/principles.md](coding/principles.md), [security/baseline.md](security/baseline.md) |
| Add or change an API endpoint | [api/rest-style.md](api/rest-style.md), [api/payload.md](api/payload.md), [api/versioning.md](api/versioning.md) |
| Call another service, or make an operation retry-safe | [api/inter-service.md](api/inter-service.md) |
| Name something, write an import, handle an error, read config, log, add a dependency | [coding/](coding/) |
| Add a module, folder or file | [structure/](structure/) |
| Write a repository, a query or a schema change | [data/](data/) |
| Build, run, test or migrate; add or change a make target, Dockerfile or compose file | [command/](command/) |
| Write tests | [testing/strategy.md](testing/strategy.md) |
| Build UI: state, accessibility, loading/error/empty states | [structure/frontend.md](structure/frontend.md), [ui/](ui/) |
| Deploy, change infrastructure, monitor, respond to an incident | [operations/](operations/) |
| Create a branch, worktree, epic or hotfix | [workflow/](workflow/) |
| Make a costly-to-reverse decision, or deviate from this guideline | [documentation/adr.md](documentation/adr.md), [documentation/subdirectory-guidelines.md](documentation/subdirectory-guidelines.md) |
| Write or move project documentation: a feature, architecture, a runbook, a diagram | [documentation/docs-folder.md](documentation/docs-folder.md) |
| Look up a term | [glossary.md](glossary.md) |

## Editing this repository

- Write in English. Keep each document under ~150 lines; split when it grows. Worked examples go in
  the topic's `examples/` folder.
- Follow the document shape described in [README.md](README.md).
- A rule lives in one document. Link to it by file and section name instead of copying it.
- Decisions that bind more than one repository keep their reasoning in
  [docs/decisions/](docs/decisions/); the settled rule lives in the topic document.
- Never put hostnames, tokens, credentials or customer data here.
