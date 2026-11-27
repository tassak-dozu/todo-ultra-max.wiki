# Database Schema

All state lives in a single SQLite file (default `/data/todos.db`), created at startup with `CREATE TABLE IF NOT EXISTS` — idempotent, so restarting the server is always safe. There are four tables.

Timestamps throughout are **integer milliseconds since the Unix epoch**, produced by `now_ms()` (`SystemTime::now().duration_since(UNIX_EPOCH).as_millis()`, falling back to `0` if the clock ever lies to us).

## `todos` — the board itself

```sql
CREATE TABLE IF NOT EXISTS todos (
  id           TEXT PRIMARY KEY,
  text         TEXT NOT NULL,
  status       TEXT NOT NULL DEFAULT 'todo',
  priority     TEXT NOT NULL DEFAULT 'medium',
  done         INTEGER NOT NULL DEFAULT 0,
  position    INTEGER NOT NULL DEFAULT 0,
  created_at  INTEGER NOT NULL,
  completed_at INTEGER
);
CREATE INDEX IF NOT EXISTS idx_todos_created_at ON todos(created_at DESC);
```

| Column | Type | Default | Notes |
|---|---|---|---|
| `id` | TEXT | — (v4 UUID) | Primary key, generated server-side with `Uuid::new_v4()`. |
| `text` | TEXT | — | The task text, trimmed on write; max 280 characters. See [Limits](limits.md). |
| `status` | TEXT | `'todo'` | Kanban column: one of `todo`, `in_progress`, `done`. |
| `priority` | TEXT | `'medium'` | One of `low`, `medium`, `high`. |
| `done` | INTEGER | 0 | Legacy boolean, kept in sync with `status == 'done'` (1 or 0). Exists for backwards compatibility and read-time fallback. |
| `position` | INTEGER | 0 | Ordering within a column. `list()` orders by `position ASC, created_at DESC`. Moving into a new column takes that column's `MIN(position) - 1` — i.e., jump to the front. |
| `created_at` | INTEGER | — | Milliseconds since epoch, set at creation. |
| `completed_at` | INTEGER | NULL | Set when a card enters `done`. If an already-completed card is moved back into `done`, the **original** timestamp is preserved; moving out of `done` clears it to NULL. This timestamp is what prediction markets settle against. |

### Read-time normalization

Rows are read through `row_to_todo`, which treats stored values as untrusted:

| Stored value | Behavior |
|---|---|
| `status` not in `{todo, in_progress, done}` | Derived from the legacy `done` flag: `done = 1` → `'done'`, else `'todo'`. |
| `priority` not in `{low, medium, high}` | Read back as `'medium'`. |

The database is untrusted input; the struct is the source of truth.

## `wallets` — the degens' money

```sql
CREATE TABLE IF NOT EXISTS wallets (
  player_id   TEXT PRIMARY KEY,
  name        TEXT NOT NULL,
  balance     INTEGER NOT NULL DEFAULT 1000,
  wins        INTEGER NOT NULL DEFAULT 0,
  losses      INTEGER NOT NULL DEFAULT 0,
  total_won   INTEGER NOT NULL DEFAULT 0,
  updated_at  INTEGER NOT NULL
);
```

| Column | Notes |
|---|---|
| `player_id` | Primary key. MCP bets get a deterministic ID: `mcp-` + the lowercased alphanumeric slug of the player name (non-alphanumerics → `-`, truncated to 24 chars). |
| `name` | Display name; defaults to `"MCP Degen 🤖"` for anonymous MCP bettors. |
| `balance` | Starting balance is **1000** (`STARTING_BALANCE`). |
| `wins` / `losses` | Bet settlement counters. |
| `total_won` | Lifetime winnings, tracked independently of current balance. |
| `updated_at` | Last balance mutation. |

## `bets` — the prediction pools

```sql
CREATE TABLE IF NOT EXISTS bets (
  id            TEXT PRIMARY KEY,
  card_id       TEXT NOT NULL,
  card_text     TEXT NOT NULL,
  player_id     TEXT NOT NULL,
  player_name   TEXT NOT NULL,
  bucket        TEXT NOT NULL,
  amount        INTEGER NOT NULL,
  status        TEXT NOT NULL DEFAULT 'open',
  payout        INTEGER NOT NULL DEFAULT 0,
  created_at    INTEGER NOT NULL,
  resolved_at   INTEGER
);
CREATE INDEX IF NOT EXISTS idx_bets_card_status ON bets(card_id, status);
CREATE INDEX IF NOT EXISTS idx_bets_player ON bets(player_id, created_at DESC);
```

| Column | Notes |
|---|---|
| `card_id` | The todo card being bet on. |
| `card_text` | Denormalized snapshot of the card text at bet time — so history survives card edits and deletions. |
| `bucket` | One of `speedrun`, `today`, `eventually`, `never`. Invalid stored values are silently read back as `'never'`. |
| `amount` | Coins wagered. |
| `status` | `'open'` until the card is moved to `done`, which settles the market; settled bets carry a `payout` and `resolved_at`. |

## `admin_sessions` — aura mode tokens

```sql
CREATE TABLE IF NOT EXISTS admin_sessions (
  token_hash TEXT PRIMARY KEY,
  created_at INTEGER NOT NULL,
  expires_at INTEGER NOT NULL
);
```

| Column | Notes |
|---|---|
| `token_hash` | SHA-256 hex of the raw `adm_<uuid>_<uuid>` token. The raw token is shown exactly once at login and never stored. |
| `created_at` / `expires_at` | Sessions live for 24 hours (`ttl_ms = 24 * 60 * 60 * 1000`). |

## Indexes, at a glance

| Index | On | Why |
|---|---|---|
| `idx_todos_created_at` | `todos(created_at DESC)` | Newest-first listings and activity ordering. |
| `idx_bets_card_status` | `bets(card_id, status)` | Market resolution: find all open bets on a card fast. |
| `idx_bets_player` | `bets(player_id, created_at DESC)` | Per-player bet history for the leaderboard. |
