# gimp-assets

[![ShadowClaw](https://img.shields.io/badge/Github-xt--ml%2Fshadow--claw-red.svg)](https://github.com/xt-ml/shadow-claw)
[![gimp-assets](https://img.shields.io/badge/Github-xt--ml%2Fgimp--assets-green.svg)](https://github.com/xt-ml/gimp-assets)
[![Ask DeepWiki](https://img.shields.io/badge/DeepWiki-xt--ml%2Fgimp--assets-blue.svg)](https://deepwiki.com/xt-ml/gimp-assets)

Pinned Alpine APK assets for the ShadowClaw [GIMP](https://xt-ml.github.io/gimp/) kiosk. The initial target is Alpine `v3.25`, `aarch64`, from `main` and `community`.

[![gimp](https://xt-ml.github.io/gimp/pages/resources/assets/screenshots/gimp-screenshot.png)](https://xt-ml.github.io/gimp/)

## Generate the Pages site

Requires Node.js 24 or newer. From this repository, run:

```sh
npm test
npm run build
```

## Immutable Pages snapshots

The publishing workflow stores a verified Alpine asset bundle as a GitHub
Release asset tagged from the SHA-256 of `assets.config.json`. After the
snapshot is created, later Pages deployments reuse that bundle instead of
fetching mutable Alpine indexes and APKs again. Changing the asset lock creates
a new snapshot; the workflow verifies its package and index checksums before
publishing it to Pages.

When `baseSnapshotTag` is set, the first build restores the earlier release
and downloads only missing pinned APKs from Alpine, verifying all checksums.
Those new APKs must remain available upstream for the first build.

## Generate an asset config for any package

New locks include matching Alpine `install_if` packages and their dependencies
in the cache. These are not necessarily mandatory recipe pins. List additional
preinstalled packages with `--preinstalled` so their conditions can be evaluated.

Use the reusable Node script to resolve one or more root packages and write
their exact dependency closure into `assets.config.json`:

```sh
npm run build:config -- \
  --package adwaita-icon-theme \
  --package font-noto \
  --package font-noto-emoji \
  --package gimp
```

Repeat `--package` for every direct package in the kiosk recipe. Unversioned
names select versions from the current Alpine indexes; the generated config
pins those versions and their full dependency closure. To request specific root
versions and customize the Alpine inputs:

```sh
npm run build:config -- \
  --package adwaita-icon-theme=51.0-r0 \
  --package font-noto=2026.12.01-r0 \
  --package font-noto-emoji=2.051-r0 \
  --package gimp=3.2.4-r2 \
  --alpine v3.25 \
  --arch aarch64 \
  --repositories main,community \
  --preinstalled musl
```

The script downloads the selected repositories' `APKINDEX.tar.gz` files,
resolves package and virtual-library dependencies, and downloads the resolved
APK archives to calculate their SHA-256 pins. It uses only Node.js built-ins,
supports Alpine `aarch64`, and does not use a container or `apk`. Use
`--preinstalled none` when the kiosk base has no packages to exclude, and
`--output <path>` to write somewhere other than `assets.config.json`.
Review the result and keep its root package versions aligned with the kiosk
recipe before publishing.

The build is plain JavaScript: it downloads and parses Alpine's
`APKINDEX.tar.gz` files, resolves the configured root packages' dependency
closure, verifies the pinned repository index hashes and APK metadata,
downloads the pinned APKs, checks their SHA-256 hashes, and writes the site to
`dist/`. It does not use a container, `apk`, `abuild`, or third-party
JavaScript dependencies.

`assets.config.json` is the lock file. It records the target release and
architecture, the preinstalled base package (`musl`), root package pins,
repository index SHA-256 pins, and each required APK's exact version,
repository, APKINDEX identity, and archive SHA-256. Refresh the lock and the
gimp recipe together when intentionally updating the package set. The build
fails if the resolved closure differs from the pins or an upstream index has
changed.

The resolver reads package names, dependencies, provided capabilities, and
provider priorities from the Alpine indexes, including dependencies crossing
from `community` into `main`. It checks dependency version constraints and
selects virtual providers by APKINDEX priority and version, rejecting
unresolved provider ties and conflict dependencies. It is intentionally not a
general replacement for apk's full solver.

The original signed indexes and APK bytes are copied without modification to:

```text
dist/alpine/v3.25/main/aarch64/
dist/alpine/v3.25/community/aarch64/
```

GitHub Actions publishes the contents of `dist/` at:

```text
https://xt-ml.github.io/gimp-assets/
```

This is a partial cache, not a complete Alpine mirror. ShadowClaw tries it
first for the configured Alpine/aarch64 gimp provisioning flow and falls
back to the existing Alpine mirrors for cache misses or service failures.

Keep Alpine's package metadata and licensing notices intact. The original
`APKINDEX` files retain upstream license fields; package sources are available
from the corresponding Alpine aports repositories.
