# 🛡️ POST /api/captcha/verify — Trade a Cloudflare Turnstile for a one-time pass

The exchange window for the [Adaptive Aura Captcha](../Security.md). Feed it a fresh Cloudflare Turnstile token and it hands back a **one-time pass** (`captchaToken`) plus your current **credit balance**. That pass is then presented on mutating endpoints in the `x-captcha-token` header to slip past the 428.

> 🎟️ **Credits are the economy.** Each successful Turnstile solve mints you a one-time pass *and* bumps your credit counter. One-time passes are single-use and short-lived; credits let you see how deep into the bank you are. Admins and valid API-key holders never need any of this — they bypass it entirely.

## Request

`POST /api/captcha/verify`

**Auth:** none (this is the captcha *entry point*, not a protected resource). It's IP-tracked, so the Turnstile verification itself is tied to your address.

### Body (JSON) — `VerifyCaptchaBody`

| Field | Type | Required | Notes |
|---|---|---|---|
| `token` | string | one of the two | The raw Cloudflare Turnstile response token. Preferred name. |
| `cf-turnstile-response` | string | one of the two | Alias for `token`. If both present, `token` wins. |

The server takes `token`, else falls back to `cf-turnstile-response`, and hands it (plus your IP) to Cloudflare's Turnstile verification.

## Response `200 OK`

| Field | Type | Notes |
|---|---|---|
| `ok` | bool | `true`. Turnstile accepted the token. |
| `captchaToken` | string | The **one-time pass** to present on mutating endpoints via `x-captcha-token`. Single-use, short TTL. |
| `credits` | number | Your current credit balance after this solve. |

```json
{ "ok": true, "captchaToken": "otp_9f8e7d6c5b4a...", "credits": 3 }
```

## Status codes

| Code | Meaning | Body |
|---|---|---|
| `200` | Turnstile token verified; pass minted. | See above. |
| `403` | Verification failed (bad/expired/missing token, or Cloudflare rejected it). | `{"error": "<verification message>"}` |

## curl

```bash
curl -X POST https://todo-ultra-max.mantikafasi.dev/api/captcha/verify \
  -H 'Content-Type: application/json' \
  -d '{"token":"0.AAAA...turnstile-response..."}'
```

Then use the returned `captchaToken` on a mutating call:

```bash
curl -X POST https://todo-ultra-max.mantikafasi.dev/api/todos \
  -H 'Content-Type: application/json' \
  -H "x-captcha-token: otp_9f8e7d6c5b4a..." \
  -d '{"text":"Beat the captcha, then add a task"}'
```

## Notes & gotchas

- **Two ways to satisfy a gated endpoint.** You can either (a) exchange here for a one-time `x-captcha-token`, or (b) send the raw Turnstile response directly as the `x-turnstile-token` header on the mutating call — the server will verify it inline and mint the pass for you. This endpoint is just the explicit, two-step version of that.
- **`403` gives Cloudflare's message verbatim.** Useful for debugging why a token was rejected (expired challenge, wrong site key, replayed token, etc.).
- **Replays don't work.** A one-time pass, once consumed by a mutating endpoint, is gone. Solve again for another.
- **You'll rarely need this if you have an API key or admin token** — both bypass the captcha gate outright (see [API Keys](../Security.md) and [Admin Mode](admin-status.md)).
