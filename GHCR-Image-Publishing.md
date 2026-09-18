# GHCR Image Publishing

Netra publishes prebuilt, multi-arch (`linux/amd64` + `linux/arm64`) Docker images to
[GHCR](https://github.com/spignelon/netra/pkgs/container/netra) (GitHub Container Registry)
automatically, via `.github/workflows/docker-publish.yml`. This page covers how that pipeline
works and how the project's branching model feeds it — relevant if you're maintaining this repo,
not something users running Netra need to know.

## What triggers a build

The workflow builds the same multi-stage `Dockerfile` already in the repo — no separate build
definition to keep in sync — on **GitHub-hosted runners**. No external server or VPS is
involved in producing these images at all.

| Trigger | Tags produced |
|---|---|
| Push to `main` | `edge`, `sha-xxxxxxx` (short commit SHA) |
| Push a tag matching `v*` (e.g. `v1.3.0`) | `latest`, the exact version (`v1.3.0`), `sha-xxxxxxx` |

Both triggers share one workflow file; `docker/metadata-action` computes which tags apply based
on the ref that triggered the run.

## Branching model this assumes

Day-to-day development happens on a **`dev`** branch, not `main` — `main` is reserved for code
that's actually meant to be built and published (merges from `dev`, plus direct release-prep
commits). This matters specifically because of the `edge` tag: since it's built from every push
to `main`, keeping `main` reasonably stable is what keeps `edge` a reasonable thing to run,
rather than main (and therefore `edge`) reflecting mid-change, untested commits.

## Publishing a new release

```bash
git tag -a v1.3.0 -m "v1.3.0 — short summary"
git push origin v1.3.0
gh release create v1.3.0 --title "..." --notes "..."   # or via the GitHub UI
```

Pushing the tag alone is what triggers the `latest`/`vX.Y.Z` image build — creating the GitHub
Release itself (notes, changelog) is a separate, independent step for human-readable release
notes; the image publish doesn't depend on it existing.

## One manual step after the very first publish: making the package public

A package published to GHCR via the workflow's automatic `GITHUB_TOKEN` can come up **private**
by default, even from a public repository — GitHub doesn't always auto-link a brand-new
package's visibility to the repo's own visibility. Until this is fixed, `docker pull` fails
with an authentication error for anyone who isn't logged in with access to the package.

**Fix (one-time, after the first successful workflow run creates the package):**

1. Go to your GitHub profile → **Packages** tab (`github.com/spignelon?tab=packages`), or the
   package directly at `github.com/spignelon/netra/pkgs/container/netra`.
2. Open **Package settings**.
3. Under **Danger Zone**, **Change visibility** → **Public** → confirm.
4. Optionally, under the same settings page, link the package to the `netra` repository if it
   isn't already, so it shows up on the repo's own sidebar.

This only needs doing once — every subsequent push from the workflow keeps the same package and
its visibility setting; it does not reset to private on later publishes.

## Verifying a published image

```bash
docker pull ghcr.io/spignelon/netra:latest
docker pull ghcr.io/spignelon/netra:edge
```

Both should succeed with no `docker login` needed once the package is public. Build progress and
logs for any run are visible under the repo's **Actions** tab
(`github.com/spignelon/netra/actions`).
