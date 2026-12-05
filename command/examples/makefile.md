# Example: Makefile

A complete Makefile for an example `orders-api` service, implementing the rules in [../targets.md](../targets.md), [../modes.md](../modes.md), [../migrations.md](../migrations.md), and [../containers.md](../containers.md). The matching `Dockerfile` and compose files are in [dockerfile-and-compose.md](dockerfile-and-compose.md).

Every recipe runs through the container runtime — nothing here assumes a
language toolchain, database client, or test runner installed on the host.
The app targets take `MODE=dev|prod` (default `prod`); everything else
ignores it.

```makefile
.PHONY: build-infra build-app start-infra start-app stop-app stop-infra \
        test-unit test-integration test lint typecheck scan deps \
        db-console migrate-up migrate-down logs up down reset-infra

# --- mode: selects how the app is built and run --------------------------
MODE ?= prod
ifeq ($(filter $(MODE),dev prod),)
$(error MODE must be 'dev' or 'prod', got '$(MODE)')
endif

VERSION      ?= $(shell git rev-parse --short HEAD)
APP_TAG_dev  := dev
APP_TAG_prod := $(VERSION)
# exported for compose.yaml's image tag (no trailing comment: make keeps
# the whitespace before it in the value)
export APP_TAG := $(APP_TAG_$(MODE))

COMPOSE_dev  := -f compose.yaml -f compose.dev.yaml
COMPOSE_prod := -f compose.yaml
INFRA := docker compose --env-file .env -f compose.yaml
APP   := docker compose --env-file .env $(COMPOSE_$(MODE))

# --- build ---------------------------------------------------------------
build-infra:                      # pull/build backing services, validate IaC
	$(INFRA) pull postgres redis
	terraform -chdir=infra validate

build-app:                        # the mode's image, plus the test image
	docker build --target $(MODE) -t orders-api:$(APP_TAG) .
	docker build --target test -t orders-api:test .

# --- run -----------------------------------------------------------------
start-infra:                      # start backing services, wait for health
	$(INFRA) up -d --wait postgres redis

migrate-up:                       # one-off container on the infra network;
                                  # assumes infra is up
	$(APP) run --rm --no-deps api ./bin/migrate up

start-app: migrate-up             # migrations first, then serve
	$(APP) up -d --no-deps api

# --- stop ----------------------------------------------------------------
stop-app:                         # whichever mode started it
	$(APP) stop api

stop-infra:                       # stops services; volumes are preserved
	$(INFRA) stop postgres redis

# --- observe: reads only, never mode-switched, never starts anything ------
logs:                             # app and infra; SERVICE=, FOLLOW=no, TAIL=n
	@test -n "$$($(INFRA) ps -q $(SERVICE))" || \
		{ echo 'nothing running: make start-infra / start-app first'; exit 1; }
	$(INFRA) logs $(if $(filter no,$(FOLLOW)),,--follow) \
		$(if $(TAIL),--tail $(TAIL),) $(SERVICE)

# --- test: never mode-switched, never bind-mounted -----------------------
test-unit:                        # hermetic; in a container, no network
	docker run --rm --network none --env-file .env \
		orders-api:test pytest tests/unit $(if $(PATTERN),-k $(PATTERN),)

test-integration:                 # container on the infra network; assumes
                                  # infra is up and migrated
	$(INFRA) run --rm --no-deps api-test \
		pytest tests/integration $(if $(PATTERN),-k $(PATTERN),)

test: test-unit test-integration  # thin composition, in that order

# --- gates: own targets, containerized, nothing running ------------------
lint:
	docker run --rm --network none orders-api:test ruff check .

typecheck:
	docker run --rm --network none orders-api:test mypy src

scan:                             # pinned tool image, not a host install
	docker run --rm -v $(PWD):/src:ro aquasec/trivy:0.54.1 fs /src

# --- developer tooling: a target per command, never a host invocation ----
deps:                             # resolve/update the lockfile in-image
	docker run --rm -v $(PWD):/app orders-api:test pip-compile requirements.in

db-console:                       # assumes infra is up
	$(INFRA) exec postgres \
		sh -c 'psql -U "$$POSTGRES_USER" "$$POSTGRES_DB"'

# --- convenience (thin composition, correct order) -----------------------
up: build-infra build-app start-infra start-app
down: stop-app stop-infra

# --- destructive: explicit, never a dependency ---------------------------
reset-infra:                      # DESTROYS local database and cache data
	$(INFRA) down -v

migrate-down:                     # DESTROYS what the rolled-back migrations
                                  # added; local only. STEPS=n, default 1
	$(APP) run --rm --no-deps api ./bin/migrate down $(or $(STEPS),1)
```
