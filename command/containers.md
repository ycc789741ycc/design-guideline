# Containers

> **Applies to:** all repositories

Infra, the app, both test tiers, migrations, the quality gates, and every other command a developer runs against a repository run in containers. The `make` targets are thin wrappers over a container runtime (`docker` / `docker compose`, or a compatible engine), so a machine with that runtime and `make` can build, start, test, lint, scan, and migrate the system without a language toolchain, database server, or package manager on the host.

## Rules

### What runs in a container
- **MUST** run infra in containers: datastores, caches, brokers, and object storage come up as compose services with pinned image tags and health checks.
- **MUST NOT** stand in for local infra with a host install (`brew install postgres`) or a shared remote instance.
- **MUST** run the app in a container: `build-app` produces an image and `start-app` runs that image, built from the same `Dockerfile` as the artifact promoted through environments, because then "works locally" and "works in staging" are the same statement (see [../coding/configuration.md](../coding/configuration.md)).
- **MUST** run both test tiers in containers built from the app image: `test-unit` with no services attached and no network; `test-integration` (in the app image or a test image built from it) on the compose network, against the containerized infra.
- **MUST NOT** let either test tier depend on an interpreter, runtime version, or client library installed on the host.
- **MUST** run migrations in the app image as a one-off container, so the migration tool, driver, and application agree on version, and the migration that runs locally is byte-for-byte the one the deploy runs (see [migrations.md](migrations.md)).
- **MUST** run the quality gates (`lint`, `typecheck`, `scan`, formatters) inside the app image or a pinned tool image, so a rule that fails in CI fails identically on a laptop.
- **MUST** give every other developer command its own `make` target whose recipe runs a container: code generation, dependency installation and lockfile updates, a database console, a REPL, one-off maintenance scripts.
- If the answer to "how do I run this?" is a bare `npm`, `pip`, `go`, `pytest`, `psql`, or `alembic` invocation on the host, a target is missing. **MUST NOT** put such an invocation in docs, a script, or CI.

### The host
- The container runtime and `make` **MUST** be the only tools a contributor installs.
- **MUST NOT** tell anyone to install a language toolchain, database, linter, scanner, or migration CLI on the host. A README that opens with "first install Python 3.11, Postgres 16, and Redis" is a defect in the repository, not onboarding.

### Images
- **MUST** pin image tags (a version or digest, never a bare `latest`) for infra images, application base images, and tool images alike, so a rebuild months later reproduces the same environment.
- A pinned tool version is part of the artifact definition, not configuration: it **MUST** live in the `Dockerfile` or compose file, not in `.env`.
- **MUST** give containers least privilege: a non-root user, and only the ports, mounts, and capabilities they need (see [../security/baseline.md](../security/baseline.md)).

### Bind mounts
- **MUST** limit bind-mounting the working tree for hot reload to `MODE=dev`, declared in the dev compose overlay (`compose.dev.yaml`) (see [modes.md](modes.md)).
- **MUST NOT** bind-mount source in the image or in how the test targets run: a test that passes only with the host's source mounted is not testing the artifact.

### When a step genuinely can't be containerized
Some steps can't run in a container: an iOS/macOS build that needs Xcode, native desktop packaging, hardware or GPU access the runtime doesn't expose, or a frontend dev server whose file watching or tooling genuinely won't work under `MODE=dev`'s bind-mount. Try the bind-mount first. Such a step is an exception, declared as one:
- The target **MUST** keep its standard name and contract; only its recipe runs on the host.
- The recipe **MUST** carry a comment saying why it can't be containerized and what the host must have installed.
- The host dependency **MUST** be pinned and checked (a version file plus an early, explicit failure), never assumed.
- Everything that *can* still run in a container **MUST** do so. A natively-run frontend dev server doesn't make the backend's tests native too.

## Examples
```makefile
# ✅ a target per command, run in a container
db-console:                       # assumes infra is up
	$(INFRA) exec postgres \
		sh -c 'psql -U "$$POSTGRES_USER" "$$POSTGRES_DB"'

scan:                             # pinned tool image, not a host install
	docker run --rm -v $(PWD):/src:ro aquasec/trivy:0.54.1 fs /src
```
❌ A README step "run `pip install -r requirements.txt && pytest`" · `image: postgres:latest` · a `docker run -v $(PWD):/app` in a test recipe.

Full worked examples: [examples/makefile.md](examples/makefile.md), [examples/dockerfile-and-compose.md](examples/dockerfile-and-compose.md).

## How it's checked
Review.

## Exceptions
A step that genuinely can't be containerized follows "When a step genuinely can't be containerized" above. Any other deviation: record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [targets.md](targets.md)
- [modes.md](modes.md)
- [migrations.md](migrations.md)
- [../coding/configuration.md](../coding/configuration.md)
- [../security/baseline.md](../security/baseline.md)
