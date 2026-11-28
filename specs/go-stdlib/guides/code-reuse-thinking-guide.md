# Code Reuse Thinking Guide

> **Purpose**: Stop and think before creating new code - does it already
> exist?

---

## The Problem

**Duplicated code is the #1 source of inconsistency bugs.**

When you copy-paste or rewrite existing logic:

- Bug fixes don't propagate
- Behavior diverges over time
- The codebase becomes harder to understand

---

## Before Writing New Code

### Step 1: Search First

```bash
# Similar names
grep -r "funcName" --include="*.go" .

# Similar logic by keyword
grep -rn "keyword" internal/
```

### Step 2: Ask These Questions

| Question | If Yes... |
| -------- | --------- |
| Does a similar function exist? | Use or extend it |
| Is this pattern used elsewhere? | Follow the existing pattern |
| Could this be a shared helper? | Create it in the right package |
| Am I copying code from another file? | **STOP** - extract to shared |

---

## Common Duplication Patterns

### Pattern 1: Copy-Paste Functions

**Bad**: copying a validation function into another package.

**Good**: extract to the package whose concern it is; both import it.

### Pattern 2: Near-Identical Types

**Bad**: a new struct that is 80% of an existing one, drifting apart over
time.

**Good**: extend the existing type, or compose - one type embedding or
holding the other - instead of forking fields.

### Pattern 3: Repeated Constants

**Bad**: the same limit/key/name defined in multiple files, edited in one and
missed in another.

**Good**: single source of truth in the leaf package; import everywhere.

### Pattern 4: Repeated Payload Field Handling

**Bad**: multiple consumers decode the same raw payload fields locally:

```go
// Two handlers, two private definitions of "a valid payload".
thread, _ := raw["thread"].(string)
labels, _ := raw["labels"].([]any)
```

**Good**: put the decoder/normalizer next to the data owner (see
[cross-layer-thinking-guide.md](./cross-layer-thinking-guide.md), Mistake 4).

**Rule**: if the same untyped payload field is read in 2+ places, create a
shared decoder/normalizer **before** adding a third reader.

---

## When to Abstract

**Abstract when**:

- The same code appears 3+ times
- The logic is complex enough to have bugs
- Multiple callers might need it

**Don't abstract when**:

- It is used once
- It is a trivial one-liner
- The abstraction would be more complex than the duplication

Go's rule of thumb: **concrete types first; interfaces appear when a consumer
needs the seam** (a test mock, a second implementation, a layer boundary).
Pre-emptive abstraction is speculation - see
[code-quality.md](../shared/code-quality.md) on interface pollution.

---

## After Batch Modifications

When you've made similar changes to multiple files:

1. **Review**: did you catch all instances?
2. **Search**: grep for the old value/name to find missed ones
3. **Consider**: should this be abstracted now? (3+ occurrences = yes)

---

## Exhaustive Switch on Kind Values

When state is derived from a kind-like value (`action`, `kind`, `status`,
`phase`), prefer one `switch` over scattered `if/else` updates:

```go
// FORBIDDEN - transitions hard to audit; new kinds fall through silently.
if ev.Kind == "opened" { ... } else if ev.Kind == "closed" { ... }

// REQUIRED - one switch owns the transition table; default fails loudly.
switch ev.Kind {
case "opened":
    ...
case "closed":
    ...
default:
    return fmt.Errorf("unknown event kind %q", ev.Kind)
}
```

**Gotcha**: Go's `switch` has no compile-time exhaustiveness check on string
kinds. When you add a new kind, grep for every switch on that kind and add
the branch - a missing branch must be a loud error (`default` returns an
error), never a silent default. If the kind set is small and stable, an
exhaustive-lint configuration (see [code-quality.md](../shared/code-quality.md))
turns this into an automated lint check (CI/vet-time, not compile-time).

---

## Gotcha: Asymmetric Mechanisms Producing the Same Output

**Problem**: when two different mechanisms must produce the same result set
(e.g., a recursive directory walk for one code path vs. a hand-maintained
list for another), structural changes - renaming, moving, adding entries -
only propagate through the automatic mechanism. The manual one silently
drifts.

**Symptom**: path A works perfectly, path B misses files or produces stale
entries.

**Prevention**:

- **Best**: eliminate the asymmetry - the manual path calls the automatic
  one instead of maintaining its own list
- **If unavoidable**: add a regression test comparing the outputs of both
  mechanisms
- When migrating structures, grep for ALL code paths referencing the old one

**Fill in for your project**: name the pairs of mechanisms in this codebase
that must produce identical outputs (build vs. install, template vs.
generated, doc registry vs. files on disk) and their sync tests.
