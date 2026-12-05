# Make targets

> **Applies to:** all repositories

Every repository exposes the same `make` interface, split along two axes: **build vs. run vs. test** (producing an artifact, starting something, or verifying it) and **app vs. infra** (our code vs. the backing services it depends on). It is the contract for local development, CI, and deployment alike: one definition of how the system builds, starts, and is tested, not a Makefile for humans and a separate pile of shell scripts for the pipeline.

## Rules

### The required targets
| Target | Responsibility |
|---|---|
| `build-infra` | Produce/prepare everything the backing services need: pull or build their images, render IaC, validate infra definitions. No application code. |
| `build-app` | Produce the application artifact: compile, bundle, build the app image. No infrastructure, no running services. |
| `start-infra` | Start the backing services (database, cache, broker, object storage, network) and wait until they are **healthy**. |
| `migrate-up` | Apply every pending migration. Assumes infra is already up. |
| `migrate-down` | Roll back the most recently applied migration (`STEPS=n` for more). Local and ephemeral environments only. |
| `start-app` | Run `migrate-up`, then start the application. Assumes infra is already up. |
| `stop-app` | Stop the application. Leaves infra running. |
| `stop-infra` | Stop the backing services. Preserves their data. |
| `test-unit` | Run the tests that need nothing running: no infra, no app, no network. |
| `test-integration` | Run the tests that cross a real boundary (DB, cache, broker, HTTP surface). Assumes infra is already up. |
| `logs` | Show the logs of the running app and infra services (`SERVICE=api` to narrow). Starts nothing. |

- **"Infra"** is the runtime our code depends on but does not itself contain: datastores, caches, brokers, object storage, and the network they share. **"App"** is our own service(s).
- **MUST** declare all eleven. Nothing outside the table is required. A repository that can't provide a target **MUST** still declare it, with a recipe that explains why it's a no-op, rather than leaving the name undefined.
- Every recipe **MUST** drive the container runtime by default: `build-infra` pulls/builds images, `build-app` builds the app image, the `start-` and `stop-` targets manage compose services, the migrate targets run a one-off container, `logs` reads from compose, and the test targets run inside a container (see [containers.md](containers.md)).
- `build-app`, `start-app`, and `stop-app` take a `MODE` argument (`dev` or `prod`) that selects how the app is built and run (see [modes.md](modes.md)). `migrate-up` and `migrate-down` accept it too, so they run through the same compose file set as the app they migrate. No other target in the table is mode-switched.

### Ordering
The dependency order is fixed, and each target does only its own step:
```
build-infra → build-app → start-infra → migrate-up → start-app

test-unit          (no dependencies — runs on its own)
test-integration   (after start-infra, and after migrate-up)
migrate-down       (on demand only — never a dependency)
logs               (any time — reads, never starts)
```
- **MUST** shut down in reverse: `stop-app` before `stop-infra`, because stopping infra out from under a running app produces connection errors that look like application bugs.
- `start-app` **MUST NOT** start infra, and `start-infra` **MUST NOT** start the app. Keeping them separate is what makes it possible to restart the app against a warm database, or to point it at already-running shared infra.
- Build targets **MUST NOT** start anything. Start targets **MUST NOT** build: a start target that silently rebuilds hides how stale the artifact is.
- Test targets **MUST NOT** build or start anything either.
- `logs` **MUST NOT** build, start, or restart anything.
- All targets **MUST** be idempotent: safe to re-run when already built, already running, or already stopped.
- Aggregate convenience targets (`make up`, `make down`) **MAY** exist as thin compositions of these targets in the correct order. They **MUST NOT** become the only way to start the system, and **MUST NOT** reimplement the work themselves.

### Tests run through make
Nobody needs to know whether a repository uses pytest, jest, or `go test`, and CI invokes exactly what a developer does locally. What belongs in each tier: [../testing/strategy.md](../testing/strategy.md).
- **MUST** keep two test targets, split by what they need: `test-unit` needs nothing running; `test-integration` needs infra up. **MUST NOT** replace them with a single `make test` that hides the distinction, because it forces every caller to pay the infra cost and makes a failure ambiguous between "our logic is wrong" and "the database wasn't ready".
- **MUST NOT** add a parallel way to run tests.
- `test-unit` **MUST** be hermetic: no database, no broker, no network, no filesystem outside a temp directory, no dependency on a running app. It **MUST** pass on a clean checkout with nothing else started, which is what makes it the fast pre-commit and first-CI-stage check.
- `test-integration` exercises real boundaries: the actual datastore, cache, broker, and the app's own HTTP surface. It **MUST** assume infra is up and migrated rather than start it, because a test target that starts infra transitively re-couples what these targets keep apart. When infra isn't up, it **MUST** fail with a message saying to run `make start-infra`.
- Both targets **MUST** run the suite inside a container built from the app image, not against a host-installed toolchain: `test-unit` with no network and no services attached, `test-integration` on the compose network next to the infra containers.
- Both targets **MUST** take configuration from `.env`, pointed at a local or ephemeral test instance. They **MUST NOT** run against a shared or production datastore, and **MUST NOT** need credentials not already declared in `.env.example`.
- `test-integration` **MUST** leave infra reusable: it creates its own schema/namespace/prefix or rolls back what it wrote, so it is re-runnable without a `reset-infra` in between.
- An aggregate `test` target **MAY** exist as a thin composition (`test: test-unit test-integration`), in that order, and **MUST NOT** be the only way to run either half.
- Both **MUST** be runnable in isolation and **MUST** exit non-zero on failure; CI gating depends on it.
- Narrowing to a subset **MUST** stay a variable on the same target (`make test-unit PATTERN=orders`), not a new target per directory.
- Lint, type-check, and security scan **MUST** have their own targets (`lint`, `typecheck`, `scan`) rather than being smuggled into a test target, so a failure names which gate failed. They run in a container with the tool version pinned by the image, never a globally installed linter, and need nothing running.

### Destructive operations are separate and named
- `stop-infra` **MUST NOT** delete volumes, drop databases, or discard state. Losing local data must never be the side effect of stopping something.
- Anything destructive **MUST** get its own explicitly named target (`reset-infra`, `clean`) that states what it destroys. `migrate-down` counts: rolling back a migration can drop columns and tables with their data (see [migrations.md](migrations.md) "The `migrate-down` target").
- A destructive target **MUST NOT** be a dependency of a build, start, stop, or test target: a test suite that wipes the database for a clean slate takes the developer's local data with it.

### Logs
One command shows what the running system is saying, whichever service it is and whichever mode started it, so nobody has to know the compose project or container names.
- `logs` **MUST** read through the container runtime (`docker compose logs`), covering the app and infra services together by default. Narrowing **MUST** stay a variable on the same target (`make logs SERVICE=postgres`), not a target per service.
- It **MUST** follow the output by default; `FOLLOW=no` prints what is there and exits, which is how CI dumps the logs of a failed stage. `TAIL=n` **MAY** bound the history shown.
- It is not mode-switched: it reads the running containers, whichever mode started the app. When nothing is running it **MUST** say so rather than start anything.
- It covers what runs through these targets: locally and in CI. Deployed environments ship logs to the platform's aggregation instead (see [../coding/logging-and-observability.md](../coding/logging-and-observability.md)).

### Configuration
- Targets **MUST** take configuration from `.env` (passed with `--env-file .env` or by exporting variables), never from literals in the recipe (see [../coding/configuration.md](../coding/configuration.md)).
- CI and the deploy pipeline **MUST** run the same target names, with different values in the environment. If the pipeline needs a step the Makefile doesn't have, **MUST** add it to the Makefile rather than grow a parallel implementation (see [../operations/deployment.md](../operations/deployment.md)).

### Local ports avoid the common defaults
Several repositories run side by side on one laptop; when two both claim `8000`, the second `start-app` fails to bind, or the browser quietly talks to the wrong service. This covers every port published on the developer's host: the app, a frontend dev server, and any infra service exposed to the host.
- **MUST NOT** publish a common default on the host: web and framework defaults (`80`, `443`, `3000`, `3001`, `4200`, `5000`, `5173`, `8000`, `8080`, `8081`, `8443`, `8888`, `9000`, `9090`) and infra defaults (`3306`, `5432`, `5672`, `6379`, `9200`, `11211`, `15672`, `27017`). **MUST NOT** use their obvious derivatives either (`18000`, `18080`, `15432`, `16379`).
- **MUST** pick from `10000`–`29999`: clear of well-known and common dev ports, and below the OS ephemeral ranges (`32768`+ on Linux, `49152`+ on macOS and Windows).
- **MUST** use one contiguous block per repository: the app first, then the frontend dev server, then any published infra (e.g. `24810` app, `24811` dev server, `24812` Postgres). A new port extends the block. **MUST** check the block against the other repositories you run alongside; a team that wants a port registry **MAY** keep it in a nearer project guideline ([../documentation/subdirectory-guidelines.md](../documentation/subdirectory-guidelines.md)).
- Host ports are configuration: each **MUST** be an optional, non-sensitive variable in `.env.example` (`APP_HOST_PORT`, `POSTGRES_HOST_PORT`) whose default is the repository's chosen number, declared once (see [../coding/configuration.md](../coding/configuration.md) "Defaults: the one exception"). A developer with a real collision changes `.env`, not the compose file.
- Conventional ports **MAY** be used inside containers (`DATABASE_URL` says `postgres:5432`). The rule covers the host side of a `ports:` mapping and anything that listens on the host itself (a natively-run dev server, see [containers.md](containers.md)).
- **MUST NOT** publish what the host doesn't need: infra ports stay unpublished unless a host tool must reach them (`make db-console` execs into the container instead).
- Deployed environments are unaffected: the platform assigns ports, and the app keeps reading its listen port from `PORT`.

## Examples
```makefile
# --- convenience (thin composition, correct order) -----------------------
up: build-infra build-app start-infra start-app
down: stop-app stop-infra

# --- destructive: explicit, never a dependency ---------------------------
reset-infra:                      # DESTROYS local database and cache data
	$(INFRA) down -v
```
❌ `start-app: start-infra migrate-up` (start-app starting infra) · `test-unit: reset-infra` or `test-integration: migrate-down` (destructive dependency) · `logs-api`, `logs-postgres` (a target per service) · `ports: ["8000:8000"]`.

Full Makefile: [examples/makefile.md](examples/makefile.md).

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [containers.md](containers.md)
- [modes.md](modes.md)
- [migrations.md](migrations.md)
- [../testing/strategy.md](../testing/strategy.md)
- [../coding/configuration.md](../coding/configuration.md)
- [../coding/logging-and-observability.md](../coding/logging-and-observability.md)
- [../operations/deployment.md](../operations/deployment.md)
