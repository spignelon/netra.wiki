# Conceal Mode

A toggle (Admin → Settings) that disguises the admin-facing surface — the login page,
dashboard/page titles, and site favicon — as a generic self-hosted
[Nextcloud](https://nextcloud.com) instance, so a casual visitor, port scanner, or a glance at
your browser tab can't tell IPGrab is running here. Same idea as a red-team C2 team-server
hiding behind a bland login page: infrastructure OPSEC, not a mechanism aimed at other people.

- **Cosmetic only.** The disguised login form still authenticates only your one real admin
  account, exactly like the normal login page — nothing extra is captured, logged, or stored
  about what anyone else types into it.
- **Uses the real Nextcloud logo, favicon, and login background** — fetched from an official
  `nextcloud` Docker image and bundled locally (`web/conceal/`, see the README there), not
  hand-drawn approximations. The login page's exact markup, colors, and layout were captured
  from a real running instance, down to floating labels and the show/hide-password toggle.
  These assets are served at paths that mirror Nextcloud's own real asset URLs
  (`/core/img/logo/logo.svg`, `/core/img/favicon.svg`,
  `/apps/theming/img/background/jo-myoung-hee-fluid.webp`) rather than anything containing the
  word "conceal" — view-source on the disguised page won't give it away.
- **Nav labels**: Dashboard, Activity, and Settings get relabeled to match Nextcloud's own nav
  (Dashboard, Activity, Settings are literally the same words Nextcloud uses). The Links page
  is deliberately kept labeled "Links" rather than disguised as "Files" — an earlier iteration
  disguised it too, but that made the admin's own links list hard to find without any hint of
  where it lived, which defeats the point of the feature for its actual owner.
- **Doesn't survive deep inspection.** It's the real login page's markup/assets, but it doesn't
  reproduce Nextcloud's actual HTTP response headers or backend API endpoints (`/status.php`,
  `/ocs/`, `/index.php/login`, WebAuthn, etc.) — the login form posts to this app's own
  `/login`, not a real Nextcloud backend. It defeats a visual/casual inspection, not a
  thorough technical fingerprinting attempt.
- **Doesn't cover first-run setup.** Conceal mode is a setting toggled from the authenticated
  dashboard, so it can only be turned on *after* your admin account already exists — the
  one-time `/setup` claim page always shows real IPGrab branding. Finish setup and enable
  conceal mode *before* pointing a public subdomain at this instance or sharing any capture
  links.
- The icon used is an original blue "cloud" mark evocative of Nextcloud's brand color, not a
  copy of their actual logo artwork.
- **Only affects the admin login/dashboard.** The public capture links (`/s/`, `/i/`, `/g/`,
  `/p/`) already have their own independent per-link disguises (custom destination, uploaded
  image, decoy theme, live-proxied real page) set when you create each link — conceal mode is
  unrelated to and doesn't touch any of that.

## Implementation notes

Stored as a key/value pair in the generic `settings` table
(`db.GetSetting`/`SetSetting`, plus typed `ConcealEnabled`/`SetConcealEnabled` wrappers).
`Handler` caches the current value in an `atomic.Bool` (loaded at startup) so every request —
including unauthenticated ones like `/login` and `/favicon.ico` — can check it without a DB
round trip; `ToggleConceal` updates both the DB and the cache together. The shared `render()`
helper auto-injects a `"Concealed"` bool into every template's data map, so templates branch on
`.Concealed` directly without every handler call site remembering to pass it.
