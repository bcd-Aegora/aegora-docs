# Invite email via Mailgun

Decision: [ADR-0013](../adr/0013-workspace-invite-email-via-ses.md). Invite email is **off by default** (`INVITE_EMAIL_ADAPTER=disabled`); the console then shows a copyable invite message instead.

## Turn it on (when your domain is ready)

1. **Create a Mailgun account** and add a sending domain (for example `mg.<your-domain>`, or the apex domain). Pick the region that matches where your data should live: `us` (default) or `eu`.
2. **DNS**: add the SPF, DKIM and (optional) tracking records Mailgun shows for the domain, then click verify in Mailgun. Add a DMARC record (start with `p=none`, tighten later).
3. **Plan**: the Free plan sends up to 100 emails per day with one sending domain and one user, which covers early invites. Basic is $15/month for 10,000 emails. Check current prices at mailgun.com/pricing before you rely on them.
4. **API key**: create a sending key scoped to the domain in Mailgun. Store it in your secret manager or deployment secrets. Never put it in a repo, a commit, a ticket or a chat.
5. **Backend env** (names only; values come from your secret store):
   ```text
   INVITE_EMAIL_ADAPTER=mailgun
   INVITE_EMAIL_FROM=Aegora <invites@<your-domain>>
   MAILGUN_DOMAIN=<verified sending domain>
   MAILGUN_API_KEY=<secret>
   MAILGUN_REGION=us
   CONSOLE_BASE_URL=https://<console-host>
   ```
   Startup fails fast if any of the required values are missing. The base URL is fixed per region (`api.mailgun.net` or `api.eu.mailgun.net`), so the key is only ever sent to Mailgun.
6. **Smoke test**: sign in as an owner, Settings → Members → add a verified address. The response `inviteEmail` should be `sent`, and the message should arrive. Then repeat with a wrong key to confirm `failed` while the member is still added.

## Behaviour to know

- `sent` = Mailgun accepted the message, not delivered. Invites can land in spam; the console keeps the copy-message fallback.
- Failure never blocks adding the member (`failed` is shown and the owner copies the message).
- Cap: 20 invite emails per workspace per rolling 24 hours; more members can still be added, but the email is skipped.
- The email links to `<CONSOLE_BASE_URL>/login?next=/overview?invited=1`, the same Invite-first link as the console's copy message, so a sign-in with the wrong email shows "no invite found" instead of offering to create a workspace.
- The console shows the outcome after an add: `sent` (emailed, may land in spam), `failed` (member saved, copy the message) or `skipped` (email off or cap reached, copy the message).
- Each send logs one line `{"event":"membership.invite_email","workspaceId":...,"outcome":...}` for monitoring. Logs record only the error class or HTTP status otherwise. Recipient addresses and the key are never logged.
- Not built yet: bounce/complaint handling (Mailgun webhooks), outbox/retry, per-user rate limits, and a durable send log (the cap counts current membership rows, so removing and re-adding members is not counted twice; see ADR trade-offs).
