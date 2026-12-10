# Local Auth0 OIDC for Aegora console

**Product decision (2026-12-01):** keep **portable OIDC** for real identity and the **cinematic local UI** for demo/craft via `AEGORA_FORCE_DEMO` ([ADR-0012](../adr/0012-authentication-model.md)). Do not build an in-house human IdP.

Portable OIDC (discovery + PKCE) against Auth0 for local smoke. Demo HMAC login remains available when `OIDC_*` is unset, or when non-production `AEGORA_FORCE_DEMO=1` keeps OIDC credentials configured but shows the cinematic `/login` + `/signup` UI.

## Why OIDC is not the same as the local UI

| | Local demo UI | Auth0 OIDC |
|---|---|---|
| What you type | Email/password on Aegora pages | Auth0 Universal Login (or social) |
| Are credentials real? | No — matching demo shape mints a signed cookie | Yes — Auth0 verifies the user |
| Password hashing | Not performed by Aegora | Done by the IdP (not in our repo — by design) |
| API auth | `Bearer dev:<subject>` (non-prod only) | Real access token, **JWKS**-verified |
| Members / invites | Useful for Matrix A UI only | Binds `sub` / email to `workspace_memberships` |
| Production | Refused | Required (ADR-0012) |

The pages look similar on purpose. The **security and identity model** are different. Production console login must be OIDC; the local form is for craft and Matrix A demos.

**JWKS (JSON Web Key Set):** the IdP publishes public keys (e.g. `/.well-known/jwks.json`). The Aegora API uses them to verify that access tokens were signed by that issuer — without Aegora ever seeing private keys or org passwords.

**Why redirect is intentional:** auth-code + PKCE sends the browser to the IdP so Aegora never receives the organization password. That is the security story for assignments and production — not a missing signup page.

## Dual local workflow

Keep `OIDC_*` in `.env.local`. Toggle only:

```env
# Polish Aegora sign-in / sign-up (cinematic demo)
AEGORA_FORCE_DEMO=1

# Smoke real SSO (Auth0) — set 0 or remove the line, then restart Next
# AEGORA_FORCE_DEMO=0
```

Restart `npm run dev` after changing the flag.

Assignment-friendly split:

- Screens / UX → `AEGORA_FORCE_DEMO=1` (honest demo copy: does not settle live funds).
- Security / membership → `AEGORA_FORCE_DEMO=0` (SSO, JWKS on API, create-workspace / Settings → Members). Leave `AEGORA_CLAIM_DEMO_WORKSPACE` unset unless you want auto-join `ws_demo`.

## Auth0 look + recommended V1 connections (“everything” for humans)

Aegora only redirects to Auth0. **Which buttons appear on Universal Login** is entirely Auth0 **Connections** — not frontend code. One OIDC app; many methods on the IdP.

One Continue button on Aegora starts OIDC; method choice (email, Google, Microsoft, GitHub, …) happens on Auth0 Universal Login after Connections are enabled for **Aegora console**.

### Recommended pack (assignment / local)

Enable all of these for the **Aegora console** application:

| Connection | Dashboard path | Notes |
|---|---|---|
| Username-Password (database) | Authentication → Database → Username-Password-Authentication → Applications → enable Aegora console | Email/password on Auth0 |
| Google | Authentication → Social → Google → Applications → enable Aegora console | Often already on |
| Microsoft | Authentication → Social → Microsoft Account → create if missing → enable for Aegora console | Work/school + personal |
| GitHub | Authentication → Social → GitHub → enable for Aegora console | Optional for developers |

### Branding Universal Login (the page after Aegora “Sign in”)

You **cannot** restyle `manage.auth0.com` (Auth0’s own admin UI). You **can** restyle **Universal Login** — the hosted login users see after Aegora’s **Sign in** button.

**Dashboard → Branding → Universal Login** (Customization Options / Themes on newer tenants).

Goal: same **sky** identity as Aegora OIDC sheet — indigo actions, ice page wash, pearl widget, muted secondary text — not Auth0’s default violet (`#635DFF`).

#### Colors (map to DESIGN.md / `globals.css`)

| Auth0 theme field | Aegora value | Token |
|---|---|---|
| Primary button | `#192B78` | `--brand-indigo` / `--brand-fill` |
| Primary button label | `#FFFFFF` | on-fill |
| Base focus / links | `#192B78` | `--brand-indigo` |
| Base hover | `#30449A` | `--brand-indigo-hover` (light) |
| Page background | `#E5EFFF` | `--brand-ice` |
| Widget background | `#FFFFFF` | surface |
| Widget border | `#D7E2F5` | soft ice rim |
| Header / body text | `#121F5C` | `--ink-deep` |
| Icons | `#192B78` | `--brand-indigo` |
| Input background | `#FFFFFF` | — |
| Input border | `#C5D2EA` | quiet rim |
| Input filled text | `#121F5C` | `--ink-deep` |
| Input labels / placeholders | `#526492` | `--brand-muted` |
| Secondary button border | `#C5D2EA` | — |
| Secondary button label | `#192B78` | `--brand-indigo` |
| Success | `#127562` | `--ok` |
| Error | `#8C1F2B` | `--bad-ink` |
| Read-only background | `#F5F8FF` | `--brand-pearl` |

#### Borders / widget (feel like Aegora controls)

| Auth0 field | Value | Why |
|---|---|---|
| Buttons style | `pill` if available, else `rounded` | Aegora CTAs are full-width rounded; UL can use rounded-pill |
| Button border radius | `10` (Auth0 max) | closest to DESIGN 12px controls |
| Input border radius | `10` (Auth0 max) | match buttons |
| Widget corner radius | `16` | marketing panel range |
| Show widget shadow | `true` | quiet lift, not a hard halo |
| Logo position | `center` | matches spare OIDC sheet |
| Logo height | `56` | wordmark-scale presence on UL |
| Page layout | `center` | one instrument on ice |

#### Friendly name (hide tenant slug)

**Settings → General → Friendly Name** = `Aegora` (Save). UL subtitle becomes “Log in to **Aegora** …” instead of `dev-…`.

#### Page background quirk

Theme **Background color** `#E5EFFF` is injected as `--page-background-color` but New Universal Login may leave `body` white. Workaround already applied: **Page → Background image URL** =

```text
https://placehold.co/2400x1600/E5EFFF/E5EFFF.png
```

(solid ice PNG ≥2000px wide). Replace with a first-party HTTPS asset when the frontend is publicly hosted.

#### Logo / favicon

- Theme **Widget → Logo URL** and Tenant **Logo URL** (HTTPS only). Do **not** use `http://localhost:…` — Auth0 rejects it.
- Private GitHub token URLs expire; do not paste those.
- Local prep: `node scripts/make-auth0-logo.mjs` in `aegora-frontend` writes transparent `public/aeri/aegora-auth0-logo.{png,svg}` from the brand mark.
- Current UL uses a public gist raw SVG of that mark at **56px** height (center). Prefer a first-party CDN URL after the frontend is publicly hosted: `https://<prod-host>/aeri/aegora-auth0-logo.svg`.

#### Fonts (optional)

Aegora UI: **Hanken Grotesk** (body) + **Bricolage Grotesque** (display). Auth0’s theme **Font URL** field requires a direct `.woff` / `.woff2` file — a Google Fonts CSS URL will not work (and must not be pasted into the theme JSON). Until a self-hosted woff2 is available, leave Auth0’s default font; keep reference text size **16** and title scale **150%** so type hierarchy stays calm.

#### Apply / verify

1. Paste colors above → Save / Publish.
2. Upload brand mark.
3. From Aegora with `AEGORA_FORCE_DEMO=0`, open `/login` → **Sign in** (fresh authorize URL).
4. Confirm indigo primary (not violet), ice page, Aegora mark, social + database methods still present.

Full custom HTML around the widget needs an Auth0 **custom domain** — skip for local/assignment unless required. Theme JSON reference for API/Terraform later: [AUTH0_UNIVERSAL_LOGIN_THEME.json](./AUTH0_UNIVERSAL_LOGIN_THEME.json).

### If Universal Login only shows Google

1. Open each connection above → **Applications** tab → toggle **Aegora console** on.  
2. Save. Start SSO again from `http://localhost:3000/login` (fresh authorize; don’t reuse a stale Auth0 URL).  
3. Database users: Authentication → Database → enable sign-ups if you want Create account on Auth0.

### OAuth 2.0 vs OIDC (exam note)

- **OAuth 2.0** — authorization framework: “allow this app to act with limited access,” using flows and tokens. It does not by itself define a standard “who is the user?” profile.
- **OpenID Connect (OIDC)** — identity layer **on top of** OAuth 2.0: same redirect/code style, plus ID token / user info so the app learns **who** signed in (`sub`, email, …).
- Aegora uses **OIDC authorization code + PKCE**: browser goes to Auth0 (OAuth authorize), returns with a code, BFF exchanges it for tokens, API verifies the access token with **JWKS**.

## 1. Auth0 application

Create a Regular Web Application.

Allowed Callback URLs:

```text
http://localhost:3000/auth/callback
```

Allowed Logout URLs:

```text
http://localhost:3000/login?signedOut=1
```

Allowed Web Origins:

```text
http://localhost:3000
```

## 2. Frontend `.env.local`

```env
OIDC_ISSUER=https://YOUR_TENANT.auth0.com/
OIDC_CLIENT_ID=...
OIDC_CLIENT_SECRET=...
OIDC_REDIRECT_URI=http://localhost:3000/auth/callback
OIDC_AUDIENCE=aegora-api
OIDC_END_SESSION_URL=https://YOUR_TENANT.auth0.com/v2/logout
# Dual workflow: 1 = Aegora demo login/signup UI; 0 = Auth0 SSO (use 0 for real OIDC smoke)
AEGORA_FORCE_DEMO=0
AEGORA_API_BASE_URL=http://localhost:4000
NEXT_PUBLIC_API_BASE_URL=http://localhost:4000
```

Include `email` **and** `email_verified` in the Auth0 access token so pending email members can bind on first login.

The API trusts the token email **only when `email_verified === true`** (aegora-backend #29). Without `email_verified`, users still sign in, but the API drops the email: pending invites never activate and new workspace owners are stored without an email. This stops someone who self-registers an address they don't own (Auth0 database connections allow unverified sign-ups by default) from claiming that person's invite.

### Access-token `email` / `email_verified` claims (Auth0 Action)

1. Auth0 Dashboard → **Actions → Library → Build Custom** → trigger **Login / Post Login**. (If you already have the older email-only Action, edit it instead of adding a second one.)
2. Paste:

```js
exports.onExecutePostLogin = async (event, api) => {
  const email = event.user.email;
  if (email) {
    api.accessToken.setCustomClaim("email", email);
    // Must be the boolean true for the API to trust the email; anything else is treated as unverified.
    api.accessToken.setCustomClaim("email_verified", event.user.email_verified === true);
  }
};
```

3. **Deploy** the Action, then **Actions → Triggers → post-login** → make sure it is in the flow → **Apply**.
4. Confirm the API identifier `aegora-api` is requested (`OIDC_AUDIENCE`) so the access token is a JWT your API verifies with JWKS. Plain (un-namespaced) claim names are accepted on access tokens for your own API audience; Auth0 silently drops them only on its own APIs (e.g. the Management API).
5. Verify: sign in, copy the access token from the BFF session (or the Auth0 **Test** tab of the Action) and decode it, e.g. on jwt.io. You should see `"email": "…"` and `"email_verified": true`.
6. Database (email/password) users get `email_verified: true` only after clicking Auth0's verification email. Keep **Branding → Email Templates → Verification Email** enabled. Social connections (Google, Microsoft) usually arrive already verified.

## 3. Backend `.env`

```env
JWT_ISSUER=https://YOUR_TENANT.auth0.com/
JWT_AUDIENCE=aegora-api
```

`JWT_ISSUER` must match the access token `iss` claim exactly (Auth0 usually includes the trailing `/`). Restart the API.

For SSO smoke against the API, the backend must have `JWT_ISSUER` set. Demo force mode on the frontend still needs the API on the **dev** bearer path if you expect `dev:` subjects — typically run API without `JWT_ISSUER` for pure demo, or use OIDC mode when the API expects Auth0 JWTs.

## 4. Membership

**Product path (slice C):** after SSO, the console loads `GET /v1/workspaces`.

- If you have no memberships, you see the empty state and can **Create workspace** (you become OWNER).
- Owners invite people by email under **Settings → Members**. Adding by Auth0 `sub` was removed (aegora-backend #27): it granted access at once without IdP verification.
- Invites stay pending until that person signs in with a matching, **verified** email claim.

**Local shortcut (opt-in):** set `AEGORA_CLAIM_DEMO_WORKSPACE=1` on the frontend (non-production only). The SSO callback then calls `POST /v1/dev/claim-demo-workspace`, which upserts OWNER on `ws_demo` for your Auth0 `sub`. **Default is off** so local OIDC matches production: zero memberships → empty state → **Create workspace**. Production never auto-claims.

**Manual SQL fallback** (if needed):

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

## 5. Smoke checklist

### Demo UI (`AEGORA_FORCE_DEMO=1`)

- [ ] `/login` and `/signup` show the cinematic demo forms (not only Continue with SSO)
- [ ] Trust copy stays honest (demo session does not settle live funds)
- [ ] Restart Next after changing the flag

### OIDC SSO (`AEGORA_FORCE_DEMO=0` or unset)

- [ ] `/login` shows Continue with SSO; `/signup` redirects to `/login`
- [ ] SSO completes and lands on `/overview` (or empty state → create workspace)
- [ ] Settings → Members lists you as owner; add by email works
- [ ] Network: `/api/aegora/...` returns 200 (not 401/403) after membership
- [ ] Sign out goes through Auth0 logout (`OIDC_END_SESSION_URL`), then `/login?signedOut=1` — Continue must not silently SSO you back in
- [ ] Expired access token with a refresh cookie is renewed by the BFF (or clears session → 401)
- [ ] Missing membership shows the empty state or “signed in, but not a member” on API errors

## 6. Common failures

| Symptom | Likely cause |
|---|---|
| `/login?error=oidc` after Auth0 | Callback URL mismatch, wrong secret, or PKCE/state cookie lost |
| API 401 Invalid bearer | `JWT_ISSUER` / trailing slash mismatch, or missing `OIDC_AUDIENCE` so Auth0 issued an opaque/id-style token |
| API 403 WORKSPACE_ACCESS_DENIED | Membership row missing for Auth0 `sub` (create workspace, or set `AEGORA_CLAIM_DEMO_WORKSPACE=1` for local smoke) |
| Pending email never activates | Access token lacks `email`, lacks `email_verified`, or `email_verified` is not `true` (user hasn't clicked Auth0's verification email) |
| Still see SSO only | `AEGORA_FORCE_DEMO` not `1`, or Next not restarted |
| Still see demo forms during SSO smoke | `AEGORA_FORCE_DEMO=1` still set — set `0` and restart |

## Out of scope here

Auth0 Organizations, outbound invite emails, production callback URLs on a deployed host, and building a first-party password IdP (rejected in ADR-0012).
