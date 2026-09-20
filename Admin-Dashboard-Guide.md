# Admin Dashboard Guide

A walkthrough of the admin surface itself — Dashboard, Links, Events, Settings — once you're
past `/setup` and logged in. See [Link Types](Link-Types) for what each link type actually does
on the capture side; this page is about navigating and reading what you've already captured.

## Rows are clickable

Every table in the admin — Dashboard's "Recent events", the global Events log, a single link's
own event log, and the Links list — treats its rows as clickable, not just the one linked label
inside them. This is the main thing to know, since it's not always obvious at a glance:

- **Any event row** (Dashboard, Events, or a link's own event log) opens a popup with everything
  captured for that event: IP, location, ISP/org/ASN, device/browser/UA, the raw request headers
  captured server-side, the JS-side browser fingerprint (timezone, screen size, language,
  platform) if the link type collects one, and precise GPS coordinates if that event has a real
  geolocation fix attached. A `title` tooltip on hover ("Click to view full event details") and a
  "Click a row to see everything captured for that event" hint above each table are there as a
  reminder. Clicking the checkbox, delete button, or a link inside the row (e.g. the link name
  in the global Events table) does its own thing instead of opening the popup — the row-click
  handler explicitly excludes those.
- **Any row on the Links page** opens that link's own detail page (its capture URL, QR code,
  stats, map if it has GPS data, and its own event log) — clicking the label text still works
  too, but so does clicking anywhere else in the row (the Events count, Last activity, Status,
  etc.). The checkbox, QR button, URL field, and the Enable/Disable/Delete buttons keep their
  own behavior rather than triggering navigation.

## Dashboard

Four stat cards (Links, Total Events, GPS Captures, Unique IPs) and four charts (events over
time, top countries, device types, browsers) summarize everything across all links. A chart
shows "No data yet" instead of an empty canvas until there's something to plot. Below that,
"Recent events" shows the latest 15 captures across every link — click a row for the full detail
popup described above, or "View all events →" for the full searchable log. Everything on this
page polls in the background (see `AutoRefreshSeconds` in [Settings](#settings) below) so a new
capture shows up without reloading.

## Links

The "Create a new link" form at the top only shows the fields relevant to whichever link type
you pick (redirect/pixel/GPS/clone) — see [Link Types](Link-Types) for what each field actually
does. Below it, "All links" lists everything you've created: event count, last-activity time,
active/expired/disabled status, and per-row Enable/Disable and Delete. Click a row (or its QR
icon specifically, for just the code) to drill into a single link — its own stats, map (if it
has GPS captures), and its own filtered event log.

## Events

The global event log across every link: free-text search (IP, location, ISP, device, link name)
plus a type filter (view/click/pixel_open/gps), infinite scroll, bulk select + delete, and the
same click-a-row detail popup as everywhere else. A single link's own detail page embeds this
same component, just pre-filtered to that one link and without the "Link" column (redundant
when you're already looking at that link's own page).

## Settings

- **Appearance** — `auto` (follows the browser's OS-level light/dark preference),
  `light`, or `dark`, saved server-side so it applies consistently regardless of which
  device/browser you're logged in from.
- **Auto-refresh** — how often (in seconds) the Dashboard, Events log, and Links list re-poll
  for new data in the background.
- **GeoIP lookups** — toggle enriching events with country/region/city/ISP/org/ASN via
  ip-api.com. Off still logs IP/device/timestamp, just without the geo fields.
- **Webhook notifications** — ntfy/Gotify push notifications on every hit and/or a dedicated
  higher-priority alert specifically when a real GPS fix comes in.
- **Conceal mode** — see [Conceal Mode](Conceal-Mode) for the full design; the toggle here is
  what turns it on/off.
