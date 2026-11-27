# 📡 API Reference — todo-ultra-max

> *"One shared board, four faces: REST, WebSocket, MCP, and the captcha gate. Every one of them is documented below, endpoint by endpoint."* 🦀🔥

This is the full REST + transport reference for **todo-ultra-max**. Each endpoint gets its own page (because it deserves a whole wiki entry to itself). This index is the table of contents plus the shared machinery that applies to *most* of them: auth, rate limiting, and the Adaptive Aura Captcha.

**Live base URL:** `https://todo-ultra-max.mantikafasi.dev`
*(Local dev binds an HTTP port via the `PORT` env var; the Docker/Cloudflare-Tunnel deployment exposes zero ports to the outside world — everything funnels through the tunnel.)*

---

## 🗂️ Endpoint index

| # | Method & Path | What it does | Page |
|---|---|---|---|
| 1 | `GET /api/health` | Liveness + config probe (no auth) | [Health](health.md) |
| 2 | `GET /api/auth/verify` | Is this API key valid? | [Auth Verify](auth-verify.md) |
| 3 | `GET /api/admin/status` | Am I an admin right now? | [Admin Status](admin-status.md) |
| 4 | `POST /api/admin/login` | Exchange password for an Admin Aura token | [Admin Login](admin-login.md) |
| 5 | `POST /api/admin/logout` | Drop the Admin Aura token | [Admin Logout](admin-logout.md) |
| 6 | `POST /api/admin/nuke` | Bulk-wipe done cards, bets, or everything 👑 | [Admin Nuke](admin-nuke.md) |
| 7 | `POST /api/captcha/verify` | Trade a Turnstile token for a one-time pass | [Captcha Verify](captcha-verify.md) |
| 8 | `GET /api/todos` | The whole board + markets + leaderboard + presence | [List Todos](todos-list.md) |
| 9 | `POST /api/todos` | Add a card | [Create Todo](todos-create.md) |
| 10 | `DELETE /api/todos?completed=true` | Bulk-clear finished cards | [Clear Completed](todos-clear-completed.md) |
| 11 | `PATCH /api/todos/{id}` | Edit text/status/priority/done/position (may settle bets) | [Patch Todo](todos-patch.md) |
| 12 | `DELETE /api/todos/{id}` | Delete one card (may void open bets on it) | [Delete Todo](todos-delete.md) |
| 13 | `GET /api/wallet` | A player's wallet + their bets + leaderboard | [Get Wallet](wallet-get.md) |
| 14 | `POST /api/wallet/bailout` | Beg for a +500 🪙 bailout (once per low balance) | [Wallet Bailout](wallet-bailout.md) |
| 15 | `GET /api/leaderboard` | Top-10 richest degens + active markets | [Leaderboard](leaderboard.md) |
| 16 | `POST /api/bets` | Place a prediction bet on an open card 🎰 | [Place Bet](bets-place.md) |
| 17 | `GET/POST/DELETE /mcp` | The MCP server (Streamable HTTP, JSON-RPC 2.0) — one page per tool in the wiki's own section | [MCP Reference](../mcp/index.md) |
| 18 | `GET /ws` | The real-time WebSocket | [WebSocket Protocol](ws-protocol.md) |
| 19 | *(no route — bets settle as a side effect of card mutations)* | How bets resolve 🎲 | [Bet Settlement](bets-settle.md) |
| 20 | *(no route — rides inside `GET /api/todos` and the WebSocket)* | The live event log 📜 | [Activity Feed](activity-feed.md) |

---

## 🔐 Shared auth machinery

Almost every mutating endpoint goes through one of two gates: **API-key auth** and/or the **Admin Aura**. Read this once; the individual pages just say which gate they use.

### Query-param auth (the common case)
Most endpoints accept these as **query string parameters**:

| Param | Type | Notes |
|---|---|---|
| `api_key` | string | The shared API key (from the server's `API_KEY` env var). Present = "I know the secret". |
| `admin_token` | string | A live Admin Aura token (see [Admin Login](admin-login.md)). Takes precedence over `api_key`. |

The server also reads an `Authorization: Bearer <key>` header as a fallback. Which of these is *required* depends on the **auth mode** (`API_KEY_MODE`, values `none` / `writes` / `all`) and whether the endpoint is a read or a write — each page documents its exact requirement.

### Admin Aura token (header)
Admin-only endpoints are authorized by the **`x-admin-token`** request header, not the query params:

```
x-admin-token: <token from POST /api/admin/login>
```

The token is SHA-256-hashed at rest, carries an expiry (default 12 h), and lives in the `sessions` table. It bypasses both API-key checks **and** the captcha gate — which is precisely why [Admin Nuke](admin-nuke.md) demands it ("required to bulk nuke done cards 👑").

### Auth mode cheat-sheet
| `API_KEY_MODE` | Reads (`GET`) | Writes (`POST/DELETE/PATCH`) | Admin endpoints |
|---|---|---|---|
| `none` (default) | Open | Open | Still gated by `ADMIN_KEY` presence |
| `writes` | Open | Requires `api_key` / admin token | Still gated by `ADMIN_KEY` presence |
| `all` | Requires `api_key` / admin token | Requires `api_key` / admin token | Still gated by `ADMIN_KEY` presence |

> ⚠️ Admin endpoints are **always** gated by the existence of an `ADMIN_KEY`. If no key is configured, login returns `503` and nuke refuses with *"Admin Aura Mode required to drop nukes 👑"*.

---

## 🛡️ Adaptive Aura Captcha (the 428 gate)

Mutating endpoints (`POST /api/todos`, `DELETE`, `PATCH`, bets, bailout, admin login) are gated behind **Cloudflare Turnstile**. The flow:

1. Client POSTs without a captcha token.
2. Server replies **`428 Precondition Required`**:
   ```json
   { "error": "Cloudflare Turnstile verification required!",
     "captchaRequired": true, "turnstileRequired": true,
     "siteKey": "<TURNSTILE_SITE_KEY>" }
   ```
3. Client renders the Turnstile widget with that `siteKey`, gets a token, then calls [`POST /api/captcha/verify`](captcha-verify.md) to mint a **one-time pass** (5-minute TTL, 1 credit).
4. Client retries the mutation carrying the pass; it is consumed and gone.

**Bypasses:** holders of a valid `api_key`, and any admin (valid `x-admin-token`), skip the captcha entirely — the server reports this via `captchaBypass: true` in [`/api/admin/status`](admin-status.md). If Turnstile isn't configured at all (`TURNSTILE_SITE_KEY` empty), the gate is disabled and mutations just go through.

---

## 🚦 Rate limiting

Per-IP token buckets, evaluated **before** auth on write paths:

| Bucket | Default | Triggered by |
|---|---|---|
| General writes | **90 / min** | `POST/DELETE/PATCH` endpoints |
| Admin logins | stricter, separate bucket | `POST /api/admin/login` |

Exceeding a bucket returns **`429 Too Many Requests`**. The exact (and deeply unhelpful) error strings are per-endpoint:

- General writes → `"Too many requests, slow down"`
- Bets → `"Chill out degenerate, rate limit hit"`
- Admin login → `"Too many admin login attempts — chill for 60s"`

---

## 📦 Shared shapes

These objects appear all over the responses. Full field-by-field tables live on the pages that return them.

**`Todo`** (camelCase): `id`, `text` (max **280** chars), `status` (`todo`/`in_progress`/`done`), `priority` (`low`/`medium`/`high`), `done` (bool, mirrors `status == "done"`), `position` (i64), `createdAt`, `completedAt?`.

**`Wallet`**: `playerId`, `name`, `balance` (starts at **1000**), `wins`, `losses`, `totalWon`.

**`Bet`**: `id`, `cardId`, `cardText`, `playerId`, `playerName`, `bucket` (`speedrun`/`today`/`eventually`/`never`), `amount`, `status` (`open`/`won`/`lost`), `payout`, `createdAt`, `resolvedAt?`.

**`MarketSummary`** (per open card): `cardId`, `totalPool`, `betCount`, `pools` (map bucket→credits), `recentBets[]`.

**`ResolutionSummary`** (emitted when a card settles): `cardId`, `cardText`, `winningBucket`, `totalPool`, `totalPaid`, `winnerCount`, `loserCount`.

**`ActivityEvent`**: `id`, `action`, `source`, `summary`, `cardId?`, `at` (ms epoch).

**`PeerState`** (presence): `id`, `color`, `typing`, `draggingId?`, `isAdmin`.

### The prediction buckets
| Bucket | Label | Wins if elapsed < |
|---|---|---|
| `speedrun` | ⚡ < 5 min | 5 min |
| `today` | 🔥 5m – 1h | 1 h |
| `eventually` | 🐢 1h – 24h | 24 h |
| `never` | 💀 24h+ / Nuked | never (house takes the pot) |

When a card moves to **Done**, the winning bucket is derived from how long it took, and every open bet on that card is settled — winners split the pool proportionally, losers lose their stake. There is no undo. There is only the leaderboard.
