# Auth0 local OIDC (console + API)

Wire Auth0 to the portable OIDC BFF ([ADR-0012](../adr/0012-authentication-model.md), [foundation spec](../specs/2026-11-30-auth-foundation-oidc-bff-design.md)).

When the four `OIDC_*` vars are set on the frontend, **demo login is disabled**. The API must verify Auth0 access tokens (`JWT_ISSUER` + `JWT_AUDIENCE`), and your Auth0 `sub` needs a `workspace_memberships` row.

## 1. Auth0 dashboard

1. Create a free Auth0 tenant (or use an existing one).
2. **Applications → Create Application**
   - Name: `Aegora console`
   - Type: **Regular Web Application** (server-side client secret + PKCE)
3. Application settings:
   - **Allowed Callback URLs:** `http://localhost:3000/auth/callback`
   - **Allowed Logout URLs:** `http://localhost:3000/login?signedOut=1`
   - **Allowed Web Origins:** `http://localhost:3000`
   - Grant types: Authorization Code (and Refresh Token if offered)
4. **APIs → Create API**
   - Name: `Aegora API`
   - Identifier (audience): `aegora-api` — must match backend `JWT_AUDIENCE`
   - Signing: RS256
5. Under the application’s **APIs** (or API → Machine to Machine / Authorized Applications), authorize **Aegora console** to call **Aegora API** (scopes can stay empty for smoke).
6. Copy:
   - Domain → issuer base `https://YOUR_TENANT.auth0.com/` (include trailing slash)
   - Client ID
   - Client Secret

## 2. Frontend `.env.local` (`aegora-frontend`)

```bash
NEXT_PUBLIC_API_BASE_URL=http://localhost:4000
SESSION_SECRET=replace-me-with-a-long-random-string

OIDC_ISSUER=https://YOUR_TENANT.auth0.com/
OIDC_CLIENT_ID=your_client_id
OIDC_CLIENT_SECRET=your_client_secret
OIDC_REDIRECT_URI=http://localhost:3000/auth/callback
OIDC_SCOPES=openid profile email
OIDC_AUDIENCE=aegora-api
OIDC_END_SESSION_URL=https://YOUR_TENANT.auth0.com/v2/logout
```

Restart `npm run dev`. `/login` should show **Continue with SSO** (not Continue as demo).

Sign out must hit Auth0 logout (`OIDC_END_SESSION_URL`). The console **Sign out** control goes through `/auth/logout`, which clears Aegora cookies and redirects to Auth0 `/v2/logout` with `returnTo` + `client_id` (not only local cookie clear). Without that, **Continue** can silently SSO you back in.

## 3. Backend `.env` (`aegora-backend`)

```bash
JWT_ISSUER=https://YOUR_TENANT.auth0.com/
JWT_AUDIENCE=aegora-api
```

`JWT_ISSUER` must match the access token `iss` claim exactly (Auth0 usually includes the trailing `/`). Restart the API.

## 4. Membership for your Auth0 user

**Automatic (local only):** after a successful SSO callback, the Next.js BFF calls `POST /v1/dev/claim-demo-workspace` with your access token. That endpoint (disabled in production) ensures `ws_demo` exists and upserts `OWNER` for your Auth0 `sub`. Sign out and SSO once more if you logged in before this existed.

**Manual fallback** (if auto-claim fails — e.g. API down during callback):

1. Auth0 → **User Management → Users** → copy **user_id** (e.g. `auth0|abc123`).
2. Upsert membership:

```sql
INSERT INTO workspace_memberships (id, workspace_id, user_subject, role, created_at)
VALUES (
  gen_random_uuid()::text,
  'ws_demo',
  'auth0|YOUR_SUB_HERE',
  'OWNER',
  NOW()
)
ON CONFLICT (workspace_id, user_subject)
DO UPDATE SET role = EXCLUDED.role;
```

3. Sign out, SSO again, open Overview — API calls should succeed with `X-Workspace-Id: ws_demo`.

Members/invites UI (slice C) still replaces this smoke path for real multi-user workspaces.

## 5. Smoke checklist

- [ ] `/login` shows Continue with SSO
- [ ] SSO completes and lands on `/overview`
- [ ] First SSO creates/updates `workspace_memberships` for your Auth0 `sub` (auto-claim)
- [ ] Network: `/api/aegora/...` returns 200 (not 401/403) after membership
- [ ] Sign out goes through Auth0 logout (`OIDC_END_SESSION_URL`), then `/login?signedOut=1` — **Continue** must not silently SSO you back in
- [ ] Expired access token with a refresh cookie is renewed by the BFF (or clears session → 401)
- [ ] Missing membership shows “signed in, but not a member” (not a fake empty list)
- [ ] Unset all `OIDC_*` on the frontend → demo login returns (for local Matrix A work)

## 6. Common failures

| Symptom | Likely cause |
|---|---|
| `/login?error=oidc` after Auth0 | Callback URL mismatch, wrong secret, or PKCE/state cookie lost |
| API 401 Invalid bearer | `JWT_ISSUER` / trailing slash mismatch, or missing `OIDC_AUDIENCE` so Auth0 issued an opaque/id-style token |
| API 403 WORKSPACE_ACCESS_DENIED | Membership row missing for Auth0 `sub` |
| Still see Continue as demo | `OIDC_*` not all set, or Next not restarted |

## Out of scope here

Members/invites UI (slice C), Auth0 Organizations, and production callback URLs on a deployed host.
