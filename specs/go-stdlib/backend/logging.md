# Logging

> `log/slog`, stdout discipline for protocol-bearing processes, and
> credential hygiene.

---

## Logger Setup

```go
// GOOD - slog with the level from env; no framework.
var level slog.Level
switch os.Getenv("LOG_LEVEL") {
case "debug":
    level = slog.LevelDebug
default:
    level = slog.LevelInfo
}
slog.SetDefault(slog.New(slog.NewTextHandler(os.Stderr, &slog.HandlerOptions{Level: level})))
```

- stdlib `slog` is the only logging dependency. Structured by default:
  `slog.Info("record fetch failed", "id", id, "err", err)` - key-value attrs,
  not string concatenation.
- **Never log through `fmt.Println` / `log.Println`** - unstructured and no
  levels. (`log.Println` defaults to stderr, but bypasses slog; `fmt.Println`
  is the worse offender - it writes to stdout.)

---

## stdout Discipline (protocol-bearing processes)

If the process speaks a protocol on stdout - an MCP stdio server, a
line-oriented daemon, a filter in a pipe - **stdout carries protocol bytes
only**. Any stray log line corrupts the stream and breaks the client
immediately.

```go
// REQUIRED - in server mode, route the std logger to stderr; the slog
// default from Logger Setup already targets stderr WITH the env level -
// never re-create it with nil options (that silently drops LOG_LEVEL).
log.SetOutput(os.Stderr) // std "log" package

// FORBIDDEN - anything on stdout except protocol frames.
fmt.Printf("starting server on %s\n", addr) // corrupts the stream
```

- CLI subcommands (`version`, `help`, `serve --check`) may write stdout -
  they are the human-facing mode. The rule is per-mode, not per-binary:
  decide at subcommand dispatch.
- Startup messages, request logs, and metrics all go to stderr.

---

## Level Policy

| Level | Use for | Examples |
| ----- | ------- | -------- |
| `Debug` | diagnosis you'd want on a bug report | request params, retry attempts, cache decisions |
| `Info` | lifecycle events worth seeing by default | started listening, upgrade applied, job batch done |
| `Warn` | degraded but continuing | invalid env value kept default, retry happened, alias resolution failed |
| `Error` | an operation failed for the caller | request failed after retries, scan aborted |

- Warn once, not per-request: a misconfiguration that applies to every call
  (bad env var) is logged the first time it is detected, not on every use.

---

## Credential & Secret Hygiene

- Never log credentials, tokens, or full URLs carrying query credentials
  (see [error-handling.md](./error-handling.md) - the same sanitization
  applies to log fields).
- Log the *shape*, not the value: `"api_key set: true"` or a prefix, never
  the key.
- Error objects logged via `slog` attrs include their text - an unsanitized
  transport error leaks through a log statement exactly as it would through
  an API payload.

---

## Common Mistakes

### stdout log corrupts a stdio protocol

**Symptom**: client fails to parse the stream / connection breaks on start.

**Cause**: a `fmt.Printf` or default-logger line landing on stdout in server
mode.

**Fix**: route all logging to stderr in server mode; pin with a test that
runs the server against a pipe and asserts stdout is byte-exact protocol
output.

### Secrets in logs

**Symptom**: credentials found in log files or agent context.

**Cause**: logging full request URLs or error text containing them.

**Fix**: sanitize at error creation (single choke point), log presence not
values; pin with the credential-hygiene test from
[testing.md](./testing.md).
