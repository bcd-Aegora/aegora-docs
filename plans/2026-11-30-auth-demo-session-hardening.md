# Signed demo session hardening — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans or implement task-by-task with TDD. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** HMAC-sign the console `aegora_session` cookie so forged base64 JSON cannot impersonate a demo subject, matching ADR-0012 / the 2026-11-30 design spec.

**Architecture:** Keep the existing `Session` payload. Cookie value becomes `base64url(payload).base64url(hmac-sha256(secret, payloadBytes))` using Web Crypto (Edge + Node). `decodeSession` / `encodeSession` become async. Production requires `SESSION_SECRET`; development may use a documented fallback.

**Tech Stack:** Next.js 16 (Edge `proxy`), Web Crypto `subtle`, Node test runner (`tsx --test`), no new dependencies.

**Spec:** `aegora-docs/specs/2026-11-30-auth-adr-and-demo-hardening-design.md`  
**ADR:** `aegora-docs/adr/0012-authentication-model.md`

## Global Constraints

- Browser never holds API secrets; BFF behavior unchanged in this slice.
- Unsigned legacy cookies fail closed (no dual-read).
- Demo login remains a stub (no password DB).
- Do not change backend OIDC / Matrix A.

## File map

| File | Responsibility |
|---|---|
| `aegora-frontend/src/lib/auth/session.ts` | Secret resolution, HMAC encode/decode, safeNextPath |
| `aegora-frontend/src/lib/auth/session.test.ts` | Unit tests |
| `aegora-frontend/src/lib/auth/actions.ts` | await encode; fail closed if mint fails |
| `aegora-frontend/src/lib/auth/get-session.ts` | await decode |
| `aegora-frontend/src/proxy.ts` | async decode |
| `aegora-frontend/src/app/api/aegora/[...path]/route.ts` | inherits getSession |
| `aegora-frontend/.env.example` | document `SESSION_SECRET` |

---

### Task 1: Failing tests for signed sessions

**Files:**
- Modify: `aegora-frontend/src/lib/auth/session.test.ts`
- Modify: `aegora-frontend/src/lib/auth/session.ts` (minimal stubs only if needed for compile)

- [ ] **Step 1:** Add async round-trip, tamper, legacy unsigned, prod missing-secret, and dev-fallback tests.
- [ ] **Step 2:** Run `npx tsx --test src/lib/auth/session.test.ts` — expect FAIL until implementation.
- [ ] **Step 3:** Implement HMAC encode/decode + `resolveSessionSecret` in `session.ts`.
- [ ] **Step 4:** Re-run tests — expect PASS.
- [ ] **Step 5:** Update all callers to `await encodeSession` / `await decodeSession`.
- [ ] **Step 6:** Document `SESSION_SECRET` in `.env.example`; set a local value in `.env` / `.env.local` if needed for smoke.
- [ ] **Step 7:** Smoke Continue as demo in the browser; forge cookie → login.
- [ ] **Step 8:** Commit frontend auth files on a dedicated branch from `main`.

## Done when

Unit tests green; demo login works; forged cookie rejected; ADR/spec already in docs.
