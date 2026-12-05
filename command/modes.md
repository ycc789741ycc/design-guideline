# Build and run modes

> **Applies to:** all repositories

The app targets serve two jobs: a tight edit-and-reload loop on a developer's machine, and an artifact fit to run in production. One `MODE` argument on `build-app`, `start-app`, and `stop-app` (and passed through by `migrate-up` and `migrate-down`) chooses between them, so there is still exactly one interface, not a second set of `dev-*` targets.

```
make build-app MODE=dev     make start-app MODE=dev     make stop-app MODE=dev
make build-app MODE=prod    make start-app MODE=prod    make stop-app MODE=prod
```

## Rules

### What each mode is
| | `MODE=dev` | `MODE=prod` |
|---|---|---|
| Image | `dev` stage of the `Dockerfile`: runtime plus dev tooling (reloader, debugger, dev dependencies). Tagged `<app>:dev`. | `prod` stage: minimal runtime, production dependencies only, application code copied in, non-root, no build toolchain or dev dependencies. Tagged with the version/commit. |
| Source | The repo's working tree **bind-mounted** into the container, so edits take effect without a rebuild. | Baked into the image at build time. Nothing mounted from the host. |
| Where it's specified | `compose.yaml` **plus** the `compose.dev.yaml` overlay, which declares the source mounts and the reload command. | `compose.yaml` alone. |
| Process | Dev server with hot reload. | The production entrypoint, exactly as deployed. |
| Used by | A developer's local machine only. | CI, every deployed environment (including the one called *dev*), and anyone who wants to run the real artifact locally. |

### Selecting a mode
- The default **MUST** be `prod`: a bare `make build-app` / `make start-app` produces and runs the production-ready image; the mount and dev tooling are opt-in with `MODE=dev`. Forgetting the flag therefore can never put a source-mounted, dev-tooled container into CI or a deploy.
- Developers who live in dev mode **MAY** `export MODE=dev` in their shell. **MUST NOT** set it in a committed file or in `.env`.
- The Makefile **MUST** validate `MODE` before running a recipe and fail on anything but `dev` or `prod`, rather than falling through to one of them.
- **MUST NOT** add a second set of `dev-*` targets.

### Dev overlay
- **MUST** declare the source bind-mounts and the reload command in `compose.dev.yaml`; the recipe only chooses which compose files to pass (`-f compose.yaml -f compose.dev.yaml`) and which image tag to run.
- **MUST NOT** stand in for dev mode with `-v $(PWD):/app` on a `docker run` line.
- **MUST NOT** name the overlay `compose.override.yaml`: compose merges that file automatically whenever it exists, which would leak the dev mounts into `MODE=prod`. The overlay is only ever applied because the recipe asked for it by name.

### One Dockerfile, multi-stage
- `dev` and `prod` **MUST** be stages of the same `Dockerfile` sharing a common base, so the two modes cannot drift on base image, OS packages, or runtime version. `build-app` picks the stage with `--target`.
- Stages **MUST NOT** take environment names, hostnames, or credentials as build args (see [../coding/configuration.md](../coding/configuration.md)).
- The prod image is the artifact: the image the pipeline scans, pushes to the registry, and promotes unchanged through every environment.
- The `dev` image is local-only: it **MUST NOT** be pushed, deployed, or scanned as a release candidate.

### The app never knows its mode
- `MODE` is a make argument, not an application setting. Application code **MUST NOT** branch on it (no `if MODE == "dev"`).
- Behavioural differences **MUST** come from the image stage, the compose overlay, and ordinary settings in `.env` (`LOG_LEVEL`, and so on).

### Modes keep the target contract
- Start still never builds: each mode runs its own tag, and `start-app` **MUST** fail if the image for the requested mode hasn't been built, rather than silently building it or falling back to the other mode's image. The compose service has no `build:` section and `pull_policy: never`.
- Both modes **MUST** run `migrate-up` first, through the same compose file set, so in dev mode a migration just written in the working tree applies without a rebuild (see [migrations.md](migrations.md)).
- Neither mode starts infra.
- One mode runs at a time: both use the same compose service and ports, so `start-app` in one mode replaces the other. `stop-app` **MUST** stop the app whichever mode started it; it accepts `MODE` so it addresses the same compose file set, and stays a no-op when nothing is running.

### Tests and gates are not mode-switched
- `test-unit`, `test-integration`, `lint`, `typecheck`, and `scan` **MUST NOT** use the bind-mount.
- The test tiers **MUST** run in the `test` stage (the `prod` stage plus test dependencies), which `build-app` builds in either mode, so what is tested is the production code path, not whatever the working tree holds at that moment.
- After editing source in dev mode, **MUST** rebuild (`make build-app MODE=dev`) before running tests; layer caching keeps that cheap.

## Examples
```makefile
# --- mode: selects how the app is built and run --------------------------
MODE ?= prod
ifeq ($(filter $(MODE),dev prod),)
$(error MODE must be 'dev' or 'prod', got '$(MODE)')
endif
```
```yaml
# compose.dev.yaml — applied only by `make ... MODE=dev`.
# Never rename to compose.override.yaml: compose would merge it
# into every prod run automatically.
services:
  api:
    volumes:
      - ./src:/app/src
      - ./bin:/app/bin
    command: ["uvicorn", "orders.main:app", "--host", "0.0.0.0", "--reload"]
```
Full worked examples: [examples/makefile.md](examples/makefile.md), [examples/dockerfile-and-compose.md](examples/dockerfile-and-compose.md).

## How it's checked
- The Makefile's `MODE` validation fails any value other than `dev` or `prod`.
- `start-app` fails when the requested mode's image hasn't been built (`pull_policy: never`, no `build:`).
- Review for everything else.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [targets.md](targets.md)
- [containers.md](containers.md)
- [migrations.md](migrations.md)
- [../coding/configuration.md](../coding/configuration.md)
- [../operations/deployment.md](../operations/deployment.md)
