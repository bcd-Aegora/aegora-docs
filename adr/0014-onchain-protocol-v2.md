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

**Resolved open items (fixed in code on `feat/protocol-v2`):**

- **A (RESOLVED in code, `6f48ced`):** No cumulative native-value cap across session-key calls.
- **B (RESOLVED in code, `cf84e84`):** De-listed hooks cannot `refundFromHook` for open escrows.
- **C (RESOLVED in code, `16263cb`):** A reinstalled policy module inherited the previous daily limit and same-day spend. Fixed with a per-account install epoch.
- **E (RESOLVED in code, `b060a6a`):** The invariant handler stayed stuck after a revoke or pause. Fixed by rotating to a fresh agent, with a deterministic regression test.
- **G (RESOLVED in code, `8875da3`):** Line-ending drift between CRLF working copies and LF index blobs. `.gitattributes` enforces LF.
- **H (RESOLVED in code, `ae9303f`):** The deploy script imported `MockERC20` from `test/`. The mock now lives in `script/mocks/`.

**Open items (require decisions before mainnet-like use):** **D**, **F**, and **I** below. **A**, **B**, **C**, **E**, **G**, and **H** are resolved in code; see Post-review decisions.

**Known limitations:**

- **C (residual):** The account owner can reset its own daily window by uninstalling and reinstalling the hook. Agents cannot trigger module lifecycle calls. See Post-review decisions.
- **D:** Policy enforcement applies only to ERC-7579 accounts that install the hook.
- **E (residual):** Under fuzzing, `deposit` still succeeds on about 48% of attempts, so funding paths are less exercised than settlement paths.
- **F:** `foundry.lock` is untracked because its keys are Windows paths. Decide whether to commit a path-normalized lockfile before relying on CI reproducibility.
- **I:** `deployments/anvil-31337.json` and `.superpowers/` are gitignored by design. Manifests for public networks are committed only after the runbook passes.

## Consequences

- Positive: audit-standard tooling (fuzz, stateful invariants, gas snapshots, static analysis); deterministic addresses; explicit role separation checked by a verification script.
- Negative: V1 Hardhat tests must be re-expressed in Solidity; the backend keeps vendored V1 ABIs until Sub-Project 2.
- Not claimed: an external security audit has not happened. The protocol is not production-ready until one completes. The audit scope, threat model and evidence set are in `engineering/PROTOCOL_V2_AUDIT_PACKAGE.md`, pinned to the release candidate tag `v2.0.0-rc1` (contracts commit `b5b8111`).

## Post-review decisions

A whole-branch review at commit `6650ca9` on `feat/protocol-v2` was classified **MERGE-READY** with 0 must-fix items; open items **A** and **B** were **ACCEPTABLE-WITH-DOCUMENTATION** for testnet. The protocol owner then chose to fix **A** and **B** in code. A delta review at `884260e` found no new must-fix items. A second read-only delta review at `860c922`, covering `16263cb`, `b060a6a`, `8875da3` and `ae9303f`, also found no must-fix items. Its two documentation findings (this ADR and `ARCHITECTURE.md` still listing C as open; spec §4.7 storage missing the epoch) are fixed in this revision.

### A (native session cap) — `6f48ced`

`SessionKeyConfig` and `SessionKey` gain `maxCumulativeNativeValue` and `cumulativeNativeSpent`. The cumulative value check runs after the per-call check, counts for every session call, and rolls back on revert. `setSessionKey` rejects `maxCumulativeNativeValue < maxNativeValuePerCall` with `InvalidNativeCap`. Re-configuring the key or incrementing the epoch resets or invalidates it. Owner self-calls are not capped by session limits (owner = the EOA itself).

### B (refund trust) — `cf84e84`

The vault records `_hookSettled[hook] = true` only after `onSettled` succeeds inside `executePayment`. `refundFromHook` accepts calls from an allowlisted hook OR a hook that has ever settled through the vault. A never-settled hook that is not allowlisted still gets `CallerNotHook`. Refunds no longer check the asset allowlist, the same as `withdraw`. A de-listed asset can therefore still grow custody through refunds, but payouts still require `consume` → `_checkLive` → `isAssetAllowed`, so no payout path opens. New payments through a de-listed hook are still rejected (`HookNotAllowed`).

### Residual trade-off (B)

A compromised hook that was de-listed can still credit balances, up to what it actually transfers into the vault. De-listing no longer cuts the refund path. The emergency stop for new settlements is pausing the escrow hook and de-listing it so `executePayment` rejects it. Pausing does not block refunds (gap 8).

### C (policy module reinstall) — `16263cb`

`AegoraPolicyModule` keeps `_installEpoch[account]`, bumped on every successful `onInstall`. Daily limits and spend are keyed by `(account, epoch, asset[, day])`, so a reinstall starts with a zero limit and zero spend until the account calls `setDailyLimit` again. `onUninstall` still clears only `_configs`; prior-epoch storage becomes unreachable. Regression tests: `test_reinstallDoesNotInheritDailyLimit`, `test_reinstallResetsDailySpend`, `test_reinstallEpochIsolatesAccounts`. Removing the increment makes the first test fail.

**Residual trade-off (C):** `onInstall`, `onUninstall` and `setDailyLimit` run only with `msg.sender == account`. Module management is gated by the smart account's own authority, which is the account owner's control, not an agent's. An owner who uninstalls and reinstalls the hook opens a fresh daily window and can spend up to a newly set limit the same calendar day. The agent-facing cap is unaffected. If the threat model requires a cap that survives owner reinstall, that needs a separate decision.

### E (invariant handler) — `b060a6a`

After a successful `revokeAgent` or `pauseAgent`, the handler rotates to a freshly registered agent, so later fuzz calls still exercise settlement. Measured under `FOUNDRY_PROFILE=ci`: `deposit` success ratio 4.8% → 48.0%; `execute` 51.7% → 65.2%; `withdraw` 1 attempt → 18 of 18 succeeded; `pauseAgent` 0 → 5. Regression test `test_handlerKeepsSettlingAfterRevoke` requires at least 15 of 20 post-revoke settlements to succeed; with rotation disabled it fails at 0. Deposit success is still below 50%, so this is an improvement, not full coverage.

### G (line endings) — `8875da3`

`.gitattributes` sets `* text=auto eol=lf` and marks common image and PDF extensions as binary. Before this change, two `src` files had CRLF working copies against LF index blobs, which made `forge fmt --check` fail. `git ls-files --eol` now shows no `i/crlf` or `i/mixed` text files.

### H (deploy script imports) — `ae9303f`

`MockERC20` moved from `test/mocks/` to `script/mocks/` with `git mv`; the contract is unchanged. `DeployProtocolV2.s.sol` imports only from `./mocks/` now, so the production deploy script no longer depends on test code. Local Anvil mocks still come from the same contract.

Open items **D**, **F**, and **I** are unchanged. This branch was **not** audited.

## Alternatives considered

- **Hardhat 3 only:** Solidity tests exist, but the fuzz and invariant tooling is less mature than Foundry's.
- **Hardhat + Foundry hybrid:** two test runners and two sources of truth for deployment. Rejected.
- **Keep V1 and patch:** cannot add multi-asset, approvals or hooks without rewriting most of the storage model. Rejected.

## Verification

Recorded **2026-12-09** on `aegora-contracts` branch `feat/protocol-v2` at HEAD **`860c922`** (`chore(v2): regenerate gas snapshot after policy epoch, invariant rotation and script mock move`). The last source commit is `ae9303f`; `860c922` changes only `.gas-snapshot`. Open items **A**, **B**, **C**, **E**, **G**, and **H** are resolved in code (`6f48ced`, `cf84e84`, `16263cb`, `b060a6a`, `8875da3`, `ae9303f`). Contracts are unaudited. No Base Sepolia broadcast was performed.

Observed at `860c922`: `forge build` exit **0**; `forge build --sizes`: every contract under EIP-170, largest **AegoraPaymentManager** at **9,669** bytes and **AegoraPolicyModule** at **5,390**; `forge fmt --check` exit **0**; `FOUNDRY_PROFILE=ci forge test`: **190 passed**, 0 failed; `forge snapshot --check` exit **0**; `node scripts/export-abis.mjs` then `git diff --exit-code artifacts-export/v2` exit **0**; Slither **0.11.0** `slither . --config-file slither.config.json --fail-medium` exit **0** (47 contracts, 95 detectors, **18** results; `reentrancy-benign` on `_hookSettled` suppressed per `slither-triage.md`).

### `forge --version`

```text
forge Version: 1.10.1
Commit SHA: 7c15a1dd0ca75f2b4d6d7961ac55aacbe5cf6378
Build Timestamp: 2026-11-26T18:58:16.215539000Z (1795719496)
Build Profile: build
```

### `FOUNDRY_PROFILE=ci forge test` (final summary line)

```text
190 passed, 0 failed
```

### Slither (`slither . --config-file slither.config.json --fail-medium`)

Exit code: **0**

```text
INFO:Slither:. analyzed (47 contracts with 95 detectors), 18 result(s) found
```

### `.gas-snapshot` SHA-256

```text
Algorithm : SHA256
Hash      : B2475092A8B32EC8569A9EE6B7C835D26B6157352ADE9B8C846439D2D5FD1937
Path      : .gas-snapshot
```

### `artifacts-export/v2/manifest.json` SHA-256

```text
Algorithm : SHA256
Hash      : 33224D365EE0654F6B47B008666636D7645E6919C56FF0C1D964C34E856BA255
Path      : artifacts-export/v2/manifest.json
```

### Anvil deploy + verify (`--rpc-url local`, chain **31337**)

This broadcast predates `16263cb` and `ae9303f` and was not repeated in this revision. The deploy and verify path is exercised in-process by `test/integration/DeploymentVerification.t.sol` in the 190-test run above, which checks wiring, role separation and the hook allowlist after `DeployProtocolV2.s.sol`.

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
