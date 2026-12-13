# Protocol V2 audit package (release candidate `v2.0.0-rc3`)

**Status: unaudited.** This package is the scope and evidence set for an external security review. It does not claim audit clearance. Do not deploy to mainnet, and do not broadcast to Base Sepolia until the gates in ADR-0014 and `aegora-contracts/docs/BASE_SEPOLIA_DEPLOY.md` are satisfied.

## 1. Release candidate

| Item | Value |
| --- | --- |
| Repository | `aegora-contracts` |
| Branch | `main` (merged from `feat/protocol-v2` via PR #2, merge commit `0098d1b`; branch deleted) |
| Tag | `v2.0.0-rc3` (annotated, local only until tagged on origin) |
| Commit | `2a8ca1f` (rc3). `src/` is identical to rc2 (`7e63ce7`). Commits after rc2 are `f3815eb` (tests), `7c92e96` (docs) and `2a8ca1f` (deploy-script guard and tests). None changes a file under `src/` or the ABI export. |
| Source tree | `src/`, `foundry.toml`, `remappings.txt` and `.gitattributes` as of `v2.0.0-rc2`, unchanged at rc3. `script/` as of `v2.0.0-rc3`. This supersedes the `rc1` source (`860c922`), which lacked ERC-1271 approvals, the vault TVL cap and the admin timelock. |
| Compiler | solc `0.8.28`, optimizer on, 200 runs, `via_ir = true` (`foundry.toml`) |
| Toolchain | Foundry `forge 1.10.1` (commit `7c15a1dd0ca75f2b4d6d7961ac55aacbe5cf6378`) |
| Dependencies | OpenZeppelin Contracts `v5.4.0` (`lib/openzeppelin-contracts`, tag `v5.4.0`); forge-std `v1.17.0` |
| Static analysis | Slither `0.11.0`, `slither . --config-file slither.config.json --fail-medium` |

Reproduce: `git checkout v2.0.0-rc3`, `git submodule update --init --recursive`, `forge build`, `FOUNDRY_PROFILE=ci forge test`.

## 2. In-scope contracts (primary)

SHA-256 is of the committed working-tree content (`.gitattributes` enforces LF).

| Path | Lines | SHA-256 |
| --- | ---: | --- |
| `src/AegoraRegistry.sol` | 259 | `40F7637E12B29F2790D331103EAC91CFA74CFCCB8F174FAEFE90BBCE2F54E1A7` |
| `src/AegoraEvidenceRegistry.sol` | 112 | `32654AAB9E99023B83E11408D2714A20157983BA59C2903FF5324555EC160965` |
| `src/AegoraPaymentManager.sol` | 396 | `9FE33BB1B55FAD9C158BC125C754ADD831DF3A010C170FF07408735C4E255880` |
| `src/AegoraSpendVault.sol` | 206 | `FD3352F90FB1A783EAFD78875496EC9DF10A61D55E9479A443241424622E72EF` |
| `src/hooks/AegoraEscrowHook.sol` | 203 | `06741761297A8B0DAF6D6B8EA944A7C50742486567A9D663B740215CD0AD34E6` |
| `src/accounts/Aegora7702Executor.sol` | 186 | `87FDDE022B36C92185C046C664A5B31C65D3886AEEC388B82C2E626239623293` |
| `src/modules/AegoraPolicyModule.sol` | 200 | `E1A4CED1D16C1E117355669637F3F927585F5927B07C53142C9EEBB4ECD49FD4` |
| `src/interfaces/IAegoraRegistry.sol` | 71 | `D7F1A79A0279B90A3103E1D17DACD8A4565DDCD89773D6651DE6EEC562550E1F` |
| `src/interfaces/IAegoraPaymentManager.sol` | 70 | `FA606BC66CA3B29C5B4C07118DD2B9203CFBEA82500E83F0769CF899EFB645DF` |
| `src/interfaces/IAegoraSpendVault.sol` | 15 | `6E272306416C3E3607CCDA2D1FE0F8E49DCF2B1AC741018562D1EA360D946A60` |
| `src/interfaces/IAegoraSettlementHook.sol` | 25 | `7ADFD6B6C44B13B526C15ECAF0DAA471F360342481186D723C214D4BFD475961` |

Total: 11 files, 1,743 non-blank lines.

**Secondary scope (deployment wiring):** `script/DeployProtocolV2.s.sol` (CREATE2 salts, role separation check, allowlists) and `script/VerifyDeployment.s.sol` (on-chain wiring checks). Review these for misconfiguration risk, not for on-chain logic.

**Out of scope:** `test/` (reference only; the tests are evidence, not the target), `script/mocks/` (test tokens), the backend and frontend repositories, V1 Hardhat artifacts, ERC-7579 account implementations (Safe, Kernel, Biconomy, Crossmint), the EIP-7702 signer tooling, off-chain approval services, and OpenZeppelin and forge-std themselves.

## 3. Contract map

- `AegoraRegistry`: governance state only (workspaces, agents, providers, policies, approvers, assets, hooks). No custody.
- `AegoraEvidenceRegistry`: single receipts and Merkle batch roots. No financial privileges.
- `AegoraPaymentManager`: EIP-712 `PaymentApproval` verification, strictly ascending m-of-n signers, `MAX_APPROVERS = 16`, `consume` callable only by `SETTLER_ROLE` (the vault). `authorizeWithApprovers` also accepts ERC-1271 smart-wallet approvers (rc2).
- `AegoraSpendVault`: multi-asset custody per agent, daily caps, local kill switch, the only settler. `nonReentrant` on `deposit`, `executePayment`, and `refundFromHook`.
- `AegoraEscrowHook`: optional escrow for deliverables. Only the vault calls `onSettled`. `SUBMITTED_GRACE_PERIOD = 7 days` lets stuck `Submitted` escrows be refunded.
- `Aegora7702Executor`: EIP-7702 delegated EOA with ERC-7201 storage, session keys, per-call and cumulative caps, epoch wipe, live Registry kill-switch.
- `AegoraPolicyModule`: ERC-7579 hook for smart accounts. Daily caps and hard limits, keyed by install epoch.

## 4. Roles

| Role | Holder (intended) | Cannot |
| --- | --- | --- |
| `DEFAULT_ADMIN_ROLE` | `TimelockController` (proposer and executor: governance multisig `ADMIN_ADDRESS`) | Never held by a runtime service key |
| `REGISTRAR_ROLE` | Chain-sync worker | Authorize payments or hold any other role |
| `AUTHORIZER_ROLE` | Payment authorizer key | Change registry limits or reactivate paused agents |
| `SETTLER_ROLE` | `AegoraSpendVault` only | Be an EOA |
| `EXECUTOR_ROLE` | Settlement signer | Authorize payments or change limits |
| `FUND_MANAGER_ROLE` | Workspace treasury | Be a backend service key |
| `PAUSER_ROLE` | Emergency responder | Be an operator or executor key |
| `EVIDENCE_ANCHOR_ROLE` | Evidence batcher | Move funds |
| `DISPUTE_RESOLVER_ROLE` | Escrow arbitration | Pull funds outside a `Disputed` escrow |

Deployment reverts if any two of the six operational addresses overlap (`RoleCollision`).

## 5. Flows

- **Payment:** agent deposits into the vault, the payment approval is verified (EIP-712, ascending signers, threshold) and stored as `Authorized`, the vault calls `executePayment`, which calls `consume` (re-checks live Registry state) and then transfers or routes to a hook. Above `autonomousLimitBaseUnits`, a valid approval set is required. Above `hardLimitBaseUnits`, the payment is rejected.
- **Escrow:** the hook takes funds via `onSettled`. The provider submits, the evaluator releases, or a dispute is resolved. Refunds return funds through `refundFromHook` (see residual B).
- **Session key (EOA):** the key calls `execute` on one target, limited to ERC-20 `transfer`/`approve` or a native value-only call (empty calldata), under per-call and cumulative caps and live Registry checks. The owner can wipe all keys by incrementing the epoch.
- **Smart account:** the policy module runs `preCheck` and `postCheck` around each execution, enforcing target allowlists, asset and amount limits, and daily caps.

## 6. Threat model

| Adversary | Capability | Protection | Where enforced | Residual |
| --- | --- | --- | --- | --- |
| Compromised agent key | Attempts spend | Daily cap, autonomous limit, approvals above the limit, kill switch | Vault, PaymentManager, Registry | None known |
| Compromised authorizer key | Signs authorizations | Hard limit, live policy and allowlist checks at `consume`, cannot settle directly | PaymentManager, Vault | Can authorize up to the hard limit within policy |
| Compromised authorizer or backend | Sets `requiresApproval = false` on a REVIEW payment under the autonomous limit | Caps at the hard limit; the authorizer cannot edit limits or approver sets | PaymentManager | **R:** the approval flag is backend-enforced (ADR-0014) |
| Compromised registrar | Edits registry state | Role separation; cannot authorize or move funds | Registry, deploy check | REGISTRAR can change per-agent limits, provider payouts and approver sets, and these are not timelocked. Asset and hook allowlists are `DEFAULT_ADMIN_ROLE` and sit behind the deploy-time `TimelockController` (2-day delay on Base Sepolia). A timelock on REGISTRAR writes is still recommended before mainnet. |
| Malicious or compromised hook | Calls `refundFromHook` | Refunds need an allowlisted hook or one that has settled through the vault | Vault | **B:** a de-listed hook that has settled can still credit balances up to what it transfers in |
| Malicious token | Fee-on-transfer, reentrant transfer, or drain | Measured balance deltas; `nonReentrant`; allowlisted assets for payouts | Vault, Escrow | Trust in allowlisted tokens is an operator decision |
| Anyone (no role) | Transfers tokens directly to `AegoraSpendVault`, pushing the raw balance past the per-asset cap | Cap checks the raw balance; no sweep; the admin can raise the cap through the timelock | SpendVault | **S:** deposits revert until the cap is raised. Griefing only: the donor loses the donated tokens. Accepted for testnet; must be fixed before mainnet (accounted-TVL tracking). |
| Replay across payments or chains | Reuses an approval | Per-payment status, `chainId` check, EIP-712 domain | PaymentManager | None known |
| Session-key abuse | Drains beyond intent | Per-call and cumulative native caps, token recipient binding, selector allowlist, registry checks | Executor | Owner-chosen caps |
| Account owner | Reconfigures its own module | Trust boundary: owner controls its account | Policy module | **C:** an owner can uninstall and reinstall to reset its own daily window; equivalent to raising the cap with `setDailyLimit` |
| Non-compliant account | Skips the hook | Not enforced on-chain | None | **D:** product claims must say "compliant ERC-7579 accounts" |

## 7. Safety invariants (AGENTS.md) and where they are evidenced

| # | Invariant | Evidence |
| --- | --- | --- |
| 1 | Policy decisions are deterministic | Pure checks in PaymentManager and Vault; no model input |
| 2 | BLOCK does not settle; REVIEW needs human authorization | Approval gate and `ApprovalsRequired` tests; invariant `invariant_approvalGateIntegrity` |
| 3 | Paused, revoked, expired and mismatched recipients fail closed | `consume` re-checks; `invariant_killSwitchFinality` |
| 4 | Exact policy version and evidence persisted | `Authorization` record, `AuthorizationConsumed` event |
| 5 | Integer base units | All amounts `uint256`; no floats |
| 6 | Atomic budget reservation | `_spent` updated before external calls; `invariant_dailySpendMatchesLedger` |
| 7 | Idempotent retries | `replay` invariant, `invariant_replayImpossible` |
| 8 | Server-side RBAC | Role checks on every privileged entry point |
| 9 | No raw signing keys | No private keys in the repository. The only 64-hex values are deployment transaction hashes in the committed V1 manifest `deployments/hardhat-31337.json`. Tests derive keys with `vm.addr`. |
| 10 | Policy hash does not enforce constraints by itself | Signer roles are separated; on-chain caps enforce the limits |

## 8. Decisions auditors should weigh

- **B (refund trust):** refunds accept allowlisted hooks or hooks that have ever settled through the vault. Refunds no longer check the asset allowlist (same as `withdraw`). Payouts still pass `consume`, `_checkLive`, and `isAssetAllowed`.
- **Reentrancy suppression:** Slither `reentrancy-benign` on the `_hookSettled` write in `executePayment` is suppressed with a written rationale (`slither-triage.md`).
- **Invariant runs use `fail_on_revert = false`:** reverts in handler calls do not fail the run. Coverage is tracked by ghost counters, which are printed per run.
- **Session cap rollback:** the cumulative native cap is incremented before the external call and rolled back on revert.
- **Approve exception:** with `enforceVaultOnly`, `approve(spendVault, x)` is allowed up to the hard limit and is not counted against the daily cap (plan gap 10).
- **Deposit hookData:** uses a balance snapshot (plan gap 1), which differs from the spec's `checkBalance=false`.
- **Timestamps:** `block.timestamp` is used for expiries and daily buckets. Code comments in `AegoraRegistry` justify why validator skew of seconds does not change pass or fail.
- **ERC-1271 approvers (rc2):** `authorizeWithApprovers` accepts contract signers through OpenZeppelin `SignatureChecker`. A contract approver must still be a registry-allowlisted workspace approver, and its signature rule is whatever that contract implements. Review the curated approver set and the threshold together.
- **Admin timelock (rc2):** `DEFAULT_ADMIN_ROLE` on each RBAC contract moves to a `TimelockController` (proposer and executor `ADMIN_ADDRESS`; minimum delay 2 days outside Anvil). Pauser and registrar actions are not timelocked, so the kill switch stays immediate.
- **Vault TVL cap (rc2):** `setAssetDepositCap` (`DEFAULT_ADMIN_ROLE`) caps the vault's total balance of an asset at deposit time. `0` disables the cap. The cap counts the raw balance, so direct transfers count toward it (residual **S**).
- **Deploy guard and timelock check (rc3):** `DeployProtocolV2` refuses any zero role address before it broadcasts. `VerifyDeployment` checks that the timelock holds `DEFAULT_ADMIN_ROLE` on all five core contracts. Neither change affects on-chain behavior. Not yet verified: the timelock's minimum delay and its proposer and executor holders, which the manifest does not record.

## 9. Evidence

| Check | Result on `2a8ca1f` (tag `v2.0.0-rc3`); `src/` and the ABI export are identical to rc2 |
| --- | --- |
| `forge fmt --check` | exit 0 |
| `forge build --sizes` | exit 0; every contract under EIP-170; largest `AegoraPaymentManager` 10,676 bytes runtime |
| `FOUNDRY_PROFILE=ci forge test` | 204 passed, 0 failed, 14 suites at `2a8ca1f` (fuzz 1,000 runs under `ci`) |
| Invariant suite | 7 invariants, 256 runs, depth 128, `fail_on_revert = false` |
| `forge snapshot --check` | exit 0 (`.gas-snapshot` SHA-256 `AA34ADCA11135764633ECA7227248587FD4A71618997D586AD6D928391F06173`) |
| ABI export | `node scripts/export-abis.mjs` produces no diff in `artifacts-export/v2`; `manifest.json` SHA-256 `5191B322E9725BD2D5DEC83B0066C44B6B3C556652F4651FFDD4573C36124117` |
| Slither 0.11.0 | exit 0; 51 contracts, 95 detectors, 18 results (12 Low timestamp, 6 informational), all triaged in `slither-triage.md` |
| Deploy and verify | Live Anvil deploy on a fresh chain (31337) and `VerifyDeployment` both exit 0 at rc3. Backend `protocol-v2.integration.spec.ts` 13/13 at rc3 (`2a8ca1f`) on the fresh chain, after funding the local test accounts. `test/integration/DeploymentVerification.t.sol` (8 tests) covers the same path in-process. No Base Sepolia broadcast. |

Known gaps in evidence: no external audit; no formal verification; the Base Sepolia runbook has not been executed.

## 10. Questions for auditors

1. Can a de-listed hook that has settled before credit balances beyond what it transfers in, or otherwise gain payout rights? (Residual B.)
2. Is the `_hookSettled` ordering safe under reentrancy through `consume` and `onSettled`, given `executePayment` is `nonReentrant`? (Slither suppression.)
3. Does the `PaymentApproval` digest cover every field that affects settlement, including `hook`, `hookDataHash` and `requestFingerprint`? Are `approvalRef` and `requiresApproval` correctly excluded?
4. Are the ascending-signer checks and `MAX_APPROVERS = 16` sound against duplicate signers, malleable signatures and threshold bypass?
5. Does the executor's ERC-7201 layout and epoch wipe hold under delegation, re-delegation and storage collisions?
6. Does the cumulative native cap hold under reentrancy from a payable target?
7. Does the policy module's epoch scheme leak limits or spend across accounts, or across install lifetimes beyond residual C?
8. Can the 7-day `SUBMITTED_GRACE_PERIOD` refund path double-pay with a release or dispute?
9. Is `authorizeWithApprovers` (ERC-1271 approvers, rc2) equivalent to the EOA `authorize` path for threshold, membership, ordering and replay?
10. Is a per-asset cap on the raw token balance acceptable, given that direct transfers count toward it (residual **S**)? Or should the cap track accounted deposits?

## 11. Remediation process

1. The auditor report is recorded in this folder as a dated file, with each finding's severity and status.
2. Fixes land on `feat/protocol-v2` as separate commits, each with a regression test. Mutation checks confirm the test fails without the fix.
3. A delta review covers only the changed lines, and the full gate set reruns.
4. A new tag (`v2.0.0-rc3`, and so on) replaces the candidate. ADR-0014 records the final tag.
5. Nothing merges or deploys without explicit human approval.

## 12. Auditor access

Auditors receive read access to the repository at the tag. No keys, RPC credentials or deployment artifacts are provided. Auditors do not need access to any network.
