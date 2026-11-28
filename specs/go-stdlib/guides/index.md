# Thinking Guides

> **Purpose**: Expand your thinking to catch things you might not have
> considered.

---

## Why Thinking Guides?

**Most bugs and tech debt come from "didn't think of that"**, not from lack
of skill:

- Didn't think about what happens at layer boundaries -> cross-layer bugs
- Didn't think about code patterns repeating -> duplicated code everywhere
- Didn't think about edge cases -> runtime errors
- Didn't think about future maintainers -> unreadable code

These guides help you **ask the right questions before coding**.

---

## Available Guides

| Guide | Purpose | When to Use |
| ----- | ------- | ----------- |
| [Code Reuse Thinking Guide](./code-reuse-thinking-guide.md) | Identify patterns and reduce duplication | When you notice repeated patterns |
| [Cross-Layer Thinking Guide](./cross-layer-thinking-guide.md) | Think through data flow across layers | Features spanning multiple layers |

---

## Quick Reference: Thinking Triggers

### When to Think About Cross-Layer Issues

- [ ] Feature touches 3+ layers (transport, service, api, store)
- [ ] Data format changes between layers
- [ ] Multiple consumers need the same data
- [ ] You're not sure where to put some logic
- [ ] You are adding an event kind, payload field, or config key
- [ ] Code starts casting raw payload fields directly instead of using a shared decoder

-> Read [Cross-Layer Thinking Guide](./cross-layer-thinking-guide.md)

### When to Think About Code Reuse

- [ ] You're writing similar code to something that exists
- [ ] You see the same pattern repeated 3+ times
- [ ] You're adding a field in multiple places
- [ ] **You're modifying any constant or config**
- [ ] **You're creating a new utility/helper function** <- Search first!
- [ ] Two files decode the same untyped payload field with local handling
- [ ] Multiple branches update the same derived state from a `kind` / `action` value

-> Read [Code Reuse Thinking Guide](./code-reuse-thinking-guide.md)

---

**Language**: All documentation must be written in **English**.
