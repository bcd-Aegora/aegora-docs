# Slice C members / invites Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Membership CRUD APIs, Settings Members UI, and production OIDC empty state with create-workspace.

**Architecture:** Nest `memberships` module with Matrix A `members:*`; Prisma email + pending subject convention; frontend resolves workspaces after SSO and gates the console on membership.

**Tech Stack:** NestJS, Prisma/Postgres, Next.js BFF, existing ApiClient.

**Spec:** `aegora-docs/specs/2026-12-01-members-invites-slice-c-design.md`

## Global Constraints

- OWNER-only `members:write`; all roles `members:read` when members.
- No invite email tokens; no auto-owner in production.
- Integer money rules unchanged; no secrets in logs.
- Fail closed on last OWNER and access checks.

---

### Task 1: Schema + Matrix A permissions (backend + docs PRD)

**Files:**
- Modify: `aegora-backend/prisma/schema.prisma`
- Create: `aegora-backend/prisma/migrations/20261201180000_membership_email/migration.sql`
- Modify: `aegora-backend/src/modules/identity/workspace-permissions.ts` (+ spec)
- Modify: `aegora-docs/PRD.md`, `architecture/DATA_MODEL.md`

- [x] Add nullable `email` on `workspace_memberships`; keep `userSubject` required; partial unique on email in SQL.
- [x] Add `MEMBERS_READ` / `MEMBERS_WRITE`; OWNER both; others read; update `workspace-permissions.spec.ts`.
- [x] Update PRD Matrix A and DATA_MODEL notes.
- [x] Run permissions unit tests.

### Task 2: Memberships service + HTTP API

**Files:**
- Create: `aegora-backend/src/modules/memberships/**`
- Modify: `aegora-backend/src/app.module.ts`
- Modify: `aegora-backend/src/app/errors/error-codes.ts`
- Modify: `aegora-backend/src/modules/identity/access-token-claims.ts`, `jose-oidc-token-verifier.ts`
- Modify: claim-demo upsert paths if unique name changes

- [x] Implement create/list workspaces, list/add/patch/delete members with last-OWNER and conflict guards.
- [x] Bind pending email rows when listing workspaces if claims.email present.
- [x] Unit tests with Prisma mock; register module.
- [x] Keep bootstrap/claim-demo unique on `(workspaceId, userSubject)`.

### Task 3: Frontend API + session resolution + empty state

**Files:**
- Modify: `aegora-frontend/src/lib/api/client.ts`, types
- Modify: `aegora-frontend/src/lib/auth/get-session.ts`, `types.ts`, `permissions.ts`, `roleCapabilities.ts`
- Create: workspace resolution helper + empty state component
- Modify: dashboard layout / shell

- [x] ApiClient methods for workspaces/members.
- [x] Resolve OIDC session workspace from API (cookie preference); no `ws_demo` default.
- [x] Empty state with create workspace when list is empty.
- [x] Mirror `members:*` in frontend permissions copy.

### Task 4: Settings Members UI + AUTH0 docs

**Files:**
- Modify: `aegora-frontend/src/features/dashboard/SettingsPage.tsx` (+ members feature component)
- Modify: `aegora-docs/engineering/AUTH0_LOCAL_OIDC.md`
- Modify: foundation design §5 note

- [x] Replace locked panel with live members UI.
- [x] Document create-workspace path; keep claim-demo as local shortcut.
- [x] Run frontend auth/permission tests and backend memberships tests.
