# Quality Checklist

> Run before every commit. Everything here is mechanical - no judgment
> calls.

---

## Commands

```bash
gofmt -l .          # empty output
go vet ./...        # clean
go build ./...      # compiles
go test ./...       # green
go test -race ./... # green (or nightly gate on large suites)
```

**Fill in for your project**: any project-specific lint config
(`.golangci.yml` and which linters are enabled), and the exact commands CI
runs.

---

## Checklist

### Formatting & Static

- [ ] `gofmt` clean (no manual formatting debates - the tool wins)
- [ ] `go vet` clean
- [ ] No new lint suppressions (`//nolint`) without a written reason

### Comments (see [code-quality.md](../shared/code-quality.md))

- [ ] Every exported identifier (type, func, const, var) has a doc comment
- [ ] Doc comments explain *why* and contracts, not what the name already says
- [ ] Comment updated in the same commit as the code it describes

### Errors (see [error-handling.md](./error-handling.md))

- [ ] No discarded errors (`_ = doThing()` needs a written justification)
- [ ] New failure paths classified: transient vs definitive
- [ ] Error text that leaves the process is shrunk/sanitized

### Concurrency (see [context-concurrency.md](./context-concurrency.md))

- [ ] New goroutines have an owner, a cancellation path, and a join
- [ ] Mutex scope documented; no I/O under lock
- [ ] `-race` clean on the touched packages

### Tests (see [testing.md](./testing.md))

- [ ] Every new behavior has a named `TestXxx_Behavior` test
- [ ] Boundary changes update the spec doc **and** the pinning test together
- [ ] No sleeps, no network, no map-order dependence in tests

### Dependencies (see [dependency-versions.md](../shared/dependency-versions.md))

- [ ] `go.mod` diff is intentional (no accidental upgrades)
- [ ] New dependency justified in the PR description (stdlib alternative
      considered)

### Specs

- [ ] If this change codifies a new convention -> update the spec doc in the
      same commit (specs rot the moment they lag the code)
