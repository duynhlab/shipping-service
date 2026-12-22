# AGENTS.md

`shipping-service` owns one shipment per order, its tracking number and status,
and the static quote rate table used to calculate checkout totals. Orders
belong to `order-service` and payments to `payment-service`. This service has
no carrier integration and never persists the customer address accepted on a
create request. It dials no other service. This file holds what is true of this
repository; the shared Go rules live in the
[duynhlab plugin](https://github.com/duynhlab/skills) (`go-*` skills).

## Contract

- **Canonical contract:** [`homelab/docs/api/shipping.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/shipping.md);
  shared rules in [`api.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/api.md).
- This repository implements the contract and does not define it. When the two
  disagree, classify the mismatch with
  [Resolving a mismatch](https://github.com/duynhlab/homelab/blob/main/docs/api/README.md#resolving-a-mismatch)
  before changing either side. An implementation that violates the intended
  contract blocks the release tag.
- The contract and this code change together, in one change set or a PR pair;
  designed but undeployed behaviour is marked `Planned` in the contract.
- No route, RPC, payload or error inventory belongs here. Manifests, gateway
  routing, NetworkPolicy and database topology live in
  [homelab](https://github.com/duynhlab/homelab).

## Build, test, lint

CI (`go-check`) runs build, test, and lint on every PR.

```bash
go build ./...
go vet ./...
go test -race ./...
go test -tags=integration ./internal/core/repository/...   # needs Docker (testcontainers)
golangci-lint run
```

`golangci-lint` uses v2+ with 60+ linters in `.golangci.yml`. For logic
tests, see `internal/logic/v1/service_test.go`.

For a local coverage profile, run `go test -race -coverprofile=coverage.out ./...`.

Sonar new-code coverage must be ≥80%. The shared Sonar workflow excludes
`**/cmd/**`, `**/internal/core/database.go`, `**/db/migrations/**` and mocks;
repository code counts through the merged integration coverage, so a new
repository method needs an integration test.

To build against an unreleased `pkg`, add one commented `replace` line per
`pkg` module, as the trailer in `go.mod` shows.

## Architecture

Three layers, dependencies one way: transport (`internal/web/v1/` for public
HTTP tracking and estimates, `internal/grpc/v1/` for east-west calls) → logic
(`internal/logic/v1/`, including the quote rate table) → core (`internal/core/`
for the domain model, repository interface and Postgres implementation over
`shipments`).

Both transports always run. The init container reuses the app image with
`args: ["migrate"]`. The `seed` subcommand loads development-only demo data.

## Invariants

Rules an implementer can violate at the keyboard.

- **Two money models, and they must never be mixed.** The **quote** is `int64`
  minor units. The **estimate** is `float64` dollars. They share no code path, and
  the estimate is an authority for nothing — it exists for display. Reusing one's
  arithmetic in the other silently changes what a customer is charged.
- **Idempotency lives in SQL, not the handler.** Creating a shipment is an upsert
  whose conflict branch is a no-op touch that still `RETURN`s the row, so a
  concurrent duplicate gets the existing shipment atomically. Replacing it with a
  select-then-insert reintroduces the race the unique constraint exists to close.
- **Compensation must succeed when there is nothing to cancel.** Cancelling a
  shipment that does not exist, or is already cancelled, affects zero rows and is
  still a success. A saga retries compensation; making it an error turns a
  successful rollback into a stuck workflow.
- **A missing shipment is not a gRPC error.** East-west, absence is an empty
  response; over HTTP the same absence is a 404. Do not "fix" the gRPC side into
  a `NotFound` status — a caller distinguishing absent from broken depends on it.
- **A non-numeric order id is rejected before Postgres.** Letting it reach the
  database raises a cast error, which surfaces as an internal failure rather than
  the clean "not found" or invalid-argument the caller should see.
- **`seed` is development-only** and refuses to run in production. It is invoked
  explicitly — never from `migrate` or the serve path — and it must not use
  golang-migrate: seeds are idempotent statements and must not share the
  `schema_migrations` version table.
- **Pooler-safe database settings live in `pkg/dbx`, not here.** Simple protocol
  and disabled statement caches are required by the pooler. The seed path
  re-asserts the execution mode explicitly because it runs multi-statement files.
  One DSN serves both the app and migrations; pool sizing is applied to the
  parsed config, never to the DSN, because the driver migrations use rejects
  `pool_*` parameters.
- **Graceful-shutdown ordering is load-bearing:** flag not-ready → readiness drain
  delay → HTTP shutdown → gRPC `GracefulStop` → pool close → OTel shutdown last,
  so pending spans, metrics and logs still flush.
- **Metric labels are bounded; no ids.** No order ids, no tracking numbers, no
  free-form text. An idempotent replay is deliberately counted as a success, and
  infrastructure failures are deliberately excluded from the lookup counter.
- **Probe suppression is one contract across logs and traces.** Successful
  `/health` and `/ready` requests are excluded from spans *and* access logs
  through the same skip list; a **failing** probe is still recorded. 4xx logs at
  warn, 5xx at error, and a trace id is only claimed when the span really has one.

## Repository map

- `cmd/main.go` — wiring, subcommand dispatch, HTTP + gRPC bootstrap, graceful shutdown
- `config/config.go` — env config, `Validate()`, `BuildDSN()`
- `db/migrations/` — forward-only golang-migrate SQL, embedded
- `db/seed/` — development-only demo seed, embedded
- `internal/web/v1/` — HTTP adapter
- `internal/grpc/v1/` — gRPC adapter and proto mapping
- `internal/logic/v1/` — service rules, the quote rate table, sentinel errors, metrics
- `internal/core/` — database wiring, domain model, repository interface and Postgres implementation
- `middleware/` — tracing and logging only

## Gotchas

- Migrations run against the direct database host, never the pooler — DDL through
  a transaction pooler is unsafe.

## Contribution workflow

- **Integrate on `dev`.** Branch from `dev`, open the PR into `dev`, and
  squash-merge it once CI is green. `main` only takes release promotions
  ([branching and release](https://github.com/duynhlab/homelab/blob/main/docs/platform/ci-cd/branching-and-release.md)).
  Never push to `dev` or `main` directly.
- **One logical change per PR.** Branch names are `<type>/<short-desc>`
  with a prefix CI accepts: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`,
  `perf/`, `test/`, `ci/`, `build/`.
- **Commits follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)**
  with the `@commitlint/config-conventional` types: `build`, `chore`, `ci`,
  `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`.
  The header is `type(scope): description`: an optional scope, a lower-case
  imperative description, no trailing period, at most 72 characters. Mark a
  breaking change with `!` after the type or scope. The body explains what
  and why, wrapped at 72 characters.
- **Author every commit** as
  `duynhne <108656040+duynhne@users.noreply.github.com>` (pass `--author`;
  agent machines default to the bot) and end the message with exactly one
  trailer, `Co-Authored-By: duynhbot <bot@duynh.me>`. No other attribution
  trailer, issue reference or `@`-mention goes in a commit; put issue links
  in the PR description.
- Agents with the [duynhlab plugin](https://github.com/duynhlab/skills)
  follow its `git-pr` skill and Ship runbook for the rest.
