# Live-Proxy Clone Engine

Clone/Preview links (`/p/{slug}`) and GPS-decoy links with an optional "clone URL"
(`/g/{slug}`) both **live-proxy** a real destination page instead of storing or redirecting to
it. Nothing is ever downloaded to disk — every request re-fetches the target live from its
origin, so the mirrored page always reflects the current, real version.

## Why network-level interception, not HTML rewriting

An earlier version of this engine worked by parsing the fetched HTML server-side
(`golang.org/x/net/html`) and rewriting every URL-bearing attribute (`href`/`src`/`srcset`,
inline `style` `url()`, `<style>` block contents) to route back through this server, so the
visitor's browser never talked to the origin directly.

That approach has one serious flaw: it breaks **hydration** on any server-rendered-then-
hydrated framework (React, Next.js, Vue, etc.). Those frameworks ship a client-side bundle
built to expect the *exact* attribute values the server sent. Rewriting `src`/`href` so
resources route back through this server makes the DOM's actual attributes differ from what
the client bundle has baked in — React (for example) detects the mismatch and aborts
hydration for that subtree, silently, since production builds don't log this. The practical
symptom: entrance animations (Framer Motion, etc.) get stuck at their initial invisible state,
and any client-side interactivity relying on hydrated event handlers just doesn't work, even
though the static markup and styling render fine.

This was confirmed directly during development: fetching a Next.js site plainly attaches a
`__reactFiber$...` key to its DOM nodes (hydrated); the same site through the old rewriting
proxy got no React key at all on any node (hydration never ran).

**The fix** — the same technique general-purpose web proxies (e.g. CroxyProxy) use — is to
intercept at the *network* layer instead of the *markup* layer, via a **Service Worker**
(`web/static/mirror-sw.js`). The served HTML keeps every original, absolute URL completely
untouched, so a client bundle sees exactly what it expects and hydration succeeds. The Service
Worker then transparently reroutes the browser's own resource fetches — the ones that would
otherwise go straight to the real origin — through this server's relay endpoint, at the
network level, invisibly to the page's own JS.

## How a visit actually flows

1. **`GET /p/{slug}`** — logs the view event, then serves a small bounce page
   (`mirror_loader.html`) that:
   - registers the Service Worker at `/p/{slug}/sw.js?origin=<target origin>&relay=<relay path>`,
     scoped to `/p/{slug}/`;
   - waits for that specific registration's worker to reach the `activated` state (not
     `navigator.serviceWorker.ready`, which doesn't resolve for this page — see the note
     below);
   - redirects (`location.replace`) to `/p/{slug}/view?eid=<event id>`.
   - Falls back to `/p/{slug}/view?eid=...&direct=1` if Service Workers aren't supported, or if
     anything in that chain fails within a 6-second safety timeout.
2. **`GET /p/{slug}/view`** — with the worker active, serves the target's HTML completely
   unmodified except for one injected `<script>` (the fingerprint beacon) appended just before
   `</body>` via a plain byte-level string insertion — not a full parse+reserialize, so nothing
   else about the document changes. With `?direct=1`, falls back to the old rewriting behavior
   instead (see below).
3. Every resource the page's own JS or markup requests — scripts, stylesheets, fonts, images,
   `fetch`/`XHR` calls, even ones the framework's own runtime constructs dynamically — gets
   intercepted by the worker's `fetch` event handler and rerouted to `/p/{slug}/r?u=<real URL>`,
   which this server fetches (through the same SSRF guard as always) and relays back byte for
   byte.

### Why the bounce page is a separate step

A Service Worker can't intercept requests that fire *before* it finishes installing and
activating — and on a completely fresh visit, the browser starts requesting the page's
scripts/images/fonts immediately as it parses the HTML, faster than a `register()` call
resolves. Bouncing through a tiny loader page first, and only navigating to the real content
once the worker is confirmed active, guarantees every single resource on the "real" page load
gets intercepted, including the very first one.

### A subtlety: same-origin-relative requests

If the target page's own JS does `fetch("/api/x")`, that resolves against `location.origin` —
which, from the browser's perspective, is *this server*, not the real target. The worker
reconstructs the intended target as `TARGET_ORIGIN + pathname`. A related wrinkle: a reference
with no leading slash (e.g. `href="news.css"`, found via testing against Hacker News) resolves
against the *current directory* of `/p/{slug}/view`, which bakes this server's own
`/p/{slug}` prefix into the resolved path — the worker strips that prefix back off before
reconstructing the real target.

### A subtlety: CSS is the one thing still rewritten

A Service-Worker-relayed response's reported `.url` is this server's own relay endpoint, not
the real stylesheet's URL — so if a stylesheet contains a *relative* `url(...)` reference (e.g.
a `@font-face` pointing at `../media/font.woff2`), the browser resolves it against the wrong
base and requests a nonsensical path (found via testing: a font referenced this way 404'd).
`mirror.Relay` absolutizes `url(...)` references in CSS responses — not proxy-wrapping them,
just making them fully-qualified — so the resulting fetch is a normal request the Service
Worker can intercept and relay correctly on its own. Nothing else gets server-side rewriting.

## The `?direct=1` fallback

For browsers without Service Worker support, or with JavaScript disabled, `/p/{slug}/view`
falls back to the original server-side HTML/CSS rewriter (`mirror.Serve`/`ServeResource`,
reachable via the separate `/p/{slug}/r-legacy` resource route). It behaves exactly as the
engine always did before this rework — including the hydration limitation described above —
and exists purely so cloned pages still basically work without a Service Worker, rather than
not loading at all.

## SSRF protection

Every fetch — the initial page, every relayed sub-resource, every redirect hop — goes through
`guardURL`, which resolves the target host and refuses loopback, private (RFC1918),
link-local, and unspecified addresses, and anything that isn't plain `http`/`https`. This is
what stops an admin (or a compromised admin session) from pointing the proxy at internal
services or cloud metadata endpoints (`169.254.169.254`, etc.). Redirects are capped at 5 hops
and re-checked the same way at each hop.

`mirror.AllowPrivateTargetsForTesting` is a test-only escape hatch (defaults to `false`,
documented in the source) that lets the end-to-end test suite point the engine at a local
`httptest` server without depending on the real internet — never set outside tests.

## What still doesn't work, and why

See [Known Limitations](Known-Limitations) — active anti-bot/WAF challenges and some
dynamically-injected SPA assets remain out of scope, for reasons that are architectural, not
bugs.
