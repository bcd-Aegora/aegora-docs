# V2 settlement: implementation plan for ADR-0017 and ADR-0018

**Status:** Proposed, awaiting review
**Goal:** a REVIEW payment from a real console agent settles on Base Sepolia (testnet only) after an OWNER or ADMIN approves it with MetaMask.
**Sources:** [ADR-0017](../adr/0017-sync-lifecycle-to-registry-v2.md), [ADR-0018](../adr/0018-wallet-signed-approvals.md)

Each step is one draft PR. Each PR passes unit and e2e tests, typecheck, lint and build, and is reviewed by a human before merge. Steps that change the schema ship an incremental Prisma migration. Steps that change public APIs re-export the OpenAPI spec.

## Production setting until step D1

Production has `PAYMENT_MANAGER_MODE=rpc-v2` set, so every settlement fails until step D1. Keep that line commented out in `.env.production` and restart the API until D1 is done.

## Part 1: ADR-0017, chain-sync to the V2 Registry (backend)

### B1. V2 applier and registrar key
- `validate-env.ts`: in `rpc-v2` mode, require `REGISTRAR_PRIVATE_KEY`; it must differ from the authorizer, executor and evidence keys. Pass it through `docker-compose.prod.yml`; document it in `.env.example` and `docs/DEPLOY.md`.
- Chain-sync module: put the job-applying behaviour behind one port with two implementations. The existing V1 one keeps its behaviour. The new V2 one writes through `RegistryV2Adapter`. Select V2 when `PAYMENT_MANAGER_MODE=rpc-v2`.
- Policies domain: a pure function that maps policy rules to per-asset limits (`hard = perTransactionMax`, `autonomous = min(approvalThreshold, perTransactionMax)`, removed assets get `0/0`). Unit tests cover the ADR's edge cases.
- On startup, the V2 applier checks that the registrar key holds `REGISTRAR_ROLE` and refuses to start otherwise.
- Tests: the mapping for each operation, with fake ports; an Anvil integration run with the existing V2 harness.

### B2. Settlement gate
- A read-only port in payments ("is the chain state for this payment in place?"), implemented by the chain-sync module. Payments does not read the chain-sync tables directly.
- `409 CHAIN_SYNC_PENDING` / `409 CHAIN_SYNC_FAILED` before any chain write, in `rpc-v2` mode only. New error codes in the OpenAPI spec.

### B3. Failures and recovery
- Revert classification: terminal reverts become `FAILED` or `SUPERSEDED` without retries.
- Error-level logs; an alert log for a failed pause or revoke.
- Sweeper: re-enqueue `PENDING` jobs older than five minutes.
- `GET /v1/chain-sync/jobs` and `POST /v1/chain-sync/jobs/:id/retry`.
  - **Open point for review:** no current permission belongs to exactly OWNER and ADMIN. The proposal is a new `chain-sync:manage` permission for OWNER and ADMIN in `workspace-permissions.ts`.

### B4. Backfill
- `npm run chain:v2-backfill`: enqueue registration, current status and active policy for every agent and service. Safe to rerun.

### V1. Vault funding tool (operator)
- `npm run chain:v2-fund-agent`: deposit testnet USDC for one agent and set its daily limit. Run on your machine with the Fund Manager key, like `chain:v2-proof`. It refuses any chain other than 84532 or 31337. The API never holds this key.

### D1. Deploy (you, by hand)
1. Fund the registrar account with Base Sepolia ETH, and check it holds `REGISTRAR_ROLE`. The address from the proof run already has the role.
2. Add `REGISTRAR_PRIVATE_KEY` to `.env.production`, then uncomment `PAYMENT_MANAGER_MODE=rpc-v2`.
3. Deploy, then run the backfill and fund one agent.
4. **Check:** a console agent settles an **ALLOW** payment on Base Sepolia.

## Part 2: ADR-0018, wallet-signed approvals

### B5. Wallet linking (backend)
- New `wallets` module.
- Migration: `user_wallets` (one active wallet per user; an address belongs to one user) and `wallet_link_challenges` (nonce, expiry, used).
- Endpoints:
  - `POST /v1/me/wallet/challenge` issues a message in EIP-4361 format. The server stores the exact text.
  - `POST /v1/me/wallet` takes the signature and links the recovered address.
  - `DELETE /v1/me/wallet` unlinks it.
  - `GET /v1/me` also returns the linked address and its on-chain approver status.
- Verification uses ethers `verifyMessage` against the stored message, so no new dependency is needed.

### B6. Approver sync (backend)
- Migration: add `SET_WORKSPACE_APPROVER` and `SET_APPROVAL_THRESHOLD` to `ChainSyncOperation`.
- Triggers:
  - a wallet is linked, replaced or unlinked;
  - `updateMemberRole` and `removeMember` in `memberships.service.ts`, when `approvals:decide` changes.
- Threshold constant, with this comment for agents and reviewers (decision 2026-12-11):
  ```ts
  /**
   * On-chain approval threshold per workspace: one approver signature.
   * Deliberate (ADR-0018, confirmed 2026-12-11): matches today's single-decision
   * approvals. m-of-n is a later product decision; do not change this as a refactor.
   */
  export const WORKSPACE_APPROVAL_THRESHOLD = 1;
  ```
- Only roles with `approvals:decide` (OWNER, ADMIN) are synced. REVIEWER is never an approver, and the role matrix is unchanged (decision 2026-12-11).

### B7. Signed approve and settlement (backend)
- Migration: `approval_requests.authorization_expires_at`, and a new `approval_signatures` table that is never updated after insert.
- `GET /v1/approvals/:id/signing-payload`. It is built with `toPaymentManagerV2Input` and `paymentApprovalMessageFor`, the same code `authorize` uses. It sets the expiry to issue time + 60 minutes.
- `POST /v1/approvals/:id/approve` accepts `signature`, which is required in `rpc-v2` mode:
  - `400 APPROVAL_SIGNATURE_INVALID` when it is missing or from another wallet;
  - `409 APPROVER_NOT_REGISTERED` when the wallet is not yet an approver on chain.

  The signature is stored in the same transaction as the decision.
- Settlement, for REVIEW in `rpc-v2` mode:
  - use the stored expiry;
  - recheck each signer's role and wallet;
  - pass the signatures to `authorize`.

  ALLOW payments are unchanged.
- Anvil integration test: the full path, plus the ADR's negative cases.

### F1. Approval wallet card (frontend)
- Settings → "Approval wallet": connect MetaMask (EIP-1193), sign the link message, and show the status: none, pending, active or failed.

### F2. Sign on approve (frontend)
- Approvals: Approve fetches the payload and switches the wallet to the configured chain. It shows a readable summary next to the MetaMask prompt (amount, recipient, agent, expiry), signs with `eth_signTypedData_v4` and posts the signature. Error copy covers the new error codes.

### D2. Final check (you, by hand)
1. Deploy, link MetaMask as OWNER, and wait for the approver status to show active.
2. Create a payment above the approval threshold. Preflight returns REVIEW.
3. Approve with MetaMask, then settle.
4. **Check:** USDC moves on Base Sepolia, and BaseScan shows `approverCount = 1`.

## Order and dependencies

```
B1 → B2 → B3 → B4 → V1 → D1 (ALLOW works)
                  └→ B5 → B6 → B7 → F1 → F2 → D2 (REVIEW works)
```

B5 can start in parallel with B2–B4. F1 needs B5. F2 needs B7.
