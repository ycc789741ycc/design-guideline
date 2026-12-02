# Security Baseline

> **Applies to:** all repositories

The minimum security bar for all code: how secrets reach a process, where auth lives, how data and
input are handled, and how dependencies and images are scanned.

## Rules

### Secrets
- **MUST NOT** commit secrets, credentials, or API keys to source control, ever, including in
  comments, test fixtures, or commit history.
- **MUST** load secrets from a secrets manager or environment variables at runtime, never hardcoded.
- Secrets **MUST** reach the process the same way all other configuration does: as an environment
  variable declared in `.env`, never as a literal in application code, a `Dockerfile`, a
  `Makefile`, or a CI definition (see [../coding/configuration.md](../coding/configuration.md)).
- A secret **MUST NOT** have a default value.
- `.env` **MUST** be git-ignored; only `.env.example`, with placeholders, is committed.

### Auth
- **MUST** keep authentication and authorization logic in one well-known place per service, not
  duplicated ad hoc across endpoints.
- **SHOULD** default to least privilege: new roles/permissions start with no access and are granted
  explicitly.
- **MUST** require explicit authentication on all external-facing endpoints unless they are
  deliberately public (and documented as such).

### Data handling
- **MUST** identify and classify PII, and log access to it.
- **MUST** use TLS for all external network traffic.
- **MUST** validate and sanitize input from any external source (user input, third-party API
  responses, file uploads) before use; never trust it by default.

### Dependencies
- **MUST** scan dependencies for known vulnerabilities as part of CI. The scan runs through
  `make scan`, in a container with the scanner version pinned to an image: the same command a
  developer runs locally, not a CI-only step or a scanner installed on the runner (see
  [../command/containers.md](../command/containers.md)).
- **MUST** scan the application image itself, not just the dependency manifest, because the base
  image contributes vulnerabilities too.
- **MUST** state a reason before adding a new dependency (see
  [../coding/dependencies.md](../coding/dependencies.md)).

## Examples
A credential baked into a `Dockerfile` (❌) versus injected at run time with no default (✅):
see [../coding/configuration-delivery.md](../coding/configuration-delivery.md) "Examples".

## How it's checked
- `make scan` in CI, containerized with a pinned scanner image, covering dependencies and the
  application image.
- Review for everything else.

## Exceptions
This file is the minimum bar. A project with stricter compliance requirements (SOC2, HIPAA, PCI,
etc.) adds them in its own guideline, nearest wins (see
[../documentation/subdirectory-guidelines.md](../documentation/subdirectory-guidelines.md)). Any
other deviation: record an ADR in the deviating repository
([../documentation/adr.md](../documentation/adr.md)).

## Related
- [../coding/configuration.md](../coding/configuration.md)
- [../coding/configuration-delivery.md](../coding/configuration-delivery.md)
- [../coding/logging-and-observability.md](../coding/logging-and-observability.md)
- [../coding/dependencies.md](../coding/dependencies.md)
- [../command/containers.md](../command/containers.md)
