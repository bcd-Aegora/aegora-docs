# ADR-0012: Authentication model (humans, console BFF, demo bridge)

- Status: Proposed
- Date: 2026-11-30
- Decision owners: Aegora team

## Context

PRD F01 and [ADR-0008](0008-nestjs-prisma-bullmq.md) already require OIDC Bearer tokens and workspace membership checks on the API. The console still uses an unsigned demo cookie and, in production, can forward a single shared `AEGORA_API_TOKEN`. Docs listed “authentication model” as an ADR topic without a written decision.

Today (observed):

- **API:** `OidcAuthGuard` + JWKS when `JWT_ISSUER` is set (always in production); otherwise local `Bearer dev` / `Bearer dev:<subject>`. Authorization is `WorkspaceAccess.assertCan` on `workspace_memberships` (Matrix A).
- **Console:** `aegora_session` is base64url(JSON) — forgeable. Sign-in does not verify credentials against a user store.
- **BFF** (`/api/aegora`): local demo forwards `Bearer dev:<session.userId>`; production forwards env `AEGORA_API_TOKEN`. The browser never sees that credential.

## Decision

1. **API identity (authoritative).** Humans authenticate to the API with an OIDC access token verified via the issuer JWKS (`JWT_ISSUER`, `JWT_AUDIENCE`). Missing or invalid tokens fail closed. Workspace scope is `X-Workspace-Id` plus a matching `workspace_memberships` row. Role permissions are Matrix A on that row — never trust console UI state.
2. **Console boundary.** The browser talks only to the Next.js BFF for API calls. Long-lived API secrets and IdP client secrets stay server-side.
3. **Target console login.** Production console login is OIDC (authorization code via BFF or equivalent). After login, the BFF forwards the caller’s access token (or a short-lived backend-exchanged token bound to that subject). A single shared human `AEGORA_API_TOKEN` is not the long-term production user model.
4. **Demo mode (local / explicit demo builds).** Until OIDC is wired in the console:
   - The console may mint a **demo session cookie** that is **HMAC-signed** with a server-only `SESSION_SECRET`.
   - Tampered or unsigned cookies are rejected (logged out).
   - The BFF may map that session to `Bearer dev:<userSubject>` only when the API is using the dev verifier (OIDC issuer unset, non-production).
   - Copy must stay honest: demo session, not a real account store. The role switcher is demo-only.
5. **Non-membership actors** (Service Provider, Platform Admin, AI Agent / API keys) are authorized outside `WorkspaceRole`, as in PRD §5. Agent API keys are a later slice; they are not human OIDC sessions.
6. **Production fail-closed (already partly landed).** No `POST /v1/dev/bootstrap` in production; no `dev:` bearer when OIDC is required.

## Options considered

### Continue unsigned demo cookie until full OIDC

Pros: no frontend change now.

Cons: anyone who can set a cookie can impersonate any demo subject; contradicts fail-closed culture.

### jose JWT for the console session instead of HMAC(payload)

Pros: familiar token shape.

Cons: extra surface for a fixed small claims set; HMAC of canonical JSON is enough for this slice.

### Encrypt the whole cookie (JWE)

Pros: hides email/role from the client.

Cons: overkill for demo claims; does not make login “real.”

## Consequences

- Immediate slice: ADR accepted + signed demo session in `aegora-frontend` (see `specs/2026-11-30-auth-adr-and-demo-hardening-design.md`).
- Next slice: wire console OIDC and stop using a shared human bearer in production BFF.
- Later: members/invites UI; agent API keys and webhooks.
- Backend Matrix A and OIDC guard stay as they are unless a later ADR changes them.

## References

- PRD F01; PRD §5 Matrix A
- [ADR-0008](0008-nestjs-prisma-bullmq.md) (OIDC on the control plane)
- `architecture/DATA_MODEL.md` (`workspace_memberships`)
- Frontend: `src/lib/auth/session.ts`, `src/app/api/aegora/[...path]/route.ts`
- Backend: `modules/identity/oidc-auth.guard.ts`, `infrastructure/auth/dev-bearer-token-verifier.ts`
