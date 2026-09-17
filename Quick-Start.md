# Quick Start

## Docker (recommended)

```bash
git clone https://github.com/spignelon/ipgrab.git && cd ipgrab
cp .env.example .env
# edit .env — at minimum set BASE_URL and SESSION_SECRET:
#   openssl rand -hex 32   (paste the output as SESSION_SECRET)

docker compose up -d --build
```

Visit `BASE_URL` (e.g. `http://localhost:8080`) — you'll land on `/setup` to create the one
admin account. After that, log in at `/login` and you're on the dashboard.

Data (the SQLite database and any uploaded pixel images) persists in the `ipgrab_data` Docker
named volume, so `docker compose down` / `up` won't lose anything. If you'd rather have the
database file directly accessible on the host, edit `docker-compose.yml` to bind-mount a local
folder instead (`./data:/data`) — make sure that folder is writable by UID 100 (the
container's non-root `ipgrab` user), e.g. `mkdir -p data && chown 100:101 data`.

## Running without Docker

```bash
go build -o ipgrab ./cmd/ipgrab
SESSION_SECRET=$(openssl rand -hex 32) BASE_URL=http://localhost:8080 ./ipgrab
```

Requires Go 1.26+. The sqlite driver is pure Go (`modernc.org/sqlite`), so no cgo/gcc toolchain
is needed.

## Running behind a reverse proxy / on the public internet

- Put a real reverse proxy (nginx, Caddy, Traefik) in front and terminate TLS there.
- Set `BASE_URL` to your real HTTPS domain so generated links are correct.
- Set `TRUST_PROXY=true` **only if** that proxy is the sole way to reach the container —
  otherwise visitors can spoof `X-Forwarded-For` and fake their own IP in your logs.
- Set `COOKIE_SECURE=true` once you're serving over HTTPS.
- The live-proxy clone engine's Service Worker (see
  [Live-Proxy Clone Engine](Live-Proxy-Clone-Engine)) requires a secure context — HTTPS, or
  `localhost` for local testing. Over plain HTTP on a real domain, cloned pages fall back to
  the older server-side-rewriting path automatically (`?direct=1`), which still works but has
  the hydration limitations described on that page.

## Configuration reference

| Variable | Default | Description |
|---|---|---|
| `PORT` | `8080` | TCP port to listen on. |
| `BASE_URL` | `http://localhost:$PORT` | Public base URL used to render shareable links. |
| `DATA_DIR` | `./data` | Directory for the SQLite DB and uploaded pixel images. |
| `SESSION_SECRET` | *(random, ephemeral)* | Secret for signing sessions — **set this in production**, or you'll be logged out on every restart. |
| `TRUST_PROXY` | `false` | Honour `X-Forwarded-For`/`X-Real-IP`. Only enable behind a trusted proxy. |
| `COOKIE_SECURE` | `false` | Mark the session cookie `Secure`. Enable once serving over HTTPS. |
