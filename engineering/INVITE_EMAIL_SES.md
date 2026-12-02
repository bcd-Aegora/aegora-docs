# Invite email via Amazon SES (alternative)

Status: alternative adapter. The chosen provider is Mailgun: see [INVITE_EMAIL_MAILGUN.md](INVITE_EMAIL_MAILGUN.md). Decision: [ADR-0013](../adr/0013-workspace-invite-email-via-ses.md). Invite email is **off by default** (`INVITE_EMAIL_ADAPTER=disabled`); the console then shows a copyable invite message instead.

## Turn it on (when your domain is ready)

1. **Verify the domain in SES** (region of your choice, for example `us-east-1`): add the three DKIM CNAME records SES gives you. Optionally set a custom MAIL FROM domain.
2. **DNS**: publish an SPF record that includes SES (or rely on the custom MAIL FROM) and a DMARC record (start with `p=none`, tighten later).
3. **Leave the sandbox**: new SES accounts can only send to verified addresses. Request production access in the SES console before inviting real users. In the sandbox, verify your own test recipient address first.
4. **Least-privilege permission** for the backend role (task/instance role, or an SSO profile locally):
   ```json
   {
     "Effect": "Allow",
     "Action": ["ses:SendEmail"],
     "Resource": "arn:aws:ses:<region>:<account-id>:identity/<your-domain>"
   }
   ```
   Do not create long-lived access keys for the app; never commit keys.
5. **Backend env**:
   ```text
   INVITE_EMAIL_ADAPTER=ses
   INVITE_EMAIL_FROM=invites@<your-domain>
   AWS_REGION=<region>
   CONSOLE_BASE_URL=https://<console-host>
   ```
   Startup fails fast if any of these is missing when the adapter is `ses`.
6. **Smoke test**: sign in as an owner, Settings → Members → add a verified address. The response `inviteEmail` should be `sent`.

## Behaviour to know

- `sent` = SES accepted the message, not delivered. Invites can land in spam; the console keeps the copy-message fallback.
- Failure never blocks adding the member (`failed` is shown and the owner copies the message).
- Cap: 20 invite emails per workspace per rolling 24 hours; more members can still be added, but the email is skipped.
- Cost: about $0.10 per 1,000 emails (à la carte). Check you are not on a bundled plan if you want that price.
- Not built yet: bounce/complaint handling, outbox/retry, per-user rate limits (see ADR trade-offs).
