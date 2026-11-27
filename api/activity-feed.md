# 📜 The Activity Feed — Live Event Log

There's **no dedicated `/api/activity` endpoint**. The activity feed is the `activity` array inside [`GET /api/todos`](todos-list.md), plus a live stream over the WebSocket. It's an append-only log of everything that happened on the board.

## Where it lives

- **REST:** the `activity` field of [`GET /api/todos`](todos-list.md) — your most recent events (newest first).
- **Live:** every event is broadcast to connected WebSocket clients as a sync message, so boards update in real time without polling.

## Event schema — `ActivityEvent`

```json
{
  "id": "evt_1a2b",
  "action": "added",
  "source": "web",
  "summary": "Spawned "Ship the feature"",
  "cardId": "card-123",
  "at": 1764235200000
}
```

| Field | Type | Notes |
|---|---|---|
| `id` | string | event id |
| `action` | string | what happened — see table below |
| `source` | string | where it came from: `web` (REST/WS) or `mcp` |
| `summary` | string | human-readable one-liner (may contain the card text, truncated) |
| `cardId` | string \| *absent* | the affected card, if any. **Omitted entirely** when there's no card (`skip_serializing_if`) — so a given event may have no `cardId` key at all |
| `at` | number | epoch ms timestamp |

## Action types

| `action` | Meaning | Example `summary` |
|---|---|---|
| `added` | new card created | `Spawned "Ship the feature"` |
| `edited` | card text/fields changed (no status change) | `Rewrote "Ship the featu…"` |
| `moved` | card's status changed (a slide across columns) | `Slid "Ship the featu…" → done` |
| `deleted` | card removed | `Yeeted "Ship the featu…"` / `Yeeted a card into the void` |
| `cleared` | bulk clear of completed cards (or admin nuke) | `Nuked 3 finished cards` / `👑☢️ ADMIN nuked 5 finished card(s)` |
| `bet` | a bet placed, or a bailout requested | `🎰 Degen#abcd bet 100 🪙 on Today for "Ship the featu…"` / `💸 Degen#abcd begged for a +500 🪙 bailout` |
| `settled` | a card's bets resolved | `🎰 "Ship the feature" settled → today WON! Paid 240 🪙` |

## curl (read the feed via the board)

```bash
curl -s "https://todo-ultra-max.mantikafasi.dev/api/todos" \
  -H "x-api-key: $API_KEY" | jq '.activity'
```

## Notes / gotchas

- Events are kept in a bounded ring buffer (a fixed max length), so very old events fall off the end.
- `cardId` is **conditionally serialized** — don't assume it's always present; treat it as optional.
- Every mutating REST/WS/MCP operation records an event and broadcasts it, which is why the board stays in sync across peers.
