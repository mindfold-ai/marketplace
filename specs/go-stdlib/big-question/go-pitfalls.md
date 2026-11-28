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
func (s *Service) Find(name string) (Finder, error) {
    r := s.find(name) // *Result; nil when not found
    return r, nil     // BUG: typed nil boxed into Finder -> err != nil upstream
}

// FORBIDDEN just the same - a helper that hides the boxing.
func wrap(r *Result) Finder { return r }

// REQUIRED - return a literal nil at the interface boundary.
func (s *Service) Find(name string) (Finder, error) {
    r := s.find(name)
    if r == nil {
        return nil, nil    // nil interface, not typed nil
    }
    return r, nil
}

func wrap(r *Result) Finder {
    if r == nil {
        return nil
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

**Pin it**: a test that fans out over a loop with goroutines typically
catches it when values differ per iteration - but under pre-1.22 semantics
the pin is probabilistic (a goroutine reading its own iteration's value can
pass flakily), so keep per-iteration binding regardless of the test.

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

**Pin it**: `runtime.NumGoroutine()` before/after N operations (with slack
for runtime background goroutines) is the zero-dependency pin but is
notoriously flaky; prefer `go.uber.org/goleak` in `TestMain` for concurrency
sites that matter. Run one pin per new concurrency site.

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

Version gate, same style as the loop-variable entry: the reusable
`timer.Reset` form without a drain is safe only when `go.mod` declares
`go 1.23` or later (new timer semantics: `Reset`/`Stop` discard stale
values). Under a `go 1.22` module directive the old buffered-channel
semantics apply - a timer that fired between iterations makes the next
select take the timeout branch instantly - so either Stop-and-drain after
each fire or keep `time.After` and accept the allocation. (Go 1.23+ also
collects unreached `time.After` timers earlier, but the allocation cost
still makes the reusable form the default in hot paths.)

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
// FORBIDDEN - ViewCount never appears; name is emitted as "name" by luck.
type Record struct {
    viewCount int    // unexported -> dropped
    Name      string // no tag -> breaks on any rename
}

// REQUIRED - exported + explicit tag + omitempty where optional.
type Record struct {
    ViewCount int    `json:"view_count,omitempty"`
    Name      string `json:"name"`
}
```

Related: a nullable upstream value decoded into a non-pointer zero-value
type loses the null/zero distinction - use `*int` / `*float64` (see
[backend/http-api.md](../backend/http-api.md)).

**Pin it**: byte-identical payload tests for stable shapes (see
[backend/testing.md](../backend/testing.md)).

---

## Pointer-to-loop-struct in tables

**Symptom**: a table-driven test (or batch builder) where every entry ends up
identical - the last one.

**Cause**: taking `&entry` of the `range` variable (pre-1.22 semantics) or
storing a pointer to a reused buffer.

**Fix**: same as loop variable capture - bind per iteration or copy the
value.

---

## Nil map write

**Symptom**: `panic: assignment to entry in nil map` - at the write site,
not the declaration.

**Cause**: `var m map[string]T` declares a nil map. Reads and len() are fine
on a nil map; the first write panics. The zero-value `map` field of a struct
that skipped its constructor has the same property.

```go
// FORBIDDEN - m is nil; reads work, this write panics.
var m map[string]int
m["k"] = 1

// REQUIRED - make before write.
m := make(map[string]int)
m["k"] = 1
```

**Pin it**: the crash is loud, but it surfaces far from the declaration -
a constructor test that exercises every exported method of a fresh zero
value catches the struct-field variant before it ships.
