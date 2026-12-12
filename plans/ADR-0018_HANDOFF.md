# Handoff: implement ADR-0018 (wallet-signed REVIEW approvals)

For the coding agent picking this up. Read this first, then:
- `adr/0018-wallet-signed-approvals.md` (the decision; accepted by the owner on 2026-12-11);
- Part 2 of `plans/V2_SETTLEMENT_IMPLEMENTATION.md` (steps B5, B6, B7, F1, F2, D2).

**Goal:** a REVIEW payment settles on Base Sepolia only with an EIP-712 signature from a human approver's own wallet (MetaMask), registered as an approver for the workspace on `AegoraRegistry`.

**Today:** every REVIEW payment in `PAYMENT_MANAGER_MODE=rpc-v2` reverts on chain (`ApprovalPolicyMissing` / `ApprovalsRequired`), because the backend sends `approvals: []`. ALLOW payments work, and are not to change.

## Ground rules (from each repo's `AGENTS.md`; they override defaults)

- Work in `aegora-backend` (NestJS, Prisma, BullMQ) and `aegora-frontend` (Next.js). Ports and adapters, with thin controllers. Do not import another module's Prisma repositories.
- One step per branch and per **draft** PR, stacked in plan order: B5 → B6 → B7 → F1 → F2.
  - Never merge.
  - No `Co-Authored-By` or AI attribution lines in commits or PRs.
- **Keys:**
  - never read, print or commit private keys; redact 64-hex values in any output you paste;
  - never open `aegora-contracts/priv-keys.txt`;
  - never run a Base Sepolia `--broadcast`.
  - Local Anvil only: back up and restore `aegora-contracts/deployments/anvil-31337.json` and `broadcast/DeployProtocolV2.s.sol/31337` if you deploy locally.
- **Money and fail-closed rules:**
  - money is integer base units (`bigint` or decimal strings), never JS floats;
  - any error must fail closed: a missing signature, unknown approver or mismatch refuses settlement, never skips the check.
- Every schema change needs an incremental Prisma migration. Every public API change needs `npm run openapi:export` committed.
- Files use LF line endings. Python on Windows writes CRLF by default: use `newline=''`.

## Commands (backend)

| What | Command |
|---|---|
| Unit tests | `npm test` (plain `npx jest` fails with an ESM error). `npm test -- <path>` for one file. |
| e2e | `npm run test:e2e`. The e2e modules are wired by hand: a new constructor dependency on a service must be provided in `test/*.e2e-spec.ts` too. |
| Anvil integration | `npm run test:integration:v2` with `RUN_CHAIN_V2_INTEGRATION=1` and the env listed at the top of `src/infrastructure/blockchain/v2/protocol-v2.integration.spec.ts` |
| Checks before every commit | `npx tsc --noEmit -p tsconfig.json`, `npm run lint`, `npm run format:check`, `npm run build`, `git diff --check` |

**Known local-only failure:** `IdentityModule › provides the auth guard` fails when the local `.env` sets `JWT_ISSUER`. It passes with `JWT_ISSUER= JWT_AUDIENCE= npm test`. Do not "fix" it by weakening the test.

**Anvil setup:** `anvil --port 8547`. From `aegora-contracts`, run `forge script script/DeployProtocolV2.s.sol --rpc-url http://127.0.0.1:8547 --broadcast` with the role addresses derived from the default Anvil mnemonic (indexes: 0 deployer, 1 admin, 2 registrar, 3 authorizer, 4 executor, 5 fund manager, 6 pauser, 7 evidence, 8 dispute, 9 approver). Copy the written manifest elsewhere, then restore the repo's own copy.

## What already exists on `main` (reuse it; don't rebuild it)

- **ADR-0017 chain-sync** (`src/modules/chain-sync/`):
  - jobs table plus BullMQ worker;
  - `RegistryV2SyncApplier` routes each operation to Registry writes;
  - `classifyChainError` (`final` / `superseded` / `retry`);
  - a sweeper for lost jobs; `GET /v1/chain-sync/jobs`, `POST /v1/chain-sync/jobs/:id/retry` (`chain-sync:manage`);
  - the settlement gate `assertRegistryReady` in `PaymentsService` (`409 CHAIN_SYNC_PENDING` / `CHAIN_SYNC_FAILED`).
- **The Registry adapter already has the approver writes:** `RegistryV2Adapter.setWorkspaceApprover({workspaceId, approver, active})` and `setWorkspaceApprovalThreshold({workspaceId, threshold})`. Both are idempotent: they read state first. Add them to the `RegistryV2Writer` port and `RpcRegistryV2Writer`. The registrar key (`REGISTRAR_ROLE`) can call them.
- **EIP-712 typed data:** `src/infrastructure/blockchain/v2/payment-approval-typed-data.ts` (`PAYMENT_APPROVAL_TYPES`, `paymentApprovalDomain`, `paymentApprovalDigest`).
- **Permissions:** `approvals:decide` = OWNER and ADMIN (`src/modules/identity/workspace-permissions.ts`). REVIEWER never approves. Do not change the matrix.
- **Approvals:** `src/modules/approvals/approvals.service.ts` (`approve` → `decide`), controller, repository. `APPROVAL_SETTLEMENT_TTL_MS` = 60 min is in `payments/domain/settlement-guard.ts`; `AUTHORIZATION_TTL_MS` = 15 min is in `payments.service.ts`.
- **Account:** `GET /v1/me` is in `src/modules/account/` (extend it in B5).
- **Membership changes:** `updateMemberRole` and `removeMember` in `src/modules/memberships/memberships.service.ts` (the B6 triggers).

### Not on `main`: bring these over first, in B7
The ADR says the payload builders were "added with `chain:v2-proof`". They exist only on the unmerged branch `feat/v2-testnet-proof`, commit `3304ad6`:
- `paymentApprovalMessageFor` in `src/infrastructure/blockchain/v2/payment-manager-v2.adapter.ts`;
- `toPaymentManagerV2Input` in `src/modules/payments/infrastructure/rpc-v2-payment-manager.adapter.ts`;
- plus their specs.

Port those four files' changes (not the 548-line script, unless the owner wants it) onto your B7 branch. The signing payload must come from exactly this code, so a signature covers exactly what `authorize` sends.

### Reference only: backend PR #41 (do not merge it)
Teammate PR #41 (branch `agent-transaction`) contains an earlier attempt at REVIEW approval signatures. **Do not merge it, rebase onto it, or copy its architecture.** It rewires the V1 `PAYMENT_MANAGER_MODE=rpc` / `CHAIN_ADAPTER=ethers` path to the V2 contracts by overwriting the V1 ABIs. `main` deliberately keeps V2 separate (`rpc-v2`, `abi/v2/`), and production runs `rpc-v2`.

Read it only for ideas when doing B7:
- `src/modules/payments/payments.service.ts` on that branch:
  - `getApprovalSigningData`: builds the EIP-712 payload;
  - `submitApprovalSignature`: `verifyTypedData` recovery, then a check that the address is an on-chain approver.
- `src/modules/payments/dto/submit-approval-signature.dto.ts`.
- `prisma/migrations/20261211060000_add_approval_signatures/migration.sql`: a unique `(approval_id, signer_address)` index.

Where it falls short of ADR-0018, so don't carry these over:
- The signer address comes from the client and is never tied to the logged-in user. ADR-0018 requires `user_wallets` linking plus approver sync from roles.
- Its table has no EIP-712 digest column.
- The signature isn't stored in the same transaction as the approval decision.
- The payload isn't built with `toPaymentManagerV2Input` / `paymentApprovalMessageFor`.
- It adds new endpoints under `/v1/payments/approvals/...`, where the ADR specifies `GET /v1/approvals/:id/signing-payload` and a `signature` field on the existing approve call.

Read it with `git fetch origin agent-transaction && git show origin/agent-transaction:<path>`.

## Steps

### B5: wallet linking (backend)
- New `wallets` module.
- Migration:
  - `user_wallets`: one active wallet per user; an address belongs to one user; store addresses checksummed or lowercased, consistently;
  - `wallet_link_challenges`: nonce, exact message text, expiry 10 min, used flag.
- Endpoints:
  - `POST /v1/me/wallet/challenge`: EIP-4361 text; the server stores the exact text;
  - `POST /v1/me/wallet` `{ signature }`: `ethers.verifyMessage` against the stored text; one use only;
  - `DELETE /v1/me/wallet`.
- `GET /v1/me` gains `wallet: { address, approverStatus } | null`. Status is `none | pending | active | failed`, derived from the B6 sync job state.
- **Tests:** expired nonce, reused nonce, address already linked to another user, wrong signer, replace wallet, unlink.

### B6: approver sync (backend)
- **Migration:** add `SET_WORKSPACE_APPROVER` and `SET_APPROVAL_THRESHOLD` to the Prisma enum `ChainSyncOperation` (currently 5 values in `prisma/schema.prisma`).
- **Wire the new operations through:**
  - `ChainSyncPort` (+ `BullmqChainSyncAdapter`, `InlineChainSyncAdapter`, recording adapters);
  - `RegistryV2SyncApplier.apply`;
  - the V1 applier: mark them `SKIPPED` outside `rpc-v2`, as the other operations do.
- **Applier rule:**
  - **Inputs:** read current state, never the payload: the member's role, its linked wallet, and whether the member still exists.
  - **Activate** when the member has `approvals:decide` and a wallet.
  - **Deactivate** the previous or unlinked address.
  - **Order:** write the threshold once per workspace, before its first activation.
- **Triggers:**
  - wallet link, replace or unlink: deactivate the old address, activate the new one;
  - `updateMemberRole` when `approvals:decide` changes;
  - `removeMember`.
- **Threshold constant:** must be exactly this, with this comment (owner decision):
  ```ts
  /**
   * On-chain approval threshold per workspace: one approver signature.
   * Deliberate (ADR-0018, confirmed 2026-12-11): matches today's single-decision
   * approvals. m-of-n is a later product decision; do not change this as a refactor.
   */
  export const WORKSPACE_APPROVAL_THRESHOLD = 1;
  ```
- **Error classification:** add any new terminal reverts to `chain-error-classification.ts`. A failed deactivation is a restriction, so `failJob` must log the `ALERT chain-sync:` line for it, like a failed pause.

### B7: signed approve and settlement (backend)
- **Migration:**
  - `approval_requests.authorization_expires_at`;
  - an insert-only `approval_signatures` table: approval id, approver address, signature, EIP-712 digest, created_at. Never updated.
- **`GET /v1/approvals/:id/signing-payload`** (PENDING only, `approvals:decide`):
  - returns `{ domain, types, primaryType, message }` built with `toPaymentManagerV2Input` + `paymentApprovalMessageFor`;
  - sets `authorization_expires_at` = issue time + 60 min, in whole seconds;
  - asking again replaces it.
- **`POST /v1/approvals/:id/approve`** takes `signature`, required in `rpc-v2` mode:
  - `400 APPROVAL_SIGNATURE_INVALID`: missing, or doesn't recover to the caller's linked wallet against the stored payload;
  - `409 APPROVER_NOT_REGISTERED`: the wallet is not an active approver on chain (registry read). Say "retry shortly" when its sync is pending.
  - The signature is stored **in the same DB transaction** as the decision.
  - Other modes: ignore the field; behaviour unchanged.
  - Reject needs no signature.
- **Settlement** (REVIEW, `rpc-v2` only):
  - use the stored expiry instead of `now + 15 min`; refuse with `DECISION_STALE` after it;
  - before `authorize`, re-check off chain that each signer is still a member with `approvals:decide` and the same linked wallet;
  - pass the signatures to `authorize`.
  - ALLOW is untouched.
- **Error codes:** add the new ones to `src/app/errors/error-codes.ts`, then run `npm run openapi:export`.
- **Anvil integration test:** link, sync to approver, preflight REVIEW, payload, sign, approve, settle, USDC moves. Negative cases:
  - tampered amount;
  - signer removed after signing;
  - expired payload;
  - another workspace's approver.

### F1: approval wallet card (frontend)
- Where: `src/app/(dashboard)/settings`, a card titled "Approval wallet".
- Flow: connect MetaMask via `window.ethereum` (EIP-1193, no SDK), request the challenge, `personal_sign` it, then post.
- Show the status: none, pending, active or failed. Allow unlink and replace.

### F2: sign on approve (frontend)
- Where: `src/app/(dashboard)/approvals`. Approve does the following:
  1. fetch the signing payload;
  2. `wallet_switchEthereumChain` to `domain.chainId`;
  3. show a readable summary next to the MetaMask prompt: amount in USDC, recipient, agent, expiry;
  4. `eth_signTypedData_v4`;
  5. post the signature.
- Error copy for `APPROVAL_SIGNATURE_INVALID`, `APPROVER_NOT_REGISTERED`, `DECISION_STALE`, `CHAIN_SYNC_*`.

### D2: owner, by hand
1. Deploy, link MetaMask as OWNER, and wait for status "active".
2. Create a payment above the approval threshold, so preflight returns REVIEW.
3. Approve with MetaMask, then settle.
4. Check: USDC moves on Base Sepolia, and BaseScan shows `approverCount = 1`.

## Lessons from ADR-0017 (they will bite you otherwise)

- **Providers:** every `JsonRpcProvider` must use `cacheTimeout: -1`. Otherwise ethers' 250 ms cache reuses a nonce across fast receipts, and you get "nonce too low".
- **Log range:** Base Sepolia's RPC refuses `eth_getLogs` over more than **200 blocks**.
  - `ProtocolV2Writer.findEvent` pages backwards in 200-block windows (backend PR #47; merge that first).
  - Registry no-ops never scan logs. Don't add full-range log queries.
- **Production startup:** it fails closed on bad V2 config (manifest, roles), and CD has **no rollback**, so a config error takes the API down.
  - The manifest is read at `/app/deployments/...` inside the container. Host paths don't work.
  - Prefer logging over throwing for optional features.
- **Sync jobs read current DB state, never the payload**, so late or out-of-order jobs can't write stale values. Keep it that way for approver sync.
- **BullMQ job ids cannot contain `:`.**

## Other work in flight (owner's other agent; don't duplicate)

- `fix/v2-log-range`, backend PR #47: the log paging above.
- `feat/v2-auto-fund`, backend PR #48 (stacked on #47): automatic vault funding (opt-in `FUND_MANAGER_PRIVATE_KEY` on the API, testnets only):
  - policy sync sets the vault daily limit to the policy's daily budget and tops up the balance;
  - a settled payment queues a refill.
  - It touches `registry-v2-sync.applier.ts`, `payments.service.ts`, `validate-env.ts` and `docker-compose.prod.yml`. Rebase on it before B6 and B7.
