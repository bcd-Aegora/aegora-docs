# Slice C: members APIs, Settings UI, invite-only empty state

Date: 2026-12-01  
Repos: `aegora-backend`, `aegora-frontend`, `aegora-docs`  
Related: [auth foundation](2026-11-30-auth-foundation-oidc-bff-design.md) §5, [ADR-0012](../adr/0012-authentication-model.md), [PRD](../PRD.md) §5 Matrix A

## 1. Goal

Ship membership write/read APIs, a Settings Members panel, and a production empty state when an authenticated OIDC user has no workspace memberships. Owners can create a workspace and add people by email and/or Auth0 `sub`. No email invite tokens in this slice.

## 2. Decisions (locked)

| Topic | Choice |
| --- | --- |
| Join model | Direct add (no invite email tokens) |
| First OWNER | Authenticated user with zero memberships can `POST /v1/workspaces` and becomes OWNER |
| Who manages members | OWNER only (`members:write`) |
| Identifier | Email-first UI; accept email and/or `userSubject` |
| Local claim-demo | Opt-in via `AEGORA_CLAIM_DEMO_WORKSPACE=1` (default off); product path is create-workspace + members — see [first-run UX](2026-12-02-oidc-first-run-workspace-ux-design.md) |

## 3. Success criteria

- Matrix A includes `members:read` (all workspace roles) and `members:write` (OWNER only).
- Authenticated callers can list their workspaces and create one.
- OWNER can list/add/update/remove members; last bound OWNER cannot be demoted or removed.
- Email-only add creates a pending membership; first login with matching email claim binds `userSubject`.
- Production OIDC with zero memberships shows an empty state with Create workspace (no auto-owner bootstrap, no hardcoded `ws_demo` session).
- Settings → Members replaces the locked placeholder for live/OIDC sessions when the caller is OWNER (others see a read-only list).
- Demo HMAC sessions keep working unchanged for local Matrix A work.

## 4. Non-goals

- Outbound invite emails / accept links.
- Auth0 Organizations.
- Multi-workspace picker UI beyond selecting the first membership or a stored preference cookie — superseded by [OIDC first-run workspace UX](2026-12-02-oidc-first-run-workspace-ux-design.md).
- Platform Admin membership tools.

## 5. Data model

Extend `workspace_memberships`:

| Field | Rule |
| --- | --- |
| `userSubject` | Required string. Active members use the IdP `sub`. Pending email-only rows use `pending:email:<normalizedEmail>`. |
| `email` | Optional normalized lowercase email. Unique per workspace when present (partial unique index). |
| `role` | Existing `WorkspaceRole`. |

Status is derived: pending when `userSubject` starts with `pending:email:`; otherwise active.

**Bind on login:** `GET /v1/workspaces` (and member list entry points that already know the caller) use optional `email` from the access token claims. Matching pending rows are updated to the real `sub`. Pending rows never pass `WorkspaceAccess` checks.

**Guards:** at least one active OWNER; refuse demote/delete of the last active OWNER; refuse duplicate email or subject in a workspace.

## 6. APIs

Module: `memberships` (Nest), thin controllers → application service → Prisma. Authorization via new permissions through `WorkspaceAccess` where a workspace header applies; create/list-mine use authenticated subject only (no workspace header).

| Method | Path | Authz | Body / notes |
| --- | --- | --- | --- |
| `POST` | `/v1/workspaces` | Authenticated | `{ name }` → workspace + OWNER membership for caller (email from claims when present) |
| `GET` | `/v1/workspaces` | Authenticated | Bind pending by email, then list workspaces for subject |
| `GET` | `/v1/workspaces/:workspaceId/members` | `members:read` + membership | List with role, email, subject (omit pending prefix in API as `null` subject + `status: pending`) |
| `POST` | `/v1/workspaces/:workspaceId/members` | `members:write` | `{ email?, userSubject?, role }` — at least one identifier |
| `PATCH` | `/v1/workspaces/:workspaceId/members/:membershipId` | `members:write` | `{ role }` |
| `DELETE` | `/v1/workspaces/:workspaceId/members/:membershipId` | `members:write` | Remove; last-OWNER guard |

Workspace-scoped routes still require `X-Workspace-Id` matching `:workspaceId`.

Error codes: existing `WORKSPACE_ACCESS_DENIED` / `WORKSPACE_ROLE_DENIED`; add `MEMBERSHIP_LAST_OWNER` (409), `MEMBERSHIP_CONFLICT` (409), `MEMBERSHIP_NOT_FOUND` (404).

## 7. Token claims

Extend `AccessTokenClaims` with optional `email`. OIDC verifier reads string `email` from the JWT when present. Dev bearer may leave email unset (add-by-subject still works).

## 8. Frontend

### 8.1 Session resolution

Stop defaulting OIDC `workspaceId` to `ws_demo`. After SSO:

1. BFF/session has `sub` + optional email meta.
2. Server layout calls `GET /v1/workspaces` with the access token.
3. If none: render **No workspace** empty state (Create workspace form) instead of the console chrome for dashboard routes.
4. If some: pick cookie `aegora_workspace` when still a member, else first membership; session role comes from that membership (map `OWNER` → `owner`, etc.).

Local non-prod claim-demo may still run on callback so existing smoke keeps working; empty state remains the production path.

### 8.2 Settings Members

Replace the locked panel:

- List members (email or subject, role, Pending/Active).
- OWNER: add form (email and/or subject + role), change role, remove.
- Non-OWNER: read-only list + short note that only the owner can change membership.

### 8.3 API client

Add typed methods for workspaces and members on `ApiClient`.

## 9. Docs

- PRD Matrix A: add `members:read` / `members:write`.
- `DATA_MODEL.md`: email + pending subject convention.
- `AUTH0_LOCAL_OIDC.md`: create-workspace / Settings path; claim-demo as local shortcut.
- Foundation design §5 marked delivered by this spec.

## 10. Testing

Backend: permission matrix rows; create workspace; add by email (pending) and subject; bind on list; last-OWNER refusal; role denied for ADMIN write.

Frontend: session mapping without `ws_demo` fallback; empty-state copy smoke (unit where pure); members client methods; Settings OWNER vs non-OWNER rendering tests if practical.

## 11. Risks

- Access tokens without `email` cannot auto-bind pending rows (add by `sub` still works; document Auth0 claim/scope).
- Partial unique on email requires a raw SQL migration alongside Prisma schema.
- Widening `Session` nullability must not break demo console pages that assume a workspace id.
