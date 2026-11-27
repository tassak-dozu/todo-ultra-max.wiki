# 🎰 `place_bet` — Wager on Completion Speed

> *"Wager Aura Coins on how fast a card gets done. The house has no edge; the clock does."*

Write-level: requires a valid API key (or admin token). This is the tool that turns the board into a casino.

## 📥 Arguments

| Name | Type | Required | Notes |
|---|---|---|---|
| `cardId` | string | **yes** | The card to bet on. Must exist and must not already be Done. |
| `bucket` | string | **yes** | `speedrun` (⚡ < 5 min), `today` (🔥 5m – 1h), `eventually` (🐢 1h – 24h), or `never` (💀 24h+ / deleted). |
| `amount` | integer | **yes** | Coins staked. Minimum **10**, maximum **100,000**. |
| `playerName` | string | no | Who the bet is credited to. Trimmed; empty/omitted → **`MCP Degen 🤖`**. |

### 🪪 How your wallet works

The server derives a deterministic wallet id from the name: lowercase, non-alphanumerics become `-`, capped at 24 chars, prefixed with `mcp-`. Same name in two calls = same wallet; balance carries over. And because of the `mcp-` prefix, MCP bettors live in their own namespace — you never collide with a browser player who happens to share your handle.

## 📤 Result

| Field | Type | Notes |
|---|---|---|
| `bet` | object | The full [Bet](../api/bets-place.md) record: `id`, `cardId`, `cardText`, `playerId`, `playerName`, `bucket`, `amount`, `status: "open"`, `payout: 0`, timestamps. |
| `wallet` | object | Your updated [Wallet](../api/wallet-get.md) — the amount already deducted from `balance`. |

## 🔁 Side effects

- **Activity feed:** action `bet`, with a custom summary in the house format: `🎰 {player} bet {amount} 🪙 on {bucket label}` — e.g. `🎰 MCP Degen 🤖 bet 50 🪙 on ⚡ < 5 min`.
- **WebSocket:** the event is broadcast like any other; peers see the new pool depth in the market UI.
- **No settlement.** Placing a bet joins a market; it doesn't resolve one. Settlement happens when the card completes ([Move Todo](move_todo.md) / [Toggle Todo](toggle_todo.md)) or gets deleted ([Delete Todo](delete_todo.md)).

## 📡 Wire example

```json
→ { "jsonrpc": "2.0", "id": 17, "method": "tools/call",
    "params": { "name": "place_bet",
                "arguments": {
                  "cardId": "8f1c…",
                  "bucket": "speedrun",
                  "amount": 50,
                  "playerName": "quantum_gambler" } } }

← { "jsonrpc": "2.0", "id": 17,
    "result": { "content": [ ... ], "isError": false } }
```

## 💥 Failure modes

Every one of these comes back as `isError: true` with the message verbatim — the server is not shy about telling you why:

| Condition | Message |
|---|---|
| Missing required args | `Required: cardId (string), bucket, amount (integer)` |
| Unknown bucket | `Invalid bucket` |
| Amount < 10 | `Minimum bet is 10 coins` |
| Amount > 100,000 | `Max single bet is 100,000 coins` |
| Unknown card | `Card not found` |
| Card already Done | `Market closed — card is already done` |
| Window already expired | `Too late! "{bucket label}" window already expired for this card` (e.g. a 3-hour-old card can't take a ⚡ bet) |
| Insufficient balance | `Not enough Aura Coins (balance: {n})` |

Plus the usual write-tool gates: no valid key → HTTP 401 code `-32001`; rate limit → HTTP 429 code `-32000`.

## See also

- [MCP index](index.md) · [Get Leaderboard](get_leaderboard.md)
- [REST Place Bet](../api/bets-place.md) · [Bets Settle](../api/bets-settle.md) — the same mechanics over HTTP
