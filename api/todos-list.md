# 📋 GET /api/todos — The whole board, in one shot

The single most-used endpoint. Returns **everything** a client needs to render the board: every card, every open market, the leaderboard, who's online, and the live activity feed. One call, full state. No pagination, no cursors — it's a small board by design (capped at `MAX_TODOS`).

## Request

`GET /api/todos`

**Auth:** read-only level. In `none` mode this is open to anyone; in `writes`/`all` modes you still need a valid key for reads here (see [API Keys](../Security.md)). No body, no path params.

### Query params

| Param | Type | Required | Notes |
|---|---|---|---|
| `api_key` | string | mode-dependent | Optional alternative to the `x-api-key` header for passing your key. |

## Response `200 OK`

The top-level object:

| Field | Type | Notes |
|---|---|---|
| `engine` | string | Always `"rust-axum-blazingly-fast"`. A little flex in every payload. |
| `todos` | array\<[Todo](#todo)\> | Every card on the board, all statuses. |
| `markets` | object | Map of `cardId → [MarketSummary](#marketsummary)` for cards that have open bets. Empty `{}` if none. |
| `leaderboard` | array\<[Wallet](#wallet)\> | Top 10 wallets by balance. |
| `online` | number | Number of connected WebSocket peers right now. |
| `peers` | array\<[PeerState](#peerstate)\> | One entry per connected peer (id, color, typing, dragging). |
| `typingCount` | number | How many peers are currently in a "typing…" state. |
| `draggingIds` | array\<string\> | Card ids some peer is mid-drag on (live drag indicators). |
| `authMode` | string | Current server auth mode: `"none"`, `"writes"`, or `"all"`. |
| `mcpCalls` | number | Lifetime count of MCP tool calls served. |
| `activity` | array\<[ActivityEvent](#activityevent)\> | Recent activity feed (newest first). |

### Todo

| Field | Type | Notes |
|---|---|---|
| `id` | string | Unique card id. |
| `text` | string | The task text (max 280 chars). |
| `status` | string | `"todo"`, `"in_progress"`, or `"done"`. |
| `priority` | string | `"low"`, `"medium"`, or `"high"`. |
| `done` | bool | Whether the card is finished (mirrors `status == "done"`). |
| `position` | number | Ordering within its column (drag-to-reorder). |
| `createdAt` | number (ms) | Unix epoch millis. |
| `completedAt` | number (ms) \| null | Set when the card is marked done; `null` otherwise. |

### MarketSummary

| Field | Type | Notes |
|---|---|---|
| `cardId` | string | The card this market is on. |
| `totalPool` | number | Sum of all open stakes on this card. |
| `betCount` | number | Number of open bets on this card. |
| `pools` | object\<bucket → number\> | Stake total per bucket (e.g. `{"speedrun": 300, "today": 150}`). |
| `recentBets` | array\<RecentBet\> | Recent bets: `{id, playerName, bucket, amount, createdAt}`. |

### Wallet (leaderboard entry)

| Field | Type | Notes |
|---|---|---|
| `playerId` | string | Player id. |
| `name` | string | Display name (or auto `Degen#xxxx`). |
| `balance` | number | Current 🪙 balance. Starts at 1000. |
| `wins` | number | Total bets won. |
| `losses` | number | Total bets lost. |
| `totalWon` | number | Lifetime coins won. |

### PeerState

| Field | Type | Notes |
|---|---|---|
| `id` | string | Peer id. |
| `color` | string | One of the seven peer hex colors. |
| `typing` | bool | Is this peer currently typing? |
| `draggingId` | string \| null | Card id they're dragging, if any. |
| `isAdmin` | bool | Whether this peer is in Admin Aura Mode. |

### ActivityEvent

| Field | Type | Notes |
|---|---|---|
| `id` | string | Event id. |
| `action` | string | e.g. `"added"`, `"edited"`, `"moved"`, `"deleted"`, `"cleared"`, bet actions. |
| `source` | string | Where it came from: `"web"` or MCP. |
| `summary` | string | Human-readable line (with the emoji). |
| `cardId` | string \| null | Affected card, if any (omitted when absent). |
| `at` | number (ms) | Timestamp. |

```json
{
  "engine": "rust-axum-blazingly-fast",
  "todos": [
    { "id": "c1", "text": "Ship it", "status": "in_progress", "priority": "high",
      "done": false, "position": 0, "createdAt": 1764300000000, "completedAt": null }
  ],
  "markets": {
    "c2": { "cardId": "c2", "totalPool": 450, "betCount": 3,
             "pools": { "speedrun": 300, "today": 150 },
             "recentBets": [ { "id": "b1", "playerName": "Degen#9f2a", "bucket": "speedrun", "amount": 300, "createdAt": 1764300100000 } ] }
  },
  "leaderboard": [ { "playerId": "p1", "name": "Degen#9f2a", "balance": 1850, "wins": 4, "losses": 1, "totalWon": 1350 } ],
  "online": 3,
  "peers": [ { "id": "p1", "color": "#a78bfa", "typing": true, "draggingId": null, "isAdmin": false } ],
  "typingCount": 1,
  "draggingIds": [],
  "authMode": "writes",
  "mcpCalls": 42,
  "activity": [ { "id": "e1", "action": "added", "source": "web", "summary": "Spawned \"Ship it\"", "at": 1764300000000 } ]
}
```

## Status codes

| Code | Meaning | Body |
|---|---|---|
| `200` | Board returned. | See above. |
| `401` | Read not authorized under the current auth mode. | `{"error":"API key required"}` |

## curl

```bash
curl https://todo-ultra-max.mantikafasi.dev/api/todos \
  -H "x-api-key: $API_KEY"      # only needed in writes/all modes
```

## Notes & gotchas

- **It's a full snapshot, not incremental.** Clients that want liveness should open the [WebSocket](ws-protocol.md) and patch state from events rather than polling this. Polling works but it's wasteful at scale.
- **`markets` is keyed by card id**, so to find "is there a market on this card?" just look up `markets[cardId]`. Absent key = no open bets.
- **Leaderboard is top 10 only.** The full wallet set isn't exposed here (you get your own via [Get Wallet](wallet-get.md)).
- **`completedAt` and `done` both exist** — `done` is the boolean flag, `completedAt` the timestamp. They're kept in sync by the server.
