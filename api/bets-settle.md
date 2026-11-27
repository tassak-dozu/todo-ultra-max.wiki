# 🎲 Bet Settlement — How Bets Resolve

There is **no `POST /api/bets/settle`** endpoint. Bets settle as a *side effect* of changing a card's state: when a card is moved to **done** (via [`PATCH /api/todos/:id`](todos-patch.md)) or **deleted** (via [`DELETE /api/todos/:id`](todos-delete.md)), the server resolves every open bet on that card and pays out.

## What triggers settlement

| Action | Effect on bets on that card |
|---|---|
| `PATCH` card → status `done` | Settles all open bets for that card |
| `DELETE` a card | Settles all open bets, then removes the card |

The winning bucket is decided by **when** the card was completed relative to the bet's bucket and the card's age. The server computes a `ResolutionSummary` and applies payouts to every affected bettor's wallet.

## Resolution summary

Every settlement produces a `ResolutionSummary` (returned in the patch/delete response under `resolution`, and logged as a `settled` activity event):

```json
{
  "cardId": "card-123",
  "cardText": "Ship the feature",
  "winningBucket": "today",
  "totalPool": 300,
  "totalPaid": 240,
  "winnerCount": 2,
  "loserCount": 1
}
```

| Field | Type | Notes |
|---|---|---|
| `cardId` / `cardText` | string | the settled card |
| `winningBucket` | string | which bucket won (`speedrun`/`today`/`eventually`/`never`) |
| `totalPool` | number | total 🪙 that was staked on the card |
| `totalPaid` | number | total 🪙 paid out to winners |
| `winnerCount` | number | bets that won |
| `loserCount` | number | bets that lost (house keeps their stake) |

## Payout outcomes

- **Winners** (`winnerCount > 0`): the pool is split and each winner's bet `status → won`, `payout` set, wallet credited. Activity:
  `🎰 "<card>" settled → <bucket> WON! Paid <totalPaid> 🪙`
- **House wins** (no bucket matched): all stakes go to the house, every bet `status → lost`. Activity:
  `🎰 "<card>" settled → <bucket> (house swept <totalPool> 🪙)`

## Where you'll see it

- In the `resolution` field of the [`PATCH`](todos-patch.md) / [`DELETE`](todos-delete.md) response.
- As a `settled` entry in the activity feed ([`/api/todos`](todos-list.md)).
- Broadcast to all connected WebSocket clients as a live sync event.

## curl (settle by completing a card)

```bash
# Move the card to done → settles its bets and returns the resolution
curl -s -X PATCH "https://todo-ultra-max.mantikafasi.dev/api/todos/card-123" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{ "status": "done" }'
```

## Notes / gotchas

- You cannot settle bets directly — the card's state is the single source of truth.
- If a bet was already resolved (e.g. card completed then re-opened), only *open* bets are affected.
