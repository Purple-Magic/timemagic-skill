# Authentication

## Header

```
Authorization: Bearer <api_token>
```

Also send `X-TimeMagic-API-Version: 1`. It is optional for the API, but the skill always sends it so an incompatible skill gets a `426` telling it to update (see `errors-and-limits.md` and "Skill and API versions" in `SKILL.md`). Every response carries `X-TimeMagic-API-Version` (current) and `X-TimeMagic-App-Version` (running release).

A legacy HTTP Token auth scheme is also accepted server-side, but `Bearer` is the documented and recommended form.

## Getting a token

1. Log into TimeMagic.
2. Go to `https://time-app.purple-magic.com/docs/api`.
3. The "API Token" section shows the current token and a "Regenerate token" button.
4. Store it as the `TIMEMAGIC_API_TOKEN` environment variable. Regenerating invalidates the old token immediately.

Tokens are plain per-user secrets (32 chars), not JWTs — there's no expiry/refresh flow. Treat a 401 as "token missing, wrong, or regenerated," not "expired."

## Access rules

- **No request needs a subscription.** Free-plan accounts can make every `GET` as well as `POST/PUT/PATCH/DELETE`. (Older API versions answered `402` to a free account's `GET`; that no longer happens.)

## Rate limits

- **5 requests per minute per user**, counted server-side (not per-IP).
- No `X-RateLimit-*` or `Retry-After` headers are returned.
- Exceeding it: `429 Too Many Requests`, `{"info": "Rate limit exceeded. Try again later."}`.
- When batching calls (e.g. listing tasks across many projects), pace requests — don't fire more than ~5/minute per token.
