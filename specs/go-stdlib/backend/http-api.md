# HTTP API

> stdlib `net/http` conventions, the single outbound choke point, timeouts,
> and retry classification.

---

## Inbound: stdlib `ServeMux` First

Go 1.22+ `ServeMux` supports method + pattern routing - enough for most
services:

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /records/{id}", s.handleGetRecord)
mux.HandleFunc("POST /jobs", s.handleCreateJob)
srv := &http.Server{
    Addr:              addr,
    Handler:           mux,
    ReadHeaderTimeout: 5 * time.Second,  // REQUIRED - slowloris protection
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      30 * time.Second,
    IdleTimeout:       120 * time.Second, // the remaining field of the standard set
}
```

| Option | When it's justified |
| ------ | ------------------- |
| stdlib `ServeMux` | default - always start here |
| `chi` | middleware ecosystem / nested route groups at scale |
| `echo` / `gin` | team standard, or an existing middleware/validation ecosystem the project depends on (raw router overhead is negligible vs stdlib) |

Moving off stdlib is a deliberate decision with a written reason, not a
default.

- Handlers stay thin: parse input -> call `service` -> shape the response.
  Business logic does not live in handlers.
- Request parsing validates once, early; a validation failure never reaches
  the network (see [error-handling.md](./error-handling.md)).

### Graceful Shutdown (required for long-running services)

```go
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()

errCh := make(chan error, 1)
go func() { errCh <- srv.ListenAndServe() }() // owner cancels, owner waits

select {
case err := <-errCh:
    // failed to start, or Serve returned an error
case <-ctx.Done():
}

shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
if err := srv.Shutdown(shutdownCtx); err != nil {
    slog.Error("graceful shutdown failed", "err", err) // in-flight requests force-closed
} // drains in-flight requests; goroutines joined per ownership rules
```

Every long-running server gets this lifecycle: signal context, `Shutdown`
with a deadline, and goroutines that observe cancellation (see
[context-concurrency.md](./context-concurrency.md)). `ListenAndServe` always
returns `http.ErrServerClosed` after a deliberate `Shutdown` - handle or
ignore it explicitly, never treat it as a failure.

---

## Outbound: The Single Choke Point

**All outbound HTTP goes through one client type.** Rate limiting, credential
injection, retries, body caps, and error sanitization are written once there
and nowhere else. Ad-hoc `http.Get` scattered across the codebase is
forbidden - each one is an un-throttled, un-sanitized, un-retried request.

```go
// GOOD - one method is the only place a request leaves the process.
func (c *Client) Get(ctx context.Context, path string, params map[string]string) ([]byte, error) {
    req := c.buildRequest(ctx, path, params) // credential injection lives here
    return c.doWithRetry(ctx, req)           // retry loop lives here
}

// FORBIDDEN - a second path to the network.
func (c *Client) quickProbe(url string) bool {
    resp, err := http.Get(url) // no throttle, no retry, no sanitization
    return err == nil
}
```

The choke point owns, in order:

1. **Rate-limit accounting** - wait your turn before the request (gap tiers:
   explicit override > credentialed > anonymous); mutex guards the
   accounting only, sleeps run unlocked (see
   [context-concurrency.md](./context-concurrency.md)).
2. **Credential injection** - only when both login and key are non-empty; an
   empty credential must never silently degrade an authenticated caller.
3. **Retry loop** - see classification below; ctx-interruptible backoffs.
4. **Body lifecycle** - bound the response read (e.g., `io.LimitReader`, 5
   MB cap) so a huge upstream response cannot exhaust memory, then
   `resp.Body.Close()` unconditionally - drain a few KB first when reusing
   connections. A skipped close is fd exhaustion and pool starvation.
5. **Error shrink + sanitization** - before any error escapes the client
   (see [error-handling.md](./error-handling.md)).

---

## Retry Classification (summary - canonical matrix in [error-handling.md](./error-handling.md))

Exactly three transient classes are retryable: **5xx**, **network/transport
errors**, **429** (and 421 where applicable). Everything else answers after
one attempt.

| Condition | Behavior |
| --------- | -------- |
| 5xx / transport / 429 | retry (2 retries, exponential 1s/3s baseline), ctx-interruptible |
| 429 with `Retry-After` | parseable value (capped, e.g., 30s) replaces the first backoff |
| ctx canceled | abort immediately, no retry |
| definitive 4xx (401/403/404/422) | one attempt, error propagated |
| response body exceeds cap | parse/serve error, not retried |

A parseable-but-wrong-shape 2xx is a parse error - it is an answer from a
reachable upstream, not an outage: never retried like a 5xx, never masked as
"unavailable".

---

## JSON Conventions

- Encode/decode with `encoding/json`; field tags on every struct field
  (`json:"view_count,omitempty"`) - untagged fields are a serialization bug
  waiting to happen (see [go-pitfalls.md](../big-question/go-pitfalls.md)).
- `omitempty` on optional fields so the payload stays stable; payload shape
  stability is pinned by byte-identical tests (see [testing.md](./testing.md)).
- Numbers that upstream may send as `null` decode into `*float64` / `*int`
  pointers, not zero-values - a missing value must stay distinguishable
  from a zero.

---

## Common Mistakes

### Second path to the network

**Symptom**: one endpoint is throttled and sanitized, another times out
unhandled with credentials in its error.

**Cause**: a convenience `http.Get` bypassing the client.

**Fix**: route through the choke point; if the client lacks the capability,
add a method there - that is the design working.

### Client without timeouts

**Symptom**: requests hang forever; goroutines pile up.

**Cause**: `&http.Client{}` - no `Timeout`, no per-request deadline.

**Fix**: every client gets a `Timeout` or every request a `ctx` deadline
(preferred); every server gets `ReadHeaderTimeout`. Pin with a test using an
`httptest` server that sleeps past the deadline.
