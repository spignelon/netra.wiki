# Exposing Netra with ngrok

ngrok gives Netra a public HTTPS URL without a domain, a VPS, or any port-forwarding — useful
for testing a real capture link on a phone over cellular data, demoing the dashboard, or
running a short-lived phishing-simulation exercise without standing up infrastructure. This
page's steps were verified directly against a running instance: full `/setup` → login →
create-link → visit-link → event-logged flow through an ngrok HTTPS tunnel with
`TRUST_PROXY=true`.

**This is a convenience path for testing/demos, not a substitute for the
[VPS Deployment](VPS-Deployment) page for a real engagement** — see the caveats at the bottom
before using it for anything that matters.

## Why HTTPS matters here specifically

The [live-proxy clone engine](Live-Proxy-Clone-Engine) (`Clone/Preview` and GPS-decoy clone
links) registers a Service Worker, which browsers only allow in a secure context — HTTPS, or
`localhost`. ngrok's free tier terminates TLS for you and hands back an `https://` URL, so
Clone/Preview links work over an ngrok tunnel exactly as they would behind a real reverse proxy
— no `?direct=1` fallback needed.

## Setup

**1. Know your ngrok URL *before* starting Netra.** `BASE_URL` is read once at process startup
and baked into every generated link/QR code/share URL — there's no way to change it without a
restart, so get the tunnel's URL first.

```bash
ngrok http 8080
```

Note the `https://xxxxxxxx.ngrok-free.dev` (or `.ngrok.io`) forwarding URL ngrok prints. Keep
this terminal running — closing it kills the tunnel and, with it, Netra's public reachability.

**2. Start Netra with `BASE_URL` set to that exact URL:**

```bash
SESSION_SECRET=$(openssl rand -hex 32) \
BASE_URL=https://xxxxxxxx.ngrok-free.dev \
TRUST_PROXY=true \
COOKIE_SECURE=true \
DATA_DIR=./data \
./netra
```

Or with Docker (edit `.env`, then `docker compose up -d --build`):

```bash
BASE_URL=https://xxxxxxxx.ngrok-free.dev
TRUST_PROXY=true
COOKIE_SECURE=true
SESSION_SECRET=...   # openssl rand -hex 32
```

- **`TRUST_PROXY=true`** is safe here because ngrok's tunnel is the only way to reach Netra
  from the internet — it's what makes Netra log the visitor's real IP (from the
  `X-Forwarded-For` header ngrok sets) instead of ngrok's own edge IP. Verified: creating a
  redirect link and visiting it through the tunnel logged the actual originating public IP,
  correctly geolocated, in the events table — not `127.0.0.1` or an ngrok-internal address.
- **`COOKIE_SECURE=true`** — the admin session cookie only over the ngrok HTTPS URL. Verified:
  `/setup`, session-cookie issuance, and `/admin` auth all worked end-to-end through the tunnel
  with this set.

**3. Visit the ngrok URL** and complete `/setup` as usual.

## Restarting the tunnel

ngrok's free tier assigns a **new random subdomain every time you restart it** (unless you've
reserved a static domain on your ngrok account). If the tunnel restarts, its URL changes —
you must restart Netra with the new `BASE_URL` too, or every previously generated share link/QR
code will point at a dead URL. A free ngrok account can reserve one static domain
(`ngrok http --domain=your-reserved-name.ngrok-free.app 8080`), which avoids this entirely for
repeat use.

## Caveats — read before using this for a real engagement

- **ngrok's free-tier interstitial**: first-time visitors on the free plan may see an ngrok
  "visit site" warning page before reaching Netra, unless the request carries the
  `ngrok-skip-browser-warning` header (browsers don't send this by default) or you're on a paid
  plan. For a phishing-simulation link, that extra ngrok-branded interstitial is a dead
  giveaway to a target — don't use a free-tier ngrok URL for anything where the target seeing
  "ngrok" before your page defeats the point.
- **`*.ngrok-free.dev`/`*.ngrok.io` domains are widely fingerprinted** by mail gateways, URL
  scanners, and security-aware users precisely because they're a well-known tunneling service —
  expect a much higher chance of a link being flagged, sandboxed, or visibly suspicious compared
  to a real domain. Fine for an internal test where the recipient already knows what's
  happening; a poor choice for anything meant to look legitimate.
- **The tunnel is only up while `ngrok` keeps running** on your machine — no `ngrok`, no
  Netra reachability, unlike a VPS which stays up independently of your laptop.
- For an actual authorized engagement where the link needs to hold up under scrutiny or survive
  longer than a demo session, use [VPS Deployment](VPS-Deployment) with a real domain and
  nginx/Caddy instead.
