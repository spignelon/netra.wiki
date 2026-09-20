# Netra Wiki

Netra is a self-hosted IP address, device, and location intelligence toolkit for
**authorized** security assessments — OSINT gathering, phishing-simulation exercises, and
physical/remote audit engagements. See the main [README](https://github.com/spignelon/netra#readme)
for the quick-start and the usage disclaimer — **read the disclaimer before deploying this.**

It's lightweight by design: a single static Go binary, no cgo/JVM/Node runtime, ~23 MB Docker
image, and the container idles around ~24 MB of RAM.

This wiki covers everything that doesn't belong in a project landing page: how the pieces fit
together, the live-proxy clone engine's internals, conceal mode's design, deployment on a real
VPS, and the limitations that are inherent to the architecture (not bugs waiting to be fixed).

## Index

| Page | What's in it |
|---|---|
| **[Quick Start](Quick-Start)** | Docker, running without Docker, and the full environment-variable reference. |
| **[VPS Deployment](VPS-Deployment)** | Hosting behind nginx or Caddy on a real VPS, with TLS — full configs for both. |
| **[ngrok Tunnel](Ngrok-Tunnel)** | Exposing a local instance with a public HTTPS URL for testing/demos — no domain or VPS needed. |
| **[Termux (Android)](Termux)** | Building and running Netra directly on a phone, no root required. |
| **[Admin Dashboard Guide](Admin-Dashboard-Guide)** | Navigating the admin surface: Dashboard, Links, Events, Settings, and which rows/elements are clickable. |
| **[Link Types](Link-Types)** | The four capture-link types in detail: redirect, pixel, GPS decoy, and Clone/Preview. |
| **[Live-Proxy Clone Engine](Live-Proxy-Clone-Engine)** | How Clone/Preview and GPS-decoy clone pages work: the Service Worker mechanism, the SSRF guard, why it's built this way. |
| **[Conceal Mode](Conceal-Mode)** | Disguising the admin surface as a Nextcloud instance: what it does and doesn't protect against. |
| **[Known Limitations](Known-Limitations)** | Things that don't work, by design, and why. |
| **[Architecture](Architecture)** | Package layout and tech stack. |
| **[Database Migrations](Database-Migrations)** | The versioned migration system, how existing installs upgrade safely, and how to add a schema change. |
| **[GHCR Image Publishing](GHCR-Image-Publishing)** | How the `latest`/`edge`/`vX.Y.Z` Docker images get built and published automatically. |
| **[Testing](Testing)** | The end-to-end test suite, and how to run it. |

## At a glance

| Type | Route | Use case |
|---|---|---|
| Redirect / shortener | `/s/{slug}` | Logs the visitor, then redirects to a real URL. |
| Tracking pixel | `/i/{slug}.png` | Logs when an embedded image loads. |
| GPS decoy page | `/g/{slug}` | Requests browser geolocation, optionally live-proxying a real page. |
| Cloned / preview link | `/p/{slug}` | Live-proxies a real destination directly, OG tags intact. |

Same category as Grabify, IPLogger, GoPhish, and Canarytokens — built for people who already
run these kinds of engagements professionally and want a self-hosted alternative they control.
