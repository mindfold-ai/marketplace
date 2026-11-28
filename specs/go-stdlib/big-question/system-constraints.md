# System Constraints

> External quotas, limits, and budgets that shape the design. These belong in
> the spec because they are invisible in code - a reviewer cannot see that
> upstream caps requests at N unless it is written here.

**Fill in for your project**: every row below is an example from a real
project; replace the whole table with your own constraints and keep it
current - a stale constraint is worse than none, because design decisions
are built on top of it.

---

## Why constraints drive design

When an external limit is tight, the design bends around it - and the bend
is the part reviewers must not "simplify away":

- A **term budget** on query complexity (upstream refuses > N terms) forces
  the overflow into a local scan; someone removing "the weird split" breaks
  the feature, not the style.
- A **payload cap** forces field selection and per-post truncation; lifting
  it "temporarily" multiplies the response size.
- A **rate limit** forces the choke point, the gap tiers, and the
  sleeps-unlocked concurrency contract.

---

## Constraint Table

| Constraint | Value | Where it bites | Design it forces |
| ---------- | ----- | -------------- | ---------------- |
| Upstream query term budget | N terms (metatags exempt) | any list-type query | local pre-parse; overflow answered by local scan, not a 422 |
| Response body cap | 5 MB | every upstream read | bounded read at the choke point |
| Error body size | 300 bytes (HTML -> status + title) | error text leaving the process | shrink rule in error-handling |
| Rate limit | anonymous / credentialed tiers | every outbound request | single choke point; gap tiers; sleeps unlocked |
| Retry budget | 2 retries, backoff 1s/3s | transient failures | classification before retry |
| Batch size | 20 names per request | batch lookups | fixed-size rows keep payloads bounded |
| Result cap | 20 items pre-flight | list endpoints | payload stays a few KB |

**Fill in for your project**: your values. For each row, name the test that
pins the enforced behavior and the spec file that documents it.

---

## Adding a constraint

When a new external limit is discovered (an upstream 422, a quota email, a
performance ceiling):

1. Add the row here with its measured value and source (live probe, docs,
   error message) - include the date it was verified.
2. Trace which design decisions it forces; update the affected spec file
   (usually [error-handling.md](../backend/error-handling.md) or
   [http-api.md](../backend/http-api.md)).
3. Pin the enforcement with a named test.
4. If the constraint later changes, update the row **and** re-check the
   designs that were bent around the old value - the bend is often load-
   bearing.
