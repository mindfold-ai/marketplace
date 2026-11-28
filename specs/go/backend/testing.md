# Testing

> Table-driven tests, mocks over interfaces, and the test-enforced boundary
> convention.

---

## Test Naming & Structure

```go
// REQUIRED - Test<Subject>_<Behavior>, one behavior per test.
func TestGet_NonRetryable4xxReturnsAfterOneAttempt(t *testing.T)
func TestSearchPosts_TagLimitFallback(t *testing.T)

// REQUIRED - table-driven for logic with input/output variations.
func TestScan_TermClassification(t *testing.T) {
    tests := []struct {
        name string
        in   string
        want termClass
    }{
        {"metatag is free", "order:random", classMeta},
        {"colon tag is content", "honkai:_star_rail", classContent},
        {"wildcard refused", "a*", classRefused},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := classify(tt.in)
            if got != tt.want {
                t.Fatalf("classify(%q) = %v, want %v", tt.in, got, tt.want)
            }
        })
    }
}
```

- The behavior lives in the test name. `TestClient` / `TestService1` are
  forbidden - a failing name must say what broke.
- Extract pure logic into private functions taking explicit params so the
  table covers the decision, not the I/O around it.
- Use `t.Fatalf`/`t.Errorf` with the relevant inputs in the message; never a
  bare `assert` library import - stdlib comparisons suffice.

---

## Mocks over Interfaces

Mocks are plain structs defined in the **consumer's** `_test.go` file,
implementing the interface the consumer declared (see
[directory-structure.md](./directory-structure.md)):

```go
// File: internal/service/service_test.go - the mock lives with its consumer.
type mockFetcher struct {
    tags []byte
    err  error
}

func (m *mockFetcher) FetchTags(ctx context.Context, p map[string]string) ([]byte, error) {
    return m.tags, m.err
}
```

- No mock-generation framework, no shared `mocks` package - a mock you can
  read in ten lines keeps tests honest.
- A mock may record calls (`calls []string`) when the test asserts
  *interaction* (e.g., "the site-count request fired exactly once"), not just
  output.

---

## HTTP Dependencies: `httptest`

```go
srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    if r.URL.Query().Get("api_key") == "" {
        t.Error("credentials not injected")
    }
    w.WriteHeader(http.StatusServiceUnavailable)
}))
defer srv.Close()
client := api.NewClient(srv.URL, api.WithReqGap(0))
```

- Every api-layer test disables real throttling (`WithReqGap(0)` and zeroed
  backoff fields). **No test sleeps.** The one exception is a deliberately
  short `Retry-After` proving the header path.
- The handler asserts on the *request* (method, path, params, headers) -
  that is the contract the test pins.

---

## Test-Enforced Boundaries

The most valuable specs in a Go codebase are behaviors someone could
accidentally break. Convention:

1. Every boundary stated in these spec docs names its pinning test(s).
2. Changing the boundary means changing the spec **and** the test in the
   same commit - a spec without its test has drifted, a test without a spec
   is undocumented behavior.

Boundary classes worth pinning (each with a named test):

| Boundary | What the test asserts |
| -------- | --------------------- |
| Error classification | transient -> marked/retried; definitive -> one attempt, unmarked; cancellation -> no retry |
| Uniform failure result | every entry point returns the same failure shape |
| Credential hygiene | error text and logs never contain the credential |
| Payload shape | byte-identical JSON for unchanged behavior (guards accidental field additions) |
| Concurrency | N concurrent calls trigger the shared work exactly once |
| Local validation | invalid input rejected before any network request (assert the server saw zero hits) |

**Fill in for your project**: list your boundaries + pinning test names as
they appear, one row each, in `big-question/cross-layer-contract.md`.

---

## Determinism Checklist

- [ ] No real time: inject gaps, backoffs, clocks; `time.Sleep` in a test is a bug
- [ ] No network: `httptest` for HTTP, mocks for everything else
- [ ] No order dependence on maps - sort before comparing
- [ ] Goroutines under test are joined (or the test polls with a deadline)
- [ ] `t.Cleanup` for anything a `defer` can't reach (servers, temp dirs)
- [ ] Registry/env-sensitive tests are explicitly gated (a dedicated env var),
      never silently skipped

---

## What Runs in CI

| Check | Command | Gate |
| ----- | ------- | ---- |
| Unit tests | `go test ./...` | every push |
| Race detector | `go test -race ./...` | every push (or nightly on a large suite) |
| Static check | `go vet ./...` | every push |
| Online/integration smoke | (project-specific) | scheduled only - it is the canary for upstream API drift, not a merge gate |

**Fill in for your project**: exact CI stages and any test tags
(`-short` splits, build tags for registry-touching tests).
