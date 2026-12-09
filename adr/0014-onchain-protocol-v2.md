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
   10. **`enforceVaultOnly` funding.** When `enforceVaultOnly` is true, `approve(spendVault, x)` stays allowed up to `hardLimitBaseUnits` (uncounted); other direct transfers and non-vault approvals revert `VaultOnlyEnforced`.
   11. **Executor registry.** `Aegora7702Executor` requires non-zero Registry and enforces agent/policy on every session call; rejects `target == address(this)`; no `transferFrom` session selector; token sessions require non-zero recipient.

**Open items (require decisions before mainnet-like use):**

- **A:** No cumulative native-value cap across session-key calls.
- **B:** De-listed hooks cannot `refundFromHook` for open escrows.

**Known limitations:**

- **C:** `AegoraPolicyModule.onUninstall` does not reset daily/spend counters.
- **D:** Policy enforcement applies only to ERC-7579 accounts that install the hook.
- **E:** Invariant handler sticky revoke/pause reduces effective fuzz coverage.

## Consequences

- Positive: audit-standard tooling (fuzz, stateful invariants, gas snapshots, static analysis); deterministic addresses; explicit role separation checked by a verification script.
- Negative: V1 Hardhat tests must be re-expressed in Solidity; the backend keeps vendored V1 ABIs until Sub-Project 2.
- Not claimed: an external security audit has not happened. The protocol is not production-ready until one completes.

## Alternatives considered

- **Hardhat 3 only:** Solidity tests exist, but the fuzz and invariant tooling is less mature than Foundry's.
- **Hardhat + Foundry hybrid:** two test runners and two sources of truth for deployment. Rejected.
- **Keep V1 and patch:** cannot add multi-asset, approvals or hooks without rewriting most of the storage model. Rejected.

## Verification

Recorded **2026-12-10** on `aegora-contracts` branch `feat/protocol-v2`. Verification commands were run against contract sources at `0f0f2b61ca2cfa15284b7be39c7eab6ebc0e1f72`; contracts documentation commit: `a2442e0505022d5c0f4af09719a92dd6b9100ab5`. Contracts are unaudited; open items **A** and **B** above remain unresolved. No Base Sepolia broadcast was performed.

### `forge --version`

```text
forge Version: 1.10.1
Commit SHA: 7c15a1dd0ca75f2b4d6d7961ac55aacbe5cf6378
Build Timestamp: 2026-11-26T18:58:16.215539000Z (1795719496)
Build Profile: build
```

### `FOUNDRY_PROFILE=ci forge test` (final summary line)

```text
Ran 14 test suites in 19.89s (24.00s CPU time): 172 tests passed, 0 failed, 0 skipped (172 total tests)
```

### Slither (`slither . --config-file slither.config.json --fail-medium`)

Exit code: **0**

```text
INFO:Slither:. analyzed (47 contracts with 95 detectors), 18 result(s) found
```

### `.gas-snapshot` SHA-256

```text
Algorithm : SHA256
Hash      : D5CA005917B7D1A2FCE8E7E87E0386134E4C1B5333A6F523A2D1C4B6655C7486
Path      : .gas-snapshot
```

### `artifacts-export/v2/manifest.json` SHA-256

```text
Algorithm : SHA256
Hash      : 469B49175FACA5FF32245FDF638253676093BD9C85CEDEDF4B93E3411355E7F5
Path      : artifacts-export/v2/manifest.json
```

### Anvil deploy + verify (`--rpc-url local`, chain **31337**)

Deploy (`forge script script/DeployProtocolV2.s.sol --rpc-url local --broadcast --start-fresh`):

Exit code: **0**

```text
ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
Deployed contracts (chain 31337):
  AegoraRegistry          0xfDe56353708d4332DC6Bc423492EC626b6FC13E2
  AegoraEvidenceRegistry  0xdAc3dE16B3316da4b519339c2CCEe6DE1717DAD9
  AegoraPaymentManager    0xf7E4c06E915e18e03f1fb1CB174E6cad119160b7
  AegoraSpendVault        0xa5ea8972715b9ad8Ec28EF473ea0D3187B2a7D6b
  AegoraEscrowHook        0x084bf1eD67205bE1EaDd79dD2f06445cf792FBDd
  Aegora7702Executor      0x7B602Cb71D5c65cd89cbFb95d4062722F1714a86
  AegoraPolicyModule      0x4eF27e73039252A402D08Dc766feF55BE8ea136C
```

Verify (`$env:MANIFEST_PATH='deployments/anvil-31337.json'; forge script script/VerifyDeployment.s.sol --rpc-url local`):

Exit code: **0** (no failure lines logged; script completed with `Script ran successfully.`).

### Other CI gates (same session)

| Command | Exit code |
| --- | ---: |
| `forge build --sizes` | 0 |
| `forge fmt --check` | 0 |
| `npm run export:abis` + `git diff --exit-code artifacts-export/v2` | 0 |
