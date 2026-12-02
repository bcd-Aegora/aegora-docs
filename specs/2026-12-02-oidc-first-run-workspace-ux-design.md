# OIDC first-run workspace UX

Date: 2026-12-02  
Repos: `aegora-frontend`, `aegora-docs` (callback/docs; API unchanged)  
Related: [Slice C members design](2026-12-01-members-invites-slice-c-design.md), [AUTH0_LOCAL_OIDC](../engineering/AUTH0_LOCAL_OIDC.md)

## 1. Goal

Make the production OIDC first-run path obvious and trustworthy: SSO → empty or create → console, with clear workspace naming and a compact switcher that can create another workspace. Remove the local auto-claim that silently lands Auth0 users on “Demo workspace.”

## 2. Decisions (locked)

| Topic | Choice |
| --- | --- |
| Product path | Redesign first-run: SSO → empty/create → console |
| Local claim-demo | Env flag `AEGORA_CLAIM_DEMO_WORKSPACE=1`, **default off** (non-production only) |
| Onboarding wizard | **Out of scope** (later) |
| Switcher scope | Naming + switcher + create another workspace |
| Switcher placement | Compact **workspace menu** in the console topbar (current name is the trigger) |
| Demo HMAC auth | Unchanged; no workspace menu create/switch against live memberships |

## 3. Approaches considered

1. **Flag + empty polish only** — Fixes reachability; no switch/create-from-console. Too narrow for locked scope.
2. **Recommended: flag + empty polish + topbar WorkspaceMenu** — Matches production first-run; switcher + create in one control; reuses `createWorkspaceAction` / workspace cookie. **Chosen.**
3. **Dedicated `/workspaces` routes + onboarding** — Heavier IA; onboarding deferred.

## 4. Success criteria

- With flag unset, new Auth0 users with zero memberships see **No workspace yet** and can create; they are not auto-joined to `ws_demo`.
- With `AEGORA_CLAIM_DEMO_WORKSPACE=1` and non-production, callback may still claim `ws_demo` for Matrix A smoke.
- Empty state copy makes create vs wait-for-owner clear; craft matches login/console tokens.
- After create, cookie + redirect land on `/overview` with the **created** workspace name.
- OIDC console topbar shows a workspace menu: list memberships, switch (set cookie + refresh), **Create workspace…** (same create API).
- Demo sessions keep showing the static demo workspace name (no false multi-workspace API UI).

## 5. Non-goals

- Full product onboarding / checklist / sample data tour.
- Renaming `ws_demo` in the database seed (optional later); flag-off is the primary fix for “Demo workspace” confusion.
- Auth0 Organizations; invite email tokens.
- Platform admin tools.

## 6. Behavior

### 6.1 Callback claim-demo

In `auth/callback/route.ts`, call `POST /v1/dev/claim-demo-workspace` only when **all** are true:

- `NODE_ENV !== "production"`
- `AEGORA_CLAIM_DEMO_WORKSPACE` is exactly `"1"`
- API base URL is configured

Document the flag in `AUTH0_LOCAL_OIDC.md` and `.env.example` if present.

### 6.2 Empty state

Keep route gate in dashboard layout (`resolveDashboardAccess` → `empty` → `NoWorkspaceEmpty`). Polish layout/copy only; still one name field + create + sign out.

### 6.3 Access resolution

Extend `ready` access (or `DashboardShell` props) so OIDC sessions receive `workspaces: { id, name, role }[]` from `listMyWorkspaces()` already fetched in `resolveDashboardAccess`. Prefer cookie when valid; else first membership.

### 6.4 Workspace menu

Client control in topbar replacing the static name:

- Trigger: current `workspaceName` (+ chevron)
- Menu: memberships (check current); action **Create workspace…**
- Switch: server action sets `aegora_workspace` cookie and `revalidatePath` / `redirect` current tree
- Create: inline mini-form or small panel reusing `createWorkspaceAction` (name → API → cookie → `/overview`)

Demo `session.kind === "demo"`: keep static name (or disabled single-item display); no claim against memberships API.

### 6.5 Errors

Create/switch failures show inline notice; expired OIDC → message to sign in again (existing create action behavior).

## 7. Testing

- Unit/logic: claim flag gating (pure helper or documented callback condition); switch action sets cookie when workspace id is in membership list (reject unknown ids).
- Manual: OIDC flag off → empty → create → name in topbar; flag on → lands on demo seed; switch between two workspaces; create another from menu.
- Docs smoke checklist updated.

## 8. Doc updates

- Supersede Slice C non-goal “no multi-workspace picker” with a pointer to this spec.
- `AUTH0_LOCAL_OIDC.md`: claim-demo flag default off; empty/create as default local product path.
