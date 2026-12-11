# ADR-0015: Webhook signing secrets are encrypted at rest, not hashed

- Status: Proposed
- Date: 2026-12-11
- Decision owners: Aegora team

## Context

Outbound webhooks (`approval.approved`, `approval.rejected`, `payment.settled`) are signed with HMAC-SHA256 so the receiving service can check that a request came from Aegora. The signing secret (`whsec_…`) is shown to the workspace once, at creation.

The first implementation stored only `SHA-256(secret)` and signed deliveries with that hash. That broke verification in two ways:

1. Receivers hold the raw `whsec_` value, so they could never reproduce the signature. Every delivery failed verification.
2. The stored hash was itself the HMAC key. Anyone who could read the `workspace_webhooks` table could forge valid deliveries.

AGENTS rule 9 and ADR-0010 forbid storing raw signing keys in databases, logs, or commits. A signing key that receivers must be able to reproduce cannot be one-way hashed, so the design needs custody of a recoverable secret outside the database.

## Decision

Store each signing secret encrypted with AES-256-GCM:

- The 32-byte data key comes from `WEBHOOK_SECRET_ENCRYPTION_KEY`, supplied by the environment or secret store. It is never written to the database. It is required in production and validated at boot.
- Each row stores `secret_ciphertext`, `secret_iv`, `secret_auth_tag`, and `encryption_key_version`. The workspace id is bound as GCM associated data, so a ciphertext copied to another workspace does not decrypt.
- The dispatcher decrypts the secret to sign each delivery. Receivers verify with the same `whsec_` value they were shown once.
- The wire format is unchanged: `x-aegora-signature: t=<unix seconds>,v1=<hex HMAC-SHA256(secret, "<t>.<body>")>`. Receivers should reject timestamps more than 300 seconds from their clock.
- Creation fails with `503 WEBHOOK_SIGNING_UNAVAILABLE` when no key is configured, instead of storing a secret that can never sign.
- Legacy rows (no `encryption_key_version`) are deactivated and their hash column is dropped by migration `20261211120000_webhook_encrypted_signing_secret`. Test delivery to a legacy row returns `409 WEBHOOK_LEGACY_SECRET`. The dispatcher never sends unverifiable events to them.

## Options considered

### A. Encrypted HMAC secret (chosen)

Pros:
- Smallest change. Receivers, the header format, and the one-time-secret UX stay the same.
- A database dump alone cannot forge signatures.

Cons:
- While the key is loaded, the backend can recover each secret, so the platform holds signing material.
- Losing the key invalidates every webhook secret. Workspaces must recreate their webhooks.
- Key rotation needs a versioned key ring, which is not built yet. Rows already record `encryption_key_version` to support it.

### B. Platform asymmetric signatures (Ed25519)

Pros:
- No per-endpoint secret is stored, and receivers verify with a public key.
- A database dump reveals nothing that can sign.

Cons:
- Changes the receiver contract, and receivers must fetch and rotate public keys.
- One platform key compromise affects every tenant.
- Larger change to the console UI and to the public API surface.

### C. Store the raw secret in plaintext, or keep hashing it (rejected)

- Plaintext violates the rule against raw signing keys in databases.
- Using the hash as the key is broken: receivers cannot verify, and a database read is enough to forge.

## Consequences

Positive:
- Deliveries are verifiable with the documented header and the secret the workspace was shown.
- A database read alone is not enough to sign or forge deliveries.

Trade-offs:
- Key custody moves to the secret store. The key must be backed up and rotated under a documented procedure.
- Production boot fails without `WEBHOOK_SECRET_ENCRYPTION_KEY`, so deployments must set it before they ship this change.
- Existing webhooks are deactivated and must be recreated.

## Validation

- Unit tests: a fan-out and a test delivery verify against the secret returned at creation. Tampered bodies, wrong secrets, and timestamps outside the window are rejected. A ciphertext copied across workspaces does not open. A wrong key or tampered ciphertext does not open. A key that is not 32 bytes is rejected without echoing it.
- Migration: all migrations apply to a scratch database with no schema drift. A legacy row ends up inactive, with `secret_hash` removed.
- Endpoint URLs are guarded against SSRF: https only in production, private and loopback targets refused, every DNS answer checked at connect time, and redirects not followed.
- Still open: key rotation procedure, and delivery retries and logs.
