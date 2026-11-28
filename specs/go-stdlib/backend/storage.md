# Storage

> Data-access conventions and the SQL/embedded decision table.
> **Pure CLI tools with no persistence: delete this file** and remove its row
> from [index.md](./index.md).

---

## Decision Table

Pick per project, write the choice down - do not let the decision be made by
whichever library a tutorial used:

| Need | Default | Alternatives | Notes |
| ---- | ------- | ------------ | ----- |
| SQL, schema-first | `database/sql` + **sqlc** (generate typed queries from SQL) | GORM (active-record style), ent (graph modeling) | sqlc keeps SQL as SQL and errors at compile time |
| Postgres-specific features (LISTEN/NOTIFY, COPY) | **pgx native API** (`pgxpool`) | - | these are NOT reachable through `database/sql` - stdlib driver mode covers plain queries only; use `database/sql` + pgx driver when plain queries suffice |
| Embedded single-file DB | **modernc.org/sqlite** (pure Go) | mattn/go-sqlite3 (cgo - blocks CGO_ENABLED=0) | pure-Go driver preserves static builds & cross-compilation |
| Embedded KV | **bbolt** | badger (larger writes, LSMT) | single-writer; fine for config/state |
| Cache / ephemeral | in-process map + mutex/TTL | - | no external dependency until measured need |
| Migrations | **goose** or **golang-migrate** | - | versioned, checked in, run by tool not code |

**Fill in for your project**: one row per store your project uses, with the
driver, the reason, and the migration strategy.

---

## Query Conventions

```go
// GOOD - explicit columns, context-aware, rows closed.
rows, err := db.QueryContext(ctx,
    "SELECT id, name, price FROM products WHERE sku = ANY($1)", skus)
if err != nil {
    return fmt.Errorf("query products: %w", err)
}
defer rows.Close()

// FORBIDDEN - SELECT * then scan by position; schema drift breaks silently.
rows, err := db.QueryContext(ctx, "SELECT * FROM products")

// FORBIDDEN - fmt-built SQL.
q := fmt.Sprintf("SELECT * FROM products WHERE sku = '%s'", sku) // injection
```

Slice arguments to `ANY($1)` are driver-dependent: pgx passes `[]string`
natively, `lib/pq` needs `pq.Array(skus)`. State the driver in the store's
doc comment (see the Decision Table).

- Queries live in one place per store type (generated `*.sql.go` from sqlc,
  or constants) - not inline in business logic.
- Every query takes `ctx` (`QueryContext` / `ExecContext`), so cancellation
  reaches the driver.

---

## N+1 and Batching

The Go equivalent of "no await in loops":

```go
// FORBIDDEN - one query per item.
for _, id := range ids {
    row := db.QueryRowContext(ctx, "SELECT ... WHERE id = $1", id) // N round trips
}

// REQUIRED - one query for the batch, then index in memory.
rows, err := db.QueryContext(ctx, "SELECT ... WHERE id = ANY($1)", ids)
byID := map[int]Row{} // build the index, use it in the loop
```

- When the upstream API (not SQL) is the N+1 source, the same rule applies:
  one batched call if the API offers it, otherwise a bounded loop behind the
  choke point with the rate limiter pacing it.

---

## Transactions

- Short transactions only: no network calls inside a transaction; do the I/O
  before or after.
- `defer tx.Rollback()` immediately after `Begin` (a successful `Commit`
  makes the deferred rollback a no-op) - the error from `Rollback` after a
  commit is intentionally ignored, all other paths must check it.
- Isolation level is chosen explicitly when it matters, not inherited.

---

## Schema Rules

- Migrations are append-only files, ordered, never edited after merge; a
  mistaken migration is reverted by a new one.
- `NOT NULL` and explicit defaults by default; nullable columns are a
  decision, not a default.
- Indexes are added with the query that needs them in the same change - an
  unindexed query merged because "the table is small now" is a future
  incident.

---

## Common Mistakes

### cgo driver breaks the release pipeline

**Symptom**: cross-compiled binary fails at runtime; reproducible build
verify job fails.

**Cause**: `mattn/go-sqlite3` (or any cgo dependency) under
`CGO_ENABLED=0`.

**Fix**: pure-Go driver (`modernc.org/sqlite`) or ship the DB out; cgo in a
release artifact must be a written, justified decision.

### Nullable upstream value decoded as zero

**Symptom**: a legitimate `null` from upstream becomes `0` / `""` and passes
validation.

**Cause**: plain `int`/`string` decode target for a nullable column/field.

**Fix**: pointer types (`*int`) for nullable values; distinguish
"absent/null" from "zero" everywhere a zero is meaningful.
