# ADR-0012: Authentication model (humans, console BFF, demo bridge)

- Status: Accepted
- Date: 2026-11-30
- Accepted amendment: 2026-12-01 (OIDC + dual local UI; reject in-house IdP)
- Decision owners: Aegora team

## Context

PRD F01 and [ADR-0008](0008-nestjs-prisma-bullmq.md) already require OIDC Bearer tokens and workspace membership checks on the API. Docs listed “authentication model” as an ADR topic without a written decision.

Observed progression:

- **API:** `OidcAuthGuard` + JWKS when `JWT_ISSUER` is set (always in production); otherwise local `Bearer dev` / `Bearer dev:<subject>`. Authorization is `WorkspaceAccess.assertCan` on `workspace_memberships` (Matrix A).
- **Console (demo):** HMAC-signed `aegora_session` with server-only `SESSION_SECRET`. Sign-in does not verify credentials against a user store. Role switcher is demo-only.
- **Console (OIDC):** Authorization code + PKCE via Next.js `/auth/*` routes; access/refresh tokens in HttpOnly cookies; BFF forwards the caller’s access token. The IdP (e.g. Auth0 Universal Login) owns password/social verification; Aegora does not store org password hashes.
- **BFF:** Never forwards a shared human `AEGORA_API_TOKEN`. Demo maps to `dev:<userId>` only in non-production when demo mode is active. Production without OIDC refuses (fail closed).

## Decision

1. **API identity (authoritative).** Humans authenticate to the API with an OIDC access token verified via the issuer JWKS (`JWT_ISSUER`, `JWT_AUDIENCE`). Missing or invalid tokens fail closed. Workspace scope is `X-Workspace-Id` plus a matching `workspace_memberships` row. Role permissions are Matrix A on that row — never trust console UI state.
2. **Console boundary.** The browser talks only to the Next.js BFF for API calls. Long-lived API secrets and IdP client secrets stay server-side.
3. **Console login (production).** Production console login is portable OIDC (authorization code + PKCE via BFF). Redirect to the IdP is intentional: Aegora never receives the organization password. Env: `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URI` (optional `OIDC_SCOPES`, `OIDC_AUDIENCE`, `OIDC_END_SESSION_URL`). A shared human `AEGORA_API_TOKEN` is not used by the console BFF.
4. **Demo mode (local / non-prod).**
   - Active when OIDC is unset **or** when non-production `AEGORA_FORCE_DEMO=1|true|yes` (dual local UI: keep OIDC_* configured while polishing cinematic `/login` + `/signup`).
   - The console may mint a **demo session cookie** that is **HMAC-signed** with a server-only `SESSION_SECRET`.
   - Tampered or unsigned cookies are rejected (logged out).
   - The BFF may map that session to `Bearer dev:<userSubject>` only when the API is using the dev verifier (OIDC issuer unset on the API, non-production).
   - Copy must stay honest: demo session, not a real account store. The role switcher is demo-only and hidden for OIDC sessions.
   - `AEGORA_FORCE_DEMO` is ignored in production.
5. **Do not build an in-house human IdP** for the console (no first-party password hashing/user store as the production identity system). Identity stays with a portable OIDC provider; Aegora’s product surface is governance after identity is proven.
6. **Non-membership actors** (Service Provider, Platform Admin, AI Agent / API keys) are authorized outside `WorkspaceRole`, as in PRD §5. Agent API keys are a later slice; they are not human OIDC sessions.
7. **Production fail-closed.** No `POST /v1/dev/bootstrap` in production; no `dev:` bearer when OIDC is required; no demo mint and no shared human bearer on the console BFF when OIDC is unset in production.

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

### Build Aegora’s own auth (password hashing + user store on our pages)

Pros: all login/sign-up UI stays on the Aegora origin; assignment can show bcrypt-style hashing in-repo.

Cons: becomes a full IdP (reset, lockout, MFA, social, breach response); high risk on a payments product; duplicates what OIDC already provides; conflicts with “never trust the browser / fail closed” by expanding our credential surface. **Rejected** — use OIDC + honest demo UI instead. Security narrative is JWKS-verified tokens and Matrix A membership, not first-party password hashes.

### Collect passwords on Aegora pages and send them to the IdP (ROPC)

Pros: no Universal Login redirect.

Cons: discouraged by IdPs; passwords transit our app; weaker than auth-code + PKCE redirect. **Rejected.**

## Consequences

- Signed demo session: `specs/2026-11-30-auth-adr-and-demo-hardening-design.md`.
- OIDC BFF foundation: `specs/2026-11-30-auth-foundation-oidc-bff-design.md` and `plans/2026-11-30-auth-foundation-oidc-bff.md`.
- Dual local workflow + Auth0 smoke: `engineering/AUTH0_LOCAL_OIDC.md` (`AEGORA_FORCE_DEMO`).
- Members/invites (slice C): `specs/2026-12-01-members-invites-slice-c-design.md` (create-workspace empty state; OWNER `members:write`).
- Later: agent API keys and webhooks.
- Backend Matrix A now includes `members:read` / `members:write` (see PRD §5).

## References

- PRD F01; PRD §5 Matrix A
- [ADR-0008](0008-nestjs-prisma-bullmq.md) (OIDC on the control plane)
- `architecture/DATA_MODEL.md` (`workspace_memberships`)
- Frontend: `src/lib/auth/session.ts`, `src/lib/auth/mode.ts`, `src/lib/auth/oidc/`, `src/app/api/aegora/[...path]/route.ts`, `src/app/auth/`
- Backend: `modules/identity/oidc-auth.guard.ts`, `infrastructure/auth/dev-bearer-token-verifier.ts`
