# 🏗️ Architecture

One process. Four source files. One SQLite database. Infinite aura.

## High-level diagram

```
   Browser (index.html)                 ┌────────────────────────────────────┐
  MCP clients                           │      todo-server · Rust · axum     │
                                        │                                    │
  ┌───────────────┐        HTTPS       │  GET /api/todos                    │
  │ Kanban board  │◄────────────────────│  POST /api/bets · GET /leaderboard │
  │ + WS client   │══════════════════════│  GET /ws   (sync·presence·typing) │
  └───────────────┘        WebSocket     │  POST /mcp   (8 tools, S-HTTP)    │
                                        │                                    │
                                        │  auth → rate limit → captcha      │
                                        │        ↓                          │
                                        │   SQLite (WAL) ──► broadcast     │
                                        │        fan-out to all peers       │
                                        └────────────┬─────────────────────┘
                                                     ▼
                                          /data/todos.db
```

## Modules

The entire backend is four files under `server/src/`:

| File | Responsibility |
|---|---|
| `main.rs` | HTTP router, WebSocket handling, auth & rate limiting, presence tracking, activity feed, broadcast fan-out. Also the place where all env vars are read. |
| `db.rs` | `TodoDB` — SQLite connection (behind a `Mutex`), schema creation + safe migrations, CRUD for todos/wallets/bets, markets map, leaderboard, betting settlement logic. |
| `mcp.rs` | The MCP server: Streamable HTTP JSON-RPC dispatch (`initialize`, `ping`, `tools/list`, `tools/call`) over eight tools, plus mutation hooks that feed the activity feed and WebSocket broadcast. |
| `captcha.rs` | `TurnstileGate` — Cloudflare Turnstile verification, one-time pass tokens, per-IP human passes with TTL and credits. |

Crate: `todo-server` v2.0.0, Rust edition 2021. Key dependencies: `axum` 0.8 (with `ws`), `tokio`, `rusqlite` 0.32 (**bundled** — SQLite ships with the binary), `reqwest` (rustls) for talking to Cloudflare, `sha2` + `subtle` for key hashing and constant-time comparison, `uuid` v4 for IDs.

## `AppState` — everything in one struct

The whole server's runtime state is a single `Arc<AppState>` shared by every handler:

| Field | Type | What it does |
|---|---|---|
| `db` | `TodoDB` | SQLite access (connection locked per operation) |
| `captcha` | `TurnstileGate` | Turnstile verification + pass store |
| `tx` | `broadcast::Sender<String>` | Fan-out channel to all WebSocket peers — **capacity 256** messages |
| `peers` | `Mutex<HashMap<String, PeerState>>` | Connected clients: `id`, `color`, `typing`, `dragging_id`, `is_admin` |
| `activity` | `Mutex<VecDeque<ActivityEvent>>` | Rolling activity feed (`id`, `action`, `source`, `summary`, optional `card_id`, `at`) — serialized as camelCase JSON |
| `rate_buckets` | `Mutex<HashMap<String, (u32, i64)>>` | Per-IP write rate limiting (token bucket: count + window start) |
| `admin_login_buckets` | same | Separate, stricter bucket for admin login attempts |
| `mcp_calls` | `AtomicU64` | Lifetime MCP call counter, reported in API responses and presence JSON |
| `api_key_hash` / `admin_key_hash` | `Option<[u8; 32]>` | SHA-256 of the configured keys — plaintext never held in memory after boot |
| `auth_mode` | `String` | `none`, `writes`, or `all` |
| `write_limit_per_min` | `u32` | Default **90** |

Peers are assigned one of seven colors at connect time: `#a78bfa #22d3ee #34d399 #fbbf24 #fb7185 #60a5fa #f472b6`.

## Request lifecycle (mutating endpoint)

Take `POST /api/todos` as the reference path — every mutating endpoint follows the same pipeline:

1. **Auth** — API key via query or header, checked against the SHA-256 hash with a constant-time comparison (`subtle::ConstantTimeEq`). Writes require auth in `writes`/`all` mode.
2. **Rate limit** — per-client-IP token bucket; exceeding it yields 429 and the house phrase: *"Too many requests, slow down"*.
3. **Captcha gate** — skipped for Admins and API-key holders. Otherwise: present `x-captcha-token` (one-time pass) or fall back to a live Turnstile token in `x-turnstile-token`, which is verified with Cloudflare and minted into a one-time pass. No pass? You get the captcha-required response.
4. **Validation** — text trimmed, must be non-empty (*"Task text is required"*), must fit `MAX_TEXT_LENGTH` characters, board must not be full (*"Todo board is full (max N items)"*).
5. **SQLite write** — insert under the DB mutex; WAL mode keeps this fast and crash-safe.
6. **Activity + fan-out** — an `ActivityEvent` is recorded (e.g. `added` / `web` / *Spawned "…"*) and broadcast to every connected peer over the WebSocket channel, so the web UI updates instantly without a refresh.

Read endpoints skip 2–4 but still require auth in `all` mode, and return presence data, markets, leaderboard, and recent activity alongside the todos — the engine reports itself as `rust-axum-blazingly-fast`.

## Data layer: SQLite

- **File**: `/data/todos.db` by default (Docker volume `todo-data`), or `:memory:` for tests. Parent directories are created automatically.
- **Pragmas**: `journal_mode = WAL`, `busy_timeout = 5000` — a full pragma page is coming, obviously.
- **Tables**: `todos`, `wallets`, `bets`, `admin_sessions`. (Column-by-column reference: *coming soon*.)
- **Ordering**: lists are `ORDER BY position ASC, created_at DESC LIMIT <max_todos>` — manual drag order wins, newest breaks ties.
- **Migrations**: on boot, the schema inspects existing columns and adds `status`, `priority`, `position`, `completed_at` if missing — with a backfill (`UPDATE … SET status = CASE WHEN done = 1 THEN 'done' ELSE 'todo' END`) for boards that predate Kanban. See [History & Changelog](History.md).
- **Legacy resilience**: rows with invalid stored `status` fall back to `done`/`todo` based on the `done` flag; invalid `priority` falls back to `medium`. The DB is assumed to have been written by other, less careful versions of itself.

## Real-time layer

- One `tokio::sync::broadcast` channel (capacity 256) carries JSON strings to all connected WebSocket peers.
- Message types on `GET /ws`: **sync** (board state + activity event), **presence** (online list, colors, typing counts, who's dragging what), **typing**, **remote drag**, and **ping/pong RTT**.
- Presence is recomputed on connect/disconnect via `broadcast_presence()`; each peer carries a `PeerState` including an `is_admin` flag so the UI knows who can bulk-nuke.

## Security layer

| Mechanism | Detail |
|---|---|
| **Key hashing** | API key and admin key are SHA-256-hashed at boot (`sha256_bytes`) and compared in constant time — no timing oracle, plaintext never kept. |
| **Auth modes** | `none` (no key configured), `writes` (default when a key is set: reads open, writes gated), `all` (everything gated). |
| **Rate limiting** | Two token-bucket maps in `AppState`; admin logins are throttled separately (*"Too many admin login attempts — chill for 60s"*). |
| **Aura Captcha** | `TurnstileGate` verifies against `https://challenges.cloudflare.com/turnstile/v0/siteverify` with an 8-second HTTP timeout. Successful verifications mint one-time tokens; human passes last **5 minutes** and carry **5 credits**. Disabled entirely if no secret key is configured. |
| **CORS** | Any origin, methods GET/POST/PATCH/DELETE/OPTIONS — the board is public by design; auth, not CORS, does the guarding. |

## Deployment topology

Docker Compose runs three services:

1. **`server`** — built from `./server`, listens on port 3000, exposes it only to `127.0.0.1`. Data lives in the named volume `todo-data` mounted at `/data`. Restarts unless stopped.
2. **`cloudflared`** — named Cloudflare Tunnel (`CLOUDFLARE_TUNNEL_TOKEN`). Runs in the server's network namespace (`network_mode: service:server`) so it can reach `http://127.0.0.1:3000`. This is how the public HTTPS URL exists with **zero exposed ports**.
3. **`cloudflared-quick`** — opt-in quick tunnel (profile `quick`), no token needed, for demos: `docker compose --profile quick up -d server cloudflared-quick`.

## Performance profile

The release build is tuned like a race car with a personality:

```
[profile.release]
opt-level = 3
lto = "thin"
codegen-units = 1
strip = true
```

Max optimization, thin link-time codegen, one codegen unit (slower builds, faster binary), symbols stripped. Bundled SQLite means no system dependency to chase on a VPS.

## See also

- [Overview](Overview.md)
- [History & Changelog](History.md) — why the schema has migrations in the first place
- *(Planned)* [Dependency Reference](#), [Database Schema](#), [WebSocket Protocol](#), [Docker Compose Setup](#)