# Infrastructure as Code

> **Applies to:** deployable services and their infrastructure

All infrastructure lives in version-controlled code and is reviewed like application code, so the
code is the source of truth and every change is visible before it is applied.

## Rules

### Principles
- **MUST** define all infrastructure in code (Terraform, Pulumi, CloudFormation, or equivalent)
  and keep it version-controlled.
- **MUST NOT** make manual changes directly in a cloud console for anything beyond a documented
  emergency.
- **MUST** backfill emergency manual changes into code within a defined window (e.g. same business
  day), so code stays the source of truth.

### Structure
- **MUST** model environments (dev/staging/prod) as separate state sharing common modules, not as
  copy-pasted configuration.
- **MUST NOT** store secrets in IaC files themselves; reference them from a secrets manager.
- IaC **MUST** supply application configuration by setting the environment variables the service
  already declares in its `.env.example`. It **MUST NOT** introduce a parallel, IaC-only set of
  setting names (see [../coding/configuration.md](../coding/configuration.md)).

### Review
- Infrastructure changes **MUST** go through the same PR review process as application code, with
  a `plan`/diff output attached so reviewers can see the actual effect before it is applied.
- Changes that affect production **MUST** be applied only after the plan output has been reviewed
  by someone other than the author.

## How it's checked
Review, with the `plan`/diff output attached to the PR; production changes need a reviewer other
than the author.

## Exceptions
- A documented emergency **MAY** be handled by a manual console change, backfilled into code
  within the defined window.
- Otherwise, record an ADR in the deviating repository
  ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [deployment.md](deployment.md)
- [../coding/configuration.md](../coding/configuration.md)
- [../security/baseline.md](../security/baseline.md)
