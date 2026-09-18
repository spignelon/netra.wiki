# Auto-Deploy on Release

Optional: automatically pull and restart a running instance whenever a new release is published,
without giving GitHub (or anyone) SSH access to that server. This page documents the pattern used
for this project's own staging deployment — adapt the domain/paths for your own.

**Not something most self-hosted users need.** If you just want to update manually, `docker
compose pull && docker compose up -d` (see [GHCR Image Publishing](GHCR-Image-Publishing)) is
enough. This is for a server you want to stay current with every release automatically.

## Why not just SSH from GitHub Actions?

The obvious approach — a workflow step that SSHes into your server and runs the pull/restart
commands — works, but means an SSH private key sits in GitHub's secret store, and your server
needs an SSH port reachable from GitHub's (dynamic, not allowlistable) runner IP ranges. Some
people are fine with that; if you'd rather not have any inbound path into your server at all,
the alternative below avoids it entirely.

## The pattern: a self-hosted pub/sub webhook (ntfy), pulled not pushed

If you already self-host [ntfy](https://ntfy.sh) (or are willing to), you can use it as a trigger
channel instead of SSH:

1. **A GitHub Actions step**, added to the release-tag-triggered job (see
   `.github/workflows/docker-publish.yml`), POSTs a message to a dedicated ntfy topic once the new
   image has finished pushing to GHCR. This is GitHub connecting *out* to your ntfy server —
   nothing connects *in* to your infrastructure.
2. **A small subscriber process on your server** — a long-running script that streams ntfy's
   `/<topic>/json` endpoint and reacts to any message by running `docker compose pull && docker
   compose up -d`. Run as a `systemd` service so it survives reboots and reconnects on stream
   drops.

The subscriber only connects outward to your own ntfy server too (whether that's on the same box
or elsewhere) — there's no inbound network exposure introduced anywhere in this design.

## Security notes

- **Scope the ntfy token narrowly.** A token used only for this should be able to publish/read
  only the one dedicated topic, nothing else on your ntfy instance. Don't reuse a broad admin
  token for this.
- **Treat the message as a pure trigger, never as data.** The subscriber script should always run
  the same fixed pull/restart command regardless of the message body — never `eval` or interpolate
  message content into a shell command. That bounds the worst case of a spoofed/replayed message to
  "triggers an unwanted redeploy," not arbitrary code execution.
- **Gate the workflow step to release tags only**, not every push to `main` — this project's own
  workflow only notifies on `startsWith(github.ref, 'refs/tags/v')`, matching the same split
  used for the `:latest`/`:vX.Y.Z` vs `:edge` image tags (see
  [GHCR Image Publishing](GHCR-Image-Publishing)). A staging/production server should only move on
  an actual release, not every commit.
- **Order matters**: put the notify step *after* the image build/push step in the same job (not a
  separate parallel workflow) — steps in a job run sequentially, so this guarantees the server is
  never told to pull before the new image actually exists in the registry.
- Keep the topic URL and token as GitHub Actions secrets, referenced in the workflow as
  `${{ secrets.NAME }}` — never the literal values in a tracked file.

## What lives where

- **In this repo**: the workflow step that publishes the ntfy message (references secrets by
  name only).
- **On the deploy server, not in this repo**: the subscriber script, the systemd unit, and the
  token file it reads (kept in a restricted-permission file, e.g. `chmod 600`, separate from the
  script itself) — none of this needs to be version-controlled here, since it's specific to that
  one server's setup.
