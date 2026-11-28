# Backend Development Guidelines Index

> **Tech Stack**: Go 1.22+ standard library first (`net/http`, `encoding/json`,
> `log/slog`, `errors`, `context`, `testing`)

## Related Guidelines

| Guideline                | Location      | When to Read                 |
| ------------------------ | ------------- | ---------------------------- |
| **Shared Code Standards** | `../shared/` | Always - applies to all code |
| **Go Pitfalls**           | `../big-question/go-pitfalls.md` | Before writing non-trivial logic |

---

## Documentation Files

| File | Description | When to Read |
| ---- | ----------- | ------------ |
| [directory-structure.md](./directory-structure.md) | `cmd/` + `internal/` layout, dependency direction, interface placement, package design | Creating a package, moving code between layers, exporting an identifier |
| [error-handling.md](./error-handling.md) | Sentinel errors, classification, boundary sanitization | Error handling decisions, new failure paths |
| [context-concurrency.md](./context-concurrency.md) | Context propagation, mutex scope, goroutine ownership | Any concurrency, any goroutine, any mutex |
| [testing.md](./testing.md) | Table-driven tests, mocks over interfaces, test-enforced boundaries | Writing any test, pinning a behavior |
| [logging.md](./logging.md) | `slog`, stdout discipline, credential hygiene | Adding any log statement |
| [build-versioning.md](./build-versioning.md) | ldflags injection, reproducible builds, toolchain pinning | Release work, CI changes, go.mod edits |
| [http-api.md](./http-api.md) | stdlib `ServeMux`, single outbound choke point, timeouts, retry classes | Any inbound route or outbound request |
| [storage.md](./storage.md) | SQL/embedded decision table, migrations, N+1 | Database work (CLI-only projects: file deleted) |
| [quality.md](./quality.md) | Quality checklist before committing | Before every commit |

---

## Quick Navigation

### Layout & Dependencies

| Task | File |
| ---- | ---- |
| Where does a new package go | [directory-structure.md](./directory-structure.md) |
| Where is the interface defined | [directory-structure.md](./directory-structure.md) |
| Which layer may import which | [directory-structure.md](./directory-structure.md) |
| Keep a package modular, export discipline | [directory-structure.md](./directory-structure.md) |
| Naming a package / type / file | [directory-structure.md](./directory-structure.md) |

### Errors

| Task | File |
| ---- | ---- |
| Define a new error sentinel | [error-handling.md](./error-handling.md) |
| Retry or not classify | [error-handling.md](./error-handling.md) |
| Error text leaves the process | [error-handling.md](./error-handling.md) |
| Add a fallback / masking path | [error-handling.md](./error-handling.md) |

### Concurrency

| Task | File |
| ---- | ---- |
| Start a goroutine | [context-concurrency.md](./context-concurrency.md) |
| Add or widen a mutex | [context-concurrency.md](./context-concurrency.md) |
| Thread context into a helper | [context-concurrency.md](./context-concurrency.md) |

### Tests

| Task | File |
| ---- | ---- |
| Name a test | [testing.md](./testing.md) |
| Mock an upstream dependency | [testing.md](./testing.md) |
| Pin a behavioral contract | [testing.md](./testing.md) |

### Logging

| Task | File |
| ---- | ---- |
| Add any log statement | [logging.md](./logging.md) |
| New server/daemon process | [logging.md](./logging.md) |

### HTTP

| Task | File |
| ---- | ---- |
| Add an inbound route | [http-api.md](./http-api.md) |
| Add an outbound request | [http-api.md](./http-api.md) |
| Long-running server lifecycle | [http-api.md](./http-api.md) |

### Release & CI

| Task | File |
| ---- | ---- |
| Release, version bump, go.mod toolchain | [build-versioning.md](./build-versioning.md) |
| Before every commit | [quality.md](./quality.md) |
| Database/schema work | [storage.md](./storage.md) |

---

**Language**: All documentation must be written in **English**.

---

## Pre-Development Checklist

Before writing code in this area:

- [ ] Read the relevant guideline files above (at minimum: the file matching the layer you touch)
- [ ] Check [big-question/go-pitfalls.md](../big-question/go-pitfalls.md) if the code involves channels, slices, closures, or goroutines
- [ ] Check whether a cross-layer contract in [big-question/cross-layer-contract.md](../big-question/cross-layer-contract.md) covers the behavior you are changing
- [ ] Check [big-question/system-constraints.md](../big-question/system-constraints.md) if the change touches a quota, limit, or budget

## Quality Check

After writing code:

- [ ] `go vet ./...` and `gofmt` clean
- [ ] Every exported identifier has a doc comment
- [ ] New behaviors pinned by named tests (see [testing.md](./testing.md))
- [ ] Error classification uses `errors.Is` / `errors.As`, not `err != nil` branching
- [ ] No goroutine started without an owner and a cancellation path
