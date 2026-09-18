# Database Migrations

Netra's schema is managed by versioned, ordered SQL migrations, applied automatically every
time the app starts — no separate `migrate up`/`alembic upgrade head` step to remember, and
nothing to wire into `docker-compose.yml`. This page covers how it works, how upgrades from
older installs are handled, and how to add a schema change yourself.

## How it works

`internal/db/migrations/*.sql` holds one file per schema change, each in
[goose](https://github.com/pressly/goose)'s SQL migration format (`-- +goose Up` / `-- +goose
Down` sections), embedded into the binary with `//go:embed` — same pattern as templates and
static assets. `db.Open()` (`internal/db/db.go`) opens the sqlite connection and immediately
hands it to a `goose.Provider`, which applies every migration not yet recorded as run, in order,
before the app serves a single request.

**goose was chosen specifically because its `Provider` API takes an already-opened `*sql.DB`
and doesn't care what driver name it's registered under.** Most Go migration tools (including
goose's own CLI and golang-migrate's database drivers) assume a specific driver — usually the
cgo-based `mattn/go-sqlite3` for SQLite — which would have reintroduced a cgo dependency this
project deliberately avoids (`modernc.org/sqlite` is pure Go so the binary stays a static,
cgo-free single executable). Using `goose.NewProvider(goose.DialectSQLite3, existingDB, fsys)`
gets goose's migration *tracking and ordering* logic without caring that the connection came
from `modernc.org/sqlite` instead. Verified directly: pulling in `goose/v3` added zero
cgo-related transitive dependencies (checked its resulting `go.sum`).

Applied migrations are tracked in a `goose_db_version` table that goose creates and manages
itself — nothing else in the codebase touches it directly.

## Upgrading an existing (pre-migration-framework) install

Every Netra install that predates this system has a database created by the old approach: a
single `schema.sql` executed with `CREATE TABLE IF NOT EXISTS` for every table, with no version
tracking at all. `internal/db/migrations/00001_baseline.sql` — the first real migration — is
**deliberately written as the exact same `CREATE TABLE IF NOT EXISTS` statements**, for exactly
one reason: run against a database that already has those tables (any existing install), it's a
complete no-op; run against a brand-new empty database, it creates everything. Either way, goose
then records migration 1 as applied, and every install — new or years old — ends up at the same
known baseline with no manual intervention, no data touched, and no separate "run this once"
step for the admin to remember.

This was verified against **real production-shaped data**, not just a synthetic test: a copy of
an actual running instance's data volume (1 admin account, 6 links, 49 events, 30 sessions, 14
settings rows, no `goose_db_version` table) was started with the new migration-enabled binary.
Result — clean startup, every row count identical before and after, and a pre-existing redirect
link kept logging new events normally post-upgrade. `internal/db/migrate_test.go` has the
automated version of this same scenario (`TestOpen_UpgradesExistingPreMigrationDatabase`), plus:

- `TestOpen_FreshDatabase` — a brand-new install gets the full schema and lands at version 1.
- `TestOpen_IdempotentAcrossRestarts` — starting the app repeatedly against the same file never
  re-applies or duplicate-records a migration (the ordinary "restart the container" case).
- `TestMigrate_FutureMigrationsApplyGoingForward` — a synthetic two-migration scenario (a table,
  then an `ALTER TABLE ... ADD COLUMN` on top of it) proving that a *second* migration applies
  correctly both to a fresh database and to one already sitting at version 1 — i.e. that the
  "new changes also auto-migrate going forward" behavior actually works, not just the one-time
  bootstrap.

Run all of them with `go test ./internal/db/...` (they're also covered by the top-level
`go test ./...`).

## Adding a schema change

1. Add a new file: `internal/db/migrations/00002_description.sql` (next sequence number,
   goose's `-- +goose Up` / `-- +goose Down` format). **Never edit `00001_baseline.sql` or any
   other migration that's already shipped** — once a migration has been released, treat it as
   immutable and add a new one on top, the same rule as any other migration tool (Alembic,
   golang-migrate, Rails).
2. That's it — `Open()` picks up anything pending on the very next startup. There's no build
   step, no Docker Compose change, no CLI command to run before `docker compose up`.

**You may not need a migration at all.** Most link-level feature work only needs new fields on
`models.LinkConfig`, which is JSON-serialized into the `links.config` `TEXT` column — new struct
fields just start showing up in the JSON, no schema change required. A real migration is only
needed for a genuinely new table/index, or a new fixed column on `events`/`links`/`admin`/etc.
(SQLite's `ALTER TABLE ... ADD COLUMN` works fine inside a goose migration for that case — see
the pattern in `TestMigrate_FutureMigrationsApplyGoingForward`).
