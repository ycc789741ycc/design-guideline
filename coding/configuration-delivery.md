# Configuration Delivery

> **Applies to:** all repositories

How configuration declared in `.env` (see [configuration.md](configuration.md)) reaches containers,
`make` targets, CI and frontend bundles, without any of them hardcoding a value. If an image can't
be promoted from staging to production unchanged, configuration has leaked into the build.

## Rules

### Containers, make targets, and CI
- **MUST** build **one** release image from a `Dockerfile`, its `prod` stage, that runs in every
  environment; the `dev` stage behind `MODE=dev` is for local development only (see
  [../command/modes.md](../command/modes.md)).
- **MUST NOT** put environment names, hostnames, endpoints, or credentials in the `Dockerfile` or
  in build args: values arrive at run time.
- Infra, the app, the tests, migrations and the tooling targets all run in containers by default
  (see [../command/containers.md](../command/containers.md)), so configuration **MUST** reach them
  the same way everywhere: `--env-file .env` at run time, never copied into the image or written
  into a compose literal.
- `Makefile` recipes **MUST** pass configuration through (`--env-file .env`, or by exporting the
  variable) instead of embedding literals. A target that needs a value not in `.env` means the
  variable is missing from `.env.example`, not that the recipe is the place to inline it.
- CI **MUST** read the same variable names from the CI variable/secret store, and CI definitions
  **MUST NOT** hold hardcoded values either.

### Client-side and build-time configuration
Anything a frontend build inlines into the bundle is public, so the `.env` rule holds but the
classification is stricter.
- Client-exposed variables **MUST** still come from `.env` (via the framework's public prefix:
  `VITE_`, `NEXT_PUBLIC_`, etc.), never from a literal in the source, and never from a hardcoded
  per-environment branch.
- **MUST** put a public prefix only on non-secret values. A secret behind a public prefix is a leak
  the moment the bundle ships, so API keys and tokens stay server-side and are proxied through a
  backend route.
- **SHOULD** serve client configuration at run time (a small `/config` endpoint, or values rendered
  into the page) for anything that differs per environment, because values inlined at build time
  make the artifact environment-specific, which conflicts with promoting one artifact through all
  environments.

## Examples
```dockerfile
# ❌ Bad — environment baked into the image; needs a rebuild per
# environment, and the credential is now in the image history
ENV DATABASE_URL=postgres://svc:hunter2@prod-db.internal:5432/orders
ENV API_BASE_URL=https://api.prod.example.com
```

```dockerfile
# ✅ Good — non-sensitive default only; everything else injected at run time
ENV PORT=24810
ENV LOG_LEVEL=info
# DATABASE_URL, API_BASE_URL: required at run time, no default
```

```makefile
# ❌ Bad — literals in the recipe, duplicated in every target
run:
	DATABASE_URL=postgres://localhost:5432/orders LOG_LEVEL=debug go run ./cmd/api
```

```makefile
# ✅ Good — one declared source; PORT may default, DATABASE_URL may not
PORT ?= 24810

run:
	docker run --env-file .env -p $(PORT):$(PORT) orders-api
```

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [configuration.md](configuration.md)
- [../command/containers.md](../command/containers.md)
- [../command/targets.md](../command/targets.md)
- [../command/modes.md](../command/modes.md)
- [../security/baseline.md](../security/baseline.md)
- [../operations/deployment.md](../operations/deployment.md)
