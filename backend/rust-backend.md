# Rust Backend

> The beating heart of todo-ultra-max. One process, one database, zero GC pauses.*

*There is no garbage collector to pause. Rust's memory safety means the only thing that can stop us is a bug — and we have made sure there are plenty of those.

## Identity

| Field | Value |
|---|---|
| Crate name | `todo-server` |
| Version | `2.0.0` |
| Edition | 2021 |
| Web framework | axum 0.8 (with the `ws` feature) |
| Async runtime | tokio, multi-threaded |
| Database driver | rusqlite 0.32 with bundled SQLite |

The server self-identifies as `"engine": "rust-axum-blazingly-fast"` in its API payload — because a brand promise is only real if it can be verified over the wire.

## The whole world in one struct

Everything the HTTP and WebSocket handlers need lives in a single `AppState`, shared behind an `Arc`:

| Field | Type | What it's for |
|---|---|---|
| `db` | `TodoDB` | All SQLite access, wrapped in a `Mutex<Connection>` |
| `captcha` | `TurnstileGate` | The Adaptive Aura Captcha (Cloudflare Turnstile) state |
| `tx` | `broadcast::Sender<String>` | Broadcast channel with capacity **256**; every mutation becomes a JSON event pushed to all connected WebSocket clients |
| `peers` | `Mutex<HashMap<…>>` | Currently connected WebSocket peers (presence, typing, drag IDs) |
| `activity` | `Mutex<VecDeque<…>>` | Rolling activity feed of `ActivityEvent`s (id, action, source, summary, card_id, at) |
| `rate_buckets` | `Mutex<HashMap<…>>` | Per-IP write rate limiter buckets |
| `admin_login_buckets` | `Mutex<HashMap<…>>` | A separate, stricter rate limit for admin login attempts |
| `mcp_calls` | `AtomicU64` | Counter of MCP tool calls served; exposed in the API payload |
| `api_key_hash` | `Option<[u8; 32]>` | SHA-256 of `API_KEY`, if configured |
| `admin_key_hash` | `Option<[u8; 32]>` | SHA-256 of `ADMIN_KEY`, if configured |
| `auth_mode` | `String` | `"none"`, `"writes"`, or `"all"` — see API Keys |
| `write_limit_per_min` | `u32` | Per-IP write limit (default 90/min) |

Design notes, extracted from the field list:

- **Secrets are stored as hashes**, never plaintext. Even the process's own memory only ever holds SHA-256 digests of `API_KEY` and `ADMIN_KEY`.
- **The MCP counter uses atomics** (`AtomicU64`) so counting a call never takes a lock.
- **There are two rate limiters.** An admin login attempt is worth more than a todo add, so it gets its own bucket map.

## Startup sequence

`main()` does the following, in order:

1. Read `PORT` (default **3000**)
2. Read `DB_PATH` (default **`/data/todos.db`**)
3. Read `MAX_TODOS` (default **500**)
4. Read `WRITE_LIMIT_PER_MIN` (default **90**)
5. Read `API_KEY` / `API_KEY_MODE`; derive `auth_mode` and hash the key
6. Read `ADMIN_KEY` and hash it
7. Read `TURNSTILE_SITE_KEY` / `TURNSTILE_SECRET_KEY`; Turnstile is enabled iff the secret key is non-empty
8. Open the SQLite database (creating parent directories if needed) — panics with `"Failed to open SQLite DB"` on failure, because a board without a database is just a very expensive opinion
9. Create the broadcast channel (capacity 256)
10. Wrap everything in `AppState`
11. Configure CORS: any origin, methods GET/POST/PATCH/DELETE/OPTIONS, any headers allowed and exposed — it's a shared board, not a bank
12. Serve

## Concurrency model

- A single tokio **multi-threaded** runtime (`rt-multi-thread`).
- The SQLite connection is guarded by a plain std `Mutex`: every DB operation locks, runs, and releases. Simple, correct, and more than fast enough for one shared board.
- WebSocket fan-out uses a `tokio::sync::broadcast` channel: each connected peer gets the same JSON event string; slow receivers simply drop messages rather than blocking the sender.
