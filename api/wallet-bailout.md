# 💸 POST /api/wallet/bailout — Beg for a Bailout

When your 🪙 hit rock bottom, this endpoint asks the house for a **bailout top-up**. It's the "I'm broke, give me coins" button.

## Request

| | |
|---|---|
| Method | `POST` |
| Path | `/api/wallet/bailout` |
| Auth | Write — needs a valid key unless mode is `none`; admin bypasses |

**Body**

| Field | Required | Type | Notes |
|---|---|---|---|
| `playerId` | **Yes** | string | who's bailing out. Missing → 400 |
| `name` | No | string | optional display name for a first-time player |

## Response `200` (bailout granted)

```json
{ "wallet": { "playerId": "p1", "name": "Degen#abcd", "balance": 540, "wins": 3, "losses": 7, "totalWon": 480 }, "granted": 500 }
```

| Field | Type | Notes |
|---|---|---|
| `wallet` | object | the updated [`Wallet`](#) after the top-up |
| `granted` | number | coins just handed over — always **500** when granted |

## Status codes

| Code | Meaning | Body |
|---|---|---|
| 200 | bailout granted | `{ wallet, granted: 500 }` |
| 400 | not eligible (still got coins) | `{ "error": "You still got <balance> coins! Bailout unlocks below 100." }` |
| 400 | no `playerId` | `{ "error": "playerId required" }` |
| 401 | key required | `{ "error": "API key required" }` |

## How the bailout works

- New wallets start at **1000 🪙**.
- A bailout is only granted when your balance is **below 100** (`BAILOUT_THRESHOLD`).
- When granted, you get **+500 🪙** (`BAILOUT_AMOUNT`) added to the balance.
- It's **repeatable**: every call while `balance < 100` tops you up by another 500. Once you're back at or above 100, the server refuses with the "You still got … coins" message until you lose your way back down.

## curl

```bash
curl -s -X POST "https://todo-ultra-max.mantikafasi.dev/api/wallet/bailout" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{ "playerId": "p1", "name": "Degen#abcd" }'
```

## Notes / gotchas

- A bailout is logged to the activity feed as `💸 <name> begged for a +500 🪙 bailout` and broadcast live.
- There's **no rate limit** on this endpoint (it isn't one of the write-op buckets), but it's gated by auth.
