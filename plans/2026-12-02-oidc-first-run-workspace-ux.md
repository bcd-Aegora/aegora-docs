# OIDC first-run workspace UX Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Default OIDC first-run is empty → create → console; claim-demo is opt-in; topbar workspace menu switches and creates workspaces.

**Architecture:** Gate claim-demo on `AEGORA_CLAIM_DEMO_WORKSPACE=1`. Extend dashboard access with membership list. Topbar `WorkspaceMenu` uses server actions for switch + existing create action.

**Tech Stack:** Next.js App Router, existing ApiClient / cookies, console topbar patterns.

**Spec:** `aegora-docs/specs/2026-12-02-oidc-first-run-workspace-ux-design.md`

## Global Constraints

- Onboarding wizard out of scope.
- Demo HMAC sessions unchanged (no live memberships switcher).
- Production never claim-demo.
- Fail closed: switch only to ids returned by `listMyWorkspaces`.
- No secrets in logs; money rules untouched.

---

### Task 1: Claim-demo flag + docs

**Files:**
- Modify: `aegora-frontend/src/app/auth/callback/route.ts`
- Create or modify: helper e.g. `aegora-frontend/src/lib/auth/claim-demo-flag.ts` (+ small test)
- Modify: `aegora-docs/engineering/AUTH0_LOCAL_OIDC.md`
- Modify: `aegora-docs/specs/2026-12-01-members-invites-slice-c-design.md` (non-goal pointer)
- Modify: frontend `.env.example` if present

- [x] Add `isClaimDemoWorkspaceEnabled()` → true only when non-production and env `=== "1"`.
- [x] Gate callback fetch on that helper.
- [x] Document flag default off; empty/create as default path.
- [x] Point Slice C picker non-goal at this spec.

### Task 2: Access resolution + switch action

**Files:**
- Modify: `aegora-frontend/src/lib/auth/resolve-dashboard-access.ts`
- Modify: `aegora-frontend/src/app/(dashboard)/layout.tsx`, `DashboardShell.tsx`, `ConsoleShell.tsx` props
- Create: `aegora-frontend/src/lib/auth/switch-workspace-action.ts` (+ test if pure validation extracted)

- [x] On `ready` OIDC, pass `workspaces` summaries into shell.
- [x] `switchWorkspaceAction(workspaceId)` validates id against list (re-fetch or pass-through with re-list), sets cookie, redirects/revalidates.
- [x] Reject unknown workspace ids.

### Task 3: Empty state polish + WorkspaceMenu

**Files:**
- Modify: `aegora-frontend/src/features/dashboard/NoWorkspaceEmpty.tsx`
- Create: `aegora-frontend/src/features/dashboard/WorkspaceMenu.tsx`
- Modify: `ConsoleShell.tsx` topbar
- Reuse: `create-workspace-action.ts`

- [x] Polish empty copy/layout (create vs ask owner).
- [x] WorkspaceMenu: list, switch, create panel; OIDC only.
- [x] Demo: static name as today.

### Task 4: Verify

- [x] Run relevant frontend tests / typecheck.
- [ ] Spot-check flag off empty path and menu create/switch manually if servers up.
