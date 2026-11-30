# ADR-0012: Authentication model (humans, console BFF, demo bridge)

- Status: Proposed
- Date: 2026-11-30
- Decision owners: Aegora team

## Context

PRD F01 and [ADR-0008](0008-nestjs-prisma-bullmq.md) already require OIDC Bearer tokens and workspace membership checks on the API. Docs listed “authentication model” as an ADR topic without a written decision.

Observed progression:

- **API:** `OidcAuthGuard` + JWKS when `JWT_ISSUER` is set (always in production); otherwise local `Bearer dev` / `Bearer dev:<subject>`. Authorization is `WorkspaceAccess.assertCan` on `workspace_memberships` (Matrix A).
- **Console (demo):** HMAC-signed `aegora_session` with server-only `SESSION_SECRET`. Sign-in does not verify credentials against a user store. Role switcher is demo-only.
- **Console (OIDC):** Authorization code + PKCE via Next.js `/auth/*` routes; access/refresh tokens in HttpOnly cookies; BFF forwards the caller’s access token.
- **BFF:** Never forwards a shared human `AEGORA_API_TOKEN`. Demo maps to `dev:<userId>` only in non-production when OIDC is unset. Production without OIDC refuses (fail closed).

## Decision

1. **API identity (authoritative).** Humans authenticate to the API with an OIDC access token verified via the issuer JWKS (`JWT_ISSUER`, `JWT_AUDIENCE`). Missing or invalid tokens fail closed. Workspace scope is `X-Workspace-Id` plus a matching `workspace_memberships` row. Role permissions are Matrix A on that row — never trust console UI state.
2. **Console boundary.** The browser talks only to the Next.js BFF for API calls. Long-lived API secrets and IdP client secrets stay server-side.
3. **Console login.** Production console login is portable OIDC (authorization code + PKCE via BFF). After login, the BFF forwards the caller’s access token. Env: `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URI` (optional `OIDC_SCOPES`, `OIDC_AUDIENCE`, `OIDC_END_SESSION_URL`). A shared human `AEGORA_API_TOKEN` is not used by the console BFF.
4. **Demo mode (local / non-prod when OIDC unset).**
   - The console may mint a **demo session cookie** that is **HMAC-signed** with a server-only `SESSION_SECRET`.
   - Tampered or unsigned cookies are rejected (logged out).
   - The BFF may map that session to `Bearer dev:<userSubject>` only when the API is using the dev verifier (OIDC issuer unset, non-production).
   - Copy must stay honest: demo session, not a real account store. The role switcher is demo-only and hidden for OIDC sessions.
5. **Non-membership actors** (Service Provider, Platform Admin, AI Agent / API keys) are authorized outside `WorkspaceRole`, as in PRD §5. Agent API keys are a later slice; they are not human OIDC sessions.
6. **Production fail-closed.** No `POST /v1/dev/bootstrap` in production; no `dev:` bearer when OIDC is required; no demo mint and no shared human bearer on the console BFF when OIDC is unset in production.

## Options considered

### Continue unsigned demo cookie until full OIDC

Pros: no frontend change now.

Cons: anyone who can set a cookie can impersonate any demo subject; contradicts fail-closed culture.

### jose JWT for the console session instead of HMAC(payload)

Pros: familiar token shape.

Cons: extra surface for a fixed small claims set; HMAC of canonical JSON is enough for demo claims.

### Encrypt the whole cookie (JWE)

Pros: hides email/role from the client.

Cons: overkill for demo claims; does not make login “real.”

### Vendor-specific IdP SDK

Pros: faster wiring for one provider.

Cons: locks the console to one vendor; portable discovery + auth code + PKCE matches the API’s JWKS model.

## Consequences

- Signed demo session: `specs/2026-11-30-auth-adr-and-demo-hardening-design.md`.
- OIDC BFF foundation: `specs/2026-11-30-auth-foundation-oidc-bff-design.md` and `plans/2026-11-30-auth-foundation-oidc-bff.md`.
- Later: members/invites UI and membership APIs (slice C); agent API keys and webhooks.
- Backend Matrix A and OIDC guard stay as they are unless a later ADR changes them.

## References

- PRD F01; PRD §5 Matrix A
- [ADR-0008](0008-nestjs-prisma-bullmq.md) (OIDC on the control plane)
- `architecture/DATA_MODEL.md` (`workspace_memberships`)
- Frontend: `src/lib/auth/session.ts`, `src/lib/auth/mode.ts`, `src/lib/auth/oidc/`, `src/app/api/aegora/[...path]/route.ts`, `src/app/auth/`
- Backend: `modules/identity/oidc-auth.guard.ts`, `infrastructure/auth/dev-bearer-token-verifier.ts`
