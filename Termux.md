# Running on Termux (Android)

Netra can run directly on an Android phone under [Termux](https://termux.dev/), no root
required. This works because the whole codebase is **pure Go with cgo disabled** — the SQLite
driver is `modernc.org/sqlite` (a Go reimplementation, not a cgo binding to system SQLite), and
every other dependency (`golang.org/x/crypto`, `golang.org/x/net`, `mssola/user_agent`,
`skip2/go-qrcode`) is pure Go too. There's no C toolchain, no cgo, and no platform-specific
build tag anywhere in this codebase — so anywhere `go build` produces a working binary, Netra
runs, and that includes Termux's Android/arm64 environment the same as any Linux host.

> **Not verified on a physical device in this pass** — there's no Android hardware available to
> test against directly. Everything below follows directly from the pure-Go, no-cgo build (which
> *was* confirmed by inspecting `go.mod` and the Dockerfile's `CGO_ENABLED=0` build) plus
> Termux's own documented Go support. If something here doesn't match what you see on-device,
> that's real signal — please open an issue.

## Install Go and git

```bash
pkg update && pkg upgrade
pkg install golang git openssl-tool
go version
```

Netra's `go.mod` requires **Go 1.26+**. If Termux's `golang` package is older, Go's own
toolchain auto-download (`GOTOOLCHAIN=auto`, the default since Go 1.21) will fetch the matching
version automatically the first time you build, as long as Termux has normal internet access —
no manual toolchain juggling needed.

## Build and run

```bash
git clone https://github.com/spignelon/netra.git
cd netra
go build -o netra ./cmd/netra
```

Keep data under Termux's own private storage (`$HOME`), not shared/external storage — no
`termux-setup-storage` needed for this:

```bash
mkdir -p ~/netra-data
SESSION_SECRET=$(openssl rand -hex 32) \
BASE_URL=http://localhost:8080 \
DATA_DIR=~/netra-data \
./netra
```

Visit `http://localhost:8080` in the phone's own browser to hit `/setup`. This is enough for
local-only testing on the same device.

## Keeping it reachable from outside the phone

By itself, `localhost:8080` is only reachable from the phone. To make it reachable from other
devices, combine this with **[the ngrok page](Ngrok-Tunnel)** — ngrok publishes Go-based static
binaries that run the same way in Termux as any Linux arm64 environment; pair a Termux-run
Netra instance with an ngrok tunnel exactly as described there (same `BASE_URL`/`TRUST_PROXY`/
`COOKIE_SECURE` guidance applies unchanged). This combination — a phone in your pocket serving
capture links over a tunnel — is a genuinely useful setup for a field engagement where carrying
a laptop or VPS isn't practical.

## Keeping it running

A few Android-specific things that don't apply to a normal server host:

- **Android will suspend Termux's background process** once the screen is off or the app is
  backgrounded, unless you either keep the Termux session in the foreground or run
  `termux-wake-lock` (from the `termux-api` package) to hold a wake lock while Netra runs.
  Also disable battery optimization for the Termux app in Android's own Settings — otherwise
  the OS can kill the process regardless of the wake lock.
- **No systemd** in Termux. For a simple always-on setup, run Netra inside `tmux` or `screen`
  (`pkg install tmux`) so it survives you closing the Termux app, and reattach later
  (`tmux attach`). For something closer to a real service manager, `pkg install
  termux-services` provides `sv`-style process supervision.
- **Start on boot**: install the separate [Termux:Boot](https://f-droid.org/packages/com.termux.boot/)
  app (F-Droid) and drop a script under `~/.termux/boot/` that starts Netra — otherwise you're
  starting it by hand after every reboot.
- **Storage persistence**: `DATA_DIR` under Termux's private `$HOME` survives app restarts but
  is wiped if Termux itself is uninstalled — treat it the same as any local dev environment, not
  as durable production storage. For anything you can't afford to lose, back up the SQLite file
  under `DATA_DIR` periodically.

## What this is (and isn't) good for

A phone running Netra under Termux is a legitimate lightweight option for short field
engagements or demos where carrying separate hardware isn't practical — same disclaimer as
everywhere else in this project applies (see the README): only for authorized assessments. It
is **not** a substitute for a properly hosted instance (see [VPS Deployment](VPS-Deployment))
for anything that needs to stay up reliably, survive the phone locking/restarting, or outlive a
single field session.
