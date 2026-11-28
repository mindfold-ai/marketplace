# Code Quality

> Mandatory rules that apply to all Go code in the project.

---

## Doc Comments on Every Exported Identifier

Every exported type, function, method, const, and var carries a doc comment.
This is both Go convention (`go vet`, pkg.go.dev) and the project's contract:

```go
// GOOD - states the responsibility and the contract, not the signature.
// Client is the single choke point for all outbound API requests.
// It owns rate limiting, credential injection, retry classification, and
// error sanitization; nothing else in the codebase performs HTTP requests.
type Client struct { /* ... */ }

// ResolveEmails normalizes and resolves a batch of addresses through the
// batch endpoint - one request for the whole list, unlike the single-name
// lookup it wraps.
func (c *Client) ResolveEmails(ctx context.Context, emails []string) ([]Contact, error)

// FORBIDDEN - restates the name, adds nothing.
// ResolveEmails resolves emails.
func (c *Client) ResolveEmails(...) (...)

// FORBIDDEN - exported, undocumented.
func NewRegistry() *Registry
```

- Comments follow the language standard (`// FuncName does ...`), start with
  the identifier name, and are plain prose - no Markdown headings inside.
- Simple getters/setters, constructors, and obvious one-liners need no
  comment.
- A code change that invalidates a comment updates the comment **in the same
  commit** - a stale contract comment is worse than none.

---

## Forbidden Patterns

Project-wide bans. Each has a concrete failure mode behind it:

### Interface pollution

```go
// FORBIDDEN - an interface with no second implementation and no consumer
// declaring it. This is speculation, not abstraction.
type TagProvider interface { /* 12 methods */ } // one impl, zero mocks

// REQUIRED - concrete types by default; interfaces appear when a consumer
// needs the seam (test mock, second implementation, layer boundary).
```

### Package-level mutable state

```go
// FORBIDDEN - hidden global that orders tests and races at scale.
var cache = map[string][]byte{}

// REQUIRED - state belongs to a type, initialized by its constructor,
// lifecycle owned by main.
```

Exception: genuinely process-wide values that are set once at startup
(`slog.SetDefault`, an injected version var).

### `init()` doing work

```go
// FORBIDDEN - ordering-sensitive side effects at import time.
func init() { os.MkdirAll(dataDir, 0o755); loadConfig() }

// REQUIRED - explicit start/teardown from main; import must stay pure.
```

### Discarded errors

```go
// FORBIDDEN - silent failure.
_ = w.Flush()

// REQUIRED - handle it or comment why it is safe to ignore (and why).
if err := w.Flush(); err != nil {
    return fmt.Errorf("flush results: %w", err)
}
```

### Grab-bag packages

`utils`, `helpers`, `common`, `misc` are forbidden package names. A function
that "could be used anywhere" belongs to the package whose concern it serves;
when two packages need the same helper, that helper earns a real package
name.

---

## Static Analysis Gates

| Gate | Expectation |
| ---- | ----------- |
| `gofmt` | always clean |
| `go vet` | always clean |
| `go test -race` | green on touched packages |
| errcheck-class lints (if configured) | no new suppressions without a written reason |

**Fill in for your project**: linter config file, enabled linter list, and
any project-specific bans beyond the ones above.
