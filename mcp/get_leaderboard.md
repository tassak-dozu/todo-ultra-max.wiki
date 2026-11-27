# 👑 `get_leaderboard` — The Richest Degens, Ranked

> *"The top ten richest bettors and every market still open. The whole casino in one call."*

Read-only. No auth in `none` mode; no rate limit; no activity feed entry.

## 📥 Arguments

None. Zero arguments, zero options — the leaderboard is what it is.

## 📤 Result

| Field | Type | Notes |
|---|---|---|
| `leaderboard` | array | The top **10** wallets by balance (ties broken by wins): `playerId`, `name`, `balance`, `wins`, `losses`, `totalWon`. This includes `mcp-*` wallets — the robot bettors rank alongside humans. |
| `markets` | object | A map of **open-card betting pools** — the same [MarketSummary](../api/index.md#shared-shapes) data that [list_todos](list_todos.md) returns: one entry per card with open bets, each with `cardId`, `totalPool`, `betCount`, per-bucket pools. Cards with no action are absent. |

The markets map is the reason this tool exists as its own thing: an agent can check who's winning and which cards are still live to bet on in a single round trip.

## 📡 Wire example

```json
→ { "jsonrpc": "2.0", "id": 19, "method": "tools/call",
    "params": { "name": "get_leaderboard",
                "arguments": {} } }

← { "jsonrpc": "2.0", "id": 19,
    "result": { "content": [ ... ], "isError": false } }
```

(illustrative — leaderboard topped by a wallet with `balance: 1450`, one open market on a high-priority card)

## 💥 Failure modes

Effectively none. The underlying query is defensive — if it fails, the tool returns an empty leaderboard rather than erroring out. Plus nothing else to trip on: no arguments to validate, and read tools skip both auth-in-`none`-mode and rate limiting.

## See also

- [MCP index](index.md) · [Place Bet](place_bet.md)
- [REST Leaderboard](../api/leaderboard.md) — same ten names over HTTP
