# ADR-0014: On-Chain Protocol V2 — Pure Foundry + Slither and Modular Multi-Asset Contracts

- Status: Proposed (becomes Accepted when `feat/protocol-v2` is merged)
- Date: 2026-12-09
- Related: [ADR-0002](0002-hybrid-onchain-offchain.md), [ADR-0010](0010-controlled-signer-payment-enforcement.md), [ADR-0011](0011-sync-lifecycle-to-registry.md)
- Spec: `specs/2026-12-09-onchain-protocol-v2-design.md`
- Plan: `plans/2026-12-09-onchain-protocol-v2.md`

## Context

V1 (`aegora-contracts`) is a single-asset Hardhat prototype with three contracts. It has these gaps: one settlement asset, provider IDs not scoped to a workspace, one operator key that holds both registrar and authorizer roles, no on-chain human approval, no hooks or escrow, no batched evidence, and no account-abstraction surface.

## Decision

1. **Toolchain:** Foundry (`forge`, `anvil`, `cast`) is the only build, test and deploy toolchain. Slither runs in CI. Hardhat is removed after V2 is green.
2. **Architecture:** seven non-upgradeable contracts in an acyclic graph. Registry and Evidence Registry hold governance state only. PaymentManager verifies m-of-n EIP-712 approvals. SpendVault holds multi-asset funds and is the only settler. EscrowHook, Aegora7702Executor and AegoraPolicyModule are optional enforcement surfaces.
3. **Deployment:** `new C{salt: keccak256("aegora.v2.<Name>")}` through the canonical deterministic deployer, on Anvil (31337) and Base Sepolia (84532). No custom factory.
4. **Resolved spec gaps** (plan: `plans/2026-12-09-onchain-protocol-v2.md`):

   1. **Vault funding from a smart account.** Spec §4.7 Path B caps every `approve` at `autonomousLimitBaseUnits`, which blocks Path A funding. `approve(spendVault, x)` requires `x <= hardLimitBaseUnits` and is not counted against the daily cap; `deposit(agentId, asset, x)` is the counted spend (hard limit, daily cap, balance in `postCheck`). Other `approve`/`transfer` stay capped at `autonomousLimitBaseUnits`; vault outflows only via `PaymentManager` with EIP-712 gating.
   2. **Session-key batching.** Spec §4.6 does not say whether session keys may batch. Session keys may call `execute` only; `executeBatch` is owner-only (`msg.sender == address(this)`).
   3. **Escrow refund allowance.** The refund paths omit the allowance `vault.refundFromHook` needs. Both `resolveDispute` and `refundExpired` call `IERC20(asset).forceApprove(vault, amount)` before `refundFromHook`.
   4. **ERC-7579 execution type.** Try-mode can swallow a failing call while the spend counter still increments. `execType` must be `0x00` (default, revert on failure); any other value reverts.
   5. **`approvalRef` and `requiresApproval` are not signed.** `PAYMENT_APPROVAL_TYPEHASH` excludes both fields. `approvalRef` is stored and emitted for audit but not signed; `requiresApproval` only adds gating so callers cannot skip approvals above `autonomousLimitBaseUnits`.
   6. **Provider lookup.** Providers live in `workspaceId => providerId => ProviderRecord`; `getProvider(bytes32 workspaceId, bytes32 providerId)` takes both IDs. There is no `computeProviderKey` function.
   7. **Stuck submitted escrows.** A `Submitted` escrow never released or disputed would lock funds forever. `refundExpired` also accepts `Submitted` escrows once `block.timestamp > deadline + 7 days`; disputed escrows are unaffected.
   8. **Pause and revocation.** Making revoke and revocation transitions `whenNotPaused` would stop the kill switch during a pause. Revocation actions (`PaymentManager.revoke`, `Registry.setAgentStatus(..., Revoked)`, `Registry.setProviderStatus(..., Revoked)`, `Registry.revokePolicy`, `SpendVault.revokeAgent`) are never paused-gated; all other writes are paused-gated.
   9. **Deployment manifest.** The spec's `deploymentTransactions` cannot be filled from inside a Foundry script. The manifest records addresses, roles, allowlists and `deployedAt`; transaction hashes live in Foundry's `broadcast/` logs and the manifest points there.

## Consequences

- Positive: audit-standard tooling (fuzz, stateful invariants, gas snapshots, static analysis); deterministic addresses; explicit role separation checked by a verification script.
- Negative: V1 Hardhat tests must be re-expressed in Solidity; the backend keeps vendored V1 ABIs until Sub-Project 2.
- Not claimed: an external security audit has not happened. The protocol is not production-ready until one completes.

## Alternatives considered

- **Hardhat 3 only:** Solidity tests exist, but the fuzz and invariant tooling is less mature than Foundry's.
- **Hardhat + Foundry hybrid:** two test runners and two sources of truth for deployment. Rejected.
- **Keep V1 and patch:** cannot add multi-asset, approvals or hooks without rewriting most of the storage model. Rejected.

## Verification

Filled in when the branch is merged: `forge --version` output, test counts, Slither result, and the Anvil deployment verification output.
