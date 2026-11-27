# ☢️ POST /api/admin/nuke — Admin Aura Mode: drop the nukes

The most dangerous endpoint on the board. Requires a live admin session, and it can **wipe completed cards, refund every open bet, or delete the entire board**. There is no undo, no confirmation prompt, and no trash bin. The activity feed announces it to everyone with a 👑.

> ⚠️ **You are what you nuke.** Scope `all` deletes *every* card on the board and refunds *every* open bet. If your token leaked to someone else, they can do this too — which is why the token is 24 h, SHA-256-hashed at rest, and rate-limited at login.

## Request

`POST /api/admin/nuke`

**Auth:** **Admin Aura Mode required.** Send a valid `x-admin-token`. Without one you get a very specific refusal.

### Headers

| Header | Required | Purpose |
|---|---|---|
| `x-admin-token` | yes | Your live admin session token (or `?admin_token=` query param). |

### Body (JSON) — `AdminNukeBody`

| Field | Type | Required | Notes |
|---|---|---|---|
| `scope` | string | no | One of `done`, `bets`, `all`. **Defaults to `done`** if omitted. |

## Responses `200 OK` (shape depends on scope)

### `scope: "done"` — delete all completed cards

| Field | Type | Notes |
|---|---|---|
| `ok` | bool | `true`. |
| `scope` | string | Echoed back: `"done"`. |
| `deleted` | number | How many finished cards were removed. |

```json
{ "ok": true, "scope": "done", "deleted": 37 }
```

### `scope: "bets"` — wipe all open markets & refund every bettor

| Field | Type | Notes |
|---|---|---|
| `ok` | bool | `true`. |
| `scope` | string | `"bets"`. |
| `refundedBets` | number | How many open bets were refunded. |
| `refundedCoins` | number | Total 🪙 returned to wallets. |

```json
{ "ok": true, "scope": "bets", "refundedBets": 12, "refundedCoins": 4850 }
```

### `scope: "all"` — nuclear option: delete every card + refund every open bet

| Field | Type | Notes |
|---|---|---|
| `ok` | bool | `true`. |
| `scope` | string | `"all"`. |
| `cardsDeleted` | number | Total cards removed from the board. |
| `refundedBets` | number | Open bets refunded (no coin count here — it's already gone). |

```json
{ "ok": true, "scope": "all", "cardsDeleted": 214, "refundedBets": 31 }
```

## Status codes

| Code | Meaning | Body |
|---|---|---|
| `200` | Nuke executed. | Scope-specific shape above. |
| `401` | Not in Admin Aura Mode (no/invalid/expired token). | `{"error":"Admin Aura Mode required to drop nukes 👑"}` |
| `400` | `scope` is not one of `done` / `bets` / `all`. | `{"error":"Invalid nuke scope (use 'done', 'bets', or 'all')"}` |
| `500` | DB error mid-nuke. | `{"error": "<db message>"}` |

## curl

```bash
# Nuke just the finished cards (the default)
curl -X POST https://todo-ultra-max.mantikafasi.dev/api/admin/nuke \
  -H "x-admin-token: adm_..._..." \
  -H 'Content-Type: application/json' \
  -d '{"scope":"done"}'

# Wipe markets and refund everyone
curl -X POST https://todo-ultra-max.mantikafasi.dev/api/admin/nuke \
  -H "x-admin-token: adm_..._..." \
  -H 'Content-Type: application/json' \
  -d '{"scope":"bets"}'

# Total board reset
curl -X POST https://todo-ultra-max.mantikafasi.dev/api/admin/nuke \
  -H "x-admin-token: adm_..._..." \
  -H 'Content-Type: application/json' \
  -d '{"scope":"all"}'
```

## Notes & gotchas

- **Bets are refunded, not just deleted.** Scope `bets` (and `all`) returns each bettor's stake to their wallet — the house doesn't keep the pot. The activity feed says so verbatim: *"👑🎰 ADMIN wiped markets & refunded N 🪙 across M open bet(s)"*.
- **Nuking `done` does not settle bets.** Settling happens when a *single* card is moved to done via [PATCH](todos-patch.md) or deleted. A bulk nuke of done cards just removes them; any bets still pinned to those (now-gone) cards are handled by the bet-resolution path, not here.
- **The board broadcasts the nuke** to every connected WebSocket peer immediately (`broadcast_sync`), so everyone watches the card count drop in real time.
- **No per-scope rate limit beyond login.** Once you're an admin, the endpoint trusts your token. That's a feature and a liability — treat the token like a crown jewel.
