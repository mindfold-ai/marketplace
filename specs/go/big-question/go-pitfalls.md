# Go Pitfalls

> The Go-specific traps that produce silent wrong behavior. Each entry:
> symptom -> cause -> fix -> how to pin it. Written from production failures,
> not from style preference.

---

## Typed nil

<a id="typed-nil"></a>

**Symptom**: `err != nil` is true even though the error "should" be nil; or a
nil-check `if v != nil` passes and the next line panics anyway.

**Cause**: an interface holding a typed nil pointer is not a nil interface.
Returning a concrete `(*T)(nil)` into an `error` / interface variable makes
the interface non-nil.

```go
// FORBIDDEN - returns a non-nil interface wrapping a nil pointer.
func (s *Service) find(name string) *Result { return nil }
func (s *Service) Find(name string) (Finder, error) {
    r := s.find(name)
    return r, nil          // fine
}
func wrap(r *Result) Finder { return r } // typed nil -> non-nil interface

// REQUIRED - return a literal nil at the interface boundary.
func wrap(r *Result) Finder {
    if r == nil {
        return nil         // nil interface, not typed nil
    }
    return r
}
```

**Pin it**: a test that returns the not-found case through every layer that
boxes the concrete type into an interface, asserting `err == nil` (or the
interface is nil) at the far end.

---

## Slice aliasing

<a id="slice-aliasing"></a>

**Symptom**: two "independent" structs mutate each other's data; an append
"corrupts" a field that was never touched.

**Cause**: slices share backing arrays. A sub-slice, a struct copy, or an
`append` within capacity all write into the same memory.

```go
// FORBIDDEN - tags and result.Tags share one backing array.
tags := make([]string, 4, 8)
result := Post{Tags: tags[:2]}
result.Tags[0] = "overwritten" // tags[0] changed too
result.Tags = append(result.Tags, "x") // may still write into tags' array

// REQUIRED - copy when the lifetime or ownership differs.
own := make([]string, len(tags))
copy(own, tags)
```

**Pin it**: a test that mutates one copy and asserts the other is unchanged
for every struct that stores slices taken from caller input.

---

## Loop variable capture (before Go 1.22)

**Symptom**: every goroutine/closure in a loop uses the last iteration's
value.

**Cause**: before Go 1.22 the loop variable is one variable reused per
iteration. (Go 1.22+ makes it per-iteration **only when `go.mod` declares
`go 1.22` or later** - an old `go` directive keeps the old semantics.)

```go
// FORBIDDEN on go < 1.22 in go.mod - all goroutines see the final id.
for _, id := range ids {
    go func() { use(id) }()
}

// REQUIRED - pass as an argument (works on every version).
for _, id := range ids {
    id := id // pre-1.22 also: rebind
    go func() { use(id) }()
}
// or: go func(id string) { use(id) }(id)
```

**Pin it**: any test that fans out over a loop with goroutines inherently
catches it when values differ per iteration - keep one such test per fan-out
site.

---

## Goroutine leaks

**Symptom**: goroutine count grows with traffic; shutdown hangs; `-race`
findings after test end (a leaked goroutine touching state).

**Cause**: `go` without a termination path - send on a channel nobody reads,
or a loop that never observes `ctx.Done()`.

```go
// FORBIDDEN - the receiver returned; this send blocks forever.
go func() { results <- compute() }()

// REQUIRED - sender observes cancellation.
go func() {
    select {
    case results <- compute():
    case <-ctx.Done():
    }
}()
```

**Pin it**: a `TestNoGoroutineLeak` helper comparing `runtime.NumGoroutine()`
before/after N operations (with slack for runtime background goroutines), run
per new concurrency site.

---

## `time.After` in hot loops

**Symptom**: memory grows under sustained load; timers pile up until the
tick fires.

**Cause**: `time.After` allocates a timer that lives until it fires - a
per-iteration `select` with `time.After(d)` creates and abandons one timer
per message.

```go
// FORBIDDEN in a hot loop.
for msg := range ch {
    select {
    case <-msg:
    case <-time.After(timeout): // new timer every message
    }
}

// REQUIRED - one reusable timer reset per iteration.
timer := time.NewTimer(timeout)
defer timer.Stop()
for msg := range ch {
    timer.Reset(timeout)
    select {
    case <-msg:
    case <-timer.C:
    }
}
```

(Go 1.23+ collects unreached `time.After` timers earlier; the allocation
cost still makes the reusable-timer form the default in hot paths.)

---

## Concurrent map access

**Symptom**: `fatal error: concurrent map writes` - a crash, not a panic
(not recoverable).

**Cause**: a map touched by two goroutines without a mutex.

**Fix**: mutex around every access (accounting only, not I/O - see
[context-concurrency.md](../backend/context-concurrency.md)), or
`sync.Map` only for the specific write-once/read-many cache shape it is
designed for.

**Pin it**: `-race` in CI catches it when the test actually runs concurrent
callers - keep at least one concurrency test per shared map.

---

## Map iteration order dependence

**Symptom**: tests/outputs flip-flop between runs.

**Cause**: map iteration is randomized **by design**; code that iterates a
map and appends in order produces different orders per run.

```go
// REQUIRED - sort keys before ordered consumption.
keys := make([]string, 0, len(m))
for k := range m {
    keys = append(keys, k)
}
sort.Strings(keys)
```

**Pin it**: comparing sorted output; a map-order-dependent test fails
flakily within a few CI runs.

---

## `defer` in a loop

**Symptom**: file handles/rows "leak" until the function ends; too many open
files under a batch.

**Cause**: `defer` runs at **function** exit, not iteration exit.

```go
// FORBIDDEN - N files held open until function return.
for _, path := range paths {
    f, _ := os.Open(path)
    defer f.Close()
}

// REQUIRED - scope per iteration.
for _, path := range paths {
    if err := func() error {
        f, err := os.Open(path)
        if err != nil { return err }
        defer f.Close()
        return process(f)
    }(); err != nil {
        return err
    }
}
```

---

## err shadowing

**Symptom**: function returns nil on failure.

**Cause**: `:=` inside a block shadows the named return / outer `err`.

```go
// FORBIDDEN - inner err shadows; outer return sees stale nil.
func run() (err error) {
    if ok {
        data, err := load() // shadows err
        use(data)
    }
    return err // nil even when load failed
}

// REQUIRED - `=` when the variable already exists.
var data []byte
if ok {
    data, err = load() // assigns the outer err
    if err != nil { return err }
}
```

---

## JSON: unexported & untagged fields

**Symptom**: a field silently missing from the payload; an API consumer sees
an empty value that the struct clearly holds.

**Cause**: `encoding/json` marshals only **exported** fields, and untagged
fields follow Go naming (case-sensitive mismatch with the wire format); an
exported field without a tag is a rename away from breaking.

```go
// FORBIDDEN - PostCount never appears; name is emitted as "name" by luck.
type Tag struct {
    postCount int      // unexported -> dropped
    Name      string   // no tag -> breaks on any rename
}

// REQUIRED - exported + explicit tag + omitempty where optional.
type Tag struct {
    PostCount int    `json:"post_count,omitempty"`
    Name      string `json:"name"`
}
```

Related: a nullable upstream value decoded into a non-pointer zero-value
type loses the null/zero distinction - use `*int` / `*float64` (see
[backend/http-api.md](../backend/http-api.md)).

**Pin it**: byte-identical payload tests for stable shapes (see
[backend/testing.md](./backend/testing.md)).

---

## Pointer-to-loop-struct in tables

**Symptom**: a table-driven test (or batch builder) where every entry ends up
identical - the last one.

**Cause**: taking `&entry` of the `range` variable (pre-1.22 semantics) or
storing a pointer to a reused buffer.

**Fix**: same as loop variable capture - bind per iteration or copy the
value.
