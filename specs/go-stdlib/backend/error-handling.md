# Error Handling

> Sentinel errors, classification before fallback, and sanitization where
> error text crosses a process boundary.

---

## Core Rules

### 1. Sentinel errors + `errors.Is` / `errors.As`

```go
// GOOD - leaf package defines sentinels; callers match with errors.Is.
// File: internal/app/errors.go (leaf package, imports nothing internal)
var ErrUpstreamUnavailable = errors.New("upstream unavailable")

// GOOD - a typed wrapper matches a sentinel via Is, and KEEPS the cause
// chain via Unwrap so errors.Is(err, context.Canceled) still works.
type upstreamError struct{ err error }

func (e *upstreamError) Error() string { return e.err.Error() }
func (e *upstreamError) Is(target error) bool {
    return target == ErrUpstreamUnavailable
}
func (e *upstreamError) Unwrap() error { return e.err } // do not omit

// GOOD - callers branch on identity, never on text.
if errors.Is(err, app.ErrUpstreamUnavailable) { ... }

var nf *NotFoundError
if errors.As(err, &nf) { /* nf.Name is available */ }

// FORBIDDEN - string matching on error text.
if strings.Contains(err.Error(), "timeout") { ... }
```

- Wrap with `%w` exactly once per layer as the error travels up; add context
  (`fmt.Errorf("fetch profile for %q: %w", name, err)`), never flatten.
- Do NOT stringify mid-chain: `fmt.Errorf("...: %s", err)` destroys the chain
  and any `errors.Is` downstream.

### 2. Classify before you fall back

**Every fallback, retry, or default-value path must answer "which error
classes may trigger me?" before it is written.** Only transient classes
(5xx, network errors, 429) mean "the answer is unavailable". A definitive
4xx is an *answer from a reachable upstream* - it must never trigger a
fallback, and an explicit `null` inside a 2xx body is the same class of
definitive answer.

```go
// FORBIDDEN - any error triggers the fallback; a revoked credential (401)
// would silently replay stale data.
data, err := fetch()
if err != nil {
    return cache.Value() // wrong on 401/403/422
}

// REQUIRED - gate on classification.
data, err := fetch()
if errors.Is(err, app.ErrUpstreamUnavailable) {
    return lastKnownGood() // only transient failures reach here
}
if err != nil {
    return err // definitive failures propagate as themselves
}
```

### 3. Sanitize where error text crosses a process boundary

Error text flows verbatim into API responses, logs, and agent/LLM context.
Two hazards are structural in Go:

- **Transport errors quote the full URL.** `net/http` reports failures as
  `*url.Error` whose text contains the full request URL - and the query
  string often carries injected credentials. Go strips userinfo passwords
  but **never** the query. Sanitize at the single point where transport
  errors are created: rebuild the `*url.Error` with scheme + host + path
  only, keeping `Op` and `Err` intact so cancellation semantics
  (`errors.Is(err, context.Canceled)`) survive.
- **Upstream error bodies are unbounded.** `fmt.Errorf("...: %s", body)` on
  a non-2xx inlines kilobytes of HTML into your error. Shrink: an HTML
  body collapses to status + `<title>`; anything else truncates (e.g., at
  300 bytes).

```go
// REQUIRED - reconstruct, do not string-replace. String-replacing literal
// secret values mangles unrelated text when the secret is short.
func sanitizeURLError(e *url.Error) *url.Error {
    if u, err := url.Parse(e.URL); err == nil {
        u.RawQuery = ""
        u.User = nil
        e.URL = u.String() // keep scheme+host+path
    }
    return e
}
```

Never "redact" by `strings.ReplaceAll` of literal credential values.

### 4. Not-found is not failure

Reserve a distinct path for "genuinely does not exist" (`*NotFoundError`
carrying the name, or an `(value, found)` return). Never reuse an outage
code for a not-found: a caller that receives "unavailable" will retry other
spellings, all futilely; one that receives "not found" stops.

---

## Project Sentinel Registry

**Fill in for your project** - every sentinel and wrapper type, its leaf
location, and what may consume it:

| Sentinel / type | Defined in | Matches via | Consumers |
| --------------- | ---------- | ----------- | --------- |
| `ErrUpstreamUnavailable` | `internal/app` | `errors.Is` | transport layer maps it to a uniform result |
| `ErrNotFound` (typed) | `internal/app` | `errors.As` | transport layer turns it into 404 / not-found payload |
| | | | |

Rule: only the layers named in the "Consumers" column may branch on a
sentinel. An `errors.Is` check appearing somewhere new is a design decision,
not a convenience.

---

## Retry & Error Matrix (canonical - http-api.md summarizes it for the choke point)

**Fill in for your project** (defaults shown are the recommended baseline):

| Condition | Behavior |
| --------- | -------- |
| 5xx / network error / 429 (and 421 where applicable) | retry with backoff, context-interruptible |
| 429 with parseable `Retry-After` | header replaces the first backoff, capped (30s) |
| retries exhausted (transient class) | wrap in the upstream sentinel; transport layer returns the uniform marked result |
| context canceled / deadline exceeded | abort immediately: no retry, no fallback, plain error |
| definitive 4xx | fail after ONE attempt; propagate as-is |
| explicit `null` in a 2xx body | a definitive answer - its own error, never a default value, never marked as an outage |
| HTML error body | collapse to status + `<title>` |
| other error body | truncate (300 bytes) |
| transport error text | sanitized: URL keeps scheme + host + path only |

---

## Common Mistakes

### Fallback fires on definitive errors

**Symptom**: revoked credentials or malformed input silently produce stale or
default data.

**Cause**: gating a fallback on `err != nil` instead of classifying first.

**Fix**: sentinels for the transient classes; every fallback branches on
`errors.Is` first. Pin with a test per class: transient triggers the
fallback, 4xx does not, cancellation does not.

### Error text leaks credentials

**Symptom**: `Get "https://api.example.com/v1/x?api_key=SECRET": timeout`
appears in logs or API payloads.

**Cause**: passing raw `*url.Error` upward from a layer that injects
credentials into the query string.

**Fix**: sanitize at creation (rebuild the URL, keep the cause chain); pin
with `TestFetch_TransportErrorsOmitCredentials`-style test asserting the key
never appears in error text.

### Unbounded upstream bodies in errors

**Symptom**: multi-KB HTML maintenance pages inline into error messages.

**Cause**: formatting the body into the error.

**Fix**: shrink rule above; two tests pin it (HTML -> title; other -> truncated).
