# 🪙 GET /api/wallet — Wallet Lookup

Read the **casino wallet** for a player: balance, win/loss record, their last bets, and the global leaderboard. This is the "how's my degenerate doing?" endpoint.

## Request

| | |
|---|---|
| Method | `GET` |
| Path | `/api/wallet` |
| Auth | Read-only — no key in `none`; any valid key otherwise |

**Query params**

| Param | Required | Type | Notes |
|---|---|---|---|
| `playerId` | **Yes** | string | Whose wallet to fetch. Missing → 400 |
| `name` | No | string | Optional display name (max ~24 chars) if the player is first seen |
| `api_key` | situational | string | Key in query instead of header |

## Response `200`

```json
{
  "wallet": { "playerId": "p1", "name": "Degen#abcd", "balance": 950, "wins": 3, "losses": 7, "totalWon": 480 },
  "bets": [ { "id": "...", "playerName": "Degen#abcd", "bucket": "today", "amount": 100, "createdAt": 1764235200000 } ],
  "leaderboard": [ { "playerId": "p9", "name": "Whale", "balance": 5200, "wins": 40, "losses": 2, "totalWon": 12000 } ]
}
```

| Field | Type | Notes |
|---|---|---|
| `wallet` | object | the [`Wallet`](#) — see below |
| `bets` | array | the player's **last 20** bets (newest first), as `RecentBet` objects |
| `leaderboard` | array | global top-10 wallets by balance |

### `wallet` object

| Field | Type | Notes |
|---|---|---|
| `playerId` | string | stable player id |
| `name` | string | display name (or auto `Degen#xxxx`) |
| `balance` | number | current 🪙. New wallets start at **1000** |
| `wins` | number | cards won |
| `losses` | number | cards lost |
| `totalWon` | number | lifetime coins won (gross) |

### `bets[]` / `leaderboard[]` items

`bets[]` are `RecentBet`: `id`, `playerName`, `bucket`, `amount`, `createdAt`.
`leaderboard[]` are full `Wallet` objects.

## Status codes

| Code | Meaning | Body |
|---|---|---|
| 200 | ok | `{ wallet, bets, leaderboard }` |
| 400 | no `playerId` | `{ "error": "playerId required" }` |
| 400 | db error | `{ "error": "<msg>" }` |
| 401 | key required | `{ "error": "API key required" }` |

## curl

```bash
curl -s "https://todo-ultra-max.mantikafasi.dev/api/wallet?playerId=p1&name=Whale"   -H "x-api-key: $API_KEY"
```

## Notes / gotchas

- **Wallets are created on demand** — the first lookup for a `playerId` mints one with the starting balance of **1000 🪙**.
- The leaderboard here is always **top 10**, same as `/api/leaderboard`.
