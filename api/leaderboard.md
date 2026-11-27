# 🏆 GET /api/leaderboard — The Degen Leaderboard & Markets

Top-10 richest wallets plus the live **markets** (which cards have open bets and what the pools look like). This is the "who's winning / where's the action" endpoint.

## Request

| | |
|---|---|
| Method | `GET` |
| Path | `/api/leaderboard` |
| Auth | Read-only — no key in `none`; any valid key otherwise |

**Query params**

| Param | Notes |
|---|---|
| `api_key` | optional key in query instead of header |

## Response `200`

```json
{
  "leaderboard": [
    { "playerId": "p9", "name": "Whale", "balance": 5200, "wins": 40, "losses": 2, "totalWon": 12000 }
  ],
  "markets": {
    "card-123": {
      "cardId": "card-123",
      "totalPool": 300,
      "betCount": 3,
      "pools": { "speedrun": 150, "today": 150 },
      "recentBets": [ { "id": "...", "playerName": "Whale", "bucket": "today", "amount": 100, "createdAt": 1764235200000 } ]
    }
  }
}
```

| Field | Type | Notes |
|---|---|---|
| `leaderboard` | array | top **10** wallets by balance (full `Wallet` objects) |
| `markets` | object | map of `cardId → MarketSummary` for every card that has open bets |

### `markets[cardId]` — `MarketSummary`

| Field | Type | Notes |
|---|---|---|
| `cardId` | string | the card being bet on |
| `totalPool` | number | total 🪙 staked across all buckets for this card |
| `betCount` | number | number of open bets on this card |
| `pools` | object | per-bucket subtotals, e.g. `{ "speedrun": 150, "today": 150 }` |
| `recentBets` | array | recent `RecentBet` items (`id`, `playerName`, `bucket`, `amount`, `createdAt`) |

## Status codes

| Code | Meaning | Body |
|---|---|---|
| 200 | ok | `{ leaderboard, markets }` |
| 401 | key required | `{ "error": "API key required" }` |

## curl

```bash
curl -s "https://todo-ultra-max.mantikafasi.dev/api/leaderboard" \
  -H "x-api-key: $API_KEY"
```

## Notes / gotchas

- `markets` is **empty** (`{}`) when no cards currently have open bets.
- The same top-10 leaderboard + markets are also embedded in [`GET /api/todos`](todos-list.md#response-200).
