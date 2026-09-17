# Link Types

Every link has a `Type` and a JSON `Config` blob whose fields are interpreted differently per
type (see `models.LinkConfig` and `internal/handlers/public.go` in the source). All four public
capture routes funnel through a shared `capture()` helper that resolves the real client IP,
runs the GeoIP lookup (if enabled), parses the User-Agent, and inserts an event row. Hitting a
slug through the wrong route type, or a disabled/expired link, returns 404.

## Redirect / shortener — `GET /s/{slug}`

The simplest type: logs a `click` event, then issues a 302 redirect to `Config.Destination`.
Looks like any other shortened link.

## Tracking pixel — `GET /i/{slug}.png`

Logs a `pixel_open` event, then serves either a hardcoded transparent 1×1 PNG or an uploaded
custom image (`Config.ImagePath`, stored under `DATA_DIR/uploads/`). Embed in an HTML email or
document: `<img src="..." width="1" height="1" alt="">`.

**Reliability caveat:** email tracking pixels are increasingly unreliable. Gmail proxies remote
images through Google's own servers, and Apple Mail Privacy Protection pre-fetches every image
regardless of whether the recipient opens the email — so a pixel often logs the *mail
provider's* IP, not the recipient's. Redirect and Clone/Preview links are far more reliable
signal sources for anything IP/device-fingerprint sensitive.

## GPS decoy page — `GET /g/{slug}` + `POST /g/{slug}/loc`

Renders a themed landing page (a "cute cat pictures" gallery or a generic loading spinner) that
requests the visitor's browser geolocation via the Geolocation API. The initial `GET` logs a
`view` event and returns an event ID embedded in the page's inline JS; that script then POSTs
coordinates back to `/g/{slug}/loc`, which attaches them to the *same* event row (not a new
one) via `AttachGPS`.

If they accept the permission prompt, precise latitude/longitude/accuracy get logged. If they
decline, you still get IP-based geolocation and device fingerprinting from the initial `view`
event — just not precise GPS. This is a hard browser/OS requirement and cannot be bypassed.

**Optional live-proxy clone:** instead of the built-in theme, a GPS decoy link can set a
"Clone page URL" — a real page gets live-proxied (see
[Live-Proxy Clone Engine](Live-Proxy-Clone-Engine)) with the same geolocation-capture script
injected into it, so the decoy looks like a real, specific page rather than a generic theme.

## Cloned / preview link — `GET /p/{slug}` (+ `/view`)

**Live-proxies** a real destination page — served directly (not a redirect, not a "click to
continue" card), with its own `<title>`/`<meta description>`/Open Graph tags intact, so the
link unfurls identically to the original in chat apps (WhatsApp, Telegram, Slack, etc.) and
opening it shows the real page rendered live. Nothing from the target is downloaded or stored;
every request re-fetches it. See [Live-Proxy Clone Engine](Live-Proxy-Clone-Engine) for exactly
how this works and its SSRF protections.

If no destination is configured yet (or the live fetch fails), it falls back to a static
preview card instead of a bare error.

## Link expiration (all types)

Any link can have an expiry date/time and/or a max-click count. Once reached, the link 404s
for visitors exactly like a disabled link, and — if a webhook is configured — fires a one-time
"link expired" notification (guaranteed to fire only once, even across repeated post-expiry
visits, via a persisted `ExpiredNotified` flag).

## Untitled links

A link created without a label displays as `#<id>` everywhere in the dashboard instead of a
blank "(untitled)" — makes it easy to reference a specific link in conversation even before
you've bothered to label it.
