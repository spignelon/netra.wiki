# Conceal Mode

A toggle (Admin → Settings) that disguises the **login page** — its title, favicon, and look —
as a generic self-hosted [Nextcloud](https://nextcloud.com) instance, so a non-admin visitor who
only has the instance URL (or a shared/shortened/cloned link) and hasn't logged in can't tell
Netra is running here. Same idea as a red-team C2 team-server hiding behind a bland login page:
infrastructure OPSEC, not a mechanism aimed at other people. This has been the feature's intent
since it was created — protecting a *non-admin* visitor at the gate — not disguising the
admin's own authenticated session, which is the one thing it was narrowed to stop doing (see
"Scope, precisely" below).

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
- **Doesn't survive deep inspection.** It's the real login page's markup/assets, but it doesn't
  reproduce Nextcloud's actual HTTP response headers or backend API endpoints (`/status.php`,
  `/ocs/`, `/index.php/login`, WebAuthn, etc.) — the login form posts to this app's own
  `/login`, not a real Nextcloud backend. It defeats a visual/casual inspection, not a
  thorough technical fingerprinting attempt.
- **Doesn't cover first-run setup.** Conceal mode is a setting toggled from the authenticated
  dashboard, so it can only be turned on *after* your admin account already exists — the
  one-time `/setup` claim page always shows real Netra branding. Finish setup and enable
  conceal mode *before* pointing a public subdomain at this instance or sharing any capture
  links.
- The icon used is an original blue "cloud" mark evocative of Nextcloud's brand color, not a
  copy of their actual logo artwork.

## Scope, precisely

**Only the login page (`/login`) is ever disguised.** Once you're actually logged in, the
dashboard, Links, Events, Settings, and a link's own detail page always show real Netra
branding — the normal navbar, the real page titles, the real favicon — *regardless of whether
conceal mode is on or off*. This isn't a downgrade from an earlier design; it's the intended
scope, corrected. Conceal mode protects a non-admin visitor at the gate they haven't gotten
past — the person looking at their own already-authenticated dashboard already knows this is
Netra, so there's nothing left to protect them from, and disguising their own working session
as Nextcloud was never actually useful to them.

The public capture links (`/s/`, `/i/`, `/g/`, `/p/`) already have their own independent
per-link disguises (custom destination, uploaded image, decoy theme, live-proxied real page)
set when you create each link — conceal mode is unrelated to and doesn't touch any of that.
What conceal mode *does* still matter for on that side: the browser tab of anyone visiting a
public link (a GPS decoy page, a Clone/Preview fallback card, or the brief loading bounce page)
must never show Netra's own identity via a leaked favicon. Those pages each declare an explicit
`<link rel="icon" href="data:,">` (no icon) so they never fall through to the site-wide
`/favicon.ico` route's Netra-or-Nextcloud icon — a visitor to one of these should see nothing
distinctive in their tab, not even the Nextcloud icon, since these pages aren't pretending to be
Nextcloud in the first place (a live-proxied Clone/Preview link keeps the real target site's own
favicon untouched, since that page is the target's actual HTML, byte for byte).

## Implementation notes

Stored as a key/value pair in the generic `settings` table
(`db.GetSetting`/`SetSetting`, plus typed `ConcealEnabled`/`SetConcealEnabled` wrappers).
`Handler` caches the current value in an `atomic.Bool` (loaded at startup) so every request —
including unauthenticated ones like `/login` and `/favicon.ico` — can check it without a DB
round trip; `ToggleConceal` updates both the DB and the cache together.

The shared `render()` helper injects **two** related-but-different booleans into every
template's data map:
- `"Concealed"` — the true, current setting value, unconditionally. Used by Settings' own
  status pill/toggle button, where the admin needs to see and control the real state no matter
  which page they're on.
- `"Disguised"` — whether *this specific page* should actually render the Nextcloud look, only
  ever true for `login.html`. Everything else (dashboard, links, events, settings' own title,
  link detail) gets `Disguised=false` unconditionally, via a short allowlist
  (`concealedTemplates` in `internal/handlers/render.go`) of the pages a signed-out visitor can
  actually reach — so a new admin page added later is concealed-safe by default instead of
  needing to remember to opt out of a disguise it should never have had in the first place.
