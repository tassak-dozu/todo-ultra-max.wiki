# 📡 Realtime WebSocket (`/ws`)

The live multi-player sync layer. One persistent socket per client; the server pushes a full **`sync`** on every mutation and lightweight **`presence`** updates when people join, leave, type, or drag. Everything is JSON-over-text frames.

- **URL:** `wss://todo-ultra-max.mantikafasi.dev/ws` (local: `ws://localhost:3000/ws`)
- **Auth:** read-level. In `writes`/`all` modes the connection is refused with **401** `{"error":"API key required"}` unless you pass `?api_key=…` or `x-api-key`. Pass `?admin_token=…` / `x-admin-token` to connect as an admin (gold presence).

## 🎟️ On connect — server → you
```json
{ "type": "welcome", "peerId": "a1b2c3d4", "color": "#a78bfa", "engine": "rust-axum-blazingly-fast" }
```
`peerId` = first 8 chars of a fresh UUIDv4. `color` is your assigned presence color (admin → `#fbbf24`; otherwise the palette entry at `peers.len() % len`). Immediately after the welcome, the server also pushes a full `sync`.

## 📤 Server → client message types
| `type` | when | fields |
|---|---|---|
| `welcome` | on connect | `peerId`, `color`, `engine` |
| `sync` | **every** mutation (add/edit/move/delete/clear/bet/settle) *and* on a new peer joining | full board: `todos[]`, `markets{}`, `leaderboard[]`, `online`, `peers[]`, `typingCount`, `draggingIds[]`, `authMode`, `mcpCalls`, `activity[]` (last 15), `lastEvent` (the triggering event, or null), `resolution` (`ResolutionSummary` or null) |
| `presence` | join / leave / typing toggle / drag start-stop | `online`, `peers[]`, `typingCount`, `draggingIds[]` |

## 📥 Client → server message types
| `type` | payload | effect |
|---|---|---|
| `ping` | `{ "t": <ms?> }` | server replies `{ "type":"pong", "t" }` (echoes your timestamp, or current time if none) |
| `typing` | `{ "active": bool }` | toggles your presence `typing`; a `presence` broadcast goes out **only when it actually changes** |
| `dragging` | `{ "cardId": string \| null }` | sets/clears your `dragging_id`; same change-only `presence` broadcast |

There's also a bare-text fallback: the literal string `"ping"` gets a literal `"pong"` back (handy for load-testers). Unknown `type`s are silently ignored.

## 🧭 Notes
- **No server→client acks** for your own mutations — you get them via the broadcast `sync` (optimistic UI can apply locally and reconcile from the next sync).
- **Broadcast channel is bounded** (capacity 256) — slow clients that fall behind may drop old frames; always treat a fresh `sync` as authoritative.
- **Disconnect = cleanup.** When your socket closes the server removes you from presence, broadcasts a `presence`, and frees your peer slot (so your palette color can be recycled).
- **Peers are capped at 12 in the payload** (`take(12)`); `online`/`typingCount`/`draggingIds` reflect the *full* set, so a large lobby shows the true counts even though only 12 avatars render.

## 🔌 Example (browser)
```js
const ws = new WebSocket(`wss://todo-ultra-max.mantikafasi.dev/ws?api_key=${API_KEY}`);
ws.onopen = () => ws.send(JSON.stringify({ type: "typing", active: true }));
ws.onmessage = (e) => {
  const m = JSON.parse(e.data);
  if (m.type === "sync") render(m.todos, m.markets, m.peers, m.activity);
  else if (m.type === "presence") updateAvatars(m);
};
setInterval(() => ws.send(JSON.stringify({ type: "ping", t: Date.now() })), 25000);
```
