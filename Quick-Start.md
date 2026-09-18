# Quick Start

## Docker — prebuilt image from GHCR (recommended)

Pulls a ready-built image instead of compiling Go locally — the difference that matters on a
weak/shared-CPU VPS, where `docker compose up --build` can otherwise peg the whole machine for
the duration of the build. No repo clone needed either:

```bash
curl -O https://raw.githubusercontent.com/spignelon/netra/main/docker-compose.ghcr.yml
SESSION_SECRET=$(openssl rand -hex 32) BASE_URL=http://YOUR_HOST:8080 \
  docker compose -f docker-compose.ghcr.yml up -d
```

No `.env` file required for this — every variable can be passed inline as shown above (or
shell-exported, or put in a `.env` file next to `docker-compose.ghcr.yml` if you prefer that;
inline/shell-exported values always win over a `.env` file's value for the same variable, see
[Configuration reference](#configuration-reference) below).

**Which image tag you get** (`docker-compose.ghcr.yml`'s `NETRA_TAG`, default `latest`):

| Tag | Built from | When to use |
|---|---|---|
| `latest` (default) | The current tagged release | Normal use — this is what most people should run. |
| `vX.Y.Z` | A specific release, e.g. `v1.3.0` | Pin an exact version for reproducibility. |
| `edge` | Every push to `main` | Testing the newest changes ahead of a release. **Not guaranteed stable** — main can move faster than releases are cut. |

Switch tags with `NETRA_TAG=edge docker compose -f docker-compose.ghcr.yml up -d` (or `NETRA_TAG=v1.3.0` for a pin). All three tags are published automatically by
[GitHub Actions](https://github.com/spignelon/netra/actions) on every push/release — see
[GHCR Image Publishing](GHCR-Image-Publishing) for exactly how.

## Docker — build from source

```bash
git clone https://github.com/spignelon/netra.git && cd netra
cp .env.example .env
# edit .env — at minimum set BASE_URL and SESSION_SECRET:
#   openssl rand -hex 32   (paste the output as SESSION_SECRET)

docker compose up -d --build
```

Visit `BASE_URL` (e.g. `http://localhost:8080`) — you'll land on `/setup` to create the one
admin account. After that, log in at `/login` and you're on the dashboard.

Data (the SQLite database and any uploaded pixel images) persists in the `netra_data` Docker
named volume, so `docker compose down` / `up` won't lose anything (same for the GHCR path
above). If you'd rather have the database file directly accessible on the host, edit
`docker-compose.yml` to bind-mount a local folder instead (`./data:/data`) — make sure that
folder is writable by UID 100 (the container's non-root `netra` user), e.g.
`mkdir -p data && chown 100:101 data`.

## Running without Docker

```bash
go build -o netra ./cmd/netra
SESSION_SECRET=$(openssl rand -hex 32) BASE_URL=http://localhost:8080 ./netra
```

Requires Go 1.26+. The sqlite driver is pure Go (`modernc.org/sqlite`), so no cgo/gcc toolchain
is needed — this also means Netra builds and runs unmodified on **[Termux on Android](Termux)**.

## Exposing a local instance publicly without a VPS

For quick testing/demos, **[ngrok](Ngrok-Tunnel)** gives a local instance (Docker or bare
binary) a public HTTPS URL in one command — no domain, no reverse proxy config. Not a
substitute for [VPS Deployment](VPS-Deployment) for a real engagement, but useful for a fast
end-to-end test of a capture link from an actual phone/browser.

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
