# ADR-0017: Sync agent, provider and policy changes to the Protocol V2 Registry

- Status: Proposed
- Date: 2026-12-11
- Decision owners: Aegora team
- Related: [ADR-0004](0004-postgresql-system-of-record.md), [ADR-0008](0008-nestjs-prisma-bullmq.md), [ADR-0011](0011-sync-lifecycle-to-registry.md), [ADR-0014](0014-onchain-protocol-v2.md)

## Context

With `PAYMENT_MANAGER_MODE=rpc-v2`, `AegoraPaymentManager` (V2) authorizes a payment only when `AegoraRegistry` (V2) already holds matching records:

| Contract check | Revert when missing or different |
| --- | --- |
| Agent registered in the workspace and `Active` | `AgentNotActive`, `WorkspaceMismatch` |
| Provider registered in the workspace, `Active`, with this `payTo` | `ProviderNotActive`, `PayToMismatch` |
| Anchored policy hash and version equal the decision's, and not expired | `PolicyMismatch`, `PolicyNotLive` |
| Per-asset hard limit set and not exceeded; approvals above the autonomous limit | `LimitNotConfigured`, `HardLimitExceeded`, `ApprovalsRequired` |
| Signers are workspace approvers, at least the threshold | `NotWorkspaceApprover`, `ApprovalsRequired`, `ApprovalPolicyMissing` |

Nothing in the backend writes these records to V2. As of `aegora-backend` `0a8146d`:

- The [ADR-0011](0011-sync-lifecycle-to-registry.md) pipeline exists: agent create and status changes, policy publish and service registration store a `chain_sync_jobs` row and a BullMQ worker applies it with 5 attempts and exponential backoff. It writes through the V1 `ChainPort` only.
- V2 requires `CHAIN_ADAPTER=disabled` (the V1 adapter cannot read a V2 manifest), so every job is marked `SKIPPED`.
- `RegistryV2Adapter` implements every V2 Registry write with idempotent replay, but only tests and `npm run chain:v2-proof` call it.
- On Base Sepolia, a proof run that registered a throwaway agent by hand settled an approved payment (`chain:v2-proof`). Real agents fail at `authorize`.

V2 also differs from what ADR-0011 mapped:

- Agents and providers are registered under a `workspaceId`; providers are keyed by `(workspaceId, providerId)`.
- Limits are per asset address, with two values: `hardLimitBaseUnits` and `autonomousLimitBaseUnits`.
- `anchorPolicy` takes the expiry directly (`0` means none).
- Approvers and the approval threshold live in the Registry per workspace.

## Decision

Proposed, for the team to accept or change:

1. **Reuse the ADR-0011 pipeline with a V2 applier.** Same `chain_sync_jobs` outbox, same worker, same per-entity ordering and supersession. A V2 applier writes through `RegistryV2Adapter`. PostgreSQL stays authoritative and no API request waits for the chain.

2. **Selection follows the payment mode** (confirmed 2026-12-11). `PAYMENT_MANAGER_MODE=rpc-v2` selects the V2 applier. Payments on V2 cannot settle without Registry records, so the two are not configured separately. `CHAIN_ADAPTER=ethers` keeps the V1 applier. Otherwise jobs stay `SKIPPED`, as today.

3. **Mapping:**

   | Backend change | V2 Registry write |
   | --- | --- |
   | Agent created | `registerAgent(workspaceId, agentId, metadataHash)` |
   | Agent paused, resumed, revoked | `setAgentStatus` |
   | Policy published | `anchorPolicy(agentId, policyHash, version, expiresAt or 0)`, then `setAgentAssetLimits` for each asset (below) |
   | Service registered | `registerProvider(workspaceId, providerId, payTo, metadataHash)` |
   | Service paused or resumed, provider verification changed | `setProviderStatus`: `Active` only when the service is active and the provider verified |
   | Service `payTo` changed | `setProviderPayTo` |

4. **Limits from the policy rules.** For each symbol in `allowedAssets` that the asset resolver maps to an address on network `eip155:<CHAIN_ID>`:
   - `hardLimitBaseUnits = perTransactionMaxBaseUnits`. The policy evaluator BLOCKs above it.
   - `autonomousLimitBaseUnits = min(approvalThresholdBaseUnits, perTransactionMaxBaseUnits)`. The evaluator returns REVIEW above `approvalThresholdBaseUnits`, and the contract requires `autonomous ≤ hard`.

   An asset that a newer policy version no longer allows is written with both limits set to `0`, so it fails closed on chain. If no allowed asset resolves on this chain, the job fails with a message naming the policy.

   This makes the chain enforce the amount-based REVIEW rule. It narrows ADR-0014 residual **R** to REVIEW reasons that are not amount-based (`MATERIAL_AMOUNT_CHANGE`).

5. **Not synced; enforced off chain only:** daily and monthly budgets, velocity, provider allowlist and denylist, categories and `activeFrom`.

   The vault's per-agent daily limit and deposits need `FUND_MANAGER_ROLE`, which the backend must not hold. ADR-0011 already put them out of scope. A separate operator tool covers them.

6. **Provider IDs stay as they are.** The on-chain `providerId` remains the hash of the service `externalKey`. V2 scopes providers by workspace, which resolves ADR-0011 item 5 without changing IDs.

7. **Settlement gate.** In `rpc-v2` mode, before `authorize`, settlement checks the latest sync jobs for the payment's agent and provider:
   - the agent's registration and latest status change have `SUCCEEDED`;
   - the `PUBLISH_POLICY` job for the decision's exact policy version has `SUCCEEDED`;
   - the provider's registration and latest status or `payTo` change have `SUCCEEDED`.

   Otherwise the API refuses before any chain write. The status is `409`, confirmed 2026-12-11: the request conflicts with state that has not caught up yet, and retrying the same request later is correct.
   - `409 CHAIN_SYNC_PENDING` when a job is pending or processing ("on-chain setup for this agent is still in progress; retry shortly");
   - `409 CHAIN_SYNC_FAILED` when one has failed.

   Pause and revoke need no gate: the off-chain settlement guard already refuses at once.

8. **Separate registrar key.** A new `REGISTRAR_PRIVATE_KEY` holds `REGISTRAR_ROLE`. `validateEnv` requires it in `rpc-v2` mode, and it must differ from the authorizer, executor and evidence keys. Before startup completes, the applier checks that it holds the role. On testnet it lives in `.env.production`. Before any mainnet-like use it moves to KMS through the existing `KmsEthersSigner`.

9. **Failures are visible and recoverable.**
   - Reverts that cannot succeed on retry are classified and not retried. Examples: `AgentRevokedTerminal`, and `PolicyVersionNotIncreasing` when a newer version is already anchored (marked `SUPERSEDED`).
   - Jobs that exhaust their retries become `FAILED`. Each failure is logged at error level. A failed pause or revoke is also logged as an alert.
   - Owners and admins can list a workspace's `FAILED` and stale `PENDING` jobs and retry one: `GET /v1/chain-sync/jobs`, `POST /v1/chain-sync/jobs/:id/retry`.
   - A sweeper re-enqueues `PENDING` jobs older than five minutes. That covers a crash between the database write and the enqueue (an ADR-0011 open item).

10. **Backfill.** `npm run chain:v2-backfill` enqueues registration, the current status and the active policy for every existing agent and service. Writes are idempotent: `RegistryV2Adapter` treats a record already on chain with the same terms as done, and the metadata hashes are fixed per entity type, as in V1. Rerunning it is safe. A record with different terms fails the job instead of being overwritten.

**Out of scope, decided in ADR-0018 (wallet-signed approvals):** syncing workspace approvers and the threshold. It needs each approver's verified wallet address, which does not exist yet. Until then, REVIEW payments cannot settle in `rpc-v2` mode (`ApprovalPolicyMissing`), while ALLOW payments at or under the autonomous limit can.

## Options considered

### Extend the ADR-0011 outbox with a V2 applier (proposed)

Pros:

- Reuses the job table, worker, retries, ordering and supersession that already exist and are tested
- Off-chain restrictions stay immediate; chain outages do not block the console
- One place to see and repair what is on chain

Cons:

- The chain lags the database. The settlement gate turns the lag into a clear, retryable error.
- V1 and V2 appliers coexist until V1 is removed

### Register just in time inside settlement

Pros:

- No sync state: settlement writes whatever is missing, then authorizes

Cons:

- The payment path holds the registrar key, the separation ADR-0011 item 6 asked for
- Pause, revoke and policy changes do not reach the chain until the next payment
- Every first payment pays for several extra transactions and their latency

### Separate V2 sync module and table

Pros:

- No shared code with V1

Cons:

- Duplicates the outbox, worker, ordering and supersession for no behavioural gain
- Two places to monitor while both protocols exist

## Consequences

Positive:

- Real agents settle on V2 without manual registration. ALLOW payments work end to end once approvers (ADR-0018) and vault funding exist.
- The chain enforces pause, revoke, the policy version, the hard limit and the amount-based approval rule
- Clear API errors instead of raw contract reverts when the chain is behind

Trade-offs:

- One more privileged key in the API process. If one process holds the registrar, authorizer and executor keys, separate keys do not protect against a compromise of that process; KMS with per-key IAM is the mitigation.
- Gas for every lifecycle change, paid by the registrar account, which must stay funded. A low balance fails jobs, which then show in the failed list.
- While the Registry is paused, writes other than revocations fail and wait.
- Settlement depends on the sync job table being correct. A wrong `SUCCEEDED` lets a payment reach the contract, which still refuses it, so the error is unclear but nothing unsafe happens.

## Validation

- Unit: the mapping for each operation; limits from rules (including `approvalThreshold > perTransactionMax`, `approvalThreshold = 0` and a removed asset); revert classification; the settlement gate's pending, failed and succeeded cases; `validateEnv` rules for `REGISTRAR_PRIVATE_KEY`.
- Integration on Anvil, using the existing V2 harness:
  - Create an agent and a service, publish a policy, then an ALLOW payment under the autonomous limit settles.
  - Pause the agent and authorization reverts on chain.
  - Publish v2 of the policy, and a decision made under v1 is refused by the gate, then by the chain.
- Chain unreachable: pause still succeeds, settlement returns `CHAIN_SYNC_PENDING`, and the jobs apply after the chain returns.
- Base Sepolia: after backfill, a real console agent settles an ALLOW payment, and a reconciliation check finds no differences between the Registry and the database for that workspace.
