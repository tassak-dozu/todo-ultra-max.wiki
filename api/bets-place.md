# 🎰 POST /api/bets — Place a Bet

Stake 🪙 on **when** a card will get done. You pick a time bucket, the house locks your stake into that card's pool, and when the card is completed in (or by) your bucket you win; otherwise the house takes it.

## Request

| | |
|---|---|
| Method | `POST` |
| Path | `/api/bets` |
| Auth | Write — needs a valid key unless mode is `none`; admin bypasses |

**Body** (`PlaceBetBody`)

| Field | Required | Type | Notes |
|---|---|---|---|
| `playerId` | **Yes** | string | who's gambling (also mints the wallet if new) |
| `cardId` | **Yes** | string | the card being bet on |
| `bucket` | **Yes** | string | one of `speedrun`, `today`, `eventually`, `never` |
| `amount` | **Yes** | number | 🪙 staked (must be ≤ your balance) |
| `playerName` | No | string | optional display name for a first-time bettor |

All four of `playerId` / `cardId` / `bucket` / `amount` must be present, else 400.

## Response `201`

```json
{
  "bet": {
    "id": "b_9f8e", "cardId": "card-123", "cardText": "Ship the feature",
    "playerId": "p1", "playerName": "Degen#abcd", "bucket": "today",
    "amount": 100, "status": "open", "payout": 0,
    "createdAt": 1764235200000, "resolvedAt": null
  },
  "wallet": { "playerId": "p1", "name": "Degen#abcd", "balance": 850, "wins": 3, "losses": 7, "totalWon": 480 },
  "bets": [ { "id": "b_9f8e", "playerName": "Degen#abcd", "bucket": "today", "amount": 100, "createdAt": 1764235200000 } ]
}
```

| Field | Type | Notes |
|---|---|---|
| `bet` | object | the placed [`Bet`](#) (status `open`, `payout` 0, `resolvedAt` null) |
| `wallet` | object | your wallet **after** the stake is deducted |
| `bets` | array | your last 20 bets (newest first), as `RecentBet` objects |

### `bet` object — `Bet`

| Field | Type | Notes |
|---|---|---|
| `id` | string | bet id |
| `cardId` / `cardText` | string | the card (text snapshotted at bet time) |
| `playerId` / `playerName` | string | the bettor |
| `bucket` | string | `speedrun` / `today` / `eventually` / `never` |
| `amount` | number | stake placed |
| `status` | string | `open` until settled, then `won` / `lost` |
| `payout` | number | 0 while open; winnings once won |
| `createdAt` | number | epoch ms |
| `resolvedAt` | number \| null | when it settled |

## Status codes

| Code | Meaning | Body |
|---|---|---|
| 201 | bet placed | `{ bet, wallet, bets }` |
| 400 | missing fields | `{ "error": "Required: playerId, cardId, bucket, amount" }` |
| 400 | validation failure | `{ "error": "<msg>" }` — e.g. unknown card, invalid bucket, or insufficient balance |
| 401 | key required | `{ "error": "API key required to gamble" }` |
| 429 | rate limited | `{ "error": "Chill out degenerate, rate limit hit" }` |

## curl

```bash
curl -s -X POST "https://todo-ultra-max.mantikafasi.dev/api/bets" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{ "playerId": "p1", "cardId": "card-123", "bucket": "today", "amount": 100 }'
```

## Notes / gotchas

- This endpoint has its **own** rate-limit message (`Chill out degenerate, rate limit hit`) — distinct from the todo endpoints' `Too many requests, slow down`.
- The stake is deducted immediately; if you can't afford it the DB layer rejects with a 400.
- A bet is logged to activity as `🎰 <name> bet <amount> 🪙 on <bucket-label> for "<card>"` and broadcast live.
