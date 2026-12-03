# Configuration

> **Applies to:** all repositories

Every runtime setting a program reads comes from the environment, and the set of variables a
service needs is declared in exactly one place: its `.env` file. This holds for application code,
`Dockerfile`s, `Makefile`s, compose files and CI definitions alike: configuration is not something
each of those gets to invent for itself. How configuration reaches containers, `make` targets, CI
and frontend bundles is in [configuration-delivery.md](configuration-delivery.md).

## Rules

### The rule
- **MUST** read all configuration from environment variables. Nothing reads a setting from a
  hardcoded literal, a checked-in config file, or a per-environment code branch.
- **MUST** declare the variables a service needs once, in `.env`, and document them in a committed
  `.env.example`.
- **MUST NOT** hardcode an environment-specific value anywhere in the repository: not in
  application code, a `Dockerfile`, a `Makefile`, compose or CI files, and not baked into the build
  artifact. The only literal allowed at a use site is a **default** for a genuinely optional
  variable (see "Defaults" below).
- **MUST NOT** commit `.env`; it is in `.gitignore` from the first commit. `.env.example` is
  committed and **MUST** list every variable with a comment and a safe placeholder, never a real
  value.

### Defaults: the one exception
A default is allowed only when the service is correct and safe running without the variable set.
- **MAY** default things that are the same everywhere and harmless if wrong: `PORT`, `LOG_LEVEL`,
  timeouts, retry counts, page sizes, feature flags that default off.
- **MUST NOT** default anything that differs per environment or that identifies, addresses, or
  authenticates against something external: hostnames, URLs, connection strings, queue and bucket
  names, account IDs, credentials, tokens, keys. These are required; a missing value is a startup
  failure.
- **MUST NOT** let a default silently point at a real environment. A default that falls back to a
  production host, or to permissive behavior (auth disabled, TLS verification off, debug endpoints
  on), is a bug even though it is "just a default".
- **MUST** keep defaults next to the variable's declaration in the config module, not scattered
  across read sites. `ENV`/`ARG` in a `Dockerfile` and `?=` in a `Makefile` **MAY** carry the same
  category of non-sensitive defaults, and **MUST** agree with the config module's default rather
  than introduce a second, conflicting one.

### Loading and validation
- **MUST** read configuration **once at startup**, through a single config module that reads,
  validates (presence, type, range, enum), and exposes a typed config object. Everything else takes
  values from that object.
- **MUST NOT** read `process.env` / `os.environ` / `System.getenv` in application code outside that
  module, because one reader means one place to audit and one place to see the full contract.
- **MUST** fail at startup on missing or invalid required configuration, with a message naming the
  variable and what was expected: never a silent fallback, and never a failure that surfaces later
  as a confusing runtime error mid-request.
- **MUST** log config by variable name only, never by value, so a startup log can't leak a
  credential (see [logging-and-observability.md](logging-and-observability.md)).

### Per-environment values
- **MUST** use the same variable **names** in every environment; only the values differ.
  Environment-specific names (`PROD_DB_HOST`) push environment logic back into the code.
- **Local / dev**: a developer's own `.env`, copied from `.env.example`.
- **Deployed (dev/staging/prod)**: the platform or orchestrator injects the variables, with secret
  values sourced from the secrets manager. A `.env` holding real credentials **MUST NOT** be baked
  into an image, committed, or copied to a server by hand.
- Adding a required variable is a breaking change to the deploy contract: **MUST** update
  `.env.example` and every environment's deploy configuration in the same change, or the next
  deploy fails at startup.

## Examples
```typescript
// ❌ Bad — read at the use site, defaulted to a real environment
const client = new ApiClient(
  process.env.API_BASE_URL ?? "https://api.prod.example.com",
);
```

```typescript
// ✅ Good — one validated config module; required values have no default
// config.ts
export const config = loadConfig({
  port: int("PORT", { default: 24810 }),
  logLevel: enum_("LOG_LEVEL", ["debug", "info", "warn", "error"], {
    default: "info",
  }),
  apiBaseUrl: url("API_BASE_URL"), // required — throws at startup if unset
  databaseUrl: url("DATABASE_URL"), // required — throws at startup if unset
});

// api-client.ts
const client = new ApiClient(config.apiBaseUrl);
```

`Dockerfile` and `Makefile` examples are in [configuration-delivery.md](configuration-delivery.md).

## How it's checked
Review. Missing required configuration fails the service at startup.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [configuration-delivery.md](configuration-delivery.md)
- [../security/baseline.md](../security/baseline.md): secret handling
- [../command/targets.md](../command/targets.md): the `make` targets that pass configuration through
- [../operations/deployment.md](../operations/deployment.md): how values reach deployed environments
