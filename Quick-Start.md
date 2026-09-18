# Quick Start

## Docker — prebuilt image from GHCR (recommended)

Pulls a ready-built image instead of compiling Go locally — the difference that matters on a
weak/shared-CPU VPS, where building from source can otherwise peg the whole machine for the
duration of the build. No repo clone needed:

```bash
docker run -d --name netra -p 8080:8080 \
  -e BASE_URL=http://YOUR_HOST:8080 \
  -e SESSION_SECRET=$(openssl rand -hex 32) \
  -v netra_data:/data \
  ghcr.io/spignelon/netra:latest
```

Add `-e TRUST_PROXY=true`/`-e COOKIE_SECURE=true` the same way once behind a reverse proxy — see
[Configuration reference](#configuration-reference) below for the full variable list.

**Which image tag you get**:

| Tag | Built from | When to use |
|---|---|---|
| `latest` (default) | The current tagged release | Normal use — this is what most people should run. |
| `vX.Y.Z` | A specific release, e.g. `v1.3.0` | Pin an exact version for reproducibility. |
| `edge` | Every push to `main` | Testing the newest changes ahead of a release. **Not guaranteed stable** — main can move faster than releases are cut. |

Swap the tag at the end of the image name (`ghcr.io/spignelon/netra:edge`, `:v1.3.0`, ...) to
pick a different one. All three are published automatically by
[GitHub Actions](https://github.com/spignelon/netra/actions) on every push/release — see
[GHCR Image Publishing](GHCR-Image-Publishing) for exactly how.

## Docker — clone the repo and use `docker-compose.yml`

The same file works for both the prebuilt image and building from source — it declares both
`image: ghcr.io/spignelon/netra:latest` and `build: .`, so which one actually runs depends only
on whether you pass `--build`:

```bash
git clone https://github.com/spignelon/netra.git && cd netra
cp .env.example .env
# edit .env — at minimum set BASE_URL and SESSION_SECRET:
#   openssl rand -hex 32   (paste the output as SESSION_SECRET)

docker compose up -d          # pulls the prebuilt ghcr.io/spignelon/netra:latest image
# docker compose up -d --build   # or: build from this checkout's source instead
```

Visit `BASE_URL` (e.g. `http://localhost:8080`) — you'll land on `/setup` to create the one
admin account. After that, log in at `/login` and you're on the dashboard.

Data (the SQLite database and any uploaded pixel images) persists in the `netra_data` Docker
named volume (or the volume named in the `docker run` command above), so `docker compose down` /
`up` won't lose anything. If you'd rather have the database file directly accessible on the
host, edit `docker-compose.yml` to bind-mount a local folder instead (`./data:/data`) — make
sure that folder is writable by UID 100 (the container's non-root `netra` user), e.g.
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
