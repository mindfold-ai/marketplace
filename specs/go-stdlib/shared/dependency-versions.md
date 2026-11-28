# Dependency Versions

> Toolchain pinning and dependency minimalism.

---

## Toolchain Pinning

The exact patch toolchain is pinned in `go.mod` - every host compiles with
identical compiler bytes:

```go
// go.mod
go 1.26

toolchain go1.26.4
```

- CI resolves the version from `go.mod` (`go-version-file` or equivalent) -
  never a separately-maintained CI version string.
- Bumping the toolchain is a deliberate commit touching `go.mod` **and** the
  CI config together; it never happens as a side effect of `go get -u`.
- A reproducible-build verify job (rebuild from tagged source, compare
  hashes) silently catches toolchain drift - if it fails, the toolchain
  changed without being pinned (see [build-versioning.md](../backend/build-versioning.md)).

---

## Dependency Minimalism

Every third-party dependency is a supply-chain surface, a build-time cost,
and a reproducibility risk. The bar:

1. **Stdlib first.** `net/http`, `encoding/json`, `log/slog`, `testing`,
   `flag`, `embed` cover most needs. A dependency that replaces stdlib
   functionality needs a measured, written reason.
2. **One deep dependency is fine; a bushel is not.** Prefer libraries with
   flat dependency graphs. Check `go mod graph` before adopting.
3. **cgo dependencies are a release-pipeline problem.** They break
   `CGO_ENABLED=0` static builds and cross-compilation; adoption must be a
   written decision (see [storage.md](../backend/storage.md)).

```bash
go mod why <dep>       # is it even reachable?
go mod graph | head    # what does it drag in?
```

**Fill in for your project**: the approved-dependency list (each with a
one-line reason), so new additions are a review decision against a baseline.
Seeded with the template's own sanctioned non-stdlib imports:
`golang.org/x/sync` (errgroup, used by the concurrency guidance) - everything
else in this template is stdlib.

---

## Upgrade Discipline

- Upgrades are deliberate commits, one dependency (or one logical group) per
  commit, with the test suite green in between - never a blanket
  `go get -u ./...` drive-by.
- Dependabot/Renovate (if enabled): configured to open grouped PRs, merged
  on a cadence, not ignored until the diff is unreviewable.
  **Fill in for your project**: tool, schedule, and who reviews.
- Security advisories (`govulncheck ./...`) gate releases.

---

## Version Control Hygiene

- `go.sum` is committed and verified; `GOSUMDB=off` / `GONOSUMDB` /
  `GOFLAGS=-mod=mod` workarounds are forbidden in CI (`GOPRIVATE` is the
  legitimate knob for private modules, not a bypass).
- Vendor directories: only when a build environment without module cache
  access is a hard requirement - otherwise `go.sum` + module proxy is the
  default.
