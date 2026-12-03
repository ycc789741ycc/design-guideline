# Testing Strategy

> **Applies to:** all repositories

The two test tiers every repository has, how a test is placed in a tier, what "done" means, and how
much coverage each risk tier needs. When AI tools generate a meaningful share of code, tests become
the primary mechanism for verifying correctness at scale: a human reviewing a large AI-generated
diff line by line doesn't scale, but a human confirming the tests assert the right behavior does.

## Rules

### Two tiers, run through `make`
Every repository runs its tests through two `make` targets, and only those two. They are part of the
standard `make` interface ([../command/targets.md](../command/targets.md)), so the commands a
developer types locally are the ones CI invokes, and a green pipeline and a green checkout mean the
same thing.

| Target | Needs | Contains |
|---|---|---|
| `make test-unit` | Nothing running | Pure logic: domain rules, calculations, validation, mapping, error paths. Dependencies are substituted at the boundary. |
| `make test-integration` | Infra up and migrated | Anything crossing a real boundary: repository/query code against the real datastore, cache and broker behavior, the app's own HTTP surface, migrations applying cleanly. |

- **MUST** run both tiers **inside a container** built from the app image: `test-unit` with no
  network and nothing attached, `test-integration` on the compose network beside the containerized
  infra. The host needs the container runtime and `make`, not a matching interpreter, database
  client, or test runner (see [../command/containers.md](../command/containers.md)).
- **MUST** decide a test's tier by what it *needs*, not by where its file lives or how slow it is.
  A "unit" test that reaches a database is an integration test in the wrong target, and it fails
  the moment someone runs `make test-unit` on a clean checkout.
- `test-unit` is the fast gate: hermetic, no infra, no network, safe to run on every save and as
  the first CI stage. `test-integration` is the slower gate that catches what mocks cannot: SQL
  that doesn't compile, a constraint that rejects the write, a serialization mismatch.
- **MUST NOT** let either target start infra or be destructive; the invocation and cleanup rules
  are in [../command/targets.md](../command/targets.md) "Tests run through make".
- **MUST NOT** run a test suite against a shared or production datastore. Integration tests point at
  a local or ephemeral instance, configured from `.env` like everything else.
- **MUST NOT** add a parallel convention for running tests: no `run-tests.sh`, no README paragraph
  of raw `pytest`/`jest`/`go test` incantations to run on the host, no CI-only test command. If a
  suite needs a new way to be run, it becomes a variable on the existing target.

### What "done" means
A change is not done until it meets all three:
- **MUST** have tests covering the new behavior, in the right tier: `test-unit` at minimum, plus
  `test-integration` where the change crosses a boundary (DB, network, another service).
- **MUST** have both `make test-unit` and `make test-integration` passing, with no tests deleted, skipped,
  or weakened just to make CI green.
- **MUST** have tests that assert on *behavior*, not implementation detail, so they don't break on
  harmless refactors.

### Coverage by risk tier

| Tier | Examples | Expectation |
|---|---|---|
| Core / stable | auth, payments, data models | High coverage, `test-integration` coverage required, strict review |
| Standard features | most application logic | `test-unit` required, `test-integration` where boundaries are crossed |
| Experimental / volatile | feature flags, A/B variants | Lighter: smoke tests acceptable, can tighten once it stabilizes |

### Review
- **MUST** treat test quality as a first-class review criterion, not an afterthought, for the reason
  given at the top of this document.

## Examples
Anti-patterns:

- ❌ Tests that just re-implement the function under test (assert-nothing tests).
- ❌ Overuse of mocks to the point that the test no longer exercises real integration points that
  matter.
- ❌ Snapshot tests with no human ever reviewing what the snapshot actually contains.
- ❌ Integration tests parked in `test-unit`, so the fast gate needs a database; or unit-level logic
  parked in `test-integration`, so a one-line rule change costs a full infra startup to verify.
- ❌ Tests that depend on each other's leftover state, or on being run in a particular order, so a
  single target can't be re-run or narrowed.
- ❌ Suites that only pass with a host-installed toolchain, a locally installed database, or the
  working tree bind-mounted into the container: each one turns "run the tests" back into a
  per-machine setup problem.

## How it's checked
- `make test-unit` and `make test-integration`, the same targets locally and in CI.
- Review, for tier placement, behavior-level assertions and coverage by risk tier.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [../command/targets.md](../command/targets.md)
- [../command/containers.md](../command/containers.md)
- [../command/migrations.md](../command/migrations.md)
- [../coding/configuration.md](../coding/configuration.md)
