# Auth ADR + demo session hardening

Date: 2026-11-30  
Slice: A (ADR + demo hardening)  
Repos: `aegora-docs`, `aegora-frontend`  
Related: [ADR-0012](../adr/0012-authentication-model.md)

## 1. Goal

Record the authentication model in ADR-0012, and harden the console demo session so cookies cannot be forged by editing base64 JSON. Do not wire a real IdP in this slice.

## 2. Success criteria

- ADR-0012 is Proposed (or Accepted after team review) and indexed from `adr/README.md`.
- Demo session cookie is HMAC-signed with server-only `SESSION_SECRET`.
- Tampered, truncated, or legacy unsigned cookies decode as logged out.
- Production builds refuse to mint a session if `SESSION_SECRET` is missing.
- Local development documents `SESSION_SECRET` in `.env.example` (and may use a documented dev-only fallback when unset and `NODE_ENV !== "production"`).
- Existing demo flows still work: Continue as demo, sign-in/sign-up stubs, role switcher, BFF `dev:<userId>` bridge.
- Unit tests cover round-trip, tamper rejection, and production missing-secret behavior.
- Login/signup copy remains honest that this is a demo session (no claim of a real password store).

## 3. Non-goals

- OIDC / Auth0 / Cognito / Clerk integration
- Changing production BFF to forward per-user OIDC tokens (called out in ADR; deferred)
- Members and invites
- Agent API keys or webhooks
- Backend `OidcAuthGuard` or Matrix A permission table changes
- Password verification against PostgreSQL

## 4. Design

### 4.1 Cookie format

Replace unsigned `base64url(JSON)` with:

```text
base64url(utf8(JSON payload)) + "." + base64url(hmac-sha256(secret, payloadBytes))
```

- Payload remains the existing `Session` fields: `userId`, `email`, `workspaceId`, `workspaceName`, `role`.
- Verify: split on `.`, recompute HMAC over the exact payload bytes, constant-time compare, then parse JSON with the same field checks as today.
- Cookie name stays `aegora_session`. Flags unchanged: `httpOnly`, `sameSite=lax`, `path=/`, `secure` in production.

### 4.2 Secret

- Env: `SESSION_SECRET` (server-only, never `NEXT_PUBLIC_`).
- Production (`NODE_ENV === "production"`): required to encode; if missing, session write fails closed (no cookie minted); decode returns null.
- Development: if unset, use a fixed documented local fallback string so `npm run dev` keeps working; log or comment that it is not for production.

### 4.3 Migration

- Old unsigned cookies fail verification → user is sent to login. Acceptable for demo.
- No dual-read of unsigned cookies (avoids leaving a forgeable path open).

### 4.4 Surfaces to touch (`aegora-frontend`)

| Unit | Change |
|---|---|
| `src/lib/auth/session.ts` | encode/decode with HMAC; secret resolution |
| `src/lib/auth/session.test.ts` | round-trip, tamper, missing secret |
| `src/lib/auth/actions.ts` | only if encode throws / returns error on missing secret — surface a clear failure |
| `.env.example` | document `SESSION_SECRET` |
| Login / signup copy | confirm demo honesty if any line overclaims |

Middleware (`proxy.ts`) already uses `decodeSession`; it inherits rejection of bad cookies.

### 4.5 Docs

| Unit | Change |
|---|---|
| `aegora-docs/adr/0012-authentication-model.md` | new ADR (Proposed) |
| `aegora-docs/adr/README.md` | index ADR-0012 |

## 5. Test plan

- [ ] `encodeSession` / `decodeSession` round-trip
- [ ] Flipped bit in payload or signature → `null`
- [ ] Legacy unsigned cookie → `null`
- [ ] Production missing secret → cannot mint (and decode null)
- [ ] Dev without secret → fallback still round-trips
- [ ] Manual: Continue as demo → overview; Sign out; forge cookie in DevTools → redirected to login
- [ ] Manual: role switcher still maps to `dev:<userId>` against local API

## 6. Implementation order

1. Land ADR-0012 + this spec in `aegora-docs`.
2. Implement signed session + tests in `aegora-frontend`.
3. Update `.env.example` (and local `.env` if needed for the developer machine).
4. Run frontend unit tests for `session.test.ts`; smoke login in the browser.

## 7. Open points (resolved for this slice)

- **JWT vs HMAC:** HMAC (ADR options).
- **Prod BFF shared token:** deferred to OIDC slice; ADR states it is not the long-term model.
