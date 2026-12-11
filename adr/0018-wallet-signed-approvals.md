# ADR-0018: Approvers sign REVIEW payments with their own wallet

- Status: Proposed
- Date: 2026-12-11
- Decision owners: Aegora team
- Related: [ADR-0009](0009-decision-vocabulary-allow-review-block.md), [ADR-0014](0014-onchain-protocol-v2.md), [ADR-0017](0017-sync-lifecycle-to-registry-v2.md) (approver sync deferred to here)

## Context

A REVIEW payment may only settle after a human approves it (AGENTS.md invariant 2). Today that approval is a database row: an OWNER or ADMIN (the roles with `approvals:decide`) clicks Approve, and `POST /v1/approvals/:id/approve` records it. The backend then trusts its own record.

Protocol V2 enforces approval on chain. `AegoraPaymentManager.authorize` requires, for any payment with `requiresApproval` or an amount above the agent's autonomous limit:

- EIP-712 `PaymentApproval` signatures over the exact payment fields;
- from addresses registered as approvers for the workspace in `AegoraRegistry`;
- at least the workspace threshold of them.

The backend sends `approvals: []`, so every REVIEW payment reverts (`ApprovalPolicyMissing` or `ApprovalsRequired`) in `rpc-v2` mode. `npm run chain:v2-proof` showed the whole path works when an approver key signs. The missing pieces are which wallet belongs to which approver, getting the signature from that person, and putting it on the payment.

**A timing constraint shapes the design.** The signed message includes `expiresAt`, the authorization's on-chain expiry. Settlement sets it today as `settle time + 15 minutes` (`AUTHORIZATION_TTL_MS`). An approver who signs earlier cannot know that value, so a signature collected at approval time would never match.

The other signed fields are already fixed by the time of approval:

| Field | Source |
| --- | --- |
| payment, workspace, agent, provider IDs | The payment request |
| `payTo` | The preflight snapshot; settlement already refuses when the recipient changed |
| asset address | The asset resolver for the request's asset and network |
| amount, `policyHash`, `policyVersion`, `requestFingerprint` | The decision |
| hook and hook data | Always zero today |

## Decision

Proposed, for the team to accept or change:

1. **Each approver links one wallet, and proves they own it.**
   - A user requests a one-time message (EIP-4361 "Sign-In with Ethereum" format, with a server nonce that expires in 10 minutes) and signs it in their wallet with `personal_sign`.
   - The backend recovers the address and stores it in `user_wallets`: one active wallet per user, and an address can belong to only one user.
   - Unlinking or replacing a wallet is allowed. The backend never sees or stores the approver's private key (invariant 9).
   - Only externally owned accounts (EOAs) in this version. The contract also accepts ERC-1271 smart-account signers; supporting them is a later decision.

2. **On-chain approvers follow the workspace's roles.**
   - A member whose role has `approvals:decide` (OWNER, ADMIN) **and** who has a linked wallet is a registered approver for that workspace.
   - REVIEWER stays read-only for approvals and is never registered on chain (confirmed 2026-12-11). The role matrix in `workspace-permissions.ts` is unchanged.
   - This uses the ADR-0017 pipeline with two new operations:
     - `SET_WORKSPACE_APPROVER`: activate or deactivate one address in one workspace;
     - `SET_APPROVAL_THRESHOLD`: written once per workspace, before its first approver is activated.
   - Triggers: a wallet is linked, replaced or unlinked; a member's role gains or loses `approvals:decide`; a member is removed.
   - The threshold is **1**, matching today's single-decision approvals (confirmed 2026-12-11). Requiring m of n approvals is a later product decision.
   - The constant that sets the threshold must carry a code comment saying so and pointing to this ADR. Agents and reviewers then see that 1 is deliberate and that changing it is a product decision, not a refactor.

3. **The server builds what is signed; the console never composes it.**
   - `GET /v1/approvals/:id/signing-payload` returns the EIP-712 `domain`, `types`, `primaryType` and `message` for a PENDING approval.
   - The domain is `AegoraPaymentManager`, version `2`, the configured `CHAIN_ID`, and the PaymentManager address from the manifest.
   - The message is built by the same code that `authorize` uses (`toPaymentManagerV2Input` and `paymentApprovalMessageFor`, added with `chain:v2-proof`). A signature therefore covers exactly what will be sent.
   - In `rpc-v2` mode a caller with no linked approval wallet gets `400 APPROVAL_WALLET_NOT_LINKED` instead of a payload. The expiry below is not set, and no wallet prompt opens for a signature that cannot count.

4. **The expiry is fixed when the payload is issued.**
   - Issuing the payload sets `approval_requests.authorization_expires_at` to issue time plus 60 minutes (the existing `APPROVAL_SETTLEMENT_TTL_MS`; window confirmed 2026-12-11), in whole seconds.
   - Asking again while the approval is still PENDING replaces it.
   - Approve verifies the signature against the stored payload.
   - For REVIEW payments, settlement uses this stored expiry instead of `now + 15 minutes`, and refuses once it has passed (`DECISION_STALE`, as today). ALLOW payments are unchanged.

5. **Approve takes the signature in `rpc-v2` mode.**
   - `POST /v1/approvals/:id/approve` accepts an optional `signature`. In `rpc-v2` mode it is required. The backend refuses before recording the approval when:
     - the caller has no linked approval wallet (for example, unlinked after the payload was issued): `400 APPROVAL_WALLET_NOT_LINKED`;
     - the signature is missing or does not recover to the caller's linked wallet: `400 APPROVAL_SIGNATURE_INVALID`;
     - that wallet is not yet an active approver on chain (registry read): `409 APPROVER_NOT_REGISTERED`, with "link your wallet and retry shortly" when its sync is pending.
   - In other modes the field is ignored and behaviour is unchanged.
   - Reject needs no signature.
   - The OpenAPI spec and generated client change with it.

6. **Signatures are immutable decision evidence.**
   - `approval_signatures` stores the approval ID, approver address, signature, EIP-712 digest and time.
   - It is written once, in the same transaction as the approval decision (invariant 4).
   - Receipts and decision evidence show the approver address.

7. **Settlement attaches the signatures.**
   - For a REVIEW payment in `rpc-v2` mode, settlement loads the stored signatures and passes them to `authorize`.
   - Before doing so it checks, off chain, that each signer is still a member with `approvals:decide` and the same linked wallet. That way a removal whose deactivation has not reached the chain yet still fails closed.
   - The adapter already checks the digest against `hashPaymentApproval` on chain before sending.

8. **Console:**
   - **Settings, "Approval wallet":** connect MetaMask, sign the link message, and see the on-chain status: pending, active or failed.
   - **Approvals page:** Approve fetches the payload, asks the wallet to switch to the configured chain (MetaMask refuses typed data for another chain), shows a readable summary next to the wallet prompt (amount in USDC, recipient, agent, expiry), calls `eth_signTypedData_v4` and posts the signature.
   - This uses the browser wallet's standard interface (EIP-1193) directly. A wallet SDK is not needed for MetaMask.

Out of scope: m-of-n thresholds, ERC-1271 and multisig approvers, WalletConnect or mobile wallets, and approver key custody policy beyond "the user's own wallet".

## Options considered

### The approver's own wallet signs in the console (proposed)

Pros:

- The chain verifies a human approver's key. A compromised backend cannot approve a REVIEW payment above the autonomous limit, because it holds no approver key.
- No new key custody for Aegora: the approver holds the key
- Uses the contract path that `chain:v2-proof` already proved on Base Sepolia

Cons:

- Approvers need a wallet, and an extra signing step per approval
- More moving parts: wallet linking, approver sync, payload expiry

### The backend signs with an "approver" key when a human clicks Approve

Pros:

- No wallet for users and no console change

Cons:

- The chain then proves only that the backend agreed, which the authorizer key already shows. It adds no protection, and stores another hot key.
- Breaks the purpose of on-chain approval and widens ADR-0014 residual R to every REVIEW payment

### Skip on-chain approval (`requiresApproval = false`, high autonomous limits)

Pros:

- Works today with no new code

Cons:

- REVIEW payments settle on the backend's word alone. The contract would no longer back invariant 2.
- Mis-states the product's on-chain guarantee

### Smart-account or multisig approvers (ERC-1271, Safe)

Pros:

- Team approvals and m-of-n without one person's key

Cons:

- Needs signature collection across signers and smart-account deployment per workspace
- Better as a follow-up once single-approver signing works

## Consequences

Positive:

- REVIEW payments settle on chain only with a registered human approver's signature over the exact payment
- Approval evidence is cryptographic and verifiable by anyone with the receipt and the chain
- Settlement behaviour for ALLOW payments is unchanged

Trade-offs:

- OWNER and ADMIN members who approve must link a wallet and keep access to it. A lost wallet means unlinking and linking a new one, then waiting for sync.
- An approval must be settled within 60 minutes of its payload being issued, the same window as today, now enforced on chain too
- Blind-signing risk if a user ignores what the wallet shows. Mitigations: a server-built payload, a domain bound to the chain and contract, a readable summary in the console, and the contract checking every field.
- Schema changes: `user_wallets`, `wallet_link_challenges`, `approval_signatures`, `approval_requests.authorization_expires_at`. Each comes with an incremental migration.

## Validation

- Unit:
  - wallet linking (expired nonce, reused nonce, address already linked, wrong signer);
  - payload building (field sources, the stored expiry);
  - approve checks (missing signature, wrong signer, not registered, non-`rpc-v2` mode unchanged);
  - approver sync triggers;
  - settlement using the stored expiry and attaching signatures.
- Integration on Anvil, using the V2 harness and ADR-0017 sync: link a wallet; sync makes it an approver; preflight returns REVIEW; fetch the payload; sign; approve; settle; USDC moves.
  - Negative cases: a tampered amount in the payload, a signer removed after signing, an expired payload, a second workspace's approver.
- Base Sepolia, by hand: an OWNER links MetaMask in the console, approves a REVIEW payment with MetaMask, and the BaseScan transaction shows `approverCount = 1`.
