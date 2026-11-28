# Cross-Layer Contract

> The format for behaviors that span layers and would silently break if one
> layer changed. One scenario per section; every contract names the tests
> that pin it.

**Fill in for your project**: this file starts with one worked example
(generalized from a real project) plus the empty skeleton - replace the
example with your own contracts as they emerge, and delete the example once
your first real contract is in.

---

## Why this format

A cross-layer behavior (a retry policy, a result shape, a classification
rule) is specified in one layer and *depended on* in another. Prose in
AGENTS-style docs rots; this format ties each claim to a named test, so the
spec and the code fail together.

Rules:

1. One scenario per section, numbered headings (stable anchors for links).
2. `Signatures` quotes the real code identifiers - update in the same commit
   as the code.
3. `Tests Required` lists exact test function names - a contract without a
   test is a wish.
4. The `Error matrix` table is the fastest thing to read in review; keep it
   complete.

---

## Worked example: outbound-request resilience layer

### 1. Scope / Trigger

Any change to the single outbound choke point (`internal/api.Client.Get`),
the transport layer's failure mapping, or any new fallback/retry path that
masks upstream errors. Cross-layer contract (the fetcher interface returns
`([]byte, error)`) and env wiring are involved.

### 2. Signatures

```go
// internal/app - leaf sentinels both layers depend on
var ErrUpstreamUnavailable = errors.New("upstream unavailable")

// internal/api
type Client struct{ /* rate limit, creds, retry budget */ }
func (c *Client) Get(ctx context.Context, path string, params map[string]string) ([]byte, error)

// internal/transport
func failResult(err error, code string) (result, error) // maps errors -> uniform failure
```

### 3. Contracts

- Retry classes are exactly three: 5xx, transport errors, 429. A definitive
  4xx is an answer from a reachable upstream - one attempt, never retried,
  never marked.
- When retries are exhausted on a transient class, the choke point wraps the
  last error in a wrapper whose `Is` matches only `ErrUpstreamUnavailable`;
  `errors.Is(err, context.Canceled)` keeps working through `Unwrap`.
- The transport layer maps the sentinel to ONE uniform failure result on
  every entry point, so a caller learns one rule ("stop calling, retry
  later"). Everything else stays a plain, unmarked result with the tool's
  own code.
- Concurrency: the client mutex guards only rate-limit accounting; sleeps
  and retries run unlocked.
- Transport errors are sanitized at their single creation point: URL reduced
  to scheme + host + path (the query carries credentials); cause chain and
  cancellation semantics preserved.

### 4. Validation & Error Matrix

| Condition | Behavior |
| --------- | -------- |
| 5xx / network / 429 | retry (2 retries, ctx-interruptible backoff) |
| retries exhausted | wrapped in the upstream sentinel -> uniform marked result |
| ctx canceled | abort, no retry, NOT marked |
| definitive 4xx | one attempt, shrunken error, NOT marked |
| validation / parse error (logic layer) | plain failure, NOT marked |
| HTML error body | status + `<title>` only |
| transport error text | sanitized (scheme + host + path) |

### 5. Good/Base/Bad Cases

- Good: upstream outage -> N attempts -> caller gets the uniform failure with
  the shrunken cause in the message.
- Base: every test disables real throttling via injected settings - no
  sleeps in tests.
- Bad (caught in review): mapping errors with `err != nil` checks that
  ignore the sentinel - a parse error masquerades as an outage. Branch on
  `errors.Is` FIRST, generic handling last.

### 6. Tests Required

- `TestFetch_UpstreamFailuresAreMarked` - transient marked; 4xx and
  cancellation unmarked
- `TestFetch_NonRetryable4xxReturnsAfterOneAttempt` - one attempt, shrunken
- `TestFetch_ContextCancelAbortsWithoutRetry` - no retry on cancel
- `TestTransport_UpstreamFailureIsUniform` - every entry point, mock service
- `TestChain_UpstreamFailureReachesTheClient` - real chain vs local 503
- `TestFetch_TransportErrorsOmitCredentials` - credential never in text

---

## Skeleton (copy for each new contract)

```markdown
## Scenario: <one-line name>

### 1. Scope / Trigger
Which files/layers may change this; what cross-layer wiring is involved.

### 2. Signatures
The real identifiers (types, funcs, sentinels) - verbatim from code.

### 3. Contracts
The numbered rules a reviewer checks. Each rule is enforceable.

### 4. Validation & Error Matrix
| Condition | Behavior |  - complete, no prose cells.

### 5. Good/Base/Bad Cases
Good = the designed outcome. Base = the test-harness baseline.
Bad = the mistake review should catch (with the why).

### 6. Tests Required
Exact test function names. A contract without tests is a wish.
```
