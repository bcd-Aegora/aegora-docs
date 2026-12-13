# ADR-0016: API keys are scoped principals, not their creator

- Status: Proposed
- Date: 2026-12-11
- Decision owners: Aegora team

## Context

Workspace API keys (`agk_live_…`) let agent backends call the control plane. Until now a key authenticated as the user who created it and inherited that user's full role. That broke several invariants:

1. A key created by an OWNER could carry `approvals:decide` and approve its own payments. AGENTS invariant 2 requires valid human authorization before a REVIEW settles.
2. The same key could carry `members:write` and add people to the workspace.
3. Keys had no scopes, so there was no least-privilege option.
4. The workspace binding was checked only when the caller sent `X-Workspace-Id`. Routes that do not read that header, such as workspace creation, never checked it.
5. `agentId` was stored on the key but never enforced.
6. Audit records named the creator, not the key that acted.

## Decision

1. **A key is its own principal.** A verified key authenticates as subject `apikey:<id>`. The guard refuses any identity token whose subject starts with `apikey:`, so that namespace belongs only to verified keys.
2. **Scopes are explicit and grantable only from a fixed list.** A key carries a `scopes` list drawn from `API_KEY_GRANTABLE_PERMISSIONS`: `preflight:run`, `payments:execute`, `payments:read`, `agents:read`, `policies:read`, `approvals:read`. Creation requires at least one scope, and the creator must hold each scope, so a key never exceeds its creator's role at issue time. The following are never grantable: `approvals:decide`, `members:*`, `providers:write`, `policies:write`, `agents:write`, and `agents:lifecycle`. The check runs at creation and again on every permission check, so a manual database edit cannot escalate a key.
3. **Permission checks read the key row on every request.** For a key principal the access port requires an active key (not revoked), in the workspace it was issued for, with the permission in its scopes. Keys have no membership rows and inherit nothing from the creator's membership.
4. **Default deny for routes.** A handler rejects key principals unless it is marked `@AllowApiKeys()`. Only these handlers are marked: preflight create, payment settle, transaction list and get, receipt reads, audit timeline, and agent, policy, and approval reads. Keys can never reach API key management, webhooks, memberships, workspace creation, providers, risk, or dev routes. Each marked handler still passes its own permission check.
5. **Agent binding is enforced.** A key created with `agentId` may run preflight and settle only for that agent. A preflight for another agent returns `403`. A settle for another agent's payment request returns `404`, the same as for a missing request, so the key learns nothing about it.
6. **Legacy keys are revoked.** Keys issued before this change have no scopes and act with their creator's full role. Migration `20261211130000_api_key_scopes` revokes them. Creators issue new scoped keys.

## Options considered

### A. Key as its own principal with scopes (chosen)

Pros:
- Permission checks are unchanged for humans and apply the same way to keys.
- Audit records show `apikey:<id>` as the actor, so an action can be traced to the key that performed it.
- Revoking a key takes effect on the next request.

Cons:
- A key outlives its creator's role. Downgrading the creator does not shrink an existing key's scopes. Revocation is explicit.
- The `apikey:` subject string appears in actor fields and must be shown as a key in the UI.

### B. Keep the creator as subject and filter by a scope list

Pros:
- Smaller change in the access port.

Cons:
- Audit still names the human, so a key's actions look like the creator's.
- A route that does not check a scope would still act with the creator's full role. Default deny would have to be added anyway.

### C. Machine accounts as workspace members (deferred)

Pros:
- Reuses membership and role tables, so keys could be managed like people.

Cons:
- Changes the membership model, the invite flow, and the seat count. This is a larger architecture change than the problem needs. Revisit if workspaces need many automated actors with roles.

## Consequences

Positive:
- A leaked key can do only what its scopes allow, in one workspace, and it cannot approve its own payments or manage members.
- Every key action is attributable to a key.

Trade-offs:
- A DEVELOPER cannot create a key with `approvals:read`, because the creator must hold each scope. An ADMIN or OWNER can.
- Routes must opt in with `@AllowApiKeys()`. A new machine-facing route stays closed until someone marks it.
- Existing keys stop working when the migration runs. Their creators must issue new keys.

## Validation

- Unit tests: the grantable list refuses human-only and configuration permissions. `assertApiKeyCan` denies an ungranted scope, a tampered non-grantable scope, another workspace, a revoked key, and an unknown key. Agent binding allows only the bound agent.
- Service tests: a key cannot carry a scope its creator lacks, cannot carry a human-only permission even when the creator is an ADMIN, and must carry at least one scope. A key verifies as `apikey:<id>`, not as its creator. A revoked key or a key used in another workspace is refused.
- Prisma access tests: a key's permission check never reads the creator's membership row.
- HTTP tests through the real guard, decorator, and access port: an allowed route accepts a key with its scope. An unmarked route refuses it. An ungranted scope, another workspace, a revoked key, and a forged `apikey:` identity token are each refused, while human callers still pass.
- Migration: applied to a scratch database that already held a key. The key ends up revoked with empty scopes, and `prisma migrate diff` shows no drift.
- Preflight and settle binding: service tests refuse another agent's preflight and settle, and allow the bound agent.

## Open items

- Key expiry and rotation. Keys currently live until revoked.
- Per-key rate limits. Limits are per workspace today.
- The SDK calls preflight, settle, receipts, and the audit timeline. `agents:read`, `policies:read`, and `approvals:read` are grantable but not needed by the SDK. Narrow the list if they stay unused.
- Agent binding covers preflight and settle only. Receipt and audit reads are by payment request id, which is not yet checked against the key's agent.
- The console should show `apikey:<id>` actors as keys, not as people.
