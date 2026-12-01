# Auth foundation (OIDC BFF + production fail-closed) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Production console refuses demo/shared-bearer auth; portable OIDC auth-code + PKCE in the Next.js BFF forwards each user’s access token; local demo HMAC remains when OIDC is unset.

**Architecture:** Mode helpers select oidc / demo / refuse. OIDC tokens live in HttpOnly cookies separate from `aegora_session`. BFF resolves Bearer from access cookie or `dev:<userId>` only. API JWKS + Matrix A stay authoritative.

**Tech Stack:** Next.js App Router (route handlers + server actions), Web Crypto HMAC (existing session helpers), standard OIDC discovery + token endpoint (no vendor SDK), Node test runner via `tsx --test`.

**Spec:** [specs/2026-11-30-auth-foundation-oidc-bff-design.md](../specs/2026-11-30-auth-foundation-oidc-bff-design.md)  
**ADR:** [adr/0012-authentication-model.md](../adr/0012-authentication-model.md)

## Global Constraints

- Browser never sees IdP client secret or access/refresh tokens.
- Production never mints demo sessions and never forwards `AEGORA_API_TOKEN` for human console BFF calls.
- Demo auth only when `NODE_ENV !== "production"` and OIDC env is incomplete.
- Do not log tokens or client secrets.
- Prefer portable OIDC (discovery + auth code + PKCE); no Auth0/Clerk/Keycloak SDK.
- Slice C (members/invites) is out of scope.
- Commit only when the human asks; otherwise leave a clean diff for review.

## File map

| Path | Responsibility |
|---|---|
| `aegora-frontend/src/lib/auth/mode.ts` | `isOidcConfigured`, `isDemoAuthAllowed`, `resolveAuthMode` |
| `aegora-frontend/src/lib/auth/mode.test.ts` | Mode matrix tests |
| `aegora-frontend/src/lib/auth/oidc/discovery.ts` | Fetch/cache OIDC discovery document |
| `aegora-frontend/src/lib/auth/oidc/pkce.ts` | PKCE verifier/challenge + state cookie encode/decode |
| `aegora-frontend/src/lib/auth/oidc/tokens.ts` | Cookie names, set/clear AT/RT/meta, refresh helper |
| `aegora-frontend/src/lib/auth/oidc/tokens.test.ts` | Meta HMAC + clear/set helpers |
| `aegora-frontend/src/lib/auth/console-session.ts` | `ConsoleSession` union + `getConsoleSession` |
| `aegora-frontend/src/lib/auth/get-session.ts` | Delegate to console session (compat) |
| `aegora-frontend/src/lib/auth/actions.ts` | Gate demo mint/switch; OIDC-aware signOut |
| `aegora-frontend/src/app/auth/login/route.ts` | Start OIDC authorize redirect |
| `aegora-frontend/src/app/auth/callback/route.ts` | Code exchange + set cookies |
| `aegora-frontend/src/app/auth/logout/route.ts` | Clear OIDC (+ optional end-session) |
| `aegora-frontend/src/app/api/aegora/[...path]/route.ts` | Token resolution without shared bearer |
| `aegora-frontend/src/features/auth/AuthForm.tsx` | SSO / demo / refuse UI |
| `aegora-frontend/src/features/dashboard/ConsoleShell.tsx` | Hide DemoRoleSwitcher unless demo |
| `aegora-frontend/src/proxy.ts` | Treat OIDC session as authenticated if needed |
| `aegora-frontend/.env.example` | OIDC env; deprecate shared human token for BFF |
| `aegora-docs/adr/0012-authentication-model.md` | Consequences update |

---

### Task 1: Auth mode helpers

**Files:**
- Create: `aegora-frontend/src/lib/auth/mode.ts`
- Create: `aegora-frontend/src/lib/auth/mode.test.ts`

**Interfaces:**
- Produces: `export type AuthMode = "oidc" | "demo" | "refuse"`
- Produces: `isOidcConfigured(env?: NodeJS.ProcessEnv): boolean`
- Produces: `isDemoAuthAllowed(env?: NodeJS.ProcessEnv): boolean`
- Produces: `resolveAuthMode(env?: NodeJS.ProcessEnv): AuthMode`

- [ ] **Step 1: Write failing tests** for: all four OIDC vars → oidc; missing any OIDC + non-prod → demo; missing OIDC + production → refuse; production + complete OIDC → oidc (demo not allowed).

- [ ] **Step 2: Run** `npx tsx --test src/lib/auth/mode.test.ts` — expect FAIL (module missing).

- [ ] **Step 3: Implement** `mode.ts` reading `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URI` (trim, all non-empty). `isDemoAuthAllowed` = `env.NODE_ENV !== "production" && !isOidcConfigured(env)`. `resolveAuthMode` = oidc if configured else demo if allowed else refuse.

- [ ] **Step 4: Re-run tests** — expect PASS.

---

### Task 2: Gate demo mint / role switch (fail-closed)

**Files:**
- Modify: `aegora-frontend/src/lib/auth/actions.ts`
- Create or extend: `aegora-frontend/src/lib/auth/actions.demo-gate.test.ts` (or unit the guard in isolation if actions are hard to import under test)

**Interfaces:**
- Consumes: `isDemoAuthAllowed` from Task 1
- Produces: `signInAction` / `signUpAction` / `enterDemoAction` / `switchDemoRoleAction` return or redirect without writing cookies when demo not allowed

- [ ] **Step 1: Add a pure helper** in `actions.ts` or `mode.ts`, e.g. `assertDemoAuthAllowed()` throwing a dedicated error when false; test that helper.

- [ ] **Step 2: Call the assert** at the start of each demo mint/switch path before `writeSession`.

- [ ] **Step 3: Map the error** to a login-safe message (`?error=auth_mode` or existing session error pattern) — never mint.

- [ ] **Step 4: Run** relevant tests + `npm run typecheck` in frontend.

---

### Task 3: OIDC PKCE + state cookies

**Files:**
- Create: `aegora-frontend/src/lib/auth/oidc/pkce.ts`
- Create: `aegora-frontend/src/lib/auth/oidc/pkce.test.ts`
- Reuse: HMAC patterns from `src/lib/auth/session.ts` / `SESSION_SECRET`

**Interfaces:**
- Produces: `createPkcePair(): Promise<{ verifier: string; challenge: string }>`
- Produces: `encodeOidcTransit(payload: { state: string; verifier: string; next: string }): Promise<string>`
- Produces: `decodeOidcTransit(raw: string | undefined): Promise<{ state; verifier; next } | null>`
- Cookie name constant e.g. `aegora_oidc_transit`

- [ ] **Step 1: Failing tests** — round-trip encode/decode; tampered payload → null; `safeNextPath` applied to `next`.

- [ ] **Step 2: Implement** S256 challenge (`BASE64URL(SHA256(verifier))`), random state/verifier, HMAC-signed transit cookie value (same style as demo session).

- [ ] **Step 3: Tests PASS.**

---

### Task 4: OIDC token cookies + meta

**Files:**
- Create: `aegora-frontend/src/lib/auth/oidc/tokens.ts`
- Create: `aegora-frontend/src/lib/auth/oidc/tokens.test.ts`

**Interfaces:**
- Produces cookie names: `aegora_oidc_at`, `aegora_oidc_rt`, `aegora_oidc_meta`
- Produces: `encodeOidcMeta` / `decodeOidcMeta` for `{ sub: string; email?: string; exp?: number }`
- Produces: `OIDC_COOKIE_OPTIONS` matching demo flags (httpOnly, sameSite lax, path `/`, secure in production)
- Produces: `clearOidcCookies(store)` helper signature documented for route handlers

- [ ] **Step 1–4:** TDD meta HMAC; never put AT/RT into meta JSON.

---

### Task 5: Discovery + authorize/callback/logout routes

**Files:**
- Create: `aegora-frontend/src/lib/auth/oidc/discovery.ts`
- Create: `aegora-frontend/src/app/auth/login/route.ts`
- Create: `aegora-frontend/src/app/auth/callback/route.ts`
- Create: `aegora-frontend/src/app/auth/logout/route.ts`
- Optional test: discovery URL join / required field checks with mocked fetch

**Interfaces:**
- Consumes: mode, pkce, tokens
- Produces: working redirects when OIDC configured; `/login?error=oidc` on failure; logout clears OIDC cookies

- [ ] **Step 1: `discovery.ts`** — GET `{issuer}/.well-known/openid-configuration`, require `authorization_endpoint` + `token_endpoint`; reject if mode is not oidc.

- [ ] **Step 2: `GET /auth/login`** — if not oidc mode redirect login with error; else create PKCE+state, set transit cookie, redirect to authorize with `client_id`, `redirect_uri`, `response_type=code`, `scope`, `state`, `code_challenge`, `code_challenge_method=S256`, and `audience`/`resource` only when `OIDC_AUDIENCE` set (document IdP variance).

- [ ] **Step 3: `GET /auth/callback`** — validate state vs transit cookie; POST token endpoint (`grant_type=authorization_code`); set AT/RT/meta; clear transit; redirect `safeNextPath(next)`.

- [ ] **Step 4: `POST` or `GET /auth/logout`** — clear OIDC cookies; if `OIDC_END_SESSION_URL` set, redirect there (`returnTo` for Auth0 `/v2/logout`, else `post_logout_redirect_uri`) back to `/login?signedOut=1`; console Sign out must use this route so IdP SSO ends.

- [ ] **Step 5: Typecheck.** Manual smoke against a real IdP is optional later; unit-test pure helpers thoroughly.

---

### Task 6: ConsoleSession + getSession + BFF token resolution

**Files:**
- Create: `aegora-frontend/src/lib/auth/console-session.ts`
- Modify: `aegora-frontend/src/lib/auth/get-session.ts`
- Modify: `aegora-frontend/src/app/api/aegora/[...path]/route.ts`
- Modify: `aegora-frontend/src/proxy.ts` if it only checks `aegora_session`
- Create: `aegora-frontend/src/lib/auth/bff-token.test.ts` (pure `resolveForwardAuthorization` extracted from route)

**Interfaces:**
- Produces:
```ts
export type ConsoleSession =
  | { kind: "demo"; userId: string; email: string; workspaceId: string; workspaceName: string; role: SessionRole }
  | { kind: "oidc"; userId: string; email: string; workspaceId: string | null; workspaceName: string | null; role: null };
```
- Produces: `resolveForwardAuthorization(args): { type: "bearer"; token: string } | { type: "unauthenticated" } | { type: "misconfigured" }`
  - oidc + AT → bearer AT
  - demo + session → `dev:${userId}`
  - production without oidc config → misconfigured
  - **never** read `AEGORA_API_TOKEN` for this path

- [ ] **Step 1: Extract and TDD** `resolveForwardAuthorization` (no shared token branch).

- [ ] **Step 2: Wire BFF** to use it; map misconfigured → 503 body; unauthenticated → 401.

- [ ] **Step 3: `getConsoleSession`** reads demo cookie or OIDC meta+AT presence; dashboard layout uses it.

- [ ] **Step 4: Optional refresh** before forward when `exp` near and RT present (failure → clear + 401). Keep implementation small; skip if it blocks the PR — document as follow-up only if deferred with a code comment citing the spec.

- [ ] **Step 5: Update proxy** so OIDC cookies count as signed-in for matched routes.

---

### Task 7: Auth UI + console chrome

**Files:**
- Modify: `aegora-frontend/src/features/auth/AuthForm.tsx`
- Modify: `aegora-frontend/src/features/auth/AuthShell.tsx` if copy needs mode awareness
- Modify: `aegora-frontend/src/features/dashboard/ConsoleShell.tsx`
- Modify: `aegora-frontend/src/lib/auth/actions.ts` `signOutAction` to clear OIDC cookies too
- Modify: login error message helper for `oidc` / `auth_mode`

- [ ] **Step 1: Pass `authMode`** from server page into AuthForm (or read via small server component wrapper).

- [ ] **Step 2: oidc** — primary link/button to `/auth/login?next=…`; hide Continue as demo and fake password submit.

- [ ] **Step 3: demo** — keep current form.

- [ ] **Step 4: refuse** — misconfig copy only; no mint controls.

- [ ] **Step 5: ConsoleShell** — render `DemoRoleSwitcher` only when `session.kind === "demo"`.

- [ ] **Step 6: Browser smoke** — `/login` and `/signup` in demo mode still work; with OIDC env, SSO CTA visible.

---

### Task 8: Env + ADR docs

**Files:**
- Modify: `aegora-frontend/.env.example`
- Modify: `aegora-docs/adr/0012-authentication-model.md`
- Modify: `aegora-docs/adr/README.md` status line if needed

- [ ] **Step 1: Document** OIDC vars; note `AEGORA_API_TOKEN` is not used by the console BFF for human calls.

- [ ] **Step 2: Update ADR-0012** “Today / Consequences” to match: signed demo local; production OIDC BFF; shared human bearer removed from console path. Keep status Proposed or Accepted per team norm.

- [ ] **Step 3: Cross-check** spec success criteria against implemented behavior.

---

### Task 9: Verification

- [ ] Run `npm test` (or targeted auth tests) and `npm run typecheck` in `aegora-frontend`.
- [ ] Confirm no `AEGORA_API_TOKEN` reference remains in BFF forward path.
- [ ] Confirm production mode helpers refuse demo mint.
- [ ] Do not push/merge unless the human asks.

---

## Spec coverage check

| Spec requirement | Task |
|---|---|
| Mode oidc/demo/refuse | 1 |
| Demo mint fail-closed | 2 |
| PKCE + state | 3 |
| OIDC cookies | 4 |
| Login/callback/logout | 5 |
| BFF per-user token; no shared bearer | 6 |
| Auth UI + hide role switcher | 7 |
| ADR + .env.example | 8 |
| Tests / verification | 1–4, 6, 9 |
| Slice C | Explicitly out of plan |

## Deferred (explicit)

- Full refresh-token rotation edge cases if not completed in Task 6.
- `GET` memberships API for workspace picker (add only if console cannot function without it; otherwise 403 empty state until slice C).
- Vendor-specific IdP dashboards / social connectors.
