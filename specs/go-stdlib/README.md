# Go (stdlib-first) Development Guidelines

> Production development guidelines for Go CLI tools and backend services, built
> standard-library-first: `net/http`, `encoding/json`, `slog`, `context`,
> `errors`, and the standard `testing` package.

This template is **opinionated but adaptation-first**: every file states the
universal Go policy in full (the part every Go project writes the same way),
and marks the spots where your project must fill in its own answers with a
**Fill in for your project** note. Nothing here is a blank page - each file is
a complete policy you prune and specialize, not a form you write from zero.

---

## Structure

### [Backend](./backend/index.md)

Core engineering policies for Go programs (CLI tools and long-running services):

- [Directory Structure](./backend/directory-structure.md) - `cmd/` + `internal/` layout, dependency direction, interface placement, package design
- [Error Handling](./backend/error-handling.md) - sentinel errors, classification, boundary sanitization
- [Context & Concurrency](./backend/context-concurrency.md) - context propagation, mutex scope, goroutine ownership
- [Testing](./backend/testing.md) - table-driven tests, mocks over interfaces, test-enforced boundaries
- [Logging](./backend/logging.md) - `slog`, stdout discipline, credential hygiene in logs
- [Build & Versioning](./backend/build-versioning.md) - ldflags injection, reproducible builds, toolchain pinning
- [HTTP API](./backend/http-api.md) - stdlib `ServeMux`, the single outbound choke point, timeouts, graceful shutdown
- [Storage](./backend/storage.md) - SQL/embedded decision table (delete for pure CLI tools)
- [Quality Checklist](./backend/quality.md) - pre-commit gates and checklist

### [Shared](./shared/index.md)

Cross-cutting conventions that apply to all code:

- [Code Quality](./shared/code-quality.md) - vet, doc comments, forbidden patterns
- [Dependency Versions](./shared/dependency-versions.md) - toolchain pinning, dependency minimalism

### [Big Questions](./big-question/index.md)

Common issues and pitfalls, and the contract formats that keep cross-layer
behavior stable:

- [Go Pitfalls](./big-question/go-pitfalls.md) - the Go-specific traps (typed nil, slice aliasing, goroutine leaks, ...)
- [Cross-Layer Contract](./big-question/cross-layer-contract.md) - the executable-contract format for behaviors that span layers
- [System Constraints](./big-question/system-constraints.md) - external quotas and budgets that shape the design

### [Guides](./guides/index.md)

Language-agnostic thinking guides to read before implementing:

- [Cross-Layer Thinking Guide](./guides/cross-layer-thinking-guide.md)
- [Code Reuse Thinking Guide](./guides/code-reuse-thinking-guide.md)

---

## Tech Stack

| Concern | Default | Notes |
| ------- | ------- | ----- |
| HTTP server/client | stdlib `net/http` | Go 1.22+ `ServeMux` has method+pattern routing; see [http-api.md](./backend/http-api.md) for the framework decision table |
| JSON | stdlib `encoding/json` | Add a library only when you hit its measured limits |
| Logging | stdlib `log/slog` | No logging framework needed |
| Errors | stdlib `errors` + sentinels | `errors.Is` / `errors.As` throughout |
| Testing | stdlib `testing` + `httptest` | No assertion library needed |
| Database | `database/sql` + `sqlc` | Optional - see [storage.md](./backend/storage.md) |

Deliberately **not** pinned by this template: HTTP framework, DB access library,
CLI framework (`flag` vs cobra), config loading. These are per-project choices -
each affected file carries a decision table with a recommended default.

---

## Adaptation Checklist (do this right after installing)

Work through these once; they take under an hour and make the specs yours:

1. **Prune what does not apply.** Pure CLI tool with no database -> delete
   `backend/storage.md` AND every reference to it: its row in
   `backend/index.md`, its row in the Tech Stack table above, and the cgo
   cross-reference in `shared/dependency-versions.md`. No outbound HTTP ->
   trim the choke-point sections of `backend/http-api.md`.
2. **Rename the spec root if you use package-scoped specs.** Trellis injects
   `.trellis/spec/<package>/<layer>/` by directory name. A monorepo with
   `internal/api`, `internal/service` may want `spec/api/`, `spec/service/`
   instead of one `backend/`. Keep `shared/`, `guides/`, `big-question/` as-is.
3. **Fill in every "Fill in for your project" block.** Each one is a decision
   only your project can make: the actual package tree, the sentinel error
   list, the retry budget, the quotas.
4. **Write your first cross-layer contract.** Copy the skeleton at the bottom
   of [cross-layer-contract.md](./big-question/cross-layer-contract.md) for one
   behavior that spans layers and is pinned by a named test.
5. **Point the workflow at these specs.** Make sure your pre-development
   checklist and check-phase hook reference `backend/index.md` so the policies
   are actually injected before coding starts.
