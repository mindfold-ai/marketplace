# Directory Structure

> Go layout conventions: `cmd/` + `internal/`, dependency direction, and where
> interfaces live.

---

## The Standard Skeleton

Go projects converge on one layout. Start here, deviate only with a reason:

```
<module>/                      # repo root, go.mod lives here
├── cmd/
│   └── <binary-name>/
│       └── main.go            # wiring + subcommand routing ONLY
├── internal/                  # compiler-enforced private code
│   ├── api/                   # outbound clients (HTTP, DB, upstream services)
│   ├── service/               # business logic; depends on interfaces, not concretions
│   ├── <transport>/           # inbound adapters: httpapi, mcp, cli, grpc, ...
│   └── app/                   # leaf package: version vars, sentinels, shared constants
├── internal/<pkg>/data/       # embedded assets (go:embed), if any
├── go.mod
└── README.md
```

Rules that are not negotiable:

- **`main.go` routes, nothing else.** It parses the subcommand, wires concrete
  implementations into interfaces, and calls into `internal/`. No business
  logic, no I/O beyond what routing needs.
- **`internal/` is the default.** Anything not explicitly meant for other
  modules to import goes there - the compiler enforces it.
- **One package per concern.** `api` owns outbound calls; `service` owns
  logic; the transport layer owns protocol shaping. When a package name
  becomes `utils`, `helpers`, or `common`, stop - that is a grab-bag forming.

---

## Dependency Direction

Dependencies point one way, from transport -> logic -> adapters -> leaf:

```
cmd/<name> -> internal/<transport> -> internal/service -> internal/api -> internal/app
                                                        (leaf: sentinels, version)
```

- A layer talks to the next layer **through an interface defined in the
  consumer's package**, not in the implementation's package. The consumer
  states what it needs; the producer satisfies it. This keeps mocks local to
  the tests that need them.
- The leaf package (`app` or similar) imports nothing internal. Sentinels,
  version vars, and error codes that several layers must share live there.
- **Never** a cycle. `go list -deps` or a failed build will tell you; when it
  happens, move the shared type down a level, not sideways.

**Fill in for your project**: draw your actual arrow diagram and list the
interface seams:

```markdown
cmd/<name> -> internal/____ -> internal/____ -> internal/____

Interfaces (defined at consumer side):
| Interface | Defined in | Implemented by | Pinned by |
| --------- | ---------- | -------------- | --------- |
|           |            |                |           |
```

---

## Interface Placement

```go
// GOOD - the consumer defines the narrow interface it needs.
// File: internal/service/store.go (package service)
type UserRepository interface {
    FindByEmail(ctx context.Context, email string) ([]byte, error)
}

// BAD - the implementation forces every consumer to know its full surface.
// File: internal/db/client.go (package db)
type Client struct{ /* 30 methods, 12 fields */ } // consumers import db and take *Client
```

- Interfaces stay small (1-3 methods) and grow at the consumer.
- Mocks are plain structs in the consumer's `_test.go` files. No mock
  generation framework unless a project-wide decision says otherwise.

---

## Package Design (modularity rules)

Layout says where code lives; these rules keep each package modular.

### Exported surface is API

- Every export is a maintenance contract: before exporting, answer "which
  package outside this one consumes it?" Default to unexported; export when
  another layer genuinely needs it.
- Changing an exported signature is a breaking change for consumers - treat
  it with the same care as a dependency upgrade, and pin it with tests.

### One concept per package

- A package owns one concern. When the doc comment and the file list tell two
  different stories, split.
- Split signals: the name needs an "and" (`storagecache`), tests need two
  unrelated setups to cover one package, or an import cycle is looming.
- Do NOT split preemptively. One 8-file package serving one concern is
  healthier than two 4-file packages coupled to each other - merging later
  is cheap, untangling is not.

### Accept interfaces, return structs

```go
// GOOD - the caller hands you a narrow interface; you return a concrete
// type so consumers keep full access without inheriting your abstraction.
func NewEngine(store KVStore) *Engine

// FORBIDDEN - returning an interface pins the surface at birth and
// forecloses the consumer-side interface pattern (see Interface Placement).
func NewEngine(store KVStore) KVEngine
```

### Functional options for constructor configuration

```go
type Option func(*Client)

// WithReqGap overrides the request gap; zero is valid (tests use it).
func WithReqGap(d time.Duration) Option { return func(c *Client) { c.gap = d } }

func NewClient(baseURL string, opts ...Option) *Client {
    c := &Client{baseURL: baseURL, gap: defaultGap} // required args positional, sane defaults
    for _, opt := range opts {
        opt(c)
    }
    return c
}
```

- Required parameters stay positional; options cover optional configuration
  only. An option value of zero must mean "disable", never "unset".
- Past ~5 options, or when options must be validated together, switch to a
  config struct - the idiom serves clarity, not line count.

---

## Naming Conventions

| Thing | Rule | Example |
| ----- | ---- | ------- |
| Package name | short, lowercase, singular, no underscores | `api`, `service`, `catalog` |
| File name | lowercase, underscores between words | `rate_limit.go`, `user_profile.go` |
| Interface | behavior noun, `-er` suffix when natural | `UserRepository`, `Store` |
| Test file | mirrored name + `_test.go` | `client.go` -> `client_test.go` |
| Test func | `TestXxx_Behavior` | `TestFetch_RetriesExhaustedErrors` |

- Avoid `internal/pkg/`, `internal/lib/`, `internal/models/` - names that say
  nothing. Name for what the code *is* (`catalog`), not what it *holds*
  (`models`).
- One `package main` per binary under `cmd/`; shared code it needs is lifted
  into `internal/`, never duplicated between binaries.

---

## Module Boundary: one go.mod or many?

- **Single module** (`go.mod` at repo root) is the default and fits almost
  everything, including multi-binary repos.
- Reach for a workspace (`go.work`) only when a genuinely separate module
  exists (e.g., a generated SDK with its own release cycle).

**Fill in for your project**: module path, single vs workspace, and the list
of binaries under `cmd/`.
