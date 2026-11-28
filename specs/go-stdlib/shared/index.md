# Shared Conventions Index

> Cross-cutting rules that apply to every package, layer, and mode of the
> codebase - read once, applied always.

| File | Description | When to Read |
| ---- | ----------- | ------------ |
| [code-quality.md](./code-quality.md) | Doc comments, forbidden patterns, static analysis gates | Always - before writing any code |
| [dependency-versions.md](./dependency-versions.md) | Toolchain pinning, dependency minimalism, upgrade discipline | Adding/upgrading a dependency, editing go.mod, CI changes |

---

## Core Rules

1. `gofmt` + `go vet` clean at all times - the tools win debates.
2. Every exported identifier has a doc comment stating its contract.
3. Stdlib first; a third-party dependency is a written decision, not a
   default.
4. The toolchain is pinned exactly; upgrades are deliberate commits.

---

## Before Every Commit

- [ ] `gofmt -l .` prints nothing
- [ ] `go vet ./...` passes
- [ ] New dependency (if any) justified against
      [dependency-versions.md](./dependency-versions.md)
- [ ] No new lint suppressions without a written reason

---

**Language**: All documentation must be written in **English**.
