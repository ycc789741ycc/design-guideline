# Incident Response

> **Applies to:** deployable services and their infrastructure

How an incident is run, which runbooks exist, and what follows afterwards: restore service first,
keep people informed, and fix the system that made the failure possible.

## Rules

### During an incident
- **MUST** declare the incident explicitly (don't let it stay ambiguous) and assign an incident
  commander to coordinate.
- **MUST** communicate status at a known cadence, even if the update is "still investigating",
  because silence during an incident erodes trust more than slow progress does.
- **MUST** mitigate first and root-cause later: restoring service takes priority over fully
  understanding the failure in the moment.

### Runbooks
- Any alert that has fired more than once **MUST** have a runbook: symptom → diagnostic steps →
  mitigation steps.
- Runbooks **MUST** be version-controlled alongside the service they cover, in its
  `docs/runbooks/` ([../documentation/docs-folder.md](../documentation/docs-folder.md)), and updated
  whenever the mitigation changes.

### After an incident
- Every incident above an agreed severity threshold **MUST** get a blameless postmortem: timeline,
  root cause, contributing factors, and concrete follow-up actions with owners and dates.
- Postmortems **MUST** focus on systemic/process fixes, not individual blame. If a person "made a
  mistake", the postmortem asks why the system made that mistake possible.

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [monitoring-and-alerting.md](monitoring-and-alerting.md): every page links to a runbook
- [deployment.md](deployment.md) "Rollback"
- [../documentation/docs-folder.md](../documentation/docs-folder.md): where runbooks live
