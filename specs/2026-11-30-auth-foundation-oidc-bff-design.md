# Auth foundation: production fail-closed + portable OIDC BFF

Date: 2026-11-30  
Slice: Foundation (B + A)  
Repos: `aegora-docs`, `aegora-frontend` (backend only if a thin “my memberships” read is required)  
Related: [ADR-0012](../adr/0012-authentication-model.md), [prior demo hardening](2026-11-30-auth-adr-and-demo-hardening-design.md)

## 1. Goal

Make console authentication production-safe and IdP-portable: refuse demo/shared-bearer paths in production, and wire OIDC authorization-code + PKCE in the Next.js BFF so each caller’s access token is forwarded to the API. Keep the HMAC demo session for local/non-prod when OIDC is unset.

## 2. Success criteria

- Production never mints a demo `aegora_session`, never exposes the role switcher as an auth control, and never forwards a shared human `AEGORA_API_TOKEN` from the console BFF.
- When `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, and `OIDC_REDIRECT_URI` are set, login uses auth code + PKCE; the BFF stores tokens in HttpOnly cookies and forwards the access token upstream.
- When OIDC is unset and `NODE_ENV !== "production"`, existing demo HMAC flows continue (`dev:<userId>` bridge).
- When OIDC is unset and production, auth UI and BFF fail closed with a clear misconfiguration signal (no silent fallback).
- Browser never sees IdP client secret or access/refresh tokens.
- ADR-0012 updated to record portable OIDC env + removal of shared human bearer for the console BFF.
- Unit tests cover mode selection, BFF token resolution, PKCE/state integrity, and demo-mint rejection outside demo mode.
- Login copy stays honest: demo vs SSO vs misconfig.

## 3. Non-goals (this slice)

- Binding to a single vendor SDK (Auth0/Clerk/Keycloak-specific APIs) — portable OIDC discovery only.
- Members/invites UI and membership write APIs (slice C).
- Agent API keys / webhooks.
- Changing Matrix A permission tables or `OidcAuthGuard` verification semantics (unless a thin authenticated memberships read is missing and required for workspace header selection).
- Password verification against PostgreSQL.

## 4. Design

### 4.1 Mode selection

| Condition | Mode | Login | BFF `Authorization` |
|---|---|---|---|
| Non-prod + `AEGORA_FORCE_DEMO=1` (even if OIDC env complete) | **demo** | Cinematic HMAC demo `/login`+`/signup` | `Bearer dev:<userId>` (API must be on dev verifier) |
| OIDC env complete (and force-demo off) | **oidc** | Auth code + PKCE via BFF → IdP | Caller access token |
| OIDC unset and non-production | **demo** | HMAC demo cookie | `Bearer dev:<userId>` |
| OIDC unset and production | **refuse** | Misconfig message; no demo mint | 503/404; no shared token |

Helpers: `isOidcConfigured()`, `isForceDemo()`, `isDemoAuthAllowed()` (demo when non-prod and OIDC unset **or** non-prod force-demo). `AEGORA_FORCE_DEMO` is ignored in production. Product decision: [ADR-0012](../adr/0012-authentication-model.md) (OIDC + dual local UI; no in-house IdP).

### 4.2 OIDC cookies and demo cookie

- Demo (non-prod): keep `aegora_session` HMAC format from the prior slice.
- OIDC (separate cookies, never mixed):
  - `aegora_oidc_at` — access token
  - `aegora_oidc_rt` — refresh token if present (optional)
  - `aegora_oidc_meta` — HMAC-signed `{ sub, email?, exp }` for UI only
- Cookie flags: HttpOnly, SameSite=Lax, path `/`, Secure when production.
- Short-lived PKCE verifier + OAuth `state` stored in an HttpOnly cookie (HMAC or equivalent integrity).

### 4.3 OIDC routes (Next.js)

- `GET /auth/login` — create PKCE + state, redirect to IdP authorize (scopes default `openid profile email`; optional `OIDC_AUDIENCE` aligned with API `JWT_AUDIENCE`).
- `GET /auth/callback` — validate state, exchange code, set OIDC cookies, redirect via `safeNextPath`.
- `POST /auth/logout` — clear OIDC cookies; optional IdP end-session if `OIDC_END_SESSION_URL` set.
- Discovery via `{issuer}/.well-known/openid-configuration` for authorize/token endpoints.
- On upstream forward, if access token near expiry and refresh token exists, refresh once; failure clears cookies → 401.

### 4.4 BFF token resolution

Replace production `AEGORA_API_TOKEN` path in `src/app/api/aegora/[...path]/route.ts`:

1. OIDC mode + access cookie → forward that Bearer.
2. Demo mode + valid demo session → `dev:<userId>`.
3. Else → 401 (or production-without-OIDC → 503 auth misconfig).

`X-Workspace-Id` remains the workspace selector; API Matrix A stays authoritative.

### 4.5 Fail-closed + UX

- Demo mint actions (`signIn`, `signUp`, `enterDemo`, `switchDemoRole`) refuse when demo auth is not allowed.
- Auth form: SSO primary in oidc mode; demo form only in demo mode; refuse mode shows misconfig only.
- `DemoRoleSwitcher` only in demo mode with a demo session.
- `getSession` / dashboard layout accept `ConsoleSession` with `kind: "demo" | "oidc"`.
- Sign-out clears the active cookie family.

### 4.6 Errors

| Case | Behavior |
|---|---|
| Bad state/PKCE | Clear temp cookies; `/login?error=oidc` |
| Token exchange/refresh fail | Clear OIDC cookies; login or BFF 401 |
| API 401 | Treat as signed out → login |
| API 403 workspace denied | Stay signed in; empty/denied membership UX (slice C provisions) |
| Prod without OIDC | Refuse UI + BFF |
| Never log | Access/refresh tokens or client secrets |

### 4.7 Env contract

- Required for oidc: `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URI`
- Optional: `OIDC_SCOPES`, `OIDC_AUDIENCE`, `OIDC_END_SESSION_URL`
- Local only: `AEGORA_FORCE_DEMO=1` — cinematic demo UI while OIDC_* stay set (see `engineering/AUTH0_LOCAL_OIDC.md`)
- Keep `SESSION_SECRET` for demo HMAC + signing meta/PKCE state
- Document deprecation of `AEGORA_API_TOKEN` for human console BFF forwarding

### 4.8 Docs

- Update ADR-0012 consequences (portable OIDC; remove shared human bearer from console BFF).
- This spec; implementation plan under `plans/`.
- Frontend `.env.example`.

## 5. Slice C preview

Delivered in [members/invites slice C](2026-12-01-members-invites-slice-c-design.md): membership APIs, Settings Members UI, create-workspace empty state (no production auto-owner).

## 6. Test plan

- [ ] Mode matrix: oidc / demo / refuse
- [ ] BFF: OIDC AT, demo `dev:`, no shared token path, missing session → 401
- [ ] PKCE/state round-trip and tamper reject
- [ ] Demo actions rejected when not allowed
- [ ] Existing demo HMAC tests still pass in demo mode
- [ ] Login surface: SSO vs demo vs misconfig

## 7. Risks

- Without slice C, a real IdP user with no `workspace_memberships` row can sign in but cannot use workspace APIs (expected; show clear 403 UX).
- Some IdPs need audience/resource parameters differently; keep `OIDC_AUDIENCE` optional and document.
- Refresh-token rotation: follow IdP response; replace stored RT when a new one is returned.
