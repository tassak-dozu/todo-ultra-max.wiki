# 🚪 POST /api/admin/logout — Leave Admin Aura Mode

Voluntarily surrender your crown. This drops the active admin session from the server's `sessions` table so the token stops working everywhere. It's the polite way to end a nuke spree.

## Request

`POST /api/admin/logout`

**Auth:** your current admin session — send it in the header (or query). There is no body.

### Headers / Query

| Where | Name | Notes |
|---|---|---|
| Header | `x-admin-token` | The `adminToken` you got from [login](admin-login.md). |
| Query (alt) | `?admin_token=` | Same value, if you'd rather not use a header. |

## Response `200 OK`

| Field | Type | Notes |
|---|---|---|
| `ok` | bool | Always `true`. The server does not echo back whether the token existed — it just deletes whatever hash matches and says done. |

```json
{ "ok": true }
```

## Status codes

| Code | Meaning | Body |
|---|---|---|
| `200` | Logged out (or there was nothing to log out). | `{"ok":true}` |

That's it — this endpoint is deliberately boring. It always returns `200` and never `401`, because logging out an already-expired or unknown token is harmless and the client shouldn't be able to tell whether its token was real.

## curl

```bash
curl -X POST https://todo-ultra-max.mantikafasi.dev/api/admin/logout \
  -H "x-admin-token: adm_1f2e3d4c-..._deadbeef-..."
```

## Notes & gotchas

- **Idempotent-ish.** No token? Expired token? Garbage token? All of them just… don't delete anything, and you still get `{"ok":true}`. You can call it as many times as you like.
- **It only affects this one session.** Logging out here does not invalidate any *other* admin tokens minted separately — each login mints its own independent 24 h token.
- **After logout, your `x-admin-token` is dead.** [Admin Nuke](admin-nuke.md) and the bulk-clear admin gate will start returning `401` again until you log back in.
