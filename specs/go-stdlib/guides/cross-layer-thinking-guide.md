# Cross-Layer Thinking Guide

> **Purpose**: Think through data flow across layers before implementing.

---

## The Problem

**Most bugs happen at layer boundaries**, not within layers.

Common cross-layer bugs:

- The api layer returns format A, the transport layer expects format B
- The store keeps X, the service transforms to Y, but loses data in between
- Multiple layers implement the same classification differently

---

## Before Implementing Cross-Layer Features

### Step 1: Map the Data Flow

Draw out how data moves:

```
Source -> Validate -> Transform -> Store/Forward -> Retrieve -> Shape -> Respond
```

For each arrow, ask:

- What format is the data in?
- What could go wrong?
- Who is responsible for validation?

### Step 2: Identify Boundaries

| Boundary | Common Issues |
| -------- | ------------- |
| Transport <-> Service | type mismatches, missing fields, double validation |
| Service <-> API/Store | null handling, sentinel wrapping |
| Your API <-> External caller | JSON shape drift, error text leaking internals |
| Package <-> Package | import cycles, interface ownership |

### Step 3: Define Contracts

For each boundary:

- What is the exact input format?
- What is the exact output format?
- What errors can occur, and how are they classified?

Write the answers down for load-bearing behaviors - see
[Cross-Layer Contract](../big-question/cross-layer-contract.md) for the
format.

---

## Common Cross-Layer Mistakes

### Mistake 1: Implicit Format Assumptions

**Bad**: assuming the upstream date/number format without checking.

**Good**: explicit conversion at the boundary; decode into a dedicated wire
type, then convert to the domain type.

### Mistake 2: Scattered Validation

**Bad**: validating the same input in multiple layers.

**Good**: validate once at the entry point; deeper layers trust the contract
(and assert it in tests).

### Mistake 3: Leaky Abstractions

**Bad**: the transport handler knows the store's schema.

**Good**: each layer only knows its neighbors, through the interface the
consumer declares.

### Mistake 4: Every Consumer Parses The Same Payload

**Bad**: each handler decodes raw bytes and picks fields inline:

```go
// FORBIDDEN - every consumer owns a private version of the payload contract.
var raw map[string]any
_ = json.Unmarshal(body, &raw)
thread, _ := raw["thread"].(string)
labels, _ := raw["labels"].([]any) // silent zero-value on any drift
```

**Good**: decode once at the payload boundary, export typed structs and
helpers:

```go
// REQUIRED - one owner of the wire contract.
type Event struct {
    Thread string   `json:"thread"`
    Labels []string `json:"labels,omitempty"`
}

func decodeEvent(body []byte) (Event, error) { ... } // validates shape
```

**Rule**: for JSON payloads, append-only logs, RPC messages, or config files,
create one owner for:

- the wire type definitions (with explicit tags)
- decoding/normalization from raw bytes
- derived projections other packages consume

Rendering code may format fields, but it must not redefine the payload
contract.

---

## Mode-Detection Probe Checklist

When the program auto-detects a mode by probing a remote resource (e.g.,
fetching an index to decide marketplace vs direct download, or a capabilities
endpoint to pick a protocol version):

### Before implementing:

- [ ] The probe runs in **ALL** code paths that use the result (interactive,
      scripted, flag combinations)
- [ ] "Not found" (404) vs transient errors are distinguished - don't treat
      both as "absent"
- [ ] Transient errors **abort or retry**, never silently switch modes
- [ ] Shared state (caches, prefetched data) is **reset** when the context
      changes (e.g., the user switches source)
- [ ] Shortcut paths (flags that skip the picker) use the same
      error-handling quality as the probed path - check that downstream
      functions don't call catch-all wrappers

### After implementing:

- [ ] Trace every path from probe result to the mode-decision branch - no
      fallthrough
- [ ] External format contracts (URL schemes, registry keys) are tested or
      documented as comments
- [ ] Reads consume the **complete** response before parsing - never parse a
      fixed-size prefix as full JSON
- [ ] Composite identifiers reconstructed from parts keep every field in the
      correct position (`provider:repo/path#ref`, not `provider:repo#ref/path`)
- [ ] Action functions behind a shortcut don't internally use an older
      catch-all fetch

---

## Event Log / Projection Boundary

Append-only logs are cross-layer contracts. A single event travels through:

```
input -> event writer -> events file -> reader -> filter -> reducer -> output
```

### Checklist: After Adding A New Event Kind Or Field

- [ ] Add the kind to the central event taxonomy
- [ ] Add a typed variant or decoder at the event layer
- [ ] Add normalization helpers for array/object fields from user input or JSON
- [ ] Keep sequence/id assignment in the writer only
- [ ] Filters and reducers consume the typed decoder, not local field casts
- [ ] Output code consumes reducer output or typed events, not raw JSON
- [ ] At least one regression proves history replay and live filtering use
      the same filter model

---

## When to Create Flow Documentation

Create a dedicated contract entry ([Cross-Layer Contract
format](../big-question/cross-layer-contract.md)) when:

- The feature spans 3+ layers
- The behavior has caused bugs before
- The data format is complex or versioned
- Two layers must agree on something a compiler cannot check
