# Common Issues and Solutions

> Documented pitfalls for Go development: language traps, contract formats,
> and system constraints. These apply to any project in this language.

## Severity Levels

| Level | Description |
| ----- | ----------- |
| Critical | Data corruption, security leak, process crash, or silent wrong answers |
| Warning | Feature breaks under a realistic condition; hard-to-debug failure |
| Info | Degraded behavior, workaround exists |

---

## Issue Index

| Issue | Category | Severity |
| ----- | -------- | -------- |
| [Go Pitfalls](./go-pitfalls.md) | Language Traps | Critical |
| [Cross-Layer Contract](./cross-layer-contract.md) | Architecture | Warning |
| [System Constraints](./system-constraints.md) | System Design | Warning |

---

## Quick Debugging Checklist

### Silent wrong behavior (Critical)

1. Typed-nil interface? (non-nil interface wrapping a nil pointer) -> See
   [go-pitfalls.md](./go-pitfalls.md#typed-nil)
2. Slice aliasing - two structs sharing one backing array? -> See
   [go-pitfalls.md](./go-pitfalls.md#slice-aliasing)
3. JSON field unexported or untagged -> silently absent from the payload

### Concurrency failure (Critical)

1. `-race` findings -> fix, never suppress
2. Goroutine count grows over time -> leak; see ownership rules in
   [backend/context-concurrency.md](../backend/context-concurrency.md)
3. Deadlock under load -> lock held across I/O, or lock-ordering violation

### Cross-layer inconsistency (Warning)

1. Same fact computed differently in two layers -> contract missing; see
   [cross-layer-contract.md](./cross-layer-contract.md)
2. A fallback fired on a definitive error -> classification bug; see
   [backend/error-handling.md](../backend/error-handling.md)
3. Payload shape changed unintentionally -> byte-identical test missing; see
   [backend/testing.md](../backend/testing.md)

---

## Adding a New Pitfall

Document it in the format [go-pitfalls.md](./go-pitfalls.md) uses -
**Symptom / Cause / Fix** with code, plus **Pin it**: the named test that
catches the regression whenever one can exist. A pitfall without a pin is a
warning; a pitfall with a pin is an enforced contract. Add the entry to this
index's Issue Index table, with its category and severity.

---

**Language**: All documentation must be written in **English**.
