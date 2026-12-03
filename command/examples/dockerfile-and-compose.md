# Example: Dockerfile and compose files

The `Dockerfile`, `compose.yaml`, and `compose.dev.yaml` behind the Makefile in [makefile.md](makefile.md), implementing [../modes.md](../modes.md) and [../containers.md](../containers.md).

One multi-stage `Dockerfile` defines both modes and the test image, so
they share a base and cannot drift:

```dockerfile
FROM python:3.12.5-slim AS base
RUN useradd --create-home app
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# dev: runtime + dev tooling; the source arrives via compose.dev.yaml mounts
FROM base AS dev
COPY requirements-dev.txt .
RUN pip install --no-cache-dir -r requirements-dev.txt
USER app

# prod: the release artifact — code baked in, no dev dependencies
FROM base AS prod
COPY --chown=app:app src/ ./src
COPY --chown=app:app bin/ ./bin
USER app
CMD ["uvicorn", "orders.main:app", "--host", "0.0.0.0"]

# test: prod + test tooling; tests and gates run here, never mounted
FROM prod AS test
USER root
COPY requirements-dev.txt .
RUN pip install --no-cache-dir -r requirements-dev.txt
COPY --chown=app:app tests/ ./tests
USER app
```

`compose.yaml` is the whole definition in `prod`; `compose.dev.yaml` only
adds what dev mode changes:

```yaml
# compose.yaml
services:
  api:
    image: orders-api:${APP_TAG:?run through make so MODE picks the tag}
    pull_policy: never            # start never builds or fetches
    env_file: .env
    ports: ["${APP_HOST_PORT:-24810}:8000"]   # uncommon host port; 8000
                                              # inside is fine

  api-test:                       # used only by make test-integration
    image: orders-api:test
    pull_policy: never
    env_file: .env
    profiles: [test]

  postgres:
    image: postgres:16.4
    # no ports: db-console execs in; an unpublished port can't collide
    # ... env_file, volumes, healthcheck

  redis:
    image: redis:7.4.0
    # ... healthcheck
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
