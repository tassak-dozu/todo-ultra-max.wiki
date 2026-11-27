# SQLite Pragmas

Two `PRAGMA` statements run on every connection, right after the database handle is opened. They are the entire tuning surface of the data layer — which is exactly why they deserve their own page.

## `PRAGMA journal_mode = WAL`

```rust
db.pragma_update("journal_mode", "WAL")?;
```

Switches SQLite from its default **rollback-journal** mode to **Write-Ahead Logging**. Consequences:

- Writes go to a separate `-wal` file and are checkpointed into the main database when it's safe, so readers never block on writers.
- Multiple concurrent reads can proceed while a write is in flight — important because `list()` (the hot endpoint) runs constantly while other requests mutate the board.
- WAL mode is persistent: it survives restarts and is stored in the database file header. Setting it once per connection is harmless; SQLite keeps the answer if it's already WAL.

The side effect to know about: every database directory now holds `todos.db`, `todos.db-wal`, and (transiently) `todos.db-shm`. That's normal, not corruption.

## `PRAGMA busy_timeout = 5000`

```rust
db.pragma_update("busy_timeout", "5000")?;
```

Sets the busy timeout to **5000 milliseconds**. When a write finds the database locked by another connection, SQLite retries for up to five seconds before giving up with `SQLITE_BUSY`. This covers the one scenario that can actually happen here: two requests touching the same row (e.g. two clients settling the same card's prediction market in the same instant).

Without it, the default busy timeout is 0 and the second write would fail immediately; with it, the lock is held briefly, the first commit lands, and the retry succeeds — no client ever sees a spurious error.

## What we deliberately did *not* set

| Pragma | Why not |
|---|---|
| `synchronous` | WAL already gives durability without full `FULL` fsyncs on every commit; touching it would be optimization theater. |
| `cache_size` / `temp_store` | Defaults are fine for a single-process board of this size. |
| `foreign_keys` | No foreign keys are declared in the schema — card/wallet references are denormalized snapshots, so there's nothing to enforce. |
