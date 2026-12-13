# ADR-0014: On-Chain Protocol V2 — Pure Foundry + Slither and Modular Multi-Asset Contracts

- Status: Accepted (2026-12-14). `feat/protocol-v2` is merged. Acceptance records the design decision; it is not a security audit.
- Date: 2026-12-09
- Related: [ADR-0002](0002-hybrid-onchain-offchain.md), [ADR-0010](0010-controlled-signer-payment-enforcement.md), [ADR-0011](0011-sync-lifecycle-to-registry.md)
- Spec: `specs/2026-12-09-onchain-protocol-v2-design.md`
- Plan: `plans/2026-12-09-onchain-protocol-v2.md`

## Context

V1 (`aegora-contracts`) is a single-asset Hardhat prototype with three contracts. It has these gaps: one settlement asset, provider IDs not scoped to a workspace, one operator key that holds both registrar and authorizer roles, no on-chain human approval, no hooks or escrow, no batched evidence, and no account-abstraction surface.

## Decision

1. **Toolchain:** Foundry (`forge`, `anvil`, `cast`) is the only build, test and deploy toolchain. Slither runs in CI. Hardhat is removed after V2 is green.
2. **Architecture:** seven non-upgradeable contracts in an acyclic graph. Registry and Evidence Registry hold governance state only. PaymentManager verifies m-of-n EIP-712 approvals. SpendVault holds multi-asset funds and is the only settler. EscrowHook, Aegora7702Executor and AegoraPolicyModule are optional enforcement surfaces.
3. **Deployment:** `new C{salt: keccak256("aegora.v2.<Name>")}` through the canonical deterministic deployer, on Anvil (31337) and Base Sepolia (84532). No custom factory. `DEFAULT_ADMIN_ROLE` is handed to an OpenZeppelin `TimelockController` that the script deploys (proposer and executor `ADMIN_ADDRESS`; 2-day delay outside Anvil).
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
   11. **Executor registry.** `Aegora7702Executor` requires non-zero Registry and enforces agent/policy on every session call; rejects `target == address(this)`; no `transferFrom` session selector; token sessions require non-zero recipient. Narrowed after rc3: see "Session key selectors" under Post-review decisions.

**Resolved open items (fixed in code on `feat/protocol-v2`):**

- **A (RESOLVED in code, `6f48ced`):** No cumulative native-value cap across session-key calls.
- **B (RESOLVED in code, `cf84e84`):** De-listed hooks cannot `refundFromHook` for open escrows.
- **C (RESOLVED in code, `16263cb`):** A reinstalled policy module inherited the previous daily limit and same-day spend. Fixed with a per-account install epoch.
- **E (RESOLVED in code, `b060a6a`):** The invariant handler stayed stuck after a revoke or pause. Fixed by rotating to a fresh agent, with a deterministic regression test.
- **G (RESOLVED in code, `8875da3`):** Line-ending drift between CRLF working copies and LF index blobs. `.gitattributes` enforces LF.
- **H (RESOLVED in code, `ae9303f`):** The deploy script imported `MockERC20` from `test/`. The mock now lives in `script/mocks/`.

**Open items (require decisions before mainnet-like use):** **D** and **I** below. **F** was decided as untracked on 2026-12-10. **A**, **B**, **C**, **E**, **G**, and **H** are resolved in code; see Post-review decisions.

**Known limitations:**

- **C (residual):** The account owner can reset its own daily window by uninstalling and reinstalling the hook. Agents cannot trigger module lifecycle calls. See Post-review decisions.
- **D:** Policy enforcement applies only to ERC-7579 accounts that install the hook. Product copy must say "compliant ERC-7579 accounts" (audit package §6).
- **E (residual):** Under fuzzing, `deposit` still succeeds on about 48% of attempts, so funding paths are less exercised than settlement paths.
- **F (decided 2026-12-10: stays untracked):** `foundry.lock` is untracked because its keys are Windows paths. CI does not read it: submodule gitlinks pin the dependency SHAs. Revisit if reproducible lockfiles are needed on Linux.
- **I:** `deployments/anvil-31337.json` and `.superpowers/` are gitignored by design. Manifests for public networks are committed only after the runbook passes.
- **R (residual, backend-enforced):** `requiresApproval` is set by the backend from its stored decision. The chain forces approvals only by amount (`amount > autonomousLimitBaseUnits`). A compromised authorizer or backend can therefore authorize a payment that policy marked REVIEW as autonomous, as long as the amount is under the autonomous limit. Mitigation: the authorizer cannot edit limits or approver sets. An on-chain approval-required flag is the follow-up, as agreed when the backend integration was planned.
- **S (resolved in `a69cfb2`):** The per-asset deposit cap compared the vault's raw token balance, so a direct transfer could block deposits. It now compares the accounted total.

## Consequences

- Positive: audit-standard tooling (fuzz, stateful invariants, gas snapshots, static analysis); deterministic addresses; explicit role separation checked by a verification script.
- Negative: V1 Hardhat tests must be re-expressed in Solidity; the backend keeps vendored V1 ABIs until Sub-Project 2.
- Not claimed: an external security audit has not happened. The protocol is not production-ready until one completes. The audit scope, threat model and evidence set are in `engineering/PROTOCOL_V2_AUDIT_PACKAGE.md`, pinned to the release candidate tag `v2.0.0-rc4` (contracts commit `852ef00`).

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

### rc2 (`7e63ce7`, tag `v2.0.0-rc2`)

Commit `7e63ce7` landed after the last ledger entry (`860c922`) and had no delta review. Its source and script diffs were read directly, not by an independent reviewer, so a human or delta review is still needed before merge. It adds:

- **ERC-1271 approvals:** `authorizeWithApprovers(p, approvers, sigs)` accepts EOA and ERC-1271 signers through OpenZeppelin `SignatureChecker`. It applies the same checks as the EOA path: threshold, registry membership, strictly ascending addresses, `MAX_APPROVERS` and the same EIP-712 digest. `authorize` behavior is unchanged.
- **Vault TVL cap:** `setAssetDepositCap` (`DEFAULT_ADMIN_ROLE`) caps the vault's total balance per asset at deposit time. `0` disables the cap.
- **Admin timelock:** `DeployProtocolV2` hands `DEFAULT_ADMIN_ROLE` to a `TimelockController` (minimum delay 0 on Anvil, 2 days otherwise). `VerifyDeployment` checks that the timelock has code.

Test follow-up in `f3815eb`: six tests for the new entry point (autonomous path with no approvers, `UnexpectedApprovals`, threshold shortfall, out-of-order approvers, non-approver signer, zero-address approver). Before this, the entry point's threshold, membership and ordering branches had no direct tests. Residual **R** is recorded under Known limitations.

Open items **D** and **I** are unchanged; **F** is decided (untracked). This branch was **not** audited.

### rc3 (`2a8ca1f`, tag `v2.0.0-rc3`)

A security review of `7e63ce7` and `f3815eb` (2026-12-10) found no critical or high issues. Three findings were checked against the code. Two are fixed in `2a8ca1f`, which changes `script/` and tests only:

- **Zero role addresses:** `DeployProtocolV2` reverts with `ZeroRoleAddress(role)` before it broadcasts, if any of the eight role addresses is zero. Before this, a zero `ADMIN_ADDRESS` became the timelock's only proposer and executor, and the deployer then renounced admin, so governance was bricked. Tests: `test_deployRefusesZeroAdmin`, `test_deployRefusesZeroDisputeResolver`.
- **Timelock hand-off check:** `VerifyDeployment` reports `TimelockController lacks DEFAULT_ADMIN_ROLE on <contract>` for any of the five core contracts. Before this, verification passed a broken hand-off as long as the deployer's admin was gone. Test: `test_verifyDetectsTimelockWithoutAdminOnRegistry`.
- **Residual S (deposit cap on raw balance):** a griefing path accepted for testnet and to be fixed before mainnet. See Known limitations.

Not yet verified by the verifier: the timelock's minimum delay and its proposer and executor holders. The manifest does not record them. This is a follow-up.

Evidence for rc3 is in Verification below. `src/` and `artifacts-export/v2` are identical to rc2.

### Session key selectors (after rc3) — `ca1fff7`

A session key may be configured only for ERC-20 `transfer`, ERC-20 `approve`, or a native value-only call (`selector == bytes4(0)` with empty calldata). Any other selector reverts with `SelectorNotAllowed`, both in `setSessionKey` and in `execute`. Before this change only `transferFrom` was rejected, so a key could be given an arbitrary function whose arguments no token cap applied to.

This commit is not in `v2.0.0-rc3`; it is in `v2.0.0-rc4`. The first Base Sepolia executor (`0x2CBA4CCE8501300F58275E1F8f0aD5f82230a068`) was deployed from `3b387e3`, which also predates it, and still enforces the old rule; do not delegate to it. On 2026-12-13 the fixed executor was deployed from contracts commit `49c1436` at `0xe6231C756a0E613A4aD3822B0392986d1f7ab1F5` (transaction `0xab4966cda73b3512b336cf33b20ff9c5ae4c3159ba88fd21804f14d1ad1bbfd8`, `forge create`, so the address is not a CREATE2 one). An account delegated to the old contract must delegate to the new one and then call `incrementSessionEpoch()`, because session key storage carries over.

### rc4 (`852ef00`, tag `v2.0.0-rc4`)

Tagged 2026-12-14 and pushed to origin. The tag was recreated the same day after a commit message was edited on `main`; the code is identical to the former commit `d51e46f`. Changes to `src/` since rc3:

- **Accounted TVL cap (`a69cfb2`):** `AegoraSpendVault` tracks `totalAccountedOf(asset)` and caps that instead of the raw balance. Zero-received deposits revert. Resolves residual S.
- **Dispute timeout (`a69cfb2`):** `AegoraEscrowHook` records `disputedAt`; 14 days later anyone can refund a `Disputed` escrow. Trade-off: the payer wins by default if the resolver does not act. `getEscrow` returns the extra field.
- **Session key selectors (`ca1fff7`):** see above.

Observed at `852ef00`: `forge fmt --check`, `forge build --sizes`, `FOUNDRY_PROFILE=ci forge test` (**217 passed**), `forge snapshot --check`, ABI freshness and Slither 0.11.0 (`--fail-medium`) all exit **0**. Fresh Anvil deploy and `VerifyDeployment` exit **0**; backend `test:integration:v2` **23/23**. The delta had an AI-assisted read-through, not an independent review. Contracts remain unaudited.

### Base Sepolia proof run (2026-12-14)

The project owner ran `npm run chain:v2-proof` (`aegora-backend`, `cindy-dev` at `origin/main`) against `deployments/baseSepolia-84532.json`, with separate registrar, fund manager, authorizer, executor and approver wallets. An unsigned REVIEW payment was refused (`ApprovalsRequired`). After one approver signature it was authorized and 0.10 test USDC (100000 base units) was paid from the vault.

Settlement: [`0x4b751024…`](https://sepolia.basescan.org/tx/0x4b7510241c47373520d7bc1f390dbe82d542602c079bacc0ffd629b093f636c4), block 71388860, status success.

Not covered: the web app and API, the escrow hook, session keys (`Aegora7702Executor`) and the policy module. The vault and escrow on Base Sepolia are from `3b387e3`, not the `rc4` tag.

## Alternatives considered

- **Hardhat 3 only:** Solidity tests exist, but the fuzz and invariant tooling is less mature than Foundry's.
- **Hardhat + Foundry hybrid:** two test runners and two sources of truth for deployment. Rejected.
- **Keep V1 and patch:** cannot add multi-asset, approvals or hooks without rewriting most of the storage model. Rejected.

## Verification

Recorded **2026-12-10** on `aegora-contracts` branch `feat/protocol-v2`. The release candidate tag **`v2.0.0-rc3`** is commit `2a8ca1f`. Its `src/` and `artifacts-export/v2` are identical to rc2 (`7e63ce7`). Later commits are test-only (`f3815eb`), docs-only (`7c92e96`), and script and test changes (`2a8ca1f`). Open items **A**, **B**, **C**, **E**, **G**, and **H** are resolved in code. Contracts are unaudited. No Base Sepolia broadcast was performed.

Observed at `2a8ca1f` (HEAD, rc3): `forge build` exit **0**; `forge build --sizes`: every contract under EIP-170, largest **AegoraPaymentManager** at **10,676** bytes runtime (margin 13,900); `forge fmt --check` exit **0**; `FOUNDRY_PROFILE=ci forge test -vvv`: **204 passed**, 0 failed (rc2 had 201; `2a8ca1f` adds three deploy-guard tests); `forge snapshot --check` exit **0**; `node scripts/export-abis.mjs` then `git diff --exit-code artifacts-export/v2` exit **0**; Slither **0.11.0** `slither . --config-file slither.config.json --fail-medium` exit **0** (51 contracts, 95 detectors, **18** results, all Low or informational; High and Medium findings are suppressed inline with rationale in `slither-triage.md`).

### `forge --version`

```text
forge Version: 1.10.1
Commit SHA: 7c15a1dd0ca75f2b4d6d7961ac55aacbe5cf6378
Build Timestamp: 2026-11-26T18:58:16.215539000Z (1795719496)
Build Profile: build
```

### `FOUNDRY_PROFILE=ci forge test` (final summary line)

```text
Ran 14 test suites: 204 tests passed, 0 failed, 0 skipped (204 total tests)
```

### Slither (`slither . --config-file slither.config.json --fail-medium`)

Exit code: **0**

```text
INFO:Slither:. analyzed (51 contracts with 95 detectors), 18 result(s) found
```

### `.gas-snapshot` SHA-256

```text
Algorithm : SHA256
Hash      : AA34ADCA11135764633ECA7227248587FD4A71618997D586AD6D928391F06173
Path      : .gas-snapshot
```

### `artifacts-export/v2/manifest.json` SHA-256

```text
Algorithm : SHA256
Hash      : 5191B322E9725BD2D5DEC83B0066C44B6B3C556652F4651FFDD4573C36124117
Path      : artifacts-export/v2/manifest.json
```

### Anvil deploy + verify (`--rpc-url local`, chain **31337**, fresh chain)

Deploy (`forge script script/DeployProtocolV2.s.sol --rpc-url local --broadcast --start-fresh --non-interactive`): exit **0**.

```text
AegoraRegistry          0xAb14c27F277046eA3fbd174030616c2B11899E04
AegoraEvidenceRegistry  0x2fE091C77ffDD323a49baebdBe510be916300b89
AegoraPaymentManager    0xAaa788611421c4dB96634B6Fdff6266aadE62ce8
AegoraSpendVault        0xc45bb7c38eE2b3997bc854f7B676aB19f2EC9A74
AegoraEscrowHook        0x467D2d3BA679E48d54183fC4A64E89E8c18c672c
Aegora7702Executor      0x2CBA4CCE8501300F58275E1F8f0aD5f82230a068
AegoraPolicyModule      0xE364393edeF15117DD74F622255EDca6D16A0415
TimelockController      0x705c751258be0c761f76e2d1E83520E34b4bAf70
```

Verify (`MANIFEST_PATH=deployments/anvil-31337.json forge script script/VerifyDeployment.s.sol --rpc-url local`): exit **0**, `Script ran successfully`, no failure lines.

Backend cross-check (`aegora-backend`, `RUN_CHAIN_V2_INTEGRATION=1 npm run test:integration:v2`): **13/13 pass** at rc3 (`2a8ca1f`) on the fresh chain, after funding the local test accounts. rc2 (`7c92e96`) also passed 13/13 on the earlier chain.

### Other CI gates (same session)

| Command | Exit code |
| --- | ---: |
| `forge fmt --check` | 0 |
| `forge build --sizes` | 0 |
| `forge snapshot --check` | 0 |
| `node scripts/export-abis.mjs` + `git diff --exit-code artifacts-export/v2` | 0 |
