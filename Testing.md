# Testing

## End-to-end suite (`test/e2e`)

A real end-to-end test suite drives the whole application over actual HTTP, against a temp
SQLite database — no mocking of internal packages. Each test spins up a fresh instance via
`internal/app.NewMux` (the exact same route table `cmd/ipgrab/main.go` builds) wrapped in an
`httptest.Server`.

Run it:

```bash
go test ./test/...
```

Or everything, including the template-parsing smoke test in `internal/handlers`:

```bash
go test ./...
```

### What's covered

- **Auth** (`auth_test.go`) — first-run `/setup`, login/logout, every admin route redirecting
  an unauthenticated client to `/login`, wrong-password rejection, and CSRF enforcement on
  state-changing POSTs.
- **Links** (`links_test.go`) — creating each of the four link types, invalid/duplicate slug
  rejection, toggle/delete, bulk delete, QR code generation (decoded and validated as a real
  PNG), and max-clicks expiration.
- **Capture** (`capture_test.go`) — each public route (redirect, pixel, GPS decoy, clone)
  logging the correct event type, and the GPS/fingerprint beacon flow attaching data to the
  *same* event rather than creating a new one.
- **Mirror / clone engine** (`mirror_test.go`) — against local `httptest` "target" servers (so
  none of this depends on the real internet):
  - the default view path preserves every original URL untouched (the hydration fix);
  - the fingerprint beacon still gets injected before `</body>`;
  - the `?direct=1` legacy path still rewrites resource URLs, unlike the default path;
  - the resource relay forwards method/body (not just GET);
  - CSS `url(...)` references get absolutized correctly;
  - the service worker script is served with the right content type and looks correct;
  - **the SSRF guard actually blocks a real local target** — this test uses a genuine
    `httptest` server on `127.0.0.1` rather than an unreachable placeholder address, so it
    can't pass vacuously.
- **Settings** (`settings_test.go`) — conceal mode toggling (and that it doesn't disguise the
  Links nav label), the GeoIP toggle skipping geo fields while still logging IP/device, and the
  events log's search filter plus single/bulk delete.

### The SSRF-guard testing seam

`mirror.AllowPrivateTargetsForTesting` (defaults to `false`) lets the test suite point the
clone engine at local `httptest` servers, which live on loopback addresses that `guardURL`
would otherwise correctly refuse to fetch. `test/e2e/main_test.go`'s `TestMain` turns it on for
the whole suite; the one test that verifies the guard itself
(`TestMirrorSSRFGuardBlocksPrivateTargets`) turns it back off for its own scope. This flag must
never be set outside tests — doing so reopens the exact SSRF hole `guardURL` exists to close.

## Template smoke test (`internal/handlers`)

`templates_check_test.go` parses every embedded template and fails if any of them don't parse
— catches a broken `{{define}}` block or a typo in a template function name before it ships.
