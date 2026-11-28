# Context & Concurrency

> Context propagation, mutex scope, and goroutine ownership.

---

## Context Rules

```go
// GOOD - ctx is the first parameter of every I/O-taking function.
func (s *Service) Fetch(ctx context.Context, name string) (*Record, error)

// FORBIDDEN - storing ctx in a struct field.
type Service struct {
    ctx context.Context // loses cancellation scope, leaks lifetimes
}
```

- Every outbound call (HTTP, DB, exec) receives and forwards the caller's
  `ctx`. A layer that drops `ctx` severs cancellation for everything below
  it.
- **Cancellation is final.** A canceled context is not an outage: no retry,
  no fallback, no default value. Check `ctx.Err()` before retry loops and
  make all sleeps context-interruptible:

```go
// REQUIRED - interruptible wait, not time.Sleep.
select {
case <-time.After(backoff):
case <-ctx.Done():
    return ctx.Err()
}
```

- Cancellation semantics must survive error wrapping: a sanitized transport
  error keeps its cause chain so `errors.Is(err, context.Canceled)` and
  `errors.Is(err, context.DeadlineExceeded)` still match after wrapping.

---

## Mutex Scope

**A mutex guards accounting, never execution.** Sleeps, network calls, and
retries run unlocked; only the shared bookkeeping around them is protected.

```go
// GOOD - read/update state under lock, act outside it.
func (c *Client) waitTurn(ctx context.Context) error {
    c.mu.Lock()
    wait := time.Until(c.lastReq.Add(c.gap))
    c.lastReq = time.Now().Add(...) // accounting
    c.mu.Unlock()
    if wait <= 0 {
        return nil
    }
    return sleepCtx(ctx, wait) // UNLOCKED
}

// FORBIDDEN - holding the lock across I/O. Every other caller serializes
// behind one slow request.
c.mu.Lock()
defer c.mu.Unlock()
resp, err := c.http.Do(req) // slow call under lock
```

- Keep critical sections to a few lines: read fields, compute, write fields,
  unlock. If a method under lock calls a method that also takes the lock,
  you have a deadlock or an abstraction bug - restructure, don't reach for
  the reentrant workaround.
- Document in the type's doc comment what the mutex does and does not guard
  (one sentence: "mu guards only the rate-limit accounting; sleeps and
  retries run unlocked").

---

## Goroutine Ownership

**Whoever starts a goroutine owns its lifecycle**: it must be cancelable and
it must be joined (or its completion explicitly documented as fire-and-forget
with a bounded lifetime).

```go
// GOOD - owner cancels, owner waits.
ctx, cancel := context.WithCancel(parent)
defer cancel()
g, ctx := errgroup.WithContext(ctx)
g.Go(func() error { return worker(ctx, ch) })
if err := g.Wait(); err != nil { ... } // join before returning

// FORBIDDEN - fire-and-forget with no handle.
go s.flush(ctx) // leaks on shutdown; races with s.Close(); panic is unrecoverable
```

- Every goroutine must have a termination path: `ctx.Done()`, a closed
  channel, or `errgroup` teardown.
- A goroutine that sends on a channel must know the receiver's exit plan -
  the classic leak is a send on an unbuffered channel whose receiver already
  returned. Use a `done` channel or buffered size-1 for "latest value" drops.
- `panic` in a goroutine kills the process. Recover only at the top of a
  worker you deliberately run untrusted work in; never swallow it.

---

## Shared State Checklist

Before adding any new shared mutable state:

- [ ] Can it be immutable? (build it once, never mutate)
- [ ] Can ownership be confined to one goroutine?
- [ ] If a mutex is truly needed: what exactly does it guard? Write it down.
- [ ] Is there a lock-ordering rule when two mutexes are involved? State it,
      and never acquire them in the other order.
- [ ] Does the race detector cover it in CI? (`go test -race ./...`)

---

## Common Mistakes

### Slow caller parks everyone

**Symptom**: one hung upstream request freezes every concurrent call.

**Cause**: mutex held across network I/O (see Mutex Scope).

**Fix**: account under lock, execute unlocked; pin with a test that fires two
concurrent calls against a server that delays the first response and asserts
the second call's total wait is bounded.

### Goroutine outlives its request

**Symptom**: goroutine count grows after repeated requests; shutdown hangs.

**Cause**: `go` without a cancel/join path (see Goroutine Ownership).

**Fix**: `errgroup` + derived context; pin with a test asserting zero leaked
goroutines after N requests (`runtime.NumGoroutine` before/after with slack - or goleak in TestMain for flake-sensitive sites).

### Cancellation retried anyway

**Symptom**: client cancel takes the full retry budget before returning.

**Cause**: retry loop not checking `ctx.Err()`, or sleeps not
context-interruptible.

**Fix**: check-and-abort at loop top + interruptible select (see Context
Rules); pin with a test that cancels mid-backoff and asserts prompt return.
