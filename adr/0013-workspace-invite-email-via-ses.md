# ADR-0013: Workspace invite email via Mailgun behind a port

- Status: Proposed (revised 2026-12-09: Mailgun-only; SES adapter removed)
- Date: 2026-12-02
- Decision owners: Aegora team

## Context
Owners add members by email (pending membership bound on first sign-in). The console only produced a copyable message; nobody was notified. We need real invite email, but:
- the sending domain is not set up yet, so the feature must be safe and off by default;
- any signed-in user can create a workspace and become its OWNER, so an invite endpoint that sends mail is an abuse vector (spam, phishing, provider reputation damage);
- the membership row must remain the source of truth; mail is a notification, not authorization.

## Decision
- Add a port `InviteNotifier` (`modules/memberships/ports`) with adapters in `infrastructure/email`: `disabled` (default) and `mailgun` (chosen provider). Selected by `INVITE_EMAIL_ADAPTER`, mirroring `CHAIN_ADAPTER`.
- The `mailgun` adapter calls the Mailgun Messages HTTP API (`POST /v3/{domain}/messages`) with `fetch`, no vendor SDK. The region (`us` or `eu`) selects a fixed base URL (`api.mailgun.net` or `api.eu.mailgun.net`); the API base is never free-form, so the key cannot be sent to an arbitrary host.
- `POST /v1/workspaces/:id/members` stays `members:write` (OWNER only). When an email is supplied, the service sends best-effort after the row is created and returns `inviteEmail: sent | skipped | failed`. A mail failure never fails or rolls back the add.
- Abuse controls: fixed subject (no owner-controlled text), workspace name only in the body (control characters stripped, 80-char cap), no tokens or links other than the console sign-in URL, a per-workspace cap of 20 invite emails per rolling 24 hours (counted from existing membership rows, no migration), 5 s send timeout.
- Credentials: the Mailgun API key is a secret. It is read from the environment (`MAILGUN_API_KEY`) only, injected by the deployment's secret store, never stored in the database, never logged, never committed, and never sent to the browser. Recipient addresses are never logged; only the error class and HTTP status are logged.
- `sent` means Mailgun accepted the message, not that it was delivered. The console keeps the copyable message as a fallback.

## Options considered

### Option A: Mailgun behind a port (chosen)
Pros:
- Free plan of 100 emails per day (about 3,000 per month) with no card, which covers early invites. Basic is $15/month for 10,000 emails.
- Simple HTTP API and clear per-message status; EU region available.
- Port keeps the provider swappable if we ever change vendors.

Cons:
- Needs a long-lived API key (a secret to store and rotate), unlike SES, which uses IAM roles.
- Free plan allows one sending domain and one user, and the daily cap is hard; paid plans start at $15/month.
- Still needs DNS verification (SPF/DKIM/DMARC) before real delivery.

### Option B: Amazon SES v2 behind a port (rejected)
Pros:
- About $0.10 per 1,000 emails with no monthly minimum; IAM-based auth with no keys in env.

Cons:
- New AWS accounts start in the sandbox (only verified recipients) until production access is approved.
- Requires AWS account setup and IAM policy wiring, which is more setup before the first invite.

### Option C: SendGrid (rejected)
Pros:
- Simple setup, good dashboard.

Cons:
- No permanent free plan (60-day trial only); paid from about $19.95/month for 50,000 emails.
- Another vendor with an API key to store, with no cost advantage over Mailgun at our volume.

### Option D: Invite tokens with accept page (deferred)
Pros:
- Works when the invitee signs in with a different email; no dependence on the `email` claim.

Cons:
- New schema, expiry/revocation flow, more surface to secure. Revisit after A lands.

## Consequences
Positive:
- Invitees are notified; behaviour is unchanged until explicitly enabled.
- Abuse is bounded without a schema change.
- Switching providers later means writing one adapter, not changing the membership service.

Trade-offs:
- Best-effort send with no outbox: a crash between insert and send loses the email (the copy message covers it). An outbox/retry job is a follow-up if needed.
- The cap is counted from current membership rows, so an owner who removes and re-adds members is not held to it. A small append-only send log (workspace id and timestamp, no recipient) would close this; do it before opening sign-ups publicly.
- The cap is per workspace, not per user; a user creating many workspaces can still send more. Add per-actor limits or a verified-email requirement before opening sign-ups publicly.
- Bounce/complaint handling (Mailgun webhooks) is not built yet; watch Mailgun delivery and bounce metrics.
- The API key is a bearer credential: rotate it if it leaks, and scope it to sending where Mailgun allows.

## Validation
- Unit tests: `mailgun` adapter (fixed subject, sanitized name, correct endpoint and Basic auth, `failed` on HTTP error or timeout, never throws), service semantics (best-effort, cap, no email for subject-only adds, no email when unauthorized), env validation (`mailgun` requires sender, API key, domain and console URL; unknown adapter rejected).
- Manual (after domain DNS is set up): with a verified recipient, add a pending member and confirm `inviteEmail: "sent"` and delivery; repeat with a wrong API key to confirm `failed` while the member is still created.
