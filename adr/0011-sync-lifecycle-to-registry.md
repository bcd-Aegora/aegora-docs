# ADR-0011: Sync agent, provider and policy changes to AegoraRegistry

- Status: Accepted (phased implementation)
- Date: 2026-11-30
- Decision owners: Aegora team

## Context

[ADR-0010](0010-controlled-signer-payment-enforcement.md) says `AegoraRegistry` anchors agent, provider and policy references, status and hard limits. `AegoraPaymentManager` reads them both when a payment is authorized and when it is consumed.

The backend does not keep those records up to date. As of `aegora-backend` commit `8d10dcb`:

- `ChainPort` has the Registry lifecycle writes, but only the local test script (`npm run chain:setup`) calls them. It registers an agent and a provider and anchors a policy.
- Pausing, resuming or revoking an agent, publishing a policy, and changing a provider or service update PostgreSQL only.

With `PAYMENT_MANAGER_MODE=rpc` this means:

- A new agent, provider or policy version cannot settle until someone writes it to the chain.
- After a pause or revoke, the Registry still says `Active`. Only the backend's own settlement check stops a payment; the on-chain status check does not.
- A pause that lands between authorization and execution is not seen on chain.

Three related gaps affect any solution:

- The on-chain provider ID is a hash of the service `externalKey` alone. The key is unique only within a workspace, so two workspaces with the same key share one record and one `payTo`.
- The contract has `setProviderPayTo`, but `ChainPort` does not expose it.
- One operator key must hold both Registry `REGISTRAR_ROLE` and PaymentManager `AUTHORIZER_ROLE`. Whoever holds it can reactivate a paused agent and then authorize its payment.

## Decision

Proposed, for the team to accept or change:

1. PostgreSQL stays authoritative ([ADR-0004](0004-postgresql-system-of-record.md)). A pause or revoke takes effect off chain at once, and no API request waits for the chain.
2. Each lifecycle change stores a chain-sync record in the same database transaction. A BullMQ worker ([ADR-0008](0008-nestjs-prisma-bullmq.md)) applies it and retries. The database record is the source of truth; the queue only triggers work.
3. Writes for one agent or provider are applied in order. A write that a later one has replaced, such as an older policy version, is marked superseded and not retried.
4. Mapping:

   | Backend change | Registry write |
   | --- | --- |
   | Agent created | `registerAgent` |
   | Agent paused, resumed, revoked | `setAgentStatus` |
   | Policy published | `setAgentHardLimit` (from `perTransactionMaxBaseUnits`), `anchorPolicy`, `setPolicyExpiry` if set |
   | Service registered | `registerProvider` |
   | Service paused or resumed, provider verification changed | `setProviderStatus`; `Active` only when the service is active and the provider verified |
   | Service `payTo` changed | `setProviderPayTo` |

5. The on-chain provider ID includes the workspace ID.
6. Registry writes use a key that is separate from the payment authorizer key.
7. Settlement of a payment whose records are not yet on chain is refused with an error that says sync is pending. Pending and failed writes are visible to operators, and a failed pause or revoke raises an alert.

Out of scope: funding the vault and setting its daily limit. Those need `FUND_MANAGER_ROLE`, which the backend must not hold.

## Options considered

### Write to the chain inside the API request

Pros:

- No queue or sync state
- The caller learns the on-chain result at once

Cons:

- A chain outage delays or fails a pause, the action that must always work
- A failure between the database write and the chain write leaves them different, with nothing to repair it

### Stored sync record applied by a worker (proposed)

Pros:

- Off-chain restrictions stay immediate
- Failed writes survive restarts and can be retried and audited

Cons:

- The chain lags the database for a short time
- Adds a table, a worker and operator visibility

### Keep manual setup and enforce lifecycle off chain only

Pros:

- No new code or keys

Cons:

- The on-chain status check does not reflect pause or revoke, so documentation and demos must not claim that it does
- `rpc` mode stays usable only after manual steps

## Implementation progress

Phase 1–2 are in `aegora-backend`:

- `chain_sync_jobs` outbox + BullMQ `chain-sync` worker
- Agent create → `REGISTER_AGENT`; pause / resume / revoke → `SET_AGENT_STATUS`
- Policy publish → `PUBLISH_POLICY` (`setAgentHardLimit`, `anchorPolicy`, optional `setPolicyExpiry`)
- Service register → `REGISTER_PROVIDER`; pause / resume → `SET_PROVIDER_STATUS` (Active only when service active, provider active, and verified)
- `ChainPort.setProviderPayTo` exists for future payTo edits (console still freezes payTo after create)
- Provider Registry id remains the service `externalKey` (same as settlement); workspace-scoped IDs still deferred
- `CHAIN_ADAPTER=disabled` marks jobs `SKIPPED` (stub demos do not need Registry writes)
- Not yet: same DB transaction as the domain row, workspace-scoped provider IDs, separate registrar key, settlement “sync pending” refusal, PENDING sweeper

## Consequences

Positive:

- The on-chain gate reflects pause, revoke and policy changes, including for payments already authorized
- `rpc` mode works without manual registration

Trade-offs:

- A second privileged key to protect. If one backend process holds both keys, separating them does not protect against a compromise of that process
- Existing on-chain provider registrations must be redone because the ID changes
- While the Registry contract is paused, its writes fail and the sync records wait
- Gas cost for each lifecycle change

## Validation

- After pause and revoke, authorizing and consuming a payment for that agent revert on a local chain
- With the chain unreachable, pause still succeeds and settlement is refused; the write applies after the chain returns
- A resume is never applied before an earlier pause
- Two workspaces with the same `externalKey` keep separate `payTo` values
- A check that compares Registry records with the database reports no differences after the demo flow
