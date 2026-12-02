# Monitoring & Alerting

> **Applies to:** deployable services and their infrastructure

What every service is watched for, when it pages a human, and how on-call finds its way. Alerts
that fire without a needed action, or that page on causes users don't feel yet, train people to
ignore pages.

## Rules

### What gets monitored
- **MUST** monitor the golden signals per service: latency, traffic, errors, saturation.
- **MUST** monitor business-relevant metrics where they exist (e.g. checkout completion rate) in
  addition to system metrics.

### Alerting philosophy
- Every alert **MUST** be actionable. If the response to an alert firing is "nothing to do", fix
  the threshold or delete the alert.
- Alerts **SHOULD** be tied to user/business impact where possible, not just raw resource
  thresholds, to avoid noisy pages for things that don't actually matter yet.
- **MUST** page on symptoms (users are affected), not on every underlying cause; route non-urgent
  causes to a ticket/dashboard instead of a page.

### On-call
- On-call rotation and escalation path **MUST** be documented and discoverable, not tribal
  knowledge.
- Every page **MUST** have a linked runbook (see [incident-response.md](incident-response.md)) or,
  if none exists yet, creating one is a required follow-up from the incident.

## Examples
✅ "error rate above X% for Y minutes" (tied to user impact)
❌ A page that fires on a raw resource threshold users don't feel yet

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [incident-response.md](incident-response.md)
- [../coding/logging-and-observability.md](../coding/logging-and-observability.md)
- [capacity-and-scaling.md](capacity-and-scaling.md)
