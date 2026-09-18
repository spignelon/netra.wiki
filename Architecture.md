# Architecture

## Tech stack

- **Backend:** Go 1.26, standard-library `net/http` (pattern-based `ServeMux`, Go 1.22+ syntax
  like `"GET /s/{slug}"`), no web framework.
- **Database:** SQLite via the pure-Go `modernc.org/sqlite` driver — no cgo, single static
  binary. Schema is managed by real, versioned migrations
  (`github.com/pressly/goose/v3`, SQL files under `internal/db/migrations/`, embedded via
  `//go:embed`), applied automatically on every startup — no separate migrate command to run
  before/alongside the app. See [Database Migrations](Database-Migrations) for how upgrades
  (including from any pre-migration-framework install) are handled safely.
- **Frontend:** server-rendered `html/template` pages + vanilla JS. Chart.js (dashboard graphs)
  and Leaflet (link-detail map) are vendored locally under `web/static/` — no CDN dependency at
  runtime except OpenStreetMap map tiles themselves.
- **GeoIP enrichment:** [ip-api.com](https://ip-api.com) free JSON API, in-memory TTL-cached,
  toggleable in Settings.
- **Live-proxy clone engine:** a Service Worker (`web/static/mirror-sw.js`) for network-level
  resource interception, plus `golang.org/x/net/html` for the older server-side rewriting
  fallback path. See [Live-Proxy Clone Engine](Live-Proxy-Clone-Engine).
- **QR codes:** `github.com/skip2/go-qrcode`, generated server-side, no external service.
- **Webhooks:** plain `net/http` POSTs to a self-hosted ntfy or Gotify server — no vendored
  client library.

Everything (templates + static assets, including the conceal-mode Nextcloud assets) is
embedded into the binary with `//go:embed`, so the Docker image is a single self-contained
executable plus its SQLite data volume.

## Package layout (`internal/`)

- **`app`** — wires the full HTTP route table (`NewMux`) into a single `http.Handler`. Both
  `cmd/netra/main.go` and the end-to-end test suite build from this exact function, so they
  can never drift into two different route tables.
- **`config`** — env-var loading. Generates an ephemeral session key with a warning if
  `SESSION_SECRET` is unset.
- **`db`** — the sqlite wrapper (`db.DB`, embedding `*sql.DB`). All queries live in
  `queries.go` as methods on `*DB`.
- **`models`** — plain structs (`Link`, `Event`, `Admin`, `Session`) plus `LinkConfig`, which
  is JSON-serialized into the `links.config` column and whose shape varies by link type.
- **`auth`** — bcrypt password hashing, opaque-token sessions stored server-side (not
  JWT/signed cookies), and a CSRF cookie/form-token pair checked on every state-changing admin
  request.
- **`geoip`** — the ip-api.com client with its in-memory TTL cache; skips private/loopback IPs.
- **`uaparse`** — wraps `github.com/mssola/user_agent` into a simplified device/OS/browser
  struct.
- **`mirror`** — the live-proxy clone engine (see its own wiki page).
- **`notify`** — ntfy/Gotify webhook client, always fired `go func() { ... }` fire-and-forget
  from the request path — a capture route never blocks on an outbound webhook call.
- **`handlers`** — `public.go` (unauthenticated capture routes), `admin.go`
  (dashboard/CRUD/CSV, all behind `auth.Manager.RequireAuth`), `render.go` (shared `Handler`
  struct, template funcs, `clientIP()`, and the `internalError()` logging helper).

## A few notable implementation details

- **Error handling:** every handler goes through `internalError(w, context, err)`, which logs
  the real error server-side (visible via `docker logs`) before returning a generic 500 — a
  past bug shipped because some handlers called `http.Error` directly on a DB error without
  logging it, making the actual cause invisible in production.
- **SQLite driver quirk:** `modernc.org/sqlite` auto-converts a plain `DATETIME` column to
  `time.Time` on scan, but loses that inference across aggregate expressions (e.g. `MAX(e.ts)`
  in the "last activity" query). The established fix: scan aggregated timestamps as a nullable
  string and parse manually (`parseSQLiteTime()`).
- **Real client IP resolution:** `clientIP()` only trusts `X-Forwarded-For`/`X-Real-IP` when
  `TRUST_PROXY` is enabled; otherwise it uses `r.RemoteAddr`. Enabling `TRUST_PROXY` without an
  actual trusted reverse proxy in front lets visitors spoof their own logged IP.
