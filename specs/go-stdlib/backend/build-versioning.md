# Build & Versioning

> ldflags version injection, reproducible builds, and toolchain pinning.

---

## Version Injection

The version lives in a leaf package variable, injected at build time - never
hardcoded, never read from a file at runtime:

```go
// File: internal/app/version.go (leaf package)
// Version is the semantic version, injected via -ldflags at build time.
// Unset builds report "dev".
var Version = "dev"
```

```bash
go build -ldflags "-X <module>/internal/app.Version=v1.2.3" -o bin/app ./cmd/app
```

- `app version` subcommand prints it; `--version` flag mirrors it. Version
  output is the contract self-update logic compares against.
- The release pipeline is the only writer of a real version: tags of the form
  `v1.2.3` drive both the build and the changelog.

---

## Reproducible Builds

The trust story for release artifacts is byte-reproducibility, not code
signing. The contract (keep in both local Makefile and CI):

```bash
CGO_ENABLED=0 go build -trimpath -buildvcs=false -ldflags "-X <module>/internal/app.Version=$VERSION" -o dist/app ./cmd/app
```

- `CGO_ENABLED=0` - static binary, cross-compiles anywhere, no libc drift
  between build hosts.
- `-trimpath` - strips absolute host paths; the same source builds to the
  same bytes.
- `-buildvcs=false` - no VCS state stamped in; the tag itself is the identity.
- Archive timestamps are pinned to the commit time (`SOURCE_DATE_EPOCH`), and
  archive tools with local-time timestamps (e.g., PowerShell
  `Compress-Archive`) are banned for release zips - use a deterministic zip
  writer.
- The release CI includes a verify job: rebuild from the tagged source on a
  clean runner and compare hashes with the published asset. If that job
  fails, the release is not trustworthy - fix, don't skip.

---

## Toolchain Pinning

```go
// go.mod
module example.com/app

go 1.26

toolchain go1.26.4   // exact patch pinned - CI reads it with go-version-file
```

- The exact patch toolchain is pinned so every host (dev, CI, release
  runner) compiles with identical compiler bytes. Bumping it is a deliberate
  commit, together with the CI reader - never a side effect of `go get`.
- Developers work through `go.work`/toolchain resolution; no local Go
  version management needed beyond a working base install.

---

## Cross-Compilation

```bash
GOOS=linux   GOARCH=amd64 CGO_ENABLED=0 go build -o dist/app-linux-amd64 ./cmd/app
GOOS=windows GOARCH=arm64 CGO_ENABLED=0 go build -o dist/app-windows-arm64.exe ./cmd/app
```

- Asset naming convention: `<name>-<GOOS>-<GOARCH>[.exe]` - consumers and
  the self-updater match on this exact pattern.
- With `CGO_ENABLED=0` cross-compilation just works; any cgo dependency is a
  release-pipeline problem and must justify itself.
- Gotcha: Make variables are exported to recipe shells. If a recipe builds
  the packager itself, strip `GOOS`/`GOARCH` (`env -u`) around that build or
  the host-target gets cross-compiled too and fails.

---

## Self-Update Convention (if the binary self-updates)

Keep the pieces aligned across the updater and the installer:

- Release assets: portable zip `<name>-<GOOS>-<GOARCH>.zip` containing one
  binary + a `checksums.txt` (sha256sum format, matched by bare file name).
- Update flow: compare versions -> download -> verify checksum -> **atomic
  replace**. On Windows a running exe cannot overwrite itself: rename the
  running binary to `.bak`, move the new one in, clean stale `.bak` files on
  next startup.
- Never hand-edit the version string; a tag drives everything, and the
  changelog entry (`## [x.y.z]` in CHANGELOG.md) becomes the release notes.

**Fill in for your project**: module path used in `-ldflags`, asset naming,
whether an installer exists, and the exact verify-repro CI step.
