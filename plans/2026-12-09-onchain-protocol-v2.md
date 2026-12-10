# On-Chain Protocol V2 (Sub-Project 1) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the single-asset Hardhat V1 prototype in `aegora-contracts` with a pure Foundry + Slither Protocol V2: seven non-upgradeable contracts that deploy deterministically to Anvil (31337) and Base Sepolia (84532), with fuzz, invariant, deployment-verification, ABI-export and Slither gates in CI.

**Architecture:** An acyclic modular composition. `AegoraRegistry` and `AegoraEvidenceRegistry` hold governance state only. `AegoraPaymentManager` binds authorizations, verifies `m-of-n` EIP-712 approvals and enforces replay locks. `AegoraSpendVault` holds multi-asset funds and is the only `SETTLER_ROLE` holder. `AegoraEscrowHook`, `Aegora7702Executor` and `AegoraPolicyModule` are optional enforcement surfaces that call into the same Registry and Vault. Contracts are deployed in dependency order with `new C{salt: ...}`, which routes through the canonical deterministic deployer.

**Tech Stack:** Solidity `^0.8.28`, OpenZeppelin Contracts `v5.4.0`, Foundry (`forge`, `anvil`, `cast`), Slither, Node 22 (ABI export only, no npm dependencies).

**Spec:** [2026-12-09-onchain-protocol-v2-design.md](../specs/2026-12-09-onchain-protocol-v2-design.md)

**Repositories and branches:** Contract work happens in `c:\Users\User\aegora-contracts` on branch `feat/protocol-v2`. The ADR (Task 1) and this plan live in `c:\Users\User\aegora-docs` on `main`. Nothing is pushed or merged without explicit user approval.

---

## Global Constraints

Copied from the spec (authoritative):
- Solidity `^0.8.28`; OpenZeppelin Contracts `^5.4.0` (this plan pins the tag `v5.4.0`).
- `foundry.toml`: `solc_version = "0.8.28"`, `optimizer = true`, `optimizer_runs = 200`, `via_ir = true`.
- Pure Foundry (`forge` / `anvil` / `cast`) plus Slither. Hardhat is removed in Task 19, only after the V2 suite is green.
- Integer base units for every money value. No floating-point arithmetic anywhere.
- No upgradeable proxies (UUPS, Transparent, Diamond).
- Every runtime contract stays under the EIP-170 limit of 24,576 bytes.
- Chain IDs: local Anvil `31337`, Base Sepolia `84532`.
- Asset allowlist: local `mUSDC` and `mEURC` mocks; Base Sepolia USDC `0x036CbD53842c5426634e7929541eC2318f3dCF7e`.
- The role matrix in spec §3 is authoritative. No address may hold two roles that spec §3 forbids together.
- CREATE2 salts: `keccak256("aegora.v2.<Name>")`.
- Gates: `forge fmt --check`, `forge build --sizes`, `FOUNDRY_PROFILE=ci forge test -vvv`, `forge snapshot --check`, Slither (no unresolved High or Medium findings), ABI export freshness.

From `aegora-contracts/AGENTS.md`:
- Prefer OpenZeppelin access and security primitives. Use explicit roles.
- Emit events for every meaningful state change.
- Test unauthorized calls, pause and revoke behavior, zero addresses and invalid transitions.
- Keep sensitive payloads off-chain. No upgrade proxies by default.
- Every interface change updates tests and the exported ABI and deployment metadata.

From the working agreement in `aegora-backend/AGENTS.md`:
- Never weaken tests, lints or CI to get a green result. Report exact command output; do not claim unobserved results.
- Never commit raw private keys, `.env` files or RPC secrets. Deployer keys come from the shell environment only.

Plan decisions (recorded in ADR-0014 in Task 1):
- Custom errors instead of revert strings. Every revert uses a named error.
- Constructors take `address admin` as the first argument and grant only `DEFAULT_ADMIN_ROLE`. Operational roles are granted by the deploy script, and the deployer renounces its admin role when it is not the final admin.
- Deployment uses Foundry's `new C{salt: s}(...)`, which goes through the canonical deterministic deployer `0x4e59b44847b379578588920cA78FbF26c0B4956C`. No custom `AegoraCreate2Deployer` contract. This keeps the audited contract count at seven.
- `foundry.toml` sets `bytecode_hash = "none"` and `cbor_metadata = false`. Metadata hashes can change bytecode between builds, which would change CREATE2 addresses.
- V2 ABI exports go to `artifacts-export/v2/`. The V1 files in `artifacts-export/` stay in place, because the backend references them (`README.md`, `src/infrastructure/blockchain/abi/README.md`, `chain.integration.spec.ts`, `docs/HARDHAT_EVIDENCE.md`). Those references are updated in Sub-Project 2.

## Resolved Spec Gaps

The spec leaves these points contradictory or underspecified. This plan resolves them. Implementers follow the plan. Task 1's ADR records each one.

1. **Vault funding from a smart account.** Spec §4.7 Path B caps every `approve` at `autonomousLimitBaseUnits`, which blocks the funding approval that Path A depends on. Resolution: `approve(spendVault, x)` requires `x <= hardLimitBaseUnits` and is not counted against the daily cap, because the approval itself moves no funds. `deposit(agentId, asset, x)` into the vault is the counted spend: it requires `x <= hardLimitBaseUnits`, counts against the account's daily cap, and is balance-checked in `postCheck`. Every other `approve` or `transfer` stays capped at `autonomousLimitBaseUnits`. Funds in the vault can only leave through a `PaymentManager` consumption, which is still gated by the EIP-712 approval rule.
2. **Session-key batching.** Spec §4.6 does not say whether session keys may batch. Resolution: session keys may call `execute` only. `executeBatch` is owner-only (`msg.sender == address(this)`).
3. **Escrow refund allowance.** The spec's `resolveDispute` refund path omits the allowance that `vault.refundFromHook` needs. Resolution: both refund paths (`resolveDispute` and `refundExpired`) call `IERC20(asset).forceApprove(vault, amount)` before `refundFromHook`.
4. **ERC-7579 execution type.** Spec §4.7 rejects batch and delegatecall but not try-mode. In try-mode a failing call is swallowed while the spend counter still increments. Resolution: `execType` must be `0x00` (default, revert on failure). Any other value reverts.
5. **`approvalRef` and `requiresApproval` are not signed.** The spec's `PAYMENT_APPROVAL_TYPEHASH` is locked and excludes both fields. Resolution: `approvalRef` is stored and emitted for audit but not signed. `requiresApproval` only adds gating, so a caller cannot use it to skip approvals above `autonomousLimitBaseUnits`.
6. **Provider lookup.** Providers are stored in a nested mapping `workspaceId => providerId => ProviderRecord`. `getProvider(bytes32 workspaceId, bytes32 providerId)` takes both IDs. There is no `computeProviderKey` function.
7. **Stuck submitted escrows.** An escrow that is `Submitted` and never released or disputed would lock funds forever. Resolution (decision for user review): `refundExpired` also accepts `Submitted` escrows once `block.timestamp > deadline + 7 days`. Disputed escrows are unaffected.
8. **Pause and revocation.** The spec makes `revoke` and the revocation transitions `whenNotPaused`, which would stop the kill switch from working during a pause. Resolution: revocation actions (`PaymentManager.revoke`, `Registry.setAgentStatus(..., Revoked)`, `Registry.setProviderStatus(..., Revoked)`, `Registry.revokePolicy`, `SpendVault.revokeAgent`) are never paused-gated. All other writes are paused-gated.
9. **Deployment manifest.** The spec's `deploymentTransactions` cannot be filled from inside a Foundry script. Resolution: the manifest records addresses, roles, allowlists and `deployedAt`. Transaction hashes live in Foundry's `broadcast/` logs and the manifest points there.
10. **`enforceVaultOnly` funding.** A literal reading of §4.7 would block all `approve` calls when `enforceVaultOnly` is true, making vault funding impossible. Resolution: when `enforceVaultOnly` is true, `approve(spendVault, x)` remains allowed up to `hardLimitBaseUnits` (uncounted); direct `transfer` and `approve` to any other spender revert `VaultOnlyEnforced`.
11. **Executor registry (fail-closed).** Spec §4.6 treated Registry as optional. Resolution: `Aegora7702Executor` requires a non-zero Registry address and enforces Registry agent-status and policy checks on every session call; `target == address(this)` is rejected; `transferFrom` cannot be configured as a session selector; token sessions require a non-zero recipient.

**Open / known (not resolved by implementation):**

- **A (spec decision):** No cumulative native-value cap for session keys. Options: add `maxCumulativeNativeValue` to session config, or document owner-only discipline.
- **B (policy decision):** A de-listed hook cannot refund open escrows through `refundFromHook` because `isHookAllowed` is checked at refund time. Options: never de-list a hook with open escrows, or track hooks that have settled payments and allow refunds from them.
- **C (known limitation):** `AegoraPolicyModule.onUninstall` does not clear daily limits or spend counters; reinstall inherits them.
- **D (known limitation):** The policy module binds only compliant ERC-7579 accounts that install the hook; non-compliant accounts can skip enforcement (product claims must say so).
- **E (known limitation):** The invariant handler's `revokeAgent` and `pauseAgent` are sticky, so many fuzzed calls revert after the first revoke; invariants still hold but coverage is lower than call counts suggest (fix with a second handler configuration).

---

## Target File Structure

```text
aegora-contracts/
  foundry.toml                      (new)
  remappings.txt                    (new)
  slither.config.json               (new)
  slither-triage.md                 (new)
  .gas-snapshot                     (generated, committed)
  .gitignore                        (modified)
  lib/openzeppelin-contracts/       (git submodule, v5.4.0)
  lib/forge-std/                    (git submodule)
  src/
    interfaces/IAegoraRegistry.sol
    interfaces/IAegoraPaymentManager.sol
    interfaces/IAegoraSpendVault.sol
    interfaces/IAegoraSettlementHook.sol
    AegoraRegistry.sol
    AegoraEvidenceRegistry.sol
    AegoraPaymentManager.sol
    AegoraSpendVault.sol
    hooks/AegoraEscrowHook.sol
    accounts/Aegora7702Executor.sol
    modules/AegoraPolicyModule.sol
  test/
    mocks/MockERC20.sol
    mocks/FeeOnTransferToken.sol
    mocks/MockSettlementHook.sol
    mocks/MockSmartAccount.sol
    helpers/AegoraTestBase.sol
    helpers/ProtocolFixture.sol
    unit/*.t.sol
    fuzz/AegoraFuzz.t.sol
    invariant/AegoraProtocolInvariant.t.sol
    invariant/handlers/AegoraHandler.sol
    integration/DeploymentVerification.t.sol
    integration/ContractSize.t.sol
  script/
    DeployProtocolV2.s.sol
    VerifyDeployment.s.sol
  scripts/
    export-abis.mjs                 (rewritten for Foundry output)
  artifacts-export/
    v2/                             (generated, committed; V1 files untouched)
  deployments/
    anvil-31337.json                (generated by deploy script)
    baseSepolia-84532.json          (generated only after human-approved broadcast)
  docs/BASE_SEPOLIA_DEPLOY.md       (runbook)
  .github/workflows/ci.yml          (replaced)
```

---

## Task 0: Install and verify the Foundry toolchain

**Files:** none (environment setup). The outcome is recorded in ADR-0014 during Task 1.

**Interfaces:**
- Produces: `forge`, `anvil`, `cast` on `PATH`, and the exact `forge` version string that Task 18 pins.

- [ ] **Step 1: Confirm the starting state**

Run in PowerShell:

```powershell
where.exe forge
where.exe anvil
where.exe cast
```

Expected: no output. On 2026-12-10 Foundry was not installed on this machine.

- [ ] **Step 2: Install Foundry**

Preferred on Windows: download the latest stable Windows build from `https://github.com/foundry-rs/foundry/releases`. Confirm the asset name on the release page, extract it, and add the folder to the user `PATH`.

Fallback if no native Windows build works: install WSL2 with Ubuntu, then inside WSL run `curl -L https://foundry.paradigm.xyz | bash` followed by `foundryup`. Run every later `forge`, `anvil` and `cast` command from inside WSL, in the repository mounted under `/mnt/c/...`.

Record the chosen install method. Do not assume either path works until Step 3 passes.

- [ ] **Step 3: Verify the binaries**

```powershell
forge --version
anvil --version
cast --version
```

Expected: three version lines. Note the `forge` version string. Task 18 pins CI to it.

- [ ] **Step 4: Smoke-test the toolchain**

```powershell
forge init --no-git --no-commit C:\Users\User\foundry-smoke
cd C:\Users\User\foundry-smoke
forge test
cd C:\Users\User
Remove-Item -Recurse -Force C:\Users\User\foundry-smoke
```

Expected: the default counter test passes (`Suite result: ok`).

- [ ] **Step 5: Verify the local node**

In a separate terminal:

```powershell
anvil --port 8545
```

Then:

```powershell
cast chain-id --rpc-url http://127.0.0.1:8545
```

Expected: `31337`. Stop anvil with Ctrl+C when done.

---

## Task 1: Record ADR-0014 in aegora-docs

**Files:**
- Create: `c:\Users\User\aegora-docs\adr\0014-onchain-protocol-v2.md`

**Interfaces:**
- Produces: the accepted-decision record that later tasks cite. The spec references this path.

- [ ] **Step 1: Read the ADR format**

Read `c:\Users\User\aegora-docs\adr\0011-sync-lifecycle-to-registry.md` and match its header and section layout.

- [ ] **Step 2: Write the ADR**

Create `c:\Users\User\aegora-docs\adr\0014-onchain-protocol-v2.md` with this content:

```markdown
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
4. **Resolved spec gaps:** see the plan's "Resolved Spec Gaps" section, items 1–9.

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
```

- [ ] **Step 3: Commit (docs repo only, staging only this file)**

The docs repo has pre-existing uncommitted changes (`adr/0013-workspace-invite-email-via-ses.md`, `engineering/INVITE_EMAIL_MAILGUN.md`, and the deleted `engineering/INVITE_EMAIL_SES.md`). Do not stage them.

```powershell
git -C c:\Users\User\aegora-docs add adr/0014-onchain-protocol-v2.md
git -C c:\Users\User\aegora-docs commit -m "docs: add ADR-0014 for on-chain protocol V2"
git -C c:\Users\User\aegora-docs status --short
```

Expected: the commit succeeds. The status output still lists the three pre-existing files and nothing new.

---

## Task 2: Scaffold the Foundry project

**Files:**
- Create: `foundry.toml`, `remappings.txt`
- Modify: `.gitignore`
- Generated: `.gitmodules`, `lib/openzeppelin-contracts`, `lib/forge-std`

**Interfaces:**
- Produces: a buildable Foundry project. Later tasks import `@openzeppelin/contracts/...` and `forge-std/...`.

- [ ] **Step 1: Create a feature branch**

```powershell
git -C c:\Users\User\aegora-contracts checkout -b feat/protocol-v2
git -C c:\Users\User\aegora-contracts status --short
```

Expected: branch switched; status clean.

- [ ] **Step 2: Write `foundry.toml`**

Create `c:\Users\User\aegora-contracts\foundry.toml`:

```toml
[profile.default]
src = "src"
test = "test"
script = "script"
out = "out"
libs = ["lib"]
solc_version = "0.8.28"
optimizer = true
optimizer_runs = 200
via_ir = true
bytecode_hash = "none"
cbor_metadata = false
fs_permissions = [{ access = "read-write", path = "./deployments" }]

[fuzz]
runs = 256
seed = "0x1"

[invariant]
runs = 256
depth = 128
fail_on_revert = false

[rpc_endpoints]
local = "http://127.0.0.1:8545"
base_sepolia = "${BASE_SEPOLIA_RPC_URL}"

[etherscan]
base_sepolia = { key = "${BASESCAN_API_KEY}", url = "https://api-sepolia.basescan.org/api" }

[profile.ci.fuzz]
runs = 1000
seed = "0x1"

[profile.ci.invariant]
runs = 256
depth = 128
fail_on_revert = false
```

- [ ] **Step 3: Install pinned dependencies**

```powershell
cd c:\Users\User\aegora-contracts
forge install OpenZeppelin/openzeppelin-contracts@v5.4.0 --no-commit
forge install foundry-rs/forge-std --no-commit
```

Expected: `lib/openzeppelin-contracts` and `lib/forge-std` exist and `.gitmodules` lists both.

- [ ] **Step 4: Verify the ERC-7579 interfaces**

OpenZeppelin v5.4.0 provides ERC-7579 interfaces in a draft file. Confirm the path before writing any code that imports it:

```powershell
Select-String -Path lib\openzeppelin-contracts\contracts\interfaces\draft-IERC7579.sol -Pattern "interface IERC7579Hook|interface IERC7579Module|MODULE_TYPE_HOOK"
```

Expected: matches for `IERC7579Hook`, `IERC7579Module` and `MODULE_TYPE_HOOK`. If the file is missing, or the interfaces are not there, create `src/interfaces/IERC7579.sol` with the ERC-7579 signatures, and record the reason in the ADR. Task 12 uses whichever source exists.

- [ ] **Step 5: Write `remappings.txt`**

```text
@openzeppelin/contracts/=lib/openzeppelin-contracts/contracts/
forge-std/=lib/forge-std/src/
```

- [ ] **Step 6: Extend `.gitignore`**

Append these lines to `c:\Users\User\aegora-contracts\.gitignore`:

```text
# Foundry
out/
cache/
broadcast/*/31337/
.env
```

- [ ] **Step 7: Verify the empty build**

```powershell
forge build
```

Expected: exit code 0.

- [ ] **Step 8: Commit**

```powershell
git add foundry.toml remappings.txt .gitignore .gitmodules lib
git commit -m "chore: scaffold Foundry project with OpenZeppelin v5.4.0 and forge-std"
```

---

## Task 3: Shared interfaces, mocks and test base

**Files:**
- Create: `src/interfaces/IAegoraRegistry.sol`, `src/interfaces/IAegoraPaymentManager.sol`, `src/interfaces/IAegoraSpendVault.sol`, `src/interfaces/IAegoraSettlementHook.sol`
- Create: `test/mocks/MockERC20.sol`, `test/mocks/FeeOnTransferToken.sol`, `test/mocks/MockSettlementHook.sol`
- Create: `test/helpers/AegoraTestBase.sol`
- Test: `test/unit/MockTokens.t.sol`

**Interfaces:**
- Consumes: Task 2 remappings.
- Produces: the types every later contract imports. Names below are the contract-wide contract. Later tasks must use these exact names.

- [ ] **Step 1: Write the Registry interface**

Create `src/interfaces/IAegoraRegistry.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

interface IAegoraRegistry {
    enum EntityStatus {
        None,
        Active,
        Paused,
        Revoked
    }

    struct AgentRecord {
        bytes32 workspaceId;
        EntityStatus status;
        bytes32 metadataHash;
    }

    struct AgentAssetLimit {
        uint256 hardLimitBaseUnits;
        uint256 autonomousLimitBaseUnits;
        bool configured;
    }

    struct ProviderRecord {
        bytes32 workspaceId;
        EntityStatus status;
        address payTo;
        bytes32 metadataHash;
    }

    struct PolicyAnchor {
        bytes32 workspaceId;
        bytes32 policyHash;
        uint64 version;
        bool exists;
        uint64 expiresAt;
        bool revoked;
    }

    function getAgent(bytes32 agentId) external view returns (AgentRecord memory);
    function getAgentAssetLimit(bytes32 agentId, address asset) external view returns (AgentAssetLimit memory);
    function getProvider(bytes32 workspaceId, bytes32 providerId) external view returns (ProviderRecord memory);
    function getPolicy(bytes32 agentId) external view returns (PolicyAnchor memory);
    function isPolicyActive(bytes32 agentId) external view returns (bool);
    function isAssetAllowed(address asset) external view returns (bool);
    function isHookAllowed(address hook) external view returns (bool);
    function isWorkspaceApprover(bytes32 workspaceId, address approver) external view returns (bool);
    function getWorkspaceApprovalThreshold(bytes32 workspaceId) external view returns (uint8);
}
```

- [ ] **Step 2: Write the PaymentManager interface**

Create `src/interfaces/IAegoraPaymentManager.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

interface IAegoraPaymentManager {
    enum AuthStatus {
        None,
        Authorized,
        Consumed,
        Revoked
    }

    struct AuthorizationParams {
        bytes32 paymentId;
        bytes32 workspaceId;
        bytes32 agentId;
        bytes32 providerId;
        address payTo;
        address asset;
        uint256 amountBaseUnits;
        bytes32 policyHash;
        uint64 policyVersion;
        bytes32 requestFingerprint;
        bytes32 approvalRef;
        address hook;
        bytes32 hookDataHash;
        uint64 expiresAt;
        bool requiresApproval;
    }

    struct Authorization {
        AuthStatus status;
        bytes32 workspaceId;
        bytes32 agentId;
        bytes32 providerId;
        address payTo;
        address asset;
        uint256 amountBaseUnits;
        bytes32 policyHash;
        uint64 policyVersion;
        bytes32 requestFingerprint;
        bytes32 approvalRef;
        address hook;
        bytes32 hookDataHash;
        uint64 expiresAt;
        uint256 chainId;
        uint8 approverCount;
        uint64 consumedAt;
    }

    function consume(
        bytes32 paymentId,
        bytes32 agentId,
        address payTo,
        address asset,
        uint256 amountBaseUnits,
        address hook,
        bytes32 hookDataHash
    ) external;
}
```

- [ ] **Step 3: Write the SpendVault and hook interfaces**

Create `src/interfaces/IAegoraSpendVault.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

interface IAegoraSpendVault {
    function refundFromHook(bytes32 agentId, address asset, uint256 amount) external;
}
```

Create `src/interfaces/IAegoraSettlementHook.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

interface IAegoraSettlementHook {
    function onSettled(
        bytes32 paymentId,
        bytes32 workspaceId,
        bytes32 agentId,
        address payTo,
        address asset,
        uint256 amount,
        bytes calldata hookData
    ) external;
}
```

- [ ] **Step 4: Write the mocks**

Create `test/mocks/MockERC20.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {ERC20} from "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract MockERC20 is ERC20 {
    uint8 private immutable _decimals;

    constructor(string memory name_, string memory symbol_, uint8 decimals_) ERC20(name_, symbol_) {
        _decimals = decimals_;
    }

    function decimals() public view override returns (uint8) {
        return _decimals;
    }

    function mint(address to, uint256 amount) external {
        _mint(to, amount);
    }
}
```

Create `test/mocks/FeeOnTransferToken.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {ERC20} from "@openzeppelin/contracts/token/ERC20/ERC20.sol";

/// @dev Burns `feeBaseUnits` from every transfer that moves value. Used to prove balance-delta accounting.
contract FeeOnTransferToken is ERC20 {
    uint256 public immutable feeBaseUnits;

    constructor(uint256 fee_) ERC20("FeeOnTransfer", "FOT") {
        feeBaseUnits = fee_;
    }

    function mint(address to, uint256 amount) external {
        _mint(to, amount);
    }

    function _update(address from, address to, uint256 value) internal override {
        if (from != address(0) && to != address(0) && value > feeBaseUnits) {
            super._update(from, address(0), feeBaseUnits);
            super._update(from, to, value - feeBaseUnits);
        } else {
            super._update(from, to, value);
        }
    }
}
```

Create `test/mocks/MockSettlementHook.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {IAegoraSettlementHook} from "../../src/interfaces/IAegoraSettlementHook.sol";

/// @dev Records every onSettled call. Used to assert the vault's hook routing and the received amount.
contract MockSettlementHook is IAegoraSettlementHook {
    struct Call {
        bytes32 paymentId;
        bytes32 workspaceId;
        bytes32 agentId;
        address payTo;
        address asset;
        uint256 amount;
        bytes hookData;
    }

    Call[] public calls;

    function onSettled(
        bytes32 paymentId,
        bytes32 workspaceId,
        bytes32 agentId,
        address payTo,
        address asset,
        uint256 amount,
        bytes calldata hookData
    ) external override {
        calls.push(Call(paymentId, workspaceId, agentId, payTo, asset, amount, hookData));
    }

    function callCount() external view returns (uint256) {
        return calls.length;
    }
}
```

- [ ] **Step 5: Write the test base**

Create `test/helpers/AegoraTestBase.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {Test} from "forge-std/Test.sol";

abstract contract AegoraTestBase is Test {
    bytes32 internal constant WORKSPACE = keccak256("workspace:acme");
    bytes32 internal constant OTHER_WORKSPACE = keccak256("workspace:globex");
    bytes32 internal constant AGENT = keccak256("agent:buyer-1");
    bytes32 internal constant PROVIDER = keccak256("provider:api-x");
    bytes32 internal constant POLICY_HASH = keccak256("policy:v1");

    uint256 internal constant APPROVER_A_KEY = 0xA11CE;
    uint256 internal constant APPROVER_B_KEY = 0xB0B;
    uint256 internal constant APPROVER_C_KEY = 0xC0DE;

    address internal admin = makeAddr("admin");
    address internal registrar = makeAddr("registrar");
    address internal authorizer = makeAddr("authorizer");
    address internal settler = makeAddr("settler");
    address internal executor = makeAddr("executor");
    address internal fundManager = makeAddr("fundManager");
    address internal pauser = makeAddr("pauser");
    address internal evidenceAnchor = makeAddr("evidenceAnchor");
    address internal disputeResolver = makeAddr("disputeResolver");
    address internal payTo = makeAddr("payTo");
    address internal stranger = makeAddr("stranger");

    /// @dev Signs `digest` with each key and returns signatures sorted by ascending signer address.
    function _sortedApprovals(uint256[] memory keys, bytes32 digest) internal returns (bytes[] memory raw) {
        uint256 n = keys.length;
        address[] memory addrs = new address[](n);
        raw = new bytes[](n);
        for (uint256 i; i < n; ++i) {
            addrs[i] = vm.addr(keys[i]);
            (uint8 v, bytes32 r, bytes32 s) = vm.sign(keys[i], digest);
            raw[i] = abi.encodePacked(r, s, v);
        }
        for (uint256 i = 1; i < n; ++i) {
            uint256 j = i;
            while (j > 0 && addrs[j - 1] > addrs[j]) {
                (addrs[j - 1], addrs[j]) = (addrs[j], addrs[j - 1]);
                (raw[j - 1], raw[j]) = (raw[j], raw[j - 1]);
                --j;
            }
        }
    }
}
```

- [ ] **Step 6: Write a smoke test for the mocks**

Create `test/unit/MockTokens.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {Test} from "forge-std/Test.sol";
import {MockERC20} from "../mocks/MockERC20.sol";
import {FeeOnTransferToken} from "../mocks/FeeOnTransferToken.sol";

contract MockTokensTest is Test {
    function test_mockUsdcHasSixDecimals() public {
        MockERC20 usdc = new MockERC20("Mock USDC", "mUSDC", 6);
        assertEq(usdc.decimals(), 6);
    }

    function test_feeOnTransferReducesReceivedAmount() public {
        address alice = makeAddr("alice");
        address bob = makeAddr("bob");
        FeeOnTransferToken fot = new FeeOnTransferToken(10);
        fot.mint(alice, 1_000);
        vm.prank(alice);
        fot.transfer(bob, 100);
        assertEq(fot.balanceOf(bob), 90);
    }
}
```

- [ ] **Step 7: Run tests**

```powershell
forge test --match-contract MockTokensTest -vv
```

Expected: `2 passed`.

- [ ] **Step 8: Build and commit**

```powershell
forge build
git add src/interfaces test/mocks test/helpers test/unit/MockTokens.t.sol
git commit -m "feat(v2): add shared interfaces, mocks and test base"
```

**Interfaces produced (names later tasks depend on):**
- `IAegoraRegistry`: `EntityStatus {None, Active, Paused, Revoked}`, `AgentRecord`, `AgentAssetLimit`, `ProviderRecord`, `PolicyAnchor`, and the view functions listed in Step 1.
- `IAegoraPaymentManager`: `AuthStatus`, `AuthorizationParams` (15 fields, in declaration order), `Authorization`, and `consume(...)`.
- `IAegoraSpendVault.refundFromHook(bytes32, address, uint256)`.
- `IAegoraSettlementHook.onSettled(bytes32, bytes32, bytes32, address, address, uint256, bytes)`.
- `AegoraTestBase` constants: `WORKSPACE`, `OTHER_WORKSPACE`, `AGENT`, `PROVIDER`, `POLICY_HASH`, `APPROVER_A_KEY` (0xA11CE), `APPROVER_B_KEY` (0xB0B), `APPROVER_C_KEY` (0xC0DE). Actors: `admin`, `registrar`, `authorizer`, `settler`, `executor`, `fundManager`, `pauser`, `evidenceAnchor`, `disputeResolver`, `payTo`, `stranger`.
- `_sortedApprovals(uint256[] keys, bytes32 digest) returns (bytes[])`.

---

## Task 4: AegoraRegistry — allowlists, agents and limits

**Files:**
- Create: `src/AegoraRegistry.sol`
- Test: `test/unit/AegoraRegistry.t.sol`

**Interfaces:**
- Consumes: `IAegoraRegistry` (Task 3).
- Produces (consumed by Tasks 5–13):
  - `constructor(address admin)`
  - Roles: `REGISTRAR_ROLE`, `PAUSER_ROLE`
  - `setAssetAllowed(address asset, bool allowed)` (`DEFAULT_ADMIN_ROLE`)
  - `setHookAllowed(address hook, bool allowed)` (`DEFAULT_ADMIN_ROLE`)
  - `registerAgent(bytes32 workspaceId, bytes32 agentId, bytes32 metadataHash)` (`REGISTRAR_ROLE`, `whenNotPaused`)
  - `setAgentStatus(bytes32 agentId, EntityStatus status)` (`REGISTRAR_ROLE`; `Revoked` target is not paused-gated per gap 8)
  - `setAgentAssetLimits(bytes32 agentId, address asset, uint256 hardLimitBaseUnits, uint256 autonomousLimitBaseUnits)` (`REGISTRAR_ROLE`, `whenNotPaused`)
  - `pause()` / `unpause()` (`PAUSER_ROLE`)
  - Views: `getAgent`, `getAgentAssetLimit`, `isAssetAllowed`, `isHookAllowed`
  - Errors: `ZeroAddress()`, `ZeroId()`, `UnknownAgent(bytes32)`, `AgentAlreadyRegistered(bytes32)`, `AgentRevokedTerminal(bytes32)`, `InvalidStatusTransition(IAegoraRegistry.EntityStatus from, IAegoraRegistry.EntityStatus to)`, `AssetNotAllowed(address)`, `AutonomousAboveHardLimit(uint256 autonomous, uint256 hard)`

- [ ] **Step 1: Write the failing tests**

Create `test/unit/AegoraRegistry.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {AegoraTestBase} from "../helpers/AegoraTestBase.sol";
import {AegoraRegistry} from "../../src/AegoraRegistry.sol";
import {IAegoraRegistry} from "../../src/interfaces/IAegoraRegistry.sol";
import {MockERC20} from "../mocks/MockERC20.sol";

contract AegoraRegistryAgentsTest is AegoraTestBase {
    AegoraRegistry internal registry;
    MockERC20 internal usdc;

    function setUp() public {
        registry = new AegoraRegistry(admin);
        usdc = new MockERC20("Mock USDC", "mUSDC", 6);
        vm.startPrank(admin);
        registry.grantRole(registry.REGISTRAR_ROLE(), registrar);
        registry.grantRole(registry.PAUSER_ROLE(), pauser);
        registry.setAssetAllowed(address(usdc), true);
        vm.stopPrank();
    }

    function test_registerAgent_setsActiveAndWorkspace() public {
        vm.prank(registrar);
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));
        IAegoraRegistry.AgentRecord memory a = registry.getAgent(AGENT);
        assertEq(a.workspaceId, WORKSPACE);
        assertEq(uint8(a.status), uint8(IAegoraRegistry.EntityStatus.Active));
    }

    function test_registerAgent_revertsOnZeroWorkspace() public {
        vm.prank(registrar);
        vm.expectRevert(AegoraRegistry.ZeroId.selector);
        registry.registerAgent(bytes32(0), AGENT, keccak256("meta"));
    }

    function test_registerAgent_revertsOnDuplicate() public {
        vm.startPrank(registrar);
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));
        vm.expectRevert(abi.encodeWithSelector(AegoraRegistry.AgentAlreadyRegistered.selector, AGENT));
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));
        vm.stopPrank();
    }

    function test_registerAgent_revertsWithoutRegistrarRole() public {
        vm.prank(stranger);
        vm.expectRevert();
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));
    }

    function test_revokedIsTerminal() public {
        vm.startPrank(registrar);
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));
        registry.setAgentStatus(AGENT, IAegoraRegistry.EntityStatus.Revoked);
        vm.expectRevert(abi.encodeWithSelector(AegoraRegistry.AgentRevokedTerminal.selector, AGENT));
        registry.setAgentStatus(AGENT, IAegoraRegistry.EntityStatus.Active);
        vm.stopPrank();
    }

    function test_setAgentAssetLimits_rejectsAutonomousAboveHard() public {
        vm.startPrank(registrar);
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));
        vm.expectRevert(abi.encodeWithSelector(AegoraRegistry.AutonomousAboveHardLimit.selector, 2, 1));
        registry.setAgentAssetLimits(AGENT, address(usdc), 1, 2);
        vm.stopPrank();
    }

    function test_setAgentAssetLimits_requiresAllowedAsset() public {
        MockERC20 other = new MockERC20("Other", "OTH", 18);
        vm.startPrank(registrar);
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));
        vm.expectRevert(abi.encodeWithSelector(AegoraRegistry.AssetNotAllowed.selector, address(other)));
        registry.setAgentAssetLimits(AGENT, address(other), 10, 1);
        vm.stopPrank();
    }

    function test_pause_blocksRegistrarWritesButNotRevocation() public {
        vm.prank(registrar);
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));
        vm.prank(pauser);
        registry.pause();

        vm.prank(registrar);
        vm.expectRevert();
        registry.setAgentAssetLimits(AGENT, address(usdc), 10, 1);

        vm.prank(registrar);
        registry.setAgentStatus(AGENT, IAegoraRegistry.EntityStatus.Revoked);
        assertEq(uint8(registry.getAgent(AGENT).status), uint8(IAegoraRegistry.EntityStatus.Revoked));
    }

    function test_setAssetAllowed_rejectsZeroAddress() public {
        vm.prank(admin);
        vm.expectRevert(AegoraRegistry.ZeroAddress.selector);
        registry.setAssetAllowed(address(0), true);
    }

    function test_allowlists_areAdminOnly() public {
        vm.prank(stranger);
        vm.expectRevert();
        registry.setHookAllowed(makeAddr("hook"), true);
    }
}
```

- [ ] **Step 2: Run the tests to confirm they fail**

```powershell
forge test --match-contract AegoraRegistryAgentsTest
```

Expected: compile failure, because `src/AegoraRegistry.sol` does not exist yet.

- [ ] **Step 3: Implement the agent, limit and allowlist logic**

Create `src/AegoraRegistry.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {AccessControl} from "@openzeppelin/contracts/access/AccessControl.sol";
import {Pausable} from "@openzeppelin/contracts/utils/Pausable.sol";
import {IAegoraRegistry} from "./interfaces/IAegoraRegistry.sol";

/// @notice Governance state: workspace-scoped agents, providers, policies, limits, approvers, allowlists.
/// @dev Holds no funds and makes no external calls (spec §4.1).
contract AegoraRegistry is AccessControl, Pausable, IAegoraRegistry {
    bytes32 public constant REGISTRAR_ROLE = keccak256("REGISTRAR_ROLE");
    bytes32 public constant PAUSER_ROLE = keccak256("PAUSER_ROLE");

    error ZeroAddress();
    error ZeroId();
    error UnknownAgent(bytes32 agentId);
    error AgentAlreadyRegistered(bytes32 agentId);
    error AgentRevokedTerminal(bytes32 agentId);
    error InvalidStatusTransition(EntityStatus from, EntityStatus to);
    error AssetNotAllowed(address asset);
    error AutonomousAboveHardLimit(uint256 autonomous, uint256 hard);

    event AssetAllowlistUpdated(address indexed asset, bool allowed);
    event HookAllowlistUpdated(address indexed hook, bool allowed);
    event AgentRegistered(bytes32 indexed agentId, bytes32 indexed workspaceId, bytes32 metadataHash);
    event AgentStatusChanged(bytes32 indexed agentId, EntityStatus from, EntityStatus to);
    event AgentAssetLimitsSet(bytes32 indexed agentId, address indexed asset, uint256 hardLimit, uint256 autonomousLimit);

    mapping(bytes32 agentId => AgentRecord) private _agents;
    mapping(bytes32 agentId => mapping(address asset => AgentAssetLimit)) private _limits;
    mapping(address asset => bool) private _allowedAssets;
    mapping(address hook => bool) private _allowedHooks;

    constructor(address admin) {
        if (admin == address(0)) revert ZeroAddress();
        _grantRole(DEFAULT_ADMIN_ROLE, admin);
    }

    function pause() external onlyRole(PAUSER_ROLE) {
        _pause();
    }

    function unpause() external onlyRole(PAUSER_ROLE) {
        _unpause();
    }

    // ---------------------------------------------------------------- allowlists

    function setAssetAllowed(address asset, bool allowed) external onlyRole(DEFAULT_ADMIN_ROLE) {
        if (asset == address(0)) revert ZeroAddress();
        _allowedAssets[asset] = allowed;
        emit AssetAllowlistUpdated(asset, allowed);
    }

    function setHookAllowed(address hook, bool allowed) external onlyRole(DEFAULT_ADMIN_ROLE) {
        if (hook == address(0)) revert ZeroAddress();
        _allowedHooks[hook] = allowed;
        emit HookAllowlistUpdated(hook, allowed);
    }

    // ---------------------------------------------------------------- agents

    function registerAgent(bytes32 workspaceId, bytes32 agentId, bytes32 metadataHash)
        external
        onlyRole(REGISTRAR_ROLE)
        whenNotPaused
    {
        if (workspaceId == bytes32(0) || agentId == bytes32(0)) revert ZeroId();
        if (_agents[agentId].status != EntityStatus.None) revert AgentAlreadyRegistered(agentId);
        _agents[agentId] = AgentRecord({workspaceId: workspaceId, status: EntityStatus.Active, metadataHash: metadataHash});
        emit AgentRegistered(agentId, workspaceId, metadataHash);
    }

    /// @dev Revocation is never paused-gated so the kill switch works during an incident (gap 8).
    function setAgentStatus(bytes32 agentId, EntityStatus next) external onlyRole(REGISTRAR_ROLE) {
        AgentRecord storage a = _agents[agentId];
        EntityStatus prev = a.status;
        if (prev == EntityStatus.None) revert UnknownAgent(agentId);
        if (prev == EntityStatus.Revoked) revert AgentRevokedTerminal(agentId);
        if (next == EntityStatus.None || next == prev) revert InvalidStatusTransition(prev, next);
        if (next != EntityStatus.Revoked && paused()) revert EnforcedPause();
        a.status = next;
        emit AgentStatusChanged(agentId, prev, next);
    }

    function setAgentAssetLimits(
        bytes32 agentId,
        address asset,
        uint256 hardLimitBaseUnits,
        uint256 autonomousLimitBaseUnits
    ) external onlyRole(REGISTRAR_ROLE) whenNotPaused {
        AgentRecord storage a = _agents[agentId];
        if (a.status == EntityStatus.None) revert UnknownAgent(agentId);
        if (a.status == EntityStatus.Revoked) revert AgentRevokedTerminal(agentId);
        if (!_allowedAssets[asset]) revert AssetNotAllowed(asset);
        if (autonomousLimitBaseUnits > hardLimitBaseUnits) {
            revert AutonomousAboveHardLimit(autonomousLimitBaseUnits, hardLimitBaseUnits);
        }
        _limits[agentId][asset] = AgentAssetLimit({
            hardLimitBaseUnits: hardLimitBaseUnits,
            autonomousLimitBaseUnits: autonomousLimitBaseUnits,
            configured: true
        });
        emit AgentAssetLimitsSet(agentId, asset, hardLimitBaseUnits, autonomousLimitBaseUnits);
    }

    // ---------------------------------------------------------------- views

    function getAgent(bytes32 agentId) external view returns (AgentRecord memory) {
        return _agents[agentId];
    }

    function getAgentAssetLimit(bytes32 agentId, address asset) external view returns (AgentAssetLimit memory) {
        return _limits[agentId][asset];
    }

    function isAssetAllowed(address asset) external view returns (bool) {
        return _allowedAssets[asset];
    }

    function isHookAllowed(address hook) external view returns (bool) {
        return _allowedHooks[hook];
    }

    // Stubs for the remaining IAegoraRegistry functions are filled in by Task 5.
}
```

Note: `EnforcedPause()` is the OpenZeppelin `Pausable` error. The interface functions not yet implemented (`getProvider`, `getPolicy`, `isPolicyActive`, `isWorkspaceApprover`, `getWorkspaceApprovalThreshold`) make the contract abstract until Task 5. For Task 4, mark the contract `abstract`: change the declaration to `abstract contract AegoraRegistry ...` and `new AegoraRegistry(admin)` will not compile. To keep the test runnable, Task 4 adds temporary no-op implementations that Task 5 replaces. Add these to the bottom of the contract:

```solidity
    function getProvider(bytes32, bytes32) external pure returns (ProviderRecord memory p) {
        return p;
    }

    function getPolicy(bytes32) external pure returns (PolicyAnchor memory p) {
        return p;
    }

    function isPolicyActive(bytes32) external pure returns (bool) {
        return false;
    }

    function isWorkspaceApprover(bytes32, address) external pure returns (bool) {
        return false;
    }

    function getWorkspaceApprovalThreshold(bytes32) external pure returns (uint8) {
        return 0;
    }
```

Task 5 replaces these five stubs with real storage-backed implementations and adds the provider, policy and approver functions. Do not leave the stubs in place after Task 5.

- [ ] **Step 4: Run the tests to confirm they pass**

```powershell
forge test --match-contract AegoraRegistryAgentsTest -vv
```

Expected: `9 passed`.

- [ ] **Step 5: Commit**

```powershell
git add src/AegoraRegistry.sol test/unit/AegoraRegistry.t.sol
git commit -m "feat(v2): AegoraRegistry agents, limits and allowlists"
```

---

## Task 5: AegoraRegistry — providers, policies and workspace approvers

**Files:**
- Modify: `src/AegoraRegistry.sol` (replace the five Task 4 stubs)
- Modify: `test/unit/AegoraRegistry.t.sol` (append a second contract)

**Interfaces:**
- Consumes: Task 4 contract.
- Produces (consumed by Tasks 7, 9, 10, 11, 12):
  - `registerProvider(bytes32 workspaceId, bytes32 providerId, address payTo, bytes32 metadataHash)` (`REGISTRAR_ROLE`, `whenNotPaused`)
  - `setProviderStatus(bytes32 workspaceId, bytes32 providerId, EntityStatus status)` (`REGISTRAR_ROLE`; revocation not paused-gated)
  - `setProviderPayTo(bytes32 workspaceId, bytes32 providerId, address payTo)` (`REGISTRAR_ROLE`, `whenNotPaused`)
  - `anchorPolicy(bytes32 agentId, bytes32 policyHash, uint64 version, uint64 expiresAt)` (`REGISTRAR_ROLE`, `whenNotPaused`)
  - `setPolicyExpiry(bytes32 agentId, uint64 expiresAt)` (`REGISTRAR_ROLE`, `whenNotPaused`)
  - `revokePolicy(bytes32 agentId)` (`REGISTRAR_ROLE`; not paused-gated)
  - `setWorkspaceApprover(bytes32 workspaceId, address approver, bool active)` (`REGISTRAR_ROLE`, `whenNotPaused`)
  - `setWorkspaceApprovalThreshold(bytes32 workspaceId, uint8 threshold)` (`REGISTRAR_ROLE`, `whenNotPaused`)
  - Views (real implementations): `getProvider`, `getPolicy`, `isPolicyActive`, `isWorkspaceApprover`, `getWorkspaceApprovalThreshold`
  - Errors: `ZeroPayTo()`, `ProviderRevokedTerminal(bytes32 providerId)`, `UnknownProvider(bytes32 providerId)`, `ProviderAlreadyRegistered(bytes32 providerId)`, `PolicyVersionNotIncreasing(uint64 last, uint64 next)`, `InvalidPolicyExpiry(uint64 expiresAt)`, `ZeroPolicyHash()`, `UnknownPolicy(bytes32 agentId)`, `PolicyIsRevoked(bytes32 agentId)`, `InvalidThreshold()`

- [ ] **Step 1: Write the failing tests**

Append to `test/unit/AegoraRegistry.t.sol`:

```solidity
contract AegoraRegistryProvidersPoliciesTest is AegoraTestBase {
    AegoraRegistry internal registry;

    function setUp() public {
        registry = new AegoraRegistry(admin);
        vm.startPrank(admin);
        registry.grantRole(registry.REGISTRAR_ROLE(), registrar);
        registry.grantRole(registry.PAUSER_ROLE(), pauser);
        vm.stopPrank();
        vm.startPrank(registrar);
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));
        vm.stopPrank();
    }

    function test_sameProviderIdInTwoWorkspacesIsIsolated() public {
        vm.startPrank(registrar);
        registry.registerProvider(WORKSPACE, PROVIDER, payTo, keccak256("p1"));
        registry.registerProvider(OTHER_WORKSPACE, PROVIDER, stranger, keccak256("p2"));
        vm.stopPrank();

        IAegoraRegistry.ProviderRecord memory a = registry.getProvider(WORKSPACE, PROVIDER);
        IAegoraRegistry.ProviderRecord memory b = registry.getProvider(OTHER_WORKSPACE, PROVIDER);
        assertEq(a.payTo, payTo);
        assertEq(b.payTo, stranger);
        assertEq(a.workspaceId, WORKSPACE);
        assertEq(b.workspaceId, OTHER_WORKSPACE);
    }

    function test_registerProvider_rejectsZeroPayTo() public {
        vm.prank(registrar);
        vm.expectRevert(AegoraRegistry.ZeroPayTo.selector);
        registry.registerProvider(WORKSPACE, PROVIDER, address(0), keccak256("p"));
    }

    function test_setProviderPayTo_rejectsRevokedProvider() public {
        vm.startPrank(registrar);
        registry.registerProvider(WORKSPACE, PROVIDER, payTo, keccak256("p"));
        registry.setProviderStatus(WORKSPACE, PROVIDER, IAegoraRegistry.EntityStatus.Revoked);
        vm.expectRevert(abi.encodeWithSelector(AegoraRegistry.ProviderRevokedTerminal.selector, PROVIDER));
        registry.setProviderPayTo(WORKSPACE, PROVIDER, stranger);
        vm.stopPrank();
    }

    function test_anchorPolicy_requiresStrictlyIncreasingVersion() public {
        vm.startPrank(registrar);
        registry.anchorPolicy(AGENT, POLICY_HASH, 1, 0);
        vm.expectRevert(abi.encodeWithSelector(AegoraRegistry.PolicyVersionNotIncreasing.selector, 1, 1));
        registry.anchorPolicy(AGENT, keccak256("policy:v1b"), 1, 0);
        registry.anchorPolicy(AGENT, keccak256("policy:v2"), 2, 0);
        vm.stopPrank();
        assertEq(registry.getPolicy(AGENT).version, 2);
    }

    function test_anchorPolicy_rejectsPastExpiry() public {
        vm.prank(registrar);
        vm.expectRevert(abi.encodeWithSelector(AegoraRegistry.InvalidPolicyExpiry.selector, uint64(block.timestamp)));
        registry.anchorPolicy(AGENT, POLICY_HASH, 1, uint64(block.timestamp));
    }

    function test_isPolicyActive_falseAfterExpiryAndRevocation() public {
        vm.startPrank(registrar);
        registry.anchorPolicy(AGENT, POLICY_HASH, 1, uint64(block.timestamp + 1 days));
        vm.stopPrank();
        assertTrue(registry.isPolicyActive(AGENT));
        vm.warp(block.timestamp + 2 days);
        assertFalse(registry.isPolicyActive(AGENT));
    }

    function test_revokePolicy_isNotPausedGated() public {
        vm.prank(registrar);
        registry.anchorPolicy(AGENT, POLICY_HASH, 1, 0);
        vm.prank(pauser);
        registry.pause();
        vm.prank(registrar);
        registry.revokePolicy(AGENT);
        assertFalse(registry.isPolicyActive(AGENT));
    }

    function test_setWorkspaceApprover_rejectsZeroApprover() public {
        vm.prank(registrar);
        vm.expectRevert(AegoraRegistry.ZeroAddress.selector);
        registry.setWorkspaceApprover(WORKSPACE, address(0), true);
    }

    function test_setWorkspaceApprovalThreshold_rejectsZero() public {
        vm.prank(registrar);
        vm.expectRevert(AegoraRegistry.InvalidThreshold.selector);
        registry.setWorkspaceApprovalThreshold(WORKSPACE, 0);
    }

    function test_approverAndThresholdRoundTrip() public {
        vm.startPrank(registrar);
        registry.setWorkspaceApprover(WORKSPACE, stranger, true);
        registry.setWorkspaceApprovalThreshold(WORKSPACE, 2);
        vm.stopPrank();
        assertTrue(registry.isWorkspaceApprover(WORKSPACE, stranger));
        assertFalse(registry.isWorkspaceApprover(OTHER_WORKSPACE, stranger));
        assertEq(registry.getWorkspaceApprovalThreshold(WORKSPACE), 2);
    }
}
```

- [ ] **Step 2: Run the tests to confirm they fail**

```powershell
forge test --match-contract AegoraRegistryProvidersPoliciesTest
```

Expected: compile failure for missing functions and errors.

- [ ] **Step 3: Replace the stubs and add the storage**

In `src/AegoraRegistry.sol`:

1. Add these errors next to the existing ones:

```solidity
    error ZeroPayTo();
    error UnknownProvider(bytes32 providerId);
    error ProviderAlreadyRegistered(bytes32 providerId);
    error ProviderRevokedTerminal(bytes32 providerId);
    error ZeroPolicyHash();
    error PolicyVersionNotIncreasing(uint64 last, uint64 next);
    error InvalidPolicyExpiry(uint64 expiresAt);
    error UnknownPolicy(bytes32 agentId);
    error PolicyIsRevoked(bytes32 agentId);
    error InvalidThreshold();
```

2. Add these events next to the existing ones:

```solidity
    event ProviderRegistered(bytes32 indexed workspaceId, bytes32 indexed providerId, address payTo, bytes32 metadataHash);
    event ProviderStatusChanged(bytes32 indexed workspaceId, bytes32 indexed providerId, EntityStatus from, EntityStatus to);
    event ProviderPayToUpdated(bytes32 indexed workspaceId, bytes32 indexed providerId, address oldPayTo, address newPayTo);
    event PolicyAnchored(bytes32 indexed agentId, bytes32 indexed workspaceId, bytes32 policyHash, uint64 version, uint64 expiresAt);
    event PolicyExpiryChanged(bytes32 indexed agentId, uint64 expiresAt);
    event PolicyRevoked(bytes32 indexed agentId);
    event WorkspaceApproverSet(bytes32 indexed workspaceId, address indexed approver, bool active);
    event WorkspaceApprovalThresholdSet(bytes32 indexed workspaceId, uint8 threshold);
```

Naming: the error is `PolicyIsRevoked(bytes32 agentId)` and the event is `PolicyRevoked(bytes32 indexed agentId)`. The two names must stay distinct so the compiler sees no clash. Tests expect `PolicyIsRevoked` on reverts and `PolicyRevoked` in `vm.expectEmit`.

3. Add storage next to the existing mappings:

```solidity
    mapping(bytes32 workspaceId => mapping(bytes32 providerId => ProviderRecord)) private _providers;
    mapping(bytes32 agentId => PolicyAnchor) private _policies;
    mapping(bytes32 workspaceId => mapping(address approver => bool)) private _workspaceApprovers;
    mapping(bytes32 workspaceId => uint8) private _approvalThresholds;
```

4. Replace the five stubs with these implementations:

```solidity
    function registerProvider(bytes32 workspaceId, bytes32 providerId, address payTo_, bytes32 metadataHash)
        external
        onlyRole(REGISTRAR_ROLE)
        whenNotPaused
    {
        if (workspaceId == bytes32(0) || providerId == bytes32(0)) revert ZeroId();
        if (payTo_ == address(0)) revert ZeroPayTo();
        if (_providers[workspaceId][providerId].status != EntityStatus.None) {
            revert ProviderAlreadyRegistered(providerId);
        }
        _providers[workspaceId][providerId] = ProviderRecord({
            workspaceId: workspaceId,
            status: EntityStatus.Active,
            payTo: payTo_,
            metadataHash: metadataHash
        });
        emit ProviderRegistered(workspaceId, providerId, payTo_, metadataHash);
    }

    /// @dev Revocation is never paused-gated (gap 8).
    function setProviderStatus(bytes32 workspaceId, bytes32 providerId, EntityStatus next)
        external
        onlyRole(REGISTRAR_ROLE)
    {
        ProviderRecord storage p = _providers[workspaceId][providerId];
        EntityStatus prev = p.status;
        if (prev == EntityStatus.None) revert UnknownProvider(providerId);
        if (prev == EntityStatus.Revoked) revert ProviderRevokedTerminal(providerId);
        if (next == EntityStatus.None || next == prev) revert InvalidStatusTransition(prev, next);
        if (next != EntityStatus.Revoked && paused()) revert EnforcedPause();
        p.status = next;
        emit ProviderStatusChanged(workspaceId, providerId, prev, next);
    }

    function setProviderPayTo(bytes32 workspaceId, bytes32 providerId, address newPayTo)
        external
        onlyRole(REGISTRAR_ROLE)
        whenNotPaused
    {
        ProviderRecord storage p = _providers[workspaceId][providerId];
        if (p.status == EntityStatus.None) revert UnknownProvider(providerId);
        if (p.status == EntityStatus.Revoked) revert ProviderRevokedTerminal(providerId);
        if (newPayTo == address(0)) revert ZeroPayTo();
        address old = p.payTo;
        p.payTo = newPayTo;
        emit ProviderPayToUpdated(workspaceId, providerId, old, newPayTo);
    }

    function anchorPolicy(bytes32 agentId, bytes32 policyHash, uint64 version, uint64 expiresAt)
        external
        onlyRole(REGISTRAR_ROLE)
        whenNotPaused
    {
        AgentRecord storage a = _agents[agentId];
        if (a.status == EntityStatus.None) revert UnknownAgent(agentId);
        if (a.status == EntityStatus.Revoked) revert AgentRevokedTerminal(agentId);
        if (policyHash == bytes32(0)) revert ZeroPolicyHash();
        PolicyAnchor storage p = _policies[agentId];
        if (version <= p.version) revert PolicyVersionNotIncreasing(p.version, version);
        if (expiresAt != 0 && expiresAt <= block.timestamp) revert InvalidPolicyExpiry(expiresAt);
        _policies[agentId] = PolicyAnchor({
            workspaceId: a.workspaceId,
            policyHash: policyHash,
            version: version,
            exists: true,
            expiresAt: expiresAt,
            revoked: false
        });
        emit PolicyAnchored(agentId, a.workspaceId, policyHash, version, expiresAt);
    }

    function setPolicyExpiry(bytes32 agentId, uint64 expiresAt) external onlyRole(REGISTRAR_ROLE) whenNotPaused {
        PolicyAnchor storage p = _policies[agentId];
        if (!p.exists) revert UnknownPolicy(agentId);
        if (p.revoked) revert PolicyIsRevoked(agentId);
        if (expiresAt != 0 && expiresAt <= block.timestamp) revert InvalidPolicyExpiry(expiresAt);
        p.expiresAt = expiresAt;
        emit PolicyExpiryChanged(agentId, expiresAt);
    }

    /// @dev Revocation is never paused-gated (gap 8).
    function revokePolicy(bytes32 agentId) external onlyRole(REGISTRAR_ROLE) {
        PolicyAnchor storage p = _policies[agentId];
        if (!p.exists) revert UnknownPolicy(agentId);
        if (p.revoked) revert PolicyIsRevoked(agentId);
        p.revoked = true;
        emit PolicyRevoked(agentId);
    }

    function setWorkspaceApprover(bytes32 workspaceId, address approver, bool active)
        external
        onlyRole(REGISTRAR_ROLE)
        whenNotPaused
    {
        if (workspaceId == bytes32(0)) revert ZeroId();
        if (approver == address(0)) revert ZeroAddress();
        _workspaceApprovers[workspaceId][approver] = active;
        emit WorkspaceApproverSet(workspaceId, approver, active);
    }

    function setWorkspaceApprovalThreshold(bytes32 workspaceId, uint8 threshold)
        external
        onlyRole(REGISTRAR_ROLE)
        whenNotPaused
    {
        if (workspaceId == bytes32(0)) revert ZeroId();
        if (threshold == 0) revert InvalidThreshold();
        _approvalThresholds[workspaceId] = threshold;
        emit WorkspaceApprovalThresholdSet(workspaceId, threshold);
    }

    function getProvider(bytes32 workspaceId, bytes32 providerId) external view returns (ProviderRecord memory) {
        return _providers[workspaceId][providerId];
    }

    function getPolicy(bytes32 agentId) external view returns (PolicyAnchor memory) {
        return _policies[agentId];
    }

    function isPolicyActive(bytes32 agentId) external view returns (bool) {
        PolicyAnchor storage p = _policies[agentId];
        if (!p.exists || p.revoked) return false;
        return p.expiresAt == 0 || block.timestamp <= p.expiresAt;
    }

    function isWorkspaceApprover(bytes32 workspaceId, address approver) external view returns (bool) {
        return _workspaceApprovers[workspaceId][approver];
    }

    function getWorkspaceApprovalThreshold(bytes32 workspaceId) external view returns (uint8) {
        return _approvalThresholds[workspaceId];
    }
```

5. Add the missing error `PolicyIsRevoked(bytes32 agentId)` in the error list (see the naming note in item 2).

6. Verify: `isPolicyActive` returns `false` when the policy's `expiresAt` is in the past. The test `test_isPolicyActive_falseAfterExpiryAndRevocation` checks this.

- [ ] **Step 4: Run all Registry tests**

```powershell
forge test --match-contract AegoraRegistry -vv
```

Expected: all tests in both contracts pass (`9 + 9 = 18 passed` if the Task 4 count was 9).

- [ ] **Step 5: Commit**

```powershell
git add src/AegoraRegistry.sol test/unit/AegoraRegistry.t.sol
git commit -m "feat(v2): AegoraRegistry providers, policies and workspace approvers"
```

---

## Task 6: AegoraEvidenceRegistry

**Files:**
- Create: `src/AegoraEvidenceRegistry.sol`
- Test: `test/unit/AegoraEvidenceRegistry.t.sol`

**Interfaces:**
- Produces:
  - `constructor(address admin)`
  - Roles: `EVIDENCE_ANCHOR_ROLE`, `PAUSER_ROLE`
  - `anchorReceipt(bytes32 paymentId, bytes32 receiptHash)` (`EVIDENCE_ANCHOR_ROLE`, `whenNotPaused`)
  - `anchorReceiptBatch(bytes32 batchId, bytes32 workspaceId, bytes32 merkleRoot, uint32 leafCount, bytes32 manifestHash)` (`EVIDENCE_ANCHOR_ROLE`, `whenNotPaused`)
  - `computeReceiptLeaf(bytes32 paymentId, bytes32 receiptHash) public pure returns (bytes32)`
  - `verifyReceiptProof(bytes32 batchId, bytes32 paymentId, bytes32 receiptHash, bytes32[] calldata proof) external view returns (bool)`
  - `getReceipt(bytes32 paymentId)`, `getBatch(bytes32 batchId)`
  - Errors: `ZeroId()`, `ZeroHash()`, `ZeroLeafCount()`, `ReceiptAlreadyAnchored(bytes32)`, `ReceiptHashAlreadyUsed(bytes32)`, `BatchAlreadyAnchored(bytes32)`
  - Events: `ReceiptAnchored(bytes32 indexed paymentId, bytes32 receiptHash, address anchoredBy)`, `ReceiptBatchAnchored(bytes32 indexed batchId, bytes32 indexed workspaceId, bytes32 merkleRoot, uint32 leafCount, bytes32 manifestHash, address anchoredBy)`

- [ ] **Step 1: Write the failing tests**

Create `test/unit/AegoraEvidenceRegistry.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {AegoraTestBase} from "../helpers/AegoraTestBase.sol";
import {AegoraEvidenceRegistry} from "../../src/AegoraEvidenceRegistry.sol";

contract AegoraEvidenceRegistryTest is AegoraTestBase {
    AegoraEvidenceRegistry internal evidence;

    bytes32 internal constant PAY_1 = keccak256("pay:1");
    bytes32 internal constant PAY_2 = keccak256("pay:2");
    bytes32 internal constant RCPT_1 = keccak256("receipt:1");
    bytes32 internal constant RCPT_2 = keccak256("receipt:2");
    bytes32 internal constant BATCH = keccak256("batch:1");

    function setUp() public {
        evidence = new AegoraEvidenceRegistry(admin);
        vm.startPrank(admin);
        evidence.grantRole(evidence.EVIDENCE_ANCHOR_ROLE(), evidenceAnchor);
        evidence.grantRole(evidence.PAUSER_ROLE(), pauser);
        vm.stopPrank();
    }

    function _pairHash(bytes32 a, bytes32 b) internal pure returns (bytes32) {
        return a < b ? keccak256(abi.encodePacked(a, b)) : keccak256(abi.encodePacked(b, a));
    }

    function test_anchorReceipt_isIdempotentlyRejected() public {
        vm.startPrank(evidenceAnchor);
        evidence.anchorReceipt(PAY_1, RCPT_1);
        vm.expectRevert(abi.encodeWithSelector(AegoraEvidenceRegistry.ReceiptAlreadyAnchored.selector, PAY_1));
        evidence.anchorReceipt(PAY_1, RCPT_2);
        vm.stopPrank();
    }

    function test_anchorReceipt_rejectsDuplicateReceiptHash() public {
        vm.startPrank(evidenceAnchor);
        evidence.anchorReceipt(PAY_1, RCPT_1);
        vm.expectRevert(abi.encodeWithSelector(AegoraEvidenceRegistry.ReceiptHashAlreadyUsed.selector, RCPT_1));
        evidence.anchorReceipt(PAY_2, RCPT_1);
        vm.stopPrank();
    }

    function test_anchorReceipt_requiresRole() public {
        vm.prank(stranger);
        vm.expectRevert();
        evidence.anchorReceipt(PAY_1, RCPT_1);
    }

    function test_verifyReceiptProof_acceptsValidTwoLeafBatch() public {
        bytes32 leaf1 = evidence.computeReceiptLeaf(PAY_1, RCPT_1);
        bytes32 leaf2 = evidence.computeReceiptLeaf(PAY_2, RCPT_2);
        bytes32 root = _pairHash(leaf1, leaf2);
        vm.prank(evidenceAnchor);
        evidence.anchorReceiptBatch(BATCH, WORKSPACE, root, 2, keccak256("manifest"));

        bytes32[] memory proof = new bytes32[](1);
        proof[0] = leaf2;
        assertTrue(evidence.verifyReceiptProof(BATCH, PAY_1, RCPT_1, proof));
    }

    function test_verifyReceiptProof_rejectsTamperedReceiptHash() public {
        bytes32 leaf1 = evidence.computeReceiptLeaf(PAY_1, RCPT_1);
        bytes32 leaf2 = evidence.computeReceiptLeaf(PAY_2, RCPT_2);
        vm.prank(evidenceAnchor);
        evidence.anchorReceiptBatch(BATCH, WORKSPACE, _pairHash(leaf1, leaf2), 2, keccak256("manifest"));

        bytes32[] memory proof = new bytes32[](1);
        proof[0] = leaf2;
        assertFalse(evidence.verifyReceiptProof(BATCH, PAY_1, RCPT_2, proof));
    }

    function test_verifyReceiptProof_returnsFalseForUnknownBatch() public {
        bytes32[] memory proof = new bytes32[](0);
        assertFalse(evidence.verifyReceiptProof(keccak256("nope"), PAY_1, RCPT_1, proof));
    }

    function test_pause_blocksAnchoring() public {
        vm.prank(pauser);
        evidence.pause();
        vm.prank(evidenceAnchor);
        vm.expectRevert();
        evidence.anchorReceipt(PAY_1, RCPT_1);
    }
}
```

- [ ] **Step 2: Run the tests to confirm they fail**

```powershell
forge test --match-contract AegoraEvidenceRegistryTest
```

Expected: compile failure, because `AegoraEvidenceRegistry` does not exist.

- [ ] **Step 3: Implement the contract**

Create `src/AegoraEvidenceRegistry.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {AccessControl} from "@openzeppelin/contracts/access/AccessControl.sol";
import {Pausable} from "@openzeppelin/contracts/utils/Pausable.sol";
import {MerkleProof} from "@openzeppelin/contracts/utils/cryptography/MerkleProof.sol";

/// @notice Tamper-evident receipt commitments: single keyed receipts and Merkle batch roots (spec §4.2).
contract AegoraEvidenceRegistry is AccessControl, Pausable {
    bytes32 public constant EVIDENCE_ANCHOR_ROLE = keccak256("EVIDENCE_ANCHOR_ROLE");
    bytes32 public constant PAUSER_ROLE = keccak256("PAUSER_ROLE");

    error ZeroAddress();
    error ZeroId();
    error ZeroHash();
    error ZeroLeafCount();
    error ReceiptAlreadyAnchored(bytes32 paymentId);
    error ReceiptHashAlreadyUsed(bytes32 receiptHash);
    error BatchAlreadyAnchored(bytes32 batchId);

    struct Receipt {
        bytes32 receiptHash;
        uint64 anchoredAt;
        address anchoredBy;
    }

    struct ReceiptBatch {
        bytes32 workspaceId;
        bytes32 merkleRoot;
        uint32 leafCount;
        bytes32 manifestHash;
        uint64 anchoredAt;
        address anchoredBy;
    }

    event ReceiptAnchored(bytes32 indexed paymentId, bytes32 receiptHash, address anchoredBy);
    event ReceiptBatchAnchored(
        bytes32 indexed batchId,
        bytes32 indexed workspaceId,
        bytes32 merkleRoot,
        uint32 leafCount,
        bytes32 manifestHash,
        address anchoredBy
    );

    mapping(bytes32 paymentId => Receipt) private _receipts;
    mapping(bytes32 receiptHash => bool) private _usedReceiptHashes;
    mapping(bytes32 batchId => ReceiptBatch) private _batches;

    constructor(address admin) {
        if (admin == address(0)) revert ZeroAddress();
        _grantRole(DEFAULT_ADMIN_ROLE, admin);
    }

    function pause() external onlyRole(PAUSER_ROLE) {
        _pause();
    }

    function unpause() external onlyRole(PAUSER_ROLE) {
        _unpause();
    }

    function anchorReceipt(bytes32 paymentId, bytes32 receiptHash)
        external
        onlyRole(EVIDENCE_ANCHOR_ROLE)
        whenNotPaused
    {
        if (paymentId == bytes32(0)) revert ZeroId();
        if (receiptHash == bytes32(0)) revert ZeroHash();
        if (_receipts[paymentId].anchoredAt != 0) revert ReceiptAlreadyAnchored(paymentId);
        if (_usedReceiptHashes[receiptHash]) revert ReceiptHashAlreadyUsed(receiptHash);
        _usedReceiptHashes[receiptHash] = true;
        _receipts[paymentId] = Receipt({
            receiptHash: receiptHash,
            anchoredAt: uint64(block.timestamp),
            anchoredBy: msg.sender
        });
        emit ReceiptAnchored(paymentId, receiptHash, msg.sender);
    }

    function anchorReceiptBatch(
        bytes32 batchId,
        bytes32 workspaceId,
        bytes32 merkleRoot,
        uint32 leafCount,
        bytes32 manifestHash
    ) external onlyRole(EVIDENCE_ANCHOR_ROLE) whenNotPaused {
        if (batchId == bytes32(0) || workspaceId == bytes32(0)) revert ZeroId();
        if (merkleRoot == bytes32(0)) revert ZeroHash();
        if (leafCount == 0) revert ZeroLeafCount();
        if (_batches[batchId].anchoredAt != 0) revert BatchAlreadyAnchored(batchId);
        _batches[batchId] = ReceiptBatch({
            workspaceId: workspaceId,
            merkleRoot: merkleRoot,
            leafCount: leafCount,
            manifestHash: manifestHash,
            anchoredAt: uint64(block.timestamp),
            anchoredBy: msg.sender
        });
        emit ReceiptBatchAnchored(batchId, workspaceId, merkleRoot, leafCount, manifestHash, msg.sender);
    }

    /// @dev Double-hash leaf (OpenZeppelin convention) prevents second-preimage attacks on internal nodes.
    function computeReceiptLeaf(bytes32 paymentId, bytes32 receiptHash) public pure returns (bytes32) {
        return keccak256(bytes.concat(keccak256(abi.encode(paymentId, receiptHash))));
    }

    function verifyReceiptProof(
        bytes32 batchId,
        bytes32 paymentId,
        bytes32 receiptHash,
        bytes32[] calldata proof
    ) external view returns (bool) {
        ReceiptBatch storage b = _batches[batchId];
        if (b.anchoredAt == 0) return false;
        return MerkleProof.verifyCalldata(proof, b.merkleRoot, computeReceiptLeaf(paymentId, receiptHash));
    }

    function getReceipt(bytes32 paymentId) external view returns (Receipt memory) {
        return _receipts[paymentId];
    }

    function getBatch(bytes32 batchId) external view returns (ReceiptBatch memory) {
        return _batches[batchId];
    }
}
```

- [ ] **Step 4: Run the tests**

```powershell
forge test --match-contract AegoraEvidenceRegistryTest -vv
```

Expected: `6 passed`.

- [ ] **Step 5: Commit**

```powershell
git add src/AegoraEvidenceRegistry.sol test/unit/AegoraEvidenceRegistry.t.sol
git commit -m "feat(v2): AegoraEvidenceRegistry with keyed receipts and Merkle batches"
```

---

## Task 7: AegoraPaymentManager — bound authorizations, m-of-n EIP-712 approvals, consume and revoke

**Files:**
- Create: `src/AegoraPaymentManager.sol`
- Test: `test/unit/AegoraPaymentManager.t.sol`

**Interfaces:**
- Consumes: `IAegoraRegistry` (Tasks 3–5), `IAegoraPaymentManager` types (Task 3).
- Produces (consumed by Tasks 9, 13, 14, 15):
  - `constructor(address admin, address registry_)`
  - Roles: `AUTHORIZER_ROLE`, `SETTLER_ROLE`, `PAUSER_ROLE`
  - `PAYMENT_APPROVAL_TYPEHASH` (constant), `MAX_APPROVERS = 16` (constant)
  - `authorize(IAegoraPaymentManager.AuthorizationParams calldata p, bytes[] calldata approverSignatures)` (`AUTHORIZER_ROLE`, `whenNotPaused`)
  - `consume(bytes32 paymentId, bytes32 agentId, address payTo, address asset, uint256 amountBaseUnits, address hook, bytes32 hookDataHash)` (`SETTLER_ROLE`, `whenNotPaused`)
  - `revoke(bytes32 paymentId)` (`AUTHORIZER_ROLE` or `PAUSER_ROLE`; not paused-gated per gap 8)
  - `hashPaymentApproval(AuthorizationParams calldata p) public view returns (bytes32)`
  - `isReadyForSettlement(bytes32 paymentId, bytes32 agentId, address payTo, address asset, uint256 amountBaseUnits, address hook, bytes32 hookDataHash) external view returns (bool)`
  - `getAuthorization(bytes32 paymentId) external view returns (Authorization memory)`
  - Errors: `ZeroId()`, `ZeroAddress()`, `ZeroAmount()`, `AlreadyExpired(uint64)`, `PaymentIdAlreadyUsed(bytes32)`, `LimitNotConfigured()`, `HardLimitExceeded(uint256 amount, uint256 hard)`, `ApprovalsRequired(uint256 threshold, uint256 provided)`, `ApprovalPolicyMissing(bytes32 workspaceId)`, `TooManyApprovals()`, `UnexpectedApprovals()`, `ApproverOrderInvalid(address signer)`, `NotWorkspaceApprover(address signer)`, `NotAuthorized(bytes32 paymentId)`, `AuthorizationExpired(bytes32 paymentId)`, `ChainMismatch()`, `BindingMismatch(bytes32 paymentId)`, `AgentNotActive(bytes32 agentId)`, `ProviderNotActive(bytes32 providerId)`, `PayToMismatch(bytes32 providerId)`, `AssetNotAllowed(address asset)`, `HookNotAllowed(address hook)`, `HookDataHashMismatch()`, `PolicyNotLive(bytes32 agentId)`, `PolicyMismatch(bytes32 agentId)`, `WorkspaceMismatch(bytes32 agentId)`
  - Events: `AuthorizationRecorded(bytes32 indexed paymentId, bytes32 indexed workspaceId, bytes32 indexed agentId, bytes32 providerId, address payTo, address asset, uint256 amountBaseUnits, bytes32 policyHash, uint64 policyVersion, bytes32 requestFingerprint, bytes32 approvalRef, address hook, bytes32 hookDataHash, uint64 expiresAt, uint8 approverCount, uint256 chainId)`, `AuthorizationConsumed(bytes32 indexed paymentId, address indexed settler, uint64 consumedAt)`, `AuthorizationRevoked(bytes32 indexed paymentId, address indexed by)`

- [ ] **Step 1: Write the failing tests**

Create `test/unit/AegoraPaymentManager.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {AegoraTestBase} from "../helpers/AegoraTestBase.sol";
import {AegoraRegistry} from "../../src/AegoraRegistry.sol";
import {AegoraPaymentManager} from "../../src/AegoraPaymentManager.sol";
import {IAegoraRegistry} from "../../src/interfaces/IAegoraRegistry.sol";
import {IAegoraPaymentManager} from "../../src/interfaces/IAegoraPaymentManager.sol";
import {MockERC20} from "../mocks/MockERC20.sol";

contract AegoraPaymentManagerTest is AegoraTestBase {
    AegoraRegistry internal registry;
    AegoraPaymentManager internal pm;
    MockERC20 internal usdc;

    uint256 internal constant HARD = 1_000e6;
    uint256 internal constant AUTONOMOUS = 100e6;
    bytes32 internal constant PAY_1 = keccak256("pay:1");

    function setUp() public {
        registry = new AegoraRegistry(admin);
        pm = new AegoraPaymentManager(admin, address(registry));
        usdc = new MockERC20("Mock USDC", "mUSDC", 6);

        vm.startPrank(admin);
        registry.grantRole(registry.REGISTRAR_ROLE(), registrar);
        registry.grantRole(registry.PAUSER_ROLE(), pauser);
        pm.grantRole(pm.AUTHORIZER_ROLE(), authorizer);
        pm.grantRole(pm.SETTLER_ROLE(), settler);
        pm.grantRole(pm.PAUSER_ROLE(), pauser);
        registry.setAssetAllowed(address(usdc), true);
        vm.stopPrank();

        vm.startPrank(registrar);
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));
        registry.setAgentAssetLimits(AGENT, address(usdc), HARD, AUTONOMOUS);
        registry.registerProvider(WORKSPACE, PROVIDER, payTo, keccak256("provider"));
        registry.anchorPolicy(AGENT, POLICY_HASH, 1, 0);
        registry.setWorkspaceApprover(WORKSPACE, vm.addr(APPROVER_A_KEY), true);
        registry.setWorkspaceApprover(WORKSPACE, vm.addr(APPROVER_B_KEY), true);
        registry.setWorkspaceApprover(WORKSPACE, vm.addr(APPROVER_C_KEY), true);
        registry.setWorkspaceApprovalThreshold(WORKSPACE, 2);
        vm.stopPrank();
    }

    function _params(bytes32 id, uint256 amount, bool requiresApproval)
        internal
        view
        returns (IAegoraPaymentManager.AuthorizationParams memory p)
    {
        p = IAegoraPaymentManager.AuthorizationParams({
            paymentId: id,
            workspaceId: WORKSPACE,
            agentId: AGENT,
            providerId: PROVIDER,
            payTo: payTo,
            asset: address(usdc),
            amountBaseUnits: amount,
            policyHash: POLICY_HASH,
            policyVersion: 1,
            requestFingerprint: keccak256("request"),
            approvalRef: keccak256("approval-ref"),
            hook: address(0),
            hookDataHash: bytes32(0),
            expiresAt: uint64(block.timestamp + 1 days),
            requiresApproval: requiresApproval
        });
    }

    // ------------------------------------------------------------ autonomous path

    function test_authorize_autonomousPaymentNeedsNoApprovals() public {
        bytes[] memory none = new bytes[](0);
        vm.prank(authorizer);
        pm.authorize(_params(PAY_1, AUTONOMOUS, false), none);
        IAegoraPaymentManager.Authorization memory a = pm.getAuthorization(PAY_1);
        assertEq(uint8(a.status), uint8(IAegoraPaymentManager.AuthStatus.Authorized));
        assertEq(a.approverCount, 0);
        assertEq(a.chainId, block.chainid);
    }

    function test_authorize_unexpectedApprovalsRevertWhenNotRequired() public {
        IAegoraPaymentManager.AuthorizationParams memory p = _params(PAY_1, AUTONOMOUS, false);
        bytes[] memory sigs = new bytes[](1);
        sigs[0] = hex"00";
        vm.prank(authorizer);
        vm.expectRevert(AegoraPaymentManager.UnexpectedApprovals.selector);
        pm.authorize(p, sigs);
    }

    function test_authorize_rejectsReusedPaymentId() public {
        bytes[] memory none = new bytes[](0);
        vm.startPrank(authorizer);
        pm.authorize(_params(PAY_1, 1e6, false), none);
        vm.expectRevert(abi.encodeWithSelector(AegoraPaymentManager.PaymentIdAlreadyUsed.selector, PAY_1));
        pm.authorize(_params(PAY_1, 1e6, false), none);
        vm.stopPrank();
    }

    function test_authorize_rejectsPayToMismatch() public {
        IAegoraPaymentManager.AuthorizationParams memory p = _params(PAY_1, 1e6, false);
        p.payTo = stranger;
        bytes[] memory none = new bytes[](0);
        vm.prank(authorizer);
        vm.expectRevert(abi.encodeWithSelector(AegoraPaymentManager.PayToMismatch.selector, PROVIDER));
        pm.authorize(p, none);
    }

    function test_authorize_rejectsAboveHardLimit() public {
        IAegoraPaymentManager.AuthorizationParams memory p = _params(PAY_1, HARD + 1, true);
        bytes[] memory none = new bytes[](0);
        vm.prank(authorizer);
        vm.expectRevert(abi.encodeWithSelector(AegoraPaymentManager.HardLimitExceeded.selector, HARD + 1, HARD));
        pm.authorize(p, none);
    }

    // ------------------------------------------------------------ EIP-712 approvals

    function test_authorize_aboveAutonomousWithoutApprovalsReverts() public {
        bytes[] memory none = new bytes[](0);
        vm.prank(authorizer);
        vm.expectRevert(abi.encodeWithSelector(AegoraPaymentManager.ApprovalsRequired.selector, 2, 0));
        pm.authorize(_params(PAY_1, AUTONOMOUS + 1, false), none);
    }

    function test_authorize_twoOfThreeApprovalsSucceed() public {
        IAegoraPaymentManager.AuthorizationParams memory p = _params(PAY_1, AUTONOMOUS + 1, false);
        uint256[] memory keys = new uint256[](2);
        keys[0] = APPROVER_A_KEY;
        keys[1] = APPROVER_C_KEY;
        bytes[] memory sigs = _sortedApprovals(keys, pm.hashPaymentApproval(p));
        vm.prank(authorizer);
        pm.authorize(p, sigs);
        assertEq(pm.getAuthorization(PAY_1).approverCount, 2);
    }

    function test_authorize_outOfOrderSignaturesRevert() public {
        IAegoraPaymentManager.AuthorizationParams memory p = _params(PAY_1, AUTONOMOUS + 1, false);
        uint256[] memory keys = new uint256[](2);
        keys[0] = APPROVER_A_KEY;
        keys[1] = APPROVER_B_KEY;
        bytes[] memory sigs = _sortedApprovals(keys, pm.hashPaymentApproval(p));
        (sigs[0], sigs[1]) = (sigs[1], sigs[0]);
        vm.prank(authorizer);
        vm.expectRevert();
        pm.authorize(p, sigs);
    }

    function test_authorize_duplicateSignerReverts() public {
        IAegoraPaymentManager.AuthorizationParams memory p = _params(PAY_1, AUTONOMOUS + 1, false);
        uint256[] memory keys = new uint256[](2);
        keys[0] = APPROVER_A_KEY;
        keys[1] = APPROVER_A_KEY;
        bytes[] memory sigs = _sortedApprovals(keys, pm.hashPaymentApproval(p));
        vm.prank(authorizer);
        vm.expectRevert();
        pm.authorize(p, sigs);
    }

    function test_authorize_signatureOverDifferentAmountIsRejected() public {
        IAegoraPaymentManager.AuthorizationParams memory signedFor = _params(PAY_1, AUTONOMOUS + 1, false);
        uint256[] memory keys = new uint256[](2);
        keys[0] = APPROVER_A_KEY;
        keys[1] = APPROVER_B_KEY;
        bytes[] memory sigs = _sortedApprovals(keys, pm.hashPaymentApproval(signedFor));

        IAegoraPaymentManager.AuthorizationParams memory tampered = _params(PAY_1, AUTONOMOUS + 2, false);
        vm.prank(authorizer);
        vm.expectRevert();
        pm.authorize(tampered, sigs);
    }

    function test_authorize_nonApproverSignatureReverts() public {
        uint256 outsiderKey = 0xDEAD;
        IAegoraPaymentManager.AuthorizationParams memory p = _params(PAY_1, AUTONOMOUS + 1, false);
        uint256[] memory keys = new uint256[](2);
        keys[0] = APPROVER_A_KEY;
        keys[1] = outsiderKey;
        bytes[] memory sigs = _sortedApprovals(keys, pm.hashPaymentApproval(p));
        vm.prank(authorizer);
        vm.expectRevert();
        pm.authorize(p, sigs);
    }

    // ------------------------------------------------------------ consume / revoke

    function _authorizedAutonomous() internal {
        bytes[] memory none = new bytes[](0);
        vm.prank(authorizer);
        pm.authorize(_params(PAY_1, 10e6, false), none);
    }

    function test_consume_exactMatchSucceeds() public {
        _authorizedAutonomous();
        vm.prank(settler);
        pm.consume(PAY_1, AGENT, payTo, address(usdc), 10e6, address(0), bytes32(0));
        assertEq(uint8(pm.getAuthorization(PAY_1).status), uint8(IAegoraPaymentManager.AuthStatus.Consumed));
    }

    function test_consume_replayReverts() public {
        _authorizedAutonomous();
        vm.startPrank(settler);
        pm.consume(PAY_1, AGENT, payTo, address(usdc), 10e6, address(0), bytes32(0));
        vm.expectRevert(abi.encodeWithSelector(AegoraPaymentManager.NotAuthorized.selector, PAY_1));
        pm.consume(PAY_1, AGENT, payTo, address(usdc), 10e6, address(0), bytes32(0));
        vm.stopPrank();
    }

    function test_consume_wrongAmountReverts() public {
        _authorizedAutonomous();
        vm.prank(settler);
        vm.expectRevert(abi.encodeWithSelector(AegoraPaymentManager.BindingMismatch.selector, PAY_1));
        pm.consume(PAY_1, AGENT, payTo, address(usdc), 10e6 + 1, address(0), bytes32(0));
    }

    function test_consume_afterRevokeReverts() public {
        _authorizedAutonomous();
        vm.prank(authorizer);
        pm.revoke(PAY_1);
        vm.prank(settler);
        vm.expectRevert(abi.encodeWithSelector(AegoraPaymentManager.NotAuthorized.selector, PAY_1));
        pm.consume(PAY_1, AGENT, payTo, address(usdc), 10e6, address(0), bytes32(0));
    }

    function test_consume_afterAgentPausedReverts() public {
        _authorizedAutonomous();
        vm.prank(registrar);
        registry.setAgentStatus(AGENT, IAegoraRegistry.EntityStatus.Paused);
        vm.prank(settler);
        vm.expectRevert(abi.encodeWithSelector(AegoraPaymentManager.AgentNotActive.selector, AGENT));
        pm.consume(PAY_1, AGENT, payTo, address(usdc), 10e6, address(0), bytes32(0));
    }

    function test_consume_afterPolicyVersionBumpReverts() public {
        _authorizedAutonomous();
        vm.prank(registrar);
        registry.anchorPolicy(AGENT, keccak256("policy:v2"), 2, 0);
        vm.prank(settler);
        vm.expectRevert(abi.encodeWithSelector(AegoraPaymentManager.PolicyMismatch.selector, AGENT));
        pm.consume(PAY_1, AGENT, payTo, address(usdc), 10e6, address(0), bytes32(0));
    }

    function test_consume_afterExpiryReverts() public {
        _authorizedAutonomous();
        vm.warp(block.timestamp + 2 days);
        vm.prank(settler);
        vm.expectRevert(abi.encodeWithSelector(AegoraPaymentManager.AuthorizationExpired.selector, PAY_1));
        pm.consume(PAY_1, AGENT, payTo, address(usdc), 10e6, address(0), bytes32(0));
    }

    function test_consume_afterChainIdChangeReverts() public {
        _authorizedAutonomous();
        vm.chainId(84532);
        vm.prank(settler);
        vm.expectRevert(AegoraPaymentManager.ChainMismatch.selector);
        pm.consume(PAY_1, AGENT, payTo, address(usdc), 10e6, address(0), bytes32(0));
    }

    function test_consume_requiresSettlerRole() public {
        _authorizedAutonomous();
        vm.prank(stranger);
        vm.expectRevert();
        pm.consume(PAY_1, AGENT, payTo, address(usdc), 10e6, address(0), bytes32(0));
    }

    function test_pause_blocksConsumeButNotRevoke() public {
        _authorizedAutonomous();
        vm.prank(pauser);
        pm.pause();
        vm.prank(settler);
        vm.expectRevert();
        pm.consume(PAY_1, AGENT, payTo, address(usdc), 10e6, address(0), bytes32(0));
        vm.prank(pauser);
        pm.revoke(PAY_1);
        assertEq(uint8(pm.getAuthorization(PAY_1).status), uint8(IAegoraPaymentManager.AuthStatus.Revoked));
    }

    function test_isReadyForSettlement_falseAfterRevoke() public {
        _authorizedAutonomous();
        assertTrue(pm.isReadyForSettlement(PAY_1, AGENT, payTo, address(usdc), 10e6, address(0), bytes32(0)));
        vm.prank(authorizer);
        pm.revoke(PAY_1);
        assertFalse(pm.isReadyForSettlement(PAY_1, AGENT, payTo, address(usdc), 10e6, address(0), bytes32(0)));
    }
}
```

- [ ] **Step 2: Run the tests to confirm they fail**

```powershell
forge test --match-contract AegoraPaymentManagerTest
```

Expected: compile failure, because `AegoraPaymentManager` does not exist.

- [ ] **Step 3: Implement the contract**

Create `src/AegoraPaymentManager.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {AccessControl} from "@openzeppelin/contracts/access/AccessControl.sol";
import {Pausable} from "@openzeppelin/contracts/utils/Pausable.sol";
import {EIP712} from "@openzeppelin/contracts/utils/cryptography/EIP712.sol";
import {ECDSA} from "@openzeppelin/contracts/utils/cryptography/ECDSA.sol";
import {IAegoraRegistry} from "./interfaces/IAegoraRegistry.sol";
import {IAegoraPaymentManager} from "./interfaces/IAegoraPaymentManager.sol";

/// @notice Records bound payment authorizations, verifies m-of-n EIP-712 workspace approvals,
///         and enforces single-use consumption with live Registry re-checks (spec §4.3).
/// @dev Holds no funds. Only SETTLER_ROLE (the SpendVault) can consume.
contract AegoraPaymentManager is AccessControl, Pausable, EIP712, IAegoraPaymentManager {
    bytes32 public constant AUTHORIZER_ROLE = keccak256("AUTHORIZER_ROLE");
    bytes32 public constant SETTLER_ROLE = keccak256("SETTLER_ROLE");
    bytes32 public constant PAUSER_ROLE = keccak256("PAUSER_ROLE");

    /// @dev Locked by spec §4.3. Do not change without a new ADR.
    bytes32 public constant PAYMENT_APPROVAL_TYPEHASH = keccak256(
        "PaymentApproval(bytes32 paymentId,bytes32 workspaceId,bytes32 agentId,bytes32 providerId,address payTo,address asset,uint256 amountBaseUnits,bytes32 policyHash,uint64 policyVersion,bytes32 requestFingerprint,address hook,bytes32 hookDataHash,uint64 expiresAt)"
    );

    uint256 public constant MAX_APPROVERS = 16;

    IAegoraRegistry public immutable registry;

    error ZeroAddress();
    error ZeroId();
    error ZeroAmount();
    error AlreadyExpired(uint64 expiresAt);
    error PaymentIdAlreadyUsed(bytes32 paymentId);
    error LimitNotConfigured();
    error HardLimitExceeded(uint256 amount, uint256 hardLimit);
    error ApprovalsRequired(uint256 threshold, uint256 provided);
    error ApprovalPolicyMissing(bytes32 workspaceId);
    error TooManyApprovals();
    error UnexpectedApprovals();
    error ApproverOrderInvalid(address signer);
    error NotWorkspaceApprover(address signer);
    error NotAuthorized(bytes32 paymentId);
    error AuthorizationExpired(bytes32 paymentId);
    error ChainMismatch();
    error BindingMismatch(bytes32 paymentId);
    error AgentNotActive(bytes32 agentId);
    error ProviderNotActive(bytes32 providerId);
    error PayToMismatch(bytes32 providerId);
    error AssetNotAllowed(address asset);
    error HookNotAllowed(address hook);
    error HookDataHashMismatch();
    error PolicyNotLive(bytes32 agentId);
    error PolicyMismatch(bytes32 agentId);
    error WorkspaceMismatch(bytes32 agentId);
    error NoRevokeRole();

    event AuthorizationRecorded(
        bytes32 indexed paymentId,
        bytes32 indexed workspaceId,
        bytes32 indexed agentId,
        bytes32 providerId,
        address payTo,
        address asset,
        uint256 amountBaseUnits,
        bytes32 policyHash,
        uint64 policyVersion,
        bytes32 requestFingerprint,
        bytes32 approvalRef,
        address hook,
        bytes32 hookDataHash,
        uint64 expiresAt,
        uint8 approverCount,
        uint256 chainId
    );
    event AuthorizationConsumed(bytes32 indexed paymentId, address indexed settler, uint64 consumedAt);
    event AuthorizationRevoked(bytes32 indexed paymentId, address indexed by);

    mapping(bytes32 paymentId => Authorization) private _authorizations;

    constructor(address admin, address registry_) EIP712("AegoraPaymentManager", "2") {
        if (admin == address(0) || registry_ == address(0)) revert ZeroAddress();
        registry = IAegoraRegistry(registry_);
        _grantRole(DEFAULT_ADMIN_ROLE, admin);
    }

    function pause() external onlyRole(PAUSER_ROLE) {
        _pause();
    }

    function unpause() external onlyRole(PAUSER_ROLE) {
        _unpause();
    }

    // ------------------------------------------------------------ authorize

    function authorize(AuthorizationParams calldata p, bytes[] calldata approverSignatures)
        external
        onlyRole(AUTHORIZER_ROLE)
        whenNotPaused
    {
        if (p.paymentId == bytes32(0) || p.workspaceId == bytes32(0) || p.agentId == bytes32(0)) revert ZeroId();
        if (p.providerId == bytes32(0) || p.policyHash == bytes32(0) || p.requestFingerprint == bytes32(0)) {
            revert ZeroId();
        }
        if (p.payTo == address(0) || p.asset == address(0)) revert ZeroAddress();
        if (p.amountBaseUnits == 0) revert ZeroAmount();
        if (p.expiresAt <= block.timestamp) revert AlreadyExpired(p.expiresAt);
        if (_authorizations[p.paymentId].status != AuthStatus.None) revert PaymentIdAlreadyUsed(p.paymentId);

        _checkLive(p.workspaceId, p.agentId, p.providerId, p.payTo, p.asset, p.hook, p.hookDataHash, p.policyHash, p.policyVersion, p.amountBaseUnits);

        IAegoraRegistry.AgentAssetLimit memory limit = registry.getAgentAssetLimit(p.agentId, p.asset);
        if (!limit.configured) revert LimitNotConfigured();
        if (p.amountBaseUnits > limit.hardLimitBaseUnits) revert HardLimitExceeded(p.amountBaseUnits, limit.hardLimitBaseUnits);

        uint8 approverCount;
        bool mustVerify = p.requiresApproval || p.amountBaseUnits > limit.autonomousLimitBaseUnits;
        if (mustVerify) {
            approverCount = _verifyApprovals(p, approverSignatures);
        } else if (approverSignatures.length != 0) {
            revert UnexpectedApprovals();
        }

        _authorizations[p.paymentId] = Authorization({
            status: AuthStatus.Authorized,
            workspaceId: p.workspaceId,
            agentId: p.agentId,
            providerId: p.providerId,
            payTo: p.payTo,
            asset: p.asset,
            amountBaseUnits: p.amountBaseUnits,
            policyHash: p.policyHash,
            policyVersion: p.policyVersion,
            requestFingerprint: p.requestFingerprint,
            approvalRef: p.approvalRef,
            hook: p.hook,
            hookDataHash: p.hookDataHash,
            expiresAt: p.expiresAt,
            chainId: block.chainid,
            approverCount: approverCount,
            consumedAt: 0
        });

        emit AuthorizationRecorded(
            p.paymentId,
            p.workspaceId,
            p.agentId,
            p.providerId,
            p.payTo,
            p.asset,
            p.amountBaseUnits,
            p.policyHash,
            p.policyVersion,
            p.requestFingerprint,
            p.approvalRef,
            p.hook,
            p.hookDataHash,
            p.expiresAt,
            approverCount,
            block.chainid
        );
    }

    // ------------------------------------------------------------ EIP-712 approvals

    function hashPaymentApproval(AuthorizationParams calldata p) public view returns (bytes32) {
        return _hashTypedDataV4(
            keccak256(
                abi.encode(
                    PAYMENT_APPROVAL_TYPEHASH,
                    p.paymentId,
                    p.workspaceId,
                    p.agentId,
                    p.providerId,
                    p.payTo,
                    p.asset,
                    p.amountBaseUnits,
                    p.policyHash,
                    p.policyVersion,
                    p.requestFingerprint,
                    p.hook,
                    p.hookDataHash,
                    p.expiresAt
                )
            )
        );
    }

    /// @dev Signatures must be ordered by strictly ascending signer address. Strict ordering also rejects duplicates.
    function _verifyApprovals(AuthorizationParams calldata p, bytes[] calldata sigs) internal view returns (uint8) {
        uint256 threshold = registry.getWorkspaceApprovalThreshold(p.workspaceId);
        if (threshold == 0) revert ApprovalPolicyMissing(p.workspaceId);
        if (sigs.length < threshold) revert ApprovalsRequired(threshold, sigs.length);
        if (sigs.length > MAX_APPROVERS) revert TooManyApprovals();

        bytes32 digest = hashPaymentApproval(p);
        address last = address(0);
        for (uint256 i; i < sigs.length; ++i) {
            address signer = ECDSA.recover(digest, sigs[i]);
            if (signer <= last) revert ApproverOrderInvalid(signer);
            if (!registry.isWorkspaceApprover(p.workspaceId, signer)) revert NotWorkspaceApprover(signer);
            last = signer;
        }
        return uint8(sigs.length);
    }

    // ------------------------------------------------------------ consume / revoke

    function consume(
        bytes32 paymentId,
        bytes32 agentId,
        address payTo,
        address asset,
        uint256 amountBaseUnits,
        address hook,
        bytes32 hookDataHash
    ) external onlyRole(SETTLER_ROLE) whenNotPaused {
        Authorization storage a = _authorizations[paymentId];
        if (a.status != AuthStatus.Authorized) revert NotAuthorized(paymentId);
        if (block.timestamp > a.expiresAt) revert AuthorizationExpired(paymentId);
        if (a.chainId != block.chainid) revert ChainMismatch();
        if (
            a.agentId != agentId || a.payTo != payTo || a.asset != asset || a.amountBaseUnits != amountBaseUnits
                || a.hook != hook || a.hookDataHash != hookDataHash
        ) revert BindingMismatch(paymentId);

        _checkLive(
            a.workspaceId,
            a.agentId,
            a.providerId,
            a.payTo,
            a.asset,
            a.hook,
            a.hookDataHash,
            a.policyHash,
            a.policyVersion,
            a.amountBaseUnits
        );

        a.status = AuthStatus.Consumed;
        a.consumedAt = uint64(block.timestamp);
        emit AuthorizationConsumed(paymentId, msg.sender, a.consumedAt);
    }

    /// @dev Never paused-gated so the kill switch works during an incident (gap 8).
    function revoke(bytes32 paymentId) external {
        if (!hasRole(AUTHORIZER_ROLE, msg.sender) && !hasRole(PAUSER_ROLE, msg.sender)) revert NoRevokeRole();
        Authorization storage a = _authorizations[paymentId];
        if (a.status != AuthStatus.Authorized) revert NotAuthorized(paymentId);
        a.status = AuthStatus.Revoked;
        emit AuthorizationRevoked(paymentId, msg.sender);
    }

    // ------------------------------------------------------------ views

    function getAuthorization(bytes32 paymentId) external view returns (Authorization memory) {
        return _authorizations[paymentId];
    }

    /// @notice Pure read-only pre-check used by the controlled signer before submitting `consume`.
    function isReadyForSettlement(
        bytes32 paymentId,
        bytes32 agentId,
        address payTo,
        address asset,
        uint256 amountBaseUnits,
        address hook,
        bytes32 hookDataHash
    ) external view returns (bool) {
        Authorization storage a = _authorizations[paymentId];
        if (a.status != AuthStatus.Authorized || block.timestamp > a.expiresAt || a.chainId != block.chainid) {
            return false;
        }
        if (
            a.agentId != agentId || a.payTo != payTo || a.asset != asset || a.amountBaseUnits != amountBaseUnits
                || a.hook != hook || a.hookDataHash != hookDataHash
        ) {
            return false;
        }
        try this.checkLive(a.workspaceId, a.agentId, a.providerId, a.payTo, a.asset, a.hook, a.hookDataHash, a.policyHash, a.policyVersion, a.amountBaseUnits) {
            return true;
        } catch {
            return false;
        }
    }

    // ------------------------------------------------------------ live Registry re-check

    /// @dev Re-reads the Registry at authorize and consume time. A pause, revoke, payTo change, policy bump
    ///      or allowlist removal between the two calls must stop settlement (spec §4.3).
    function _checkLive(
        bytes32 workspaceId,
        bytes32 agentId,
        bytes32 providerId,
        address payTo,
        address asset,
        address hook,
        bytes32 hookDataHash,
        bytes32 policyHash,
        uint64 policyVersion,
        uint256 amountBaseUnits
    ) internal view {
        IAegoraRegistry.AgentRecord memory agent = registry.getAgent(agentId);
        if (agent.status != IAegoraRegistry.EntityStatus.Active) revert AgentNotActive(agentId);
        if (agent.workspaceId != workspaceId) revert WorkspaceMismatch(agentId);

        IAegoraRegistry.ProviderRecord memory provider = registry.getProvider(workspaceId, providerId);
        if (provider.status != IAegoraRegistry.EntityStatus.Active) revert ProviderNotActive(providerId);
        if (provider.payTo != payTo) revert PayToMismatch(providerId);

        if (!registry.isAssetAllowed(asset)) revert AssetNotAllowed(asset);

        if (hook != address(0)) {
            if (!registry.isHookAllowed(hook)) revert HookNotAllowed(hook);
        } else if (hookDataHash != bytes32(0)) {
            revert HookDataHashMismatch();
        }

        IAegoraRegistry.PolicyAnchor memory policy = registry.getPolicy(agentId);
        if (!policy.exists || policy.revoked) revert PolicyNotLive(agentId);
        if (policy.expiresAt != 0 && block.timestamp > policy.expiresAt) revert PolicyNotLive(agentId);
        if (policy.policyHash != policyHash || policy.version != policyVersion) revert PolicyMismatch(agentId);
        if (policy.workspaceId != workspaceId) revert WorkspaceMismatch(agentId);

        IAegoraRegistry.AgentAssetLimit memory limit = registry.getAgentAssetLimit(agentId, asset);
        if (!limit.configured) revert LimitNotConfigured();
        if (amountBaseUnits > limit.hardLimitBaseUnits) revert HardLimitExceeded(amountBaseUnits, limit.hardLimitBaseUnits);
    }

    /// @notice External wrapper so `isReadyForSettlement` can use try/catch. It is a view and changes no state.
    function checkLive(
        bytes32 workspaceId,
        bytes32 agentId,
        bytes32 providerId,
        address payTo,
        address asset,
        address hook,
        bytes32 hookDataHash,
        bytes32 policyHash,
        uint64 policyVersion,
        uint256 amountBaseUnits
    ) external view {
        _checkLive(workspaceId, agentId, providerId, payTo, asset, hook, hookDataHash, policyHash, policyVersion, amountBaseUnits);
    }
}
```

The limit is read a second time inside `_checkLive` on purpose: `consume` must reject a limit that was lowered after `authorize`. The `NoRevokeRole` error is used by `revoke` and stays.

- [ ] **Step 4: Run the tests**

```powershell
forge test --match-contract AegoraPaymentManagerTest -vv
```

Expected: all tests pass. If the `try this.checkLive` call fails to compile because it is an external call from a view function, keep the call but mark the enclosing function `view` (it already is) and confirm the compiler accepts `this.` in a view. Record the exact error if it does not, and fix it by moving `isReadyForSettlement` logic into `_checkLive` with a boolean return. Do not weaken any test.

- [ ] **Step 5: Commit**

```powershell
git add src/AegoraPaymentManager.sol test/unit/AegoraPaymentManager.t.sol
git commit -m "feat(v2): AegoraPaymentManager with bound authorizations and m-of-n EIP-712 approvals"
```

---

## Task 8: AegoraSpendVault — deposits, daily limits, withdrawals and local kill switch

**Files:**
- Create: `src/AegoraSpendVault.sol`
- Test: `test/unit/AegoraSpendVault.t.sol`

**Interfaces:**
- Consumes: `IAegoraRegistry`, `IAegoraPaymentManager` (Task 3), `AegoraRegistry` (Tasks 4–5), `AegoraPaymentManager` (Task 7).
- Produces (consumed by Tasks 9–15):
  - `constructor(address admin, address registry_, address paymentManager_)`
  - Roles: `EXECUTOR_ROLE`, `FUND_MANAGER_ROLE`, `PAUSER_ROLE`
  - `deposit(bytes32 agentId, address asset, uint256 amount)` (`whenNotPaused`, `nonReentrant`; no role)
  - `setDailyLimit(bytes32 agentId, address asset, uint256 limit)` (`FUND_MANAGER_ROLE`)
  - `withdraw(bytes32 agentId, address asset, address to, uint256 amount)` (`FUND_MANAGER_ROLE`, `nonReentrant`; works while paused)
  - `revokeAgent(bytes32 agentId)` (`PAUSER_ROLE`; not paused-gated per gap 8)
  - `pause()` / `unpause()` (`PAUSER_ROLE`)
  - Views: `balanceOf(bytes32 agentId, address asset)`, `dailyLimitOf(bytes32 agentId, address asset)`, `spentToday(bytes32 agentId, address asset)`, `isAgentRevokedLocally(bytes32 agentId)`
  - Errors: `ZeroAddress()`, `ZeroAmount()`, `AssetNotAllowed(address)`, `UnknownAgent(bytes32)`, `AgentRevokedInRegistry(bytes32)`, `AgentRevokedLocally(bytes32)`, `AlreadyRevokedLocally(bytes32)`, `InsufficientBalance(bytes32 agentId, address asset, uint256 requested, uint256 available)`, `DailyLimitExceeded(bytes32 agentId, address asset, uint256 requested, uint256 remaining)`
  - Events: `Deposited(bytes32 indexed agentId, address indexed asset, address indexed from, uint256 received)`, `Withdrawn(bytes32 indexed agentId, address indexed asset, address indexed to, uint256 amount)`, `DailyLimitSet(bytes32 indexed agentId, address indexed asset, uint256 limit)`, `AgentRevokedLocallyEvent(bytes32 indexed agentId)` (named to avoid clashing with the error), `PaymentExecuted` (added in Task 9)
  - Shared internal helper `_spendDaily(bytes32 agentId, address asset, uint256 amount)` for reuse by Task 9's execution path and the PolicyModule design (see Task 9).

- [ ] **Step 1: Write the failing tests**

Create `test/unit/AegoraSpendVault.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {AegoraTestBase} from "../helpers/AegoraTestBase.sol";
import {AegoraRegistry} from "../../src/AegoraRegistry.sol";
import {AegoraPaymentManager} from "../../src/AegoraPaymentManager.sol";
import {AegoraSpendVault} from "../../src/AegoraSpendVault.sol";
import {IAegoraRegistry} from "../../src/interfaces/IAegoraRegistry.sol";
import {MockERC20} from "../mocks/MockERC20.sol";
import {FeeOnTransferToken} from "../mocks/FeeOnTransferToken.sol";

contract AegoraSpendVaultDepositTest is AegoraTestBase {
    AegoraRegistry internal registry;
    AegoraPaymentManager internal pm;
    AegoraSpendVault internal vault;
    MockERC20 internal usdc;
    address internal funder = makeAddr("funder");

    function setUp() public {
        registry = new AegoraRegistry(admin);
        pm = new AegoraPaymentManager(admin, address(registry));
        vault = new AegoraSpendVault(admin, address(registry), address(pm));
        usdc = new MockERC20("Mock USDC", "mUSDC", 6);

        vm.startPrank(admin);
        registry.grantRole(registry.REGISTRAR_ROLE(), registrar);
        registry.grantRole(registry.PAUSER_ROLE(), pauser);
        vault.grantRole(vault.EXECUTOR_ROLE(), executor);
        vault.grantRole(vault.FUND_MANAGER_ROLE(), fundManager);
        vault.grantRole(vault.PAUSER_ROLE(), pauser);
        registry.setAssetAllowed(address(usdc), true);
        vm.stopPrank();

        vm.prank(registrar);
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));

        usdc.mint(funder, 1_000_000e6);
        vm.prank(funder);
        usdc.approve(address(vault), type(uint256).max);
    }

    function test_deposit_creditsReceivedAmount() public {
        vm.prank(funder);
        vault.deposit(AGENT, address(usdc), 500e6);
        assertEq(vault.balanceOf(AGENT, address(usdc)), 500e6);
        assertEq(usdc.balanceOf(address(vault)), 500e6);
    }

    function test_deposit_feeOnTransferCreditsBalanceDelta() public {
        FeeOnTransferToken fot = new FeeOnTransferToken(10);
        vm.prank(admin);
        registry.setAssetAllowed(address(fot), true);
        fot.mint(funder, 1_000);
        vm.startPrank(funder);
        fot.approve(address(vault), type(uint256).max);
        vault.deposit(AGENT, address(fot), 100);
        vm.stopPrank();
        assertEq(vault.balanceOf(AGENT, address(fot)), 90);
    }

    function test_deposit_rejectsDisallowedAsset() public {
        MockERC20 other = new MockERC20("Other", "OTH", 18);
        other.mint(funder, 1);
        vm.startPrank(funder);
        other.approve(address(vault), 1);
        vm.expectRevert(abi.encodeWithSelector(AegoraSpendVault.AssetNotAllowed.selector, address(other)));
        vault.deposit(AGENT, address(other), 1);
        vm.stopPrank();
    }

    function test_deposit_rejectsUnknownAgent() public {
        vm.prank(funder);
        vm.expectRevert(abi.encodeWithSelector(AegoraSpendVault.UnknownAgent.selector, bytes32("nope")));
        vault.deposit(bytes32("nope"), address(usdc), 1);
    }

    function test_deposit_rejectsZeroAmount() public {
        vm.prank(funder);
        vm.expectRevert(AegoraSpendVault.ZeroAmount.selector);
        vault.deposit(AGENT, address(usdc), 0);
    }

    function test_deposit_blockedWhenPaused() public {
        vm.prank(pauser);
        vault.pause();
        vm.prank(funder);
        vm.expectRevert();
        vault.deposit(AGENT, address(usdc), 1);
    }

    function test_setDailyLimit_isFundManagerOnly() public {
        vm.prank(stranger);
        vm.expectRevert();
        vault.setDailyLimit(AGENT, address(usdc), 100e6);

        vm.prank(fundManager);
        vault.setDailyLimit(AGENT, address(usdc), 100e6);
        assertEq(vault.dailyLimitOf(AGENT, address(usdc)), 100e6);
    }

    function test_withdraw_worksWhilePaused() public {
        vm.prank(funder);
        vault.deposit(AGENT, address(usdc), 300e6);
        vm.prank(pauser);
        vault.pause();
        vm.prank(fundManager);
        vault.withdraw(AGENT, address(usdc), payTo, 300e6);
        assertEq(usdc.balanceOf(payTo), 300e6);
        assertEq(vault.balanceOf(AGENT, address(usdc)), 0);
    }

    function test_withdraw_rejectsOverBalance() public {
        vm.prank(funder);
        vault.deposit(AGENT, address(usdc), 1e6);
        vm.prank(fundManager);
        vm.expectRevert(
            abi.encodeWithSelector(AegoraSpendVault.InsufficientBalance.selector, AGENT, address(usdc), 2e6, 1e6)
        );
        vault.withdraw(AGENT, address(usdc), payTo, 2e6);
    }

    function test_revokeAgent_blocksDepositsAndIsNotPausedGated() public {
        vm.prank(pauser);
        vault.pause();
        vm.prank(pauser);
        vault.revokeAgent(AGENT);
        assertTrue(vault.isAgentRevokedLocally(AGENT));
    }

    function test_revokeAgent_twiceReverts() public {
        vm.startPrank(pauser);
        vault.revokeAgent(AGENT);
        vm.expectRevert(abi.encodeWithSelector(AegoraSpendVault.AlreadyRevokedLocally.selector, AGENT));
        vault.revokeAgent(AGENT);
        vm.stopPrank();
    }

    function test_revokedAgentCannotReceiveDeposits() public {
        vm.prank(pauser);
        vault.revokeAgent(AGENT);
        vm.prank(funder);
        vm.expectRevert(abi.encodeWithSelector(AegoraSpendVault.AgentRevokedLocally.selector, AGENT));
        vault.deposit(AGENT, address(usdc), 1);
    }
}
```

- [ ] **Step 2: Run the tests to confirm they fail**

```powershell
forge test --match-contract AegoraSpendVaultDepositTest
```

Expected: compile failure, because `AegoraSpendVault` does not exist.

- [ ] **Step 3: Implement the contract (deposit, limits, withdraw, revoke)**

Create `src/AegoraSpendVault.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {AccessControl} from "@openzeppelin/contracts/access/AccessControl.sol";
import {Pausable} from "@openzeppelin/contracts/utils/Pausable.sol";
import {ReentrancyGuard} from "@openzeppelin/contracts/utils/ReentrancyGuard.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {SafeERC20} from "@openzeppelin/contracts/token/ERC20/utils/SafeERC20.sol";
import {IAegoraRegistry} from "./interfaces/IAegoraRegistry.sol";
import {IAegoraPaymentManager} from "./interfaces/IAegoraPaymentManager.sol";

/// @notice Multi-asset, per-agent fund custody with daily caps and a local kill switch (spec §4.4).
/// @dev Only EXECUTOR_ROLE may spend, and only after PaymentManager.consume succeeds.
contract AegoraSpendVault is AccessControl, Pausable, ReentrancyGuard {
    using SafeERC20 for IERC20;

    bytes32 public constant EXECUTOR_ROLE = keccak256("EXECUTOR_ROLE");
    bytes32 public constant FUND_MANAGER_ROLE = keccak256("FUND_MANAGER_ROLE");
    bytes32 public constant PAUSER_ROLE = keccak256("PAUSER_ROLE");

    IAegoraRegistry public immutable registry;
    IAegoraPaymentManager public immutable paymentManager;

    error ZeroAddress();
    error ZeroAmount();
    error AssetNotAllowed(address asset);
    error UnknownAgent(bytes32 agentId);
    error AgentRevokedInRegistry(bytes32 agentId);
    error AgentRevokedLocally(bytes32 agentId);
    error AlreadyRevokedLocally(bytes32 agentId);
    error InsufficientBalance(bytes32 agentId, address asset, uint256 requested, uint256 available);
    error DailyLimitExceeded(bytes32 agentId, address asset, uint256 requested, uint256 remaining);

    event Deposited(bytes32 indexed agentId, address indexed asset, address indexed from, uint256 received);
    event Withdrawn(bytes32 indexed agentId, address indexed asset, address indexed to, uint256 amount);
    event DailyLimitSet(bytes32 indexed agentId, address indexed asset, uint256 limit);
    event AgentRevokedLocallyEvent(bytes32 indexed agentId);

    mapping(bytes32 agentId => mapping(address asset => uint256)) private _balances;
    mapping(bytes32 agentId => mapping(address asset => uint256)) private _dailyLimits;
    mapping(bytes32 agentId => mapping(address asset => mapping(uint256 day => uint256))) private _spent;
    mapping(bytes32 agentId => bool) private _revokedAgents;

    constructor(address admin, address registry_, address paymentManager_) {
        if (admin == address(0) || registry_ == address(0) || paymentManager_ == address(0)) revert ZeroAddress();
        registry = IAegoraRegistry(registry_);
        paymentManager = IAegoraPaymentManager(paymentManager_);
        _grantRole(DEFAULT_ADMIN_ROLE, admin);
    }

    function pause() external onlyRole(PAUSER_ROLE) {
        _pause();
    }

    function unpause() external onlyRole(PAUSER_ROLE) {
        _unpause();
    }

    // ------------------------------------------------------------ funding

    function deposit(bytes32 agentId, address asset, uint256 amount) external whenNotPaused nonReentrant {
        if (amount == 0) revert ZeroAmount();
        if (!registry.isAssetAllowed(asset)) revert AssetNotAllowed(asset);
        _requireUsableAgent(agentId);

        uint256 before = IERC20(asset).balanceOf(address(this));
        IERC20(asset).safeTransferFrom(msg.sender, address(this), amount);
        uint256 received = IERC20(asset).balanceOf(address(this)) - before;

        _balances[agentId][asset] += received;
        emit Deposited(agentId, asset, msg.sender, received);
    }

    function setDailyLimit(bytes32 agentId, address asset, uint256 limit) external onlyRole(FUND_MANAGER_ROLE) {
        if (!registry.isAssetAllowed(asset)) revert AssetNotAllowed(asset);
        _requireUsableAgent(agentId);
        _dailyLimits[agentId][asset] = limit;
        emit DailyLimitSet(agentId, asset, limit);
    }

    // ------------------------------------------------------------ treasury

    /// @dev Works while paused and for revoked agents so the treasury can always recover funds (spec §4.4).
    function withdraw(bytes32 agentId, address asset, address to, uint256 amount)
        external
        onlyRole(FUND_MANAGER_ROLE)
        nonReentrant
    {
        if (to == address(0)) revert ZeroAddress();
        if (amount == 0) revert ZeroAmount();
        uint256 available = _balances[agentId][asset];
        if (available < amount) revert InsufficientBalance(agentId, asset, amount, available);
        _balances[agentId][asset] = available - amount;
        IERC20(asset).safeTransfer(to, amount);
        emit Withdrawn(agentId, asset, to, amount);
    }

    /// @dev Never paused-gated (gap 8). Permanent local kill switch, effective even if Registry sync lags.
    function revokeAgent(bytes32 agentId) external onlyRole(PAUSER_ROLE) {
        if (_revokedAgents[agentId]) revert AlreadyRevokedLocally(agentId);
        _revokedAgents[agentId] = true;
        emit AgentRevokedLocallyEvent(agentId);
    }

    // ------------------------------------------------------------ internal

    function _requireUsableAgent(bytes32 agentId) internal view {
        if (_revokedAgents[agentId]) revert AgentRevokedLocally(agentId);
        IAegoraRegistry.AgentRecord memory a = registry.getAgent(agentId);
        if (a.status == IAegoraRegistry.EntityStatus.None) revert UnknownAgent(agentId);
        if (a.status == IAegoraRegistry.EntityStatus.Revoked) revert AgentRevokedInRegistry(agentId);
    }

    /// @dev Counts `amount` against today's cap. Refunds never decrement this counter (spec §4.4 invariant).
    function _spendDaily(bytes32 agentId, address asset, uint256 amount) internal {
        uint256 day = block.timestamp / 1 days;
        uint256 used = _spent[agentId][asset][day];
        uint256 limit = _dailyLimits[agentId][asset];
        uint256 remaining = limit > used ? limit - used : 0;
        if (amount > remaining) revert DailyLimitExceeded(agentId, asset, amount, remaining);
        _spent[agentId][asset][day] = used + amount;
    }

    // ------------------------------------------------------------ views

    function balanceOf(bytes32 agentId, address asset) external view returns (uint256) {
        return _balances[agentId][asset];
    }

    function dailyLimitOf(bytes32 agentId, address asset) external view returns (uint256) {
        return _dailyLimits[agentId][asset];
    }

    function spentToday(bytes32 agentId, address asset) external view returns (uint256) {
        return _spent[agentId][asset][block.timestamp / 1 days];
    }

    function isAgentRevokedLocally(bytes32 agentId) external view returns (bool) {
        return _revokedAgents[agentId];
    }
}
```

- [ ] **Step 4: Run the tests**

```powershell
forge test --match-contract AegoraSpendVaultDepositTest -vv
```

Expected: `12 passed` (the test file defines 12 tests).

Note on `test_revokedAgentCannotReceiveDeposits`: `_requireUsableAgent` checks revocation before the Registry read, and `AgentRevokedLocally` is the expected error. Passing this test confirms the ordering.

- [ ] **Step 5: Commit**

```powershell
git add src/AegoraSpendVault.sol test/unit/AegoraSpendVault.t.sol
git commit -m "feat(v2): AegoraSpendVault deposits, daily limits, withdrawals and local kill switch"
```

---

## Task 9: AegoraSpendVault — execution, hook routing and refunds

**Files:**
- Modify: `src/AegoraSpendVault.sol`
- Create: `test/mocks/MockSmartAccount.sol` (used by Task 12; created here only if needed for the fixture)
- Create: `test/helpers/ProtocolFixture.sol`
- Test: `test/unit/AegoraSpendVaultExecution.t.sol`

**Interfaces:**
- Consumes: Task 8 vault, Task 7 PaymentManager, Task 5 Registry.
- Produces:
  - `executePayment(bytes32 paymentId, bytes32 agentId, address asset, address payTo, uint256 amount, address hook, bytes calldata hookData)` (`EXECUTOR_ROLE`, `whenNotPaused`, `nonReentrant`)
  - `refundFromHook(bytes32 agentId, address asset, uint256 amount)` (`nonReentrant`; caller must be an allowlisted hook; not paused-gated)
  - Event `PaymentExecuted(bytes32 indexed paymentId, bytes32 indexed agentId, address indexed asset, address payTo, uint256 amount, address hook, uint256 hookReceived)`
  - Event `RefundCredited(bytes32 indexed agentId, address indexed asset, address indexed hook, uint256 received)`
  - Errors: `UnexpectedHookData()`, `HookNotAllowed(address)`, `ZeroReceived()`, `ZeroHookRecipient()`, `CallerNotHook(address)`.
  - `ProtocolFixture` (test helper): deploys Registry, EvidenceRegistry, PaymentManager, SpendVault, USDC/EURC mocks; wires roles; registers agent, provider, policy, limits, approvers, threshold 2. Used by Tasks 10–15.

- [ ] **Step 1: Write the fixture**

Create `test/helpers/ProtocolFixture.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {AegoraTestBase} from "./AegoraTestBase.sol";
import {AegoraRegistry} from "../../src/AegoraRegistry.sol";
import {AegoraEvidenceRegistry} from "../../src/AegoraEvidenceRegistry.sol";
import {AegoraPaymentManager} from "../../src/AegoraPaymentManager.sol";
import {AegoraSpendVault} from "../../src/AegoraSpendVault.sol";
import {IAegoraRegistry} from "../../src/interfaces/IAegoraRegistry.sol";
import {IAegoraPaymentManager} from "../../src/interfaces/IAegoraPaymentManager.sol";
import {MockERC20} from "../mocks/MockERC20.sol";

/// @dev Deploys and wires the core protocol. Later tasks extend this with escrow, executor and module.
abstract contract ProtocolFixture is AegoraTestBase {
    uint256 internal constant HARD_LIMIT = 1_000e6;
    uint256 internal constant AUTONOMOUS_LIMIT = 100e6;

    AegoraRegistry internal registry;
    AegoraEvidenceRegistry internal evidence;
    AegoraPaymentManager internal pm;
    AegoraSpendVault internal vault;
    MockERC20 internal usdc;
    MockERC20 internal eurc;

    function _deployCore() internal {
        registry = new AegoraRegistry(admin);
        evidence = new AegoraEvidenceRegistry(admin);
        pm = new AegoraPaymentManager(admin, address(registry));
        vault = new AegoraSpendVault(admin, address(registry), address(pm));
        usdc = new MockERC20("Mock USDC", "mUSDC", 6);
        eurc = new MockERC20("Mock EURC", "mEURC", 6);

        vm.startPrank(admin);
        registry.grantRole(registry.REGISTRAR_ROLE(), registrar);
        registry.grantRole(registry.PAUSER_ROLE(), pauser);
        evidence.grantRole(evidence.EVIDENCE_ANCHOR_ROLE(), evidenceAnchor);
        pm.grantRole(pm.AUTHORIZER_ROLE(), authorizer);
        pm.grantRole(pm.SETTLER_ROLE(), address(vault));
        pm.grantRole(pm.PAUSER_ROLE(), pauser);
        vault.grantRole(vault.EXECUTOR_ROLE(), executor);
        vault.grantRole(vault.FUND_MANAGER_ROLE(), fundManager);
        vault.grantRole(vault.PAUSER_ROLE(), pauser);
        registry.setAssetAllowed(address(usdc), true);
        registry.setAssetAllowed(address(eurc), true);
        vm.stopPrank();

        vm.startPrank(registrar);
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));
        registry.setAgentAssetLimits(AGENT, address(usdc), HARD_LIMIT, AUTONOMOUS_LIMIT);
        registry.setAgentAssetLimits(AGENT, address(eurc), HARD_LIMIT, AUTONOMOUS_LIMIT);
        registry.registerProvider(WORKSPACE, PROVIDER, payTo, keccak256("provider"));
        registry.anchorPolicy(AGENT, POLICY_HASH, 1, 0);
        registry.setWorkspaceApprover(WORKSPACE, vm.addr(APPROVER_A_KEY), true);
        registry.setWorkspaceApprover(WORKSPACE, vm.addr(APPROVER_B_KEY), true);
        registry.setWorkspaceApprover(WORKSPACE, vm.addr(APPROVER_C_KEY), true);
        registry.setWorkspaceApprovalThreshold(WORKSPACE, 2);
        vm.stopPrank();

        vm.prank(fundManager);
        vault.setDailyLimit(AGENT, address(usdc), 500e6);
    }

    function _params(bytes32 id, address asset, uint256 amount, address hook, bytes32 hookDataHash)
        internal
        view
        returns (IAegoraPaymentManager.AuthorizationParams memory p)
    {
        p = IAegoraPaymentManager.AuthorizationParams({
            paymentId: id,
            workspaceId: WORKSPACE,
            agentId: AGENT,
            providerId: PROVIDER,
            payTo: payTo,
            asset: asset,
            amountBaseUnits: amount,
            policyHash: POLICY_HASH,
            policyVersion: 1,
            requestFingerprint: keccak256(abi.encode(id)),
            approvalRef: bytes32(0),
            hook: hook,
            hookDataHash: hookDataHash,
            expiresAt: uint64(block.timestamp + 1 days),
            requiresApproval: false
        });
    }

    /// @dev Authorizes an autonomous payment (amount <= autonomous limit, no approvals).
    function _authorizeAutonomous(bytes32 id, address asset, uint256 amount, address hook, bytes32 hookDataHash) internal {
        bytes[] memory none = new bytes[](0);
        vm.prank(authorizer);
        pm.authorize(_params(id, asset, amount, hook, hookDataHash), none);
    }

    /// @dev Authorizes a payment above the autonomous limit with two of three approver signatures.
    function _authorizeApproved(bytes32 id, address asset, uint256 amount) internal {
        IAegoraPaymentManager.AuthorizationParams memory p = _params(id, asset, amount, address(0), bytes32(0));
        uint256[] memory keys = new uint256[](2);
        keys[0] = APPROVER_A_KEY;
        keys[1] = APPROVER_B_KEY;
        bytes[] memory sigs = _sortedApprovals(keys, pm.hashPaymentApproval(p));
        vm.prank(authorizer);
        pm.authorize(p, sigs);
    }
}
```

- [ ] **Step 2: Write the failing tests**

Create `test/unit/AegoraSpendVaultExecution.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {ProtocolFixture} from "../helpers/ProtocolFixture.sol";
import {AegoraSpendVault} from "../../src/AegoraSpendVault.sol";
import {MockSettlementHook} from "../mocks/MockSettlementHook.sol";
import {FeeOnTransferToken} from "../mocks/FeeOnTransferToken.sol";

contract AegoraSpendVaultExecutionTest is ProtocolFixture {
    MockSettlementHook internal hook;
    address internal funder = makeAddr("funder");

    function setUp() public {
        _deployCore();
        hook = new MockSettlementHook();
        vm.prank(admin);
        registry.setHookAllowed(address(hook), true);
        usdc.mint(funder, 10_000e6);
        vm.startPrank(funder);
        usdc.approve(address(vault), type(uint256).max);
        vault.deposit(AGENT, address(usdc), 2_000e6);
        vm.stopPrank();
    }

    function test_instantSettlementTransfersToPayTo() public {
        _authorizeAutonomous(bytes32("p1"), address(usdc), 50e6, address(0), bytes32(0));
        vm.prank(executor);
        vault.executePayment(bytes32("p1"), AGENT, address(usdc), payTo, 50e6, address(0), "");
        assertEq(usdc.balanceOf(payTo), 50e6);
        assertEq(vault.balanceOf(AGENT, address(usdc)), 1_950e6);
        assertEq(vault.spentToday(AGENT, address(usdc)), 50e6);
    }

    function test_hookSettlementRoutesToHookAndCallsOnSettled() public {
        bytes memory data = abi.encode(stranger, uint64(block.timestamp + 1 days), keccak256("terms"));
        bytes32 dataHash = keccak256(data);
        _authorizeAutonomous(bytes32("p2"), address(usdc), 40e6, address(hook), dataHash);
        vm.prank(executor);
        vault.executePayment(bytes32("p2"), AGENT, address(usdc), payTo, 40e6, address(hook), data);
        assertEq(usdc.balanceOf(address(hook)), 40e6);
        assertEq(hook.callCount(), 1);
        assertEq(usdc.balanceOf(payTo), 0);
    }

    function test_hookWithoutAllowlistReverts() public {
        MockSettlementHook rogue = new MockSettlementHook();
        bytes memory data = abi.encode(stranger, uint64(block.timestamp + 1 days), keccak256("t"));
        _authorizeAutonomous(bytes32("p3"), address(usdc), 1e6, address(rogue), keccak256(data));
        vm.prank(executor);
        vm.expectRevert(abi.encodeWithSelector(AegoraSpendVault.HookNotAllowed.selector, address(rogue)));
        vault.executePayment(bytes32("p3"), AGENT, address(usdc), payTo, 1e6, address(rogue), data);
    }

    function test_hookDataWithoutHookReverts() public {
        _authorizeAutonomous(bytes32("p4"), address(usdc), 1e6, address(0), bytes32(0));
        vm.prank(executor);
        vm.expectRevert(AegoraSpendVault.UnexpectedHookData.selector);
        vault.executePayment(bytes32("p4"), AGENT, address(usdc), payTo, 1e6, address(0), hex"01");
    }

    function test_executeRequiresExecutorRole() public {
        _authorizeAutonomous(bytes32("p5"), address(usdc), 1e6, address(0), bytes32(0));
        vm.prank(stranger);
        vm.expectRevert();
        vault.executePayment(bytes32("p5"), AGENT, address(usdc), payTo, 1e6, address(0), "");
    }

    function test_dailyCapBlocksOverspendAndResetsNextDay() public {
        vm.prank(fundManager);
        vault.setDailyLimit(AGENT, address(usdc), 100e6);
        _authorizeAutonomous(bytes32("d1"), address(usdc), 60e6, address(0), bytes32(0));
        _authorizeAutonomous(bytes32("d2"), address(usdc), 60e6, address(0), bytes32(0));
        vm.startPrank(executor);
        vault.executePayment(bytes32("d1"), AGENT, address(usdc), payTo, 60e6, address(0), "");
        vm.expectRevert(
            abi.encodeWithSelector(AegoraSpendVault.DailyLimitExceeded.selector, AGENT, address(usdc), 60e6, 40e6)
        );
        vault.executePayment(bytes32("d2"), AGENT, address(usdc), payTo, 60e6, address(0), "");
        vm.stopPrank();

        vm.warp(block.timestamp + 1 days);
        vm.prank(executor);
        vault.executePayment(bytes32("d2"), AGENT, address(usdc), payTo, 60e6, address(0), "");
        assertEq(vault.spentToday(AGENT, address(usdc)), 60e6);
    }

    function test_pausedVaultBlocksExecution() public {
        _authorizeAutonomous(bytes32("pz"), address(usdc), 1e6, address(0), bytes32(0));
        vm.prank(pauser);
        vault.pause();
        vm.prank(executor);
        vm.expectRevert();
        vault.executePayment(bytes32("pz"), AGENT, address(usdc), payTo, 1e6, address(0), "");
    }

    function test_revokedAgentCannotExecute() public {
        _authorizeAutonomous(bytes32("rv"), address(usdc), 1e6, address(0), bytes32(0));
        vm.prank(pauser);
        vault.revokeAgent(AGENT);
        vm.prank(executor);
        vm.expectRevert(abi.encodeWithSelector(AegoraSpendVault.AgentRevokedLocally.selector, AGENT));
        vault.executePayment(bytes32("rv"), AGENT, address(usdc), payTo, 1e6, address(0), "");
    }

    function test_refundFromHookCreditsWithoutResettingSpent() public {
        bytes memory data = abi.encode(stranger, uint64(block.timestamp + 1 days), keccak256("t"));
        _authorizeAutonomous(bytes32("rf"), address(usdc), 30e6, address(hook), keccak256(data));
        vm.prank(executor);
        vault.executePayment(bytes32("rf"), AGENT, address(usdc), payTo, 30e6, address(hook), data);
        uint256 spentBefore = vault.spentToday(AGENT, address(usdc));

        // The hook (allowlisted) returns 30e6 to the vault through refundFromHook.
        vm.startPrank(address(hook));
        usdc.mint(address(hook), 30e6);
        usdc.approve(address(vault), 30e6);
        vault.refundFromHook(AGENT, address(usdc), 30e6);
        vm.stopPrank();

        assertEq(vault.spentToday(AGENT, address(usdc)), spentBefore);
        assertEq(vault.balanceOf(AGENT, address(usdc)), 2_000e6);
    }

    function test_refundFromNonHookReverts() public {
        vm.prank(stranger);
        vm.expectRevert(abi.encodeWithSelector(AegoraSpendVault.CallerNotHook.selector, stranger));
        vault.refundFromHook(AGENT, address(usdc), 1);
    }

    function test_feeOnTransferHookCountsReceivedAmount() public {
        FeeOnTransferToken fot = new FeeOnTransferToken(10);
        vm.prank(admin);
        registry.setAssetAllowed(address(fot), true);
        vm.prank(admin);
        registry.setAgentAssetLimits(AGENT, address(fot), HARD_LIMIT, AUTONOMOUS_LIMIT);
        fot.mint(funder, 1_000);
        vm.startPrank(funder);
        fot.approve(address(vault), type(uint256).max);
        vault.deposit(AGENT, address(fot), 500);
        vm.stopPrank();

        bytes memory data = abi.encode(stranger, uint64(block.timestamp + 1 days), keccak256("t"));
        _authorizeAutonomous(bytes32("fot"), address(fot), 100, address(hook), keccak256(data));
        vm.prank(executor);
        vault.executePayment(bytes32("fot"), AGENT, address(fot), payTo, 100, address(hook), data);
        assertEq(hook.callCount(), 1);
        (, , , , , uint256 amount, ) = hook.calls(0);
        assertEq(amount, 90);
    }
}
```

Note: the fee-on-transfer test assumes `MockSettlementHook.calls(0)` returns the tuple in field order. Since `Call` has 7 fields (`paymentId`, `workspaceId`, `agentId`, `payTo`, `asset`, `amount`, `hookData`), the destructuring above reads the `amount` field at index 5. Adjust the destructuring if the field order in `MockSettlementHook.Call` changes.

- [ ] **Step 3: Run the tests to confirm they fail**

```powershell
forge test --match-contract AegoraSpendVaultExecutionTest
```

Expected: compile failure, because `executePayment`, `refundFromHook`, and the new errors do not exist yet.

- [ ] **Step 4: Implement execution and refunds**

Add to `src/AegoraSpendVault.sol`. First add these errors and events next to the existing ones:

```solidity
    error UnexpectedHookData();
    error HookNotAllowed(address hook);
    error ZeroReceived();
    error CallerNotHook(address caller);

    event PaymentExecuted(
        bytes32 indexed paymentId,
        bytes32 indexed agentId,
        address indexed asset,
        address payTo,
        uint256 amount,
        address hook,
        uint256 hookReceived
    );
    event RefundCredited(bytes32 indexed agentId, address indexed asset, address indexed hook, uint256 received);
```

Add these imports at the top of the file:

```solidity
import {IAegoraSettlementHook} from "./interfaces/IAegoraSettlementHook.sol";
```

Then add these functions before the `// ------------------------------------------------------------ views` section:

```solidity
    // ------------------------------------------------------------ execution

    /// @dev Effects before interactions. PaymentManager.consume is the authorization gate: if it reverts, the
    ///      whole call reverts and no balance or counter changes persist.
    function executePayment(
        bytes32 paymentId,
        bytes32 agentId,
        address asset,
        address payTo_,
        uint256 amount,
        address hook,
        bytes calldata hookData
    ) external onlyRole(EXECUTOR_ROLE) whenNotPaused nonReentrant {
        if (_revokedAgents[agentId]) revert AgentRevokedLocally(agentId);
        if (amount == 0) revert ZeroAmount();
        if (hook == address(0) && hookData.length != 0) revert UnexpectedHookData();

        uint256 available = _balances[agentId][asset];
        if (available < amount) revert InsufficientBalance(agentId, asset, amount, available);
        _spendDaily(agentId, asset, amount);

        _balances[agentId][asset] = available - amount;

        bytes32 hookDataHash = hook == address(0) ? bytes32(0) : keccak256(hookData);
        paymentManager.consume(paymentId, agentId, payTo_, asset, amount, hook, hookDataHash);

        uint256 hookReceived;
        if (hook == address(0)) {
            IERC20(asset).safeTransfer(payTo_, amount);
        } else {
            if (!registry.isHookAllowed(hook)) revert HookNotAllowed(hook);
            bytes32 workspaceId = registry.getAgent(agentId).workspaceId;
            uint256 hookBefore = IERC20(asset).balanceOf(hook);
            IERC20(asset).safeTransfer(hook, amount);
            hookReceived = IERC20(asset).balanceOf(hook) - hookBefore;
            if (hookReceived == 0) revert ZeroReceived();
            IAegoraSettlementHook(hook).onSettled(paymentId, workspaceId, agentId, payTo_, asset, hookReceived, hookData);
        }

        emit PaymentExecuted(paymentId, agentId, asset, payTo_, amount, hook, hookReceived);
    }

    /// @notice Allowlisted hooks return funds here (escrow refunds). Deliberately does not reset daily spend.
    /// @dev Not paused-gated: refunds must flow during an incident (gap 8).
    function refundFromHook(bytes32 agentId, address asset, uint256 amount) external nonReentrant {
        if (!registry.isHookAllowed(msg.sender)) revert CallerNotHook(msg.sender);
        if (amount == 0) revert ZeroAmount();
        if (!registry.isAssetAllowed(asset)) revert AssetNotAllowed(asset);
        _requireUsableAgent(agentId);

        uint256 before = IERC20(asset).balanceOf(address(this));
        IERC20(asset).safeTransferFrom(msg.sender, address(this), amount);
        uint256 received = IERC20(asset).balanceOf(address(this)) - before;

        _balances[agentId][asset] += received;
        emit RefundCredited(agentId, asset, msg.sender, received);
    }
```

Also add the `using` directive if not already present: `using SafeERC20 for IERC20;` is already in the Task 8 code.

Note `hookReceived` and the `PaymentExecuted` event: when `hook == 0`, `hookReceived` is 0.

- [ ] **Step 5: Run all vault tests**

```powershell
forge test --match-contract AegoraSpendVault -vv
```

Expected: all tests from Task 8 and Task 9 pass.

- [ ] **Step 6: Commit**

```powershell
git add src/AegoraSpendVault.sol test/helpers/ProtocolFixture.sol test/unit/AegoraSpendVaultExecution.t.sol
git commit -m "feat(v2): SpendVault execution with hook routing, refunds and protocol fixture"
```

---

## Task 10: AegoraEscrowHook — deliverable escrow with evaluator, dispute and expiry

**Files:**
- Create: `src/hooks/AegoraEscrowHook.sol`
- Modify: `test/helpers/ProtocolFixture.sol` (add `escrow` field, deploy, allowlist, and roles)
- Test: `test/unit/AegoraEscrowHook.t.sol`

**Interfaces:**
- Consumes: `IAegoraSettlementHook` (Task 3), `IAegoraSpendVault` (Task 3), `IAegoraRegistry` (Task 3), `AegoraSpendVault` (Tasks 8–9).
- Produces:
  - `constructor(address admin, address registry_, address vault_)`
  - Roles: `DISPUTE_RESOLVER_ROLE`, `PAUSER_ROLE`
  - `onSettled(...)` (only the immutable `vault`; `whenNotPaused`)
  - `submitDeliverable(bytes32 paymentId, bytes32 deliverableHash)` (only the `payTo` of a `Funded` escrow, before `deadline`)
  - `release(bytes32 paymentId)` (`evaluator` or active workspace approver; `Funded` or `Submitted`; `whenNotPaused`)
  - `dispute(bytes32 paymentId, bytes32 reasonHash)` (`evaluator`, `PAUSER_ROLE`, or active workspace approver; `Funded` or `Submitted`)
  - `resolveDispute(bytes32 paymentId, bool releaseToProvider)` (`DISPUTE_RESOLVER_ROLE`; `Disputed` only)
  - `refundExpired(bytes32 paymentId)` (anyone; `Funded` after `deadline`, or `Submitted` after `deadline + 7 days`)
  - `getEscrow(bytes32 paymentId) returns (EscrowRecord memory)`, `totalEscrowed(address asset) returns (uint256)`
  - `EscrowStatus { None, Funded, Submitted, Released, Disputed, Refunded }`, `EscrowRecord`
  - Errors: `OnlyVault(address caller)`, `EscrowAlreadyExists(bytes32)`, `ZeroEvaluator()`, `DeadlineNotInFuture(uint64)`, `Insolvent(address asset)`, `UnknownEscrow(bytes32)`, `InvalidState(bytes32 paymentId, EscrowStatus current)`, `NotDeliverer(address)`, `NotReleaser(address)`, `NotDisputer(address)`, `DeadlinePassed(bytes32)`, `DeadlineNotPassed(bytes32)`, `ZeroAddress()`
  - Events: `EscrowFunded(bytes32 indexed paymentId, bytes32 indexed workspaceId, bytes32 indexed agentId, address payTo, address asset, uint256 amount, address evaluator, uint64 deadline, bytes32 termsHash)`, `DeliverableSubmitted(bytes32 indexed paymentId, bytes32 deliverableHash)`, `EscrowReleased(bytes32 indexed paymentId, address indexed payTo, uint256 amount, address by)`, `EscrowDisputed(bytes32 indexed paymentId, bytes32 reasonHash, address by)`, `DisputeResolved(bytes32 indexed paymentId, bool releasedToProvider)`, `EscrowRefunded(bytes32 indexed paymentId, bool expired)`

- [ ] **Step 1: Extend the fixture**

In `test/helpers/ProtocolFixture.sol`, add the field and deployment. Add the import `import {AegoraEscrowHook} from "../../src/hooks/AegoraEscrowHook.sol";`, the field `AegoraEscrowHook internal escrow;`, and the following block at the end of `_deployCore()`:

```solidity
        escrow = new AegoraEscrowHook(admin, address(registry), address(vault));
        vm.startPrank(admin);
        registry.setHookAllowed(address(escrow), true);
        escrow.grantRole(escrow.DISPUTE_RESOLVER_ROLE(), disputeResolver);
        escrow.grantRole(escrow.PAUSER_ROLE(), pauser);
        vm.stopPrank();
```

- [ ] **Step 2: Write the failing tests**

Create `test/unit/AegoraEscrowHook.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {ProtocolFixture} from "../helpers/ProtocolFixture.sol";
import {AegoraEscrowHook} from "../../src/hooks/AegoraEscrowHook.sol";

contract AegoraEscrowHookTest is ProtocolFixture {
    address internal evaluator = makeAddr("evaluator");
    address internal funder = makeAddr("funder");
    bytes32 internal constant TERMS = keccak256("terms:v1");
    bytes32 internal constant DELIVERABLE = keccak256("deliverable");
    bytes32 internal constant REASON = keccak256("reason");
    uint256 internal constant ESCROW_AMOUNT = 200e6;
    uint64 internal deadline;

    function setUp() public {
        _deployCore();
        usdc.mint(funder, 10_000e6);
        vm.startPrank(funder);
        usdc.approve(address(vault), type(uint256).max);
        vault.deposit(AGENT, address(usdc), 2_000e6);
        vm.stopPrank();
        deadline = uint64(block.timestamp + 3 days);
    }

    function _fund(bytes32 id) internal {
        bytes memory data = abi.encode(evaluator, deadline, TERMS);
        _authorizeApprovedWithHook(id, ESCROW_AMOUNT, data);
        vm.prank(executor);
        vault.executePayment(id, AGENT, address(usdc), payTo, ESCROW_AMOUNT, address(escrow), data);
    }

    function _authorizeApprovedWithHook(bytes32 id, uint256 amount, bytes memory data) internal {
        // Escrow amount is above the autonomous limit, so it requires two approver signatures.
        _authorizeApprovedFull(id, amount, address(escrow), keccak256(data));
    }

    function test_fundingCreatesFundedEscrow() public {
        _fund(bytes32("e1"));
        AegoraEscrowHook.EscrowRecord memory r = escrow.getEscrow(bytes32("e1"));
        assertEq(uint8(r.status), uint8(AegoraEscrowHook.EscrowStatus.Funded));
        assertEq(r.evaluator, evaluator);
        assertEq(r.amount, ESCROW_AMOUNT);
        assertEq(escrow.totalEscrowed(address(usdc)), ESCROW_AMOUNT);
    }

    function test_happyPath_submitThenReleaseByEvaluator() public {
        _fund(bytes32("e2"));
        vm.prank(payTo);
        escrow.submitDeliverable(bytes32("e2"), DELIVERABLE);
        vm.prank(evaluator);
        escrow.release(bytes32("e2"));
        assertEq(usdc.balanceOf(payTo), ESCROW_AMOUNT);
        assertEq(escrow.totalEscrowed(address(usdc)), 0);
        assertEq(uint8(escrow.getEscrow(bytes32("e2")).status), uint8(AegoraEscrowHook.EscrowStatus.Released));
    }

    function test_releaseByActiveWorkspaceApprover() public {
        _fund(bytes32("e3"));
        vm.prank(vm.addr(APPROVER_A_KEY));
        escrow.release(bytes32("e3"));
        assertEq(usdc.balanceOf(payTo), ESCROW_AMOUNT);
    }

    function test_releaseByStrangerReverts() public {
        _fund(bytes32("e4"));
        vm.prank(stranger);
        vm.expectRevert(abi.encodeWithSelector(AegoraEscrowHook.NotReleaser.selector, stranger));
        escrow.release(bytes32("e4"));
    }

    function test_submitByNonProviderReverts() public {
        _fund(bytes32("e5"));
        vm.prank(stranger);
        vm.expectRevert(abi.encodeWithSelector(AegoraEscrowHook.NotDeliverer.selector, stranger));
        escrow.submitDeliverable(bytes32("e5"), DELIVERABLE);
    }

    function test_disputeFreezesRelease() public {
        _fund(bytes32("e6"));
        vm.prank(evaluator);
        escrow.dispute(bytes32("e6"), REASON);
        vm.prank(evaluator);
        vm.expectRevert(
            abi.encodeWithSelector(AegoraEscrowHook.InvalidState.selector, bytes32("e6"), AegoraEscrowHook.EscrowStatus.Disputed)
        );
        escrow.release(bytes32("e6"));
    }

    function test_resolveDisputeRefundsVaultAndRestoresBalance() public {
        _fund(bytes32("e7"));
        uint256 vaultBefore = vault.balanceOf(AGENT, address(usdc));
        vm.prank(evaluator);
        escrow.dispute(bytes32("e7"), REASON);
        vm.prank(disputeResolver);
        escrow.resolveDispute(bytes32("e7"), false);
        assertEq(vault.balanceOf(AGENT, address(usdc)), vaultBefore + ESCROW_AMOUNT);
        assertEq(escrow.totalEscrowed(address(usdc)), 0);
        assertEq(uint8(escrow.getEscrow(bytes32("e7")).status), uint8(AegoraEscrowHook.EscrowStatus.Refunded));
    }

    function test_resolveDisputeReleaseToProvider() public {
        _fund(bytes32("e8"));
        vm.prank(evaluator);
        escrow.dispute(bytes32("e8"), REASON);
        vm.prank(disputeResolver);
        escrow.resolveDispute(bytes32("e8"), true);
        assertEq(usdc.balanceOf(payTo), ESCROW_AMOUNT);
    }

    function test_resolveDisputeRequiresResolverRole() public {
        _fund(bytes32("e9"));
        vm.prank(evaluator);
        escrow.dispute(bytes32("e9"), REASON);
        vm.prank(stranger);
        vm.expectRevert();
        escrow.resolveDispute(bytes32("e9"), true);
    }

    function test_refundExpiredFundedAfterDeadlineDoesNotResetSpent() public {
        _fund(bytes32("e10"));
        uint256 spentBefore = vault.spentToday(AGENT, address(usdc));
        vm.warp(deadline + 1);
        escrow.refundExpired(bytes32("e10"));
        assertEq(vault.spentToday(AGENT, address(usdc)), spentBefore);
        assertEq(vault.balanceOf(AGENT, address(usdc)), 2_000e6);
        assertEq(uint8(escrow.getEscrow(bytes32("e10")).status), uint8(AegoraEscrowHook.EscrowStatus.Refunded));
    }

    function test_refundExpiredBeforeDeadlineReverts() public {
        _fund(bytes32("e11"));
        vm.expectRevert(abi.encodeWithSelector(AegoraEscrowHook.DeadlineNotPassed.selector, bytes32("e11")));
        escrow.refundExpired(bytes32("e11"));
    }

    function test_refundExpiredSubmittedNeedsSevenDayGrace() public {
        _fund(bytes32("e12"));
        vm.prank(payTo);
        escrow.submitDeliverable(bytes32("e12"), DELIVERABLE);
        vm.warp(deadline + 1 days);
        vm.expectRevert(abi.encodeWithSelector(AegoraEscrowHook.DeadlineNotPassed.selector, bytes32("e12")));
        escrow.refundExpired(bytes32("e12"));
        vm.warp(deadline + 7 days + 1);
        escrow.refundExpired(bytes32("e12"));
        assertEq(uint8(escrow.getEscrow(bytes32("e12")).status), uint8(AegoraEscrowHook.EscrowStatus.Refunded));
    }

    function test_onSettledOnlyCallableByVault() public {
        vm.prank(stranger);
        vm.expectRevert(abi.encodeWithSelector(AegoraEscrowHook.OnlyVault.selector, stranger));
        escrow.onSettled(bytes32("x"), WORKSPACE, AGENT, payTo, address(usdc), 1, abi.encode(evaluator, deadline, TERMS));
    }

    function test_onSettledRejectsZeroEvaluatorAndPastDeadline() public {
        // Only the vault can call onSettled. Exercise the validation through a real vault call.
        bytes memory badEvaluator = abi.encode(address(0), deadline, TERMS);
        _authorizeApprovedFull(bytes32("bad1"), ESCROW_AMOUNT, address(escrow), keccak256(badEvaluator));
        vm.prank(executor);
        vm.expectRevert(AegoraEscrowHook.ZeroEvaluator.selector);
        vault.executePayment(bytes32("bad1"), AGENT, address(usdc), payTo, ESCROW_AMOUNT, address(escrow), badEvaluator);

        bytes memory pastDeadline = abi.encode(evaluator, uint64(block.timestamp), TERMS);
        _authorizeApprovedFull(bytes32("bad2"), ESCROW_AMOUNT, address(escrow), keccak256(pastDeadline));
        vm.prank(executor);
        vm.expectRevert(abi.encodeWithSelector(AegoraEscrowHook.DeadlineNotInFuture.selector, uint64(block.timestamp)));
        vault.executePayment(bytes32("bad2"), AGENT, address(usdc), payTo, ESCROW_AMOUNT, address(escrow), pastDeadline);
    }

    function test_pauseBlocksRelease() public {
        _fund(bytes32("e13"));
        vm.prank(pauser);
        escrow.pause();
        vm.prank(evaluator);
        vm.expectRevert();
        escrow.release(bytes32("e13"));
    }
}
```

This test file uses `_authorizeApprovedFull(id, amount, hook, hookDataHash)`, a fixture helper that takes a hook and a hook-data hash. Add it to `test/helpers/ProtocolFixture.sol`:

```solidity
    /// @dev Like `_authorizeApproved`, but with a hook and hook-data hash bound into the approval.
    function _authorizeApprovedFull(bytes32 id, uint256 amount, address hook, bytes32 hookDataHash) internal {
        IAegoraPaymentManager.AuthorizationParams memory p = _params(id, address(usdc), amount, hook, hookDataHash);
        uint256[] memory keys = new uint256[](2);
        keys[0] = APPROVER_A_KEY;
        keys[1] = APPROVER_B_KEY;
        bytes[] memory sigs = _sortedApprovals(keys, pm.hashPaymentApproval(p));
        vm.prank(authorizer);
        pm.authorize(p, sigs);
    }
```

Note: `_authorizeApproved` in Task 9 can delegate to this helper with `hook = 0`.

- [ ] **Step 3: Run the tests to confirm they fail**

```powershell
forge test --match-contract AegoraEscrowHookTest
```

Expected: compile failure, because `AegoraEscrowHook` does not exist.

- [ ] **Step 4: Implement the escrow hook**

Create `src/hooks/AegoraEscrowHook.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {AccessControl} from "@openzeppelin/contracts/access/AccessControl.sol";
import {Pausable} from "@openzeppelin/contracts/utils/Pausable.sol";
import {ReentrancyGuard} from "@openzeppelin/contracts/utils/ReentrancyGuard.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {SafeERC20} from "@openzeppelin/contracts/token/ERC20/utils/SafeERC20.sol";
import {IAegoraRegistry} from "../interfaces/IAegoraRegistry.sol";
import {IAegoraSettlementHook} from "../interfaces/IAegoraSettlementHook.sol";
import {IAegoraSpendVault} from "../interfaces/IAegoraSpendVault.sol";

/// @notice Deliverable escrow for agent jobs (spec §4.5). Instant settlement is used when no hook is set.
contract AegoraEscrowHook is AccessControl, Pausable, ReentrancyGuard, IAegoraSettlementHook {
    using SafeERC20 for IERC20;

    bytes32 public constant DISPUTE_RESOLVER_ROLE = keccak256("DISPUTE_RESOLVER_ROLE");
    bytes32 public constant PAUSER_ROLE = keccak256("PAUSER_ROLE");

    /// @dev Gap 7: a submitted escrow that nobody releases or disputes is refundable after this grace period.
    uint64 public constant SUBMITTED_GRACE_PERIOD = 7 days;

    enum EscrowStatus {
        None,
        Funded,
        Submitted,
        Released,
        Disputed,
        Refunded
    }

    struct EscrowRecord {
        bytes32 workspaceId;
        bytes32 agentId;
        address payTo;
        address asset;
        uint256 amount;
        address evaluator;
        uint64 deadline;
        bytes32 termsHash;
        bytes32 deliverableHash;
        EscrowStatus status;
    }

    IAegoraRegistry public immutable registry;
    address public immutable vault;

    error ZeroAddress();
    error OnlyVault(address caller);
    error EscrowAlreadyExists(bytes32 paymentId);
    error ZeroEvaluator();
    error DeadlineNotInFuture(uint64 deadline);
    error Insolvent(address asset);
    error UnknownEscrow(bytes32 paymentId);
    error InvalidState(bytes32 paymentId, EscrowStatus current);
    error NotDeliverer(address caller);
    error NotReleaser(address caller);
    error NotDisputer(address caller);
    error DeadlinePassed(bytes32 paymentId);
    error DeadlineNotPassed(bytes32 paymentId);

    event EscrowFunded(
        bytes32 indexed paymentId,
        bytes32 indexed workspaceId,
        bytes32 indexed agentId,
        address payTo,
        address asset,
        uint256 amount,
        address evaluator,
        uint64 deadline,
        bytes32 termsHash
    );
    event DeliverableSubmitted(bytes32 indexed paymentId, bytes32 deliverableHash);
    event EscrowReleased(bytes32 indexed paymentId, address indexed payTo, uint256 amount, address by);
    event EscrowDisputed(bytes32 indexed paymentId, bytes32 reasonHash, address by);
    event DisputeResolved(bytes32 indexed paymentId, bool releasedToProvider);
    event EscrowRefunded(bytes32 indexed paymentId, bool expired);

    mapping(bytes32 paymentId => EscrowRecord) private _escrows;
    mapping(address asset => uint256) private _totalEscrowed;

    constructor(address admin, address registry_, address vault_) {
        if (admin == address(0) || registry_ == address(0) || vault_ == address(0)) revert ZeroAddress();
        registry = IAegoraRegistry(registry_);
        vault = vault_;
        _grantRole(DEFAULT_ADMIN_ROLE, admin);
    }

    function pause() external onlyRole(PAUSER_ROLE) {
        _pause();
    }

    function unpause() external onlyRole(PAUSER_ROLE) {
        _unpause();
    }

    // ------------------------------------------------------------ funding

    function onSettled(
        bytes32 paymentId,
        bytes32 workspaceId,
        bytes32 agentId,
        address payTo,
        address asset,
        uint256 amount,
        bytes calldata hookData
    ) external whenNotPaused nonReentrant {
        if (msg.sender != vault) revert OnlyVault(msg.sender);
        if (_escrows[paymentId].status != EscrowStatus.None) revert EscrowAlreadyExists(paymentId);

        (address evaluator, uint64 deadline, bytes32 termsHash) = abi.decode(hookData, (address, uint64, bytes32));
        if (evaluator == address(0)) revert ZeroEvaluator();
        if (deadline <= block.timestamp) revert DeadlineNotInFuture(deadline);

        // The vault has already transferred `amount` to this contract; solvency must cover all escrows.
        if (IERC20(asset).balanceOf(address(this)) < _totalEscrowed[asset] + amount) revert Insolvent(asset);
        _totalEscrowed[asset] += amount;

        _escrows[paymentId] = EscrowRecord({
            workspaceId: workspaceId,
            agentId: agentId,
            payTo: payTo,
            asset: asset,
            amount: amount,
            evaluator: evaluator,
            deadline: deadline,
            termsHash: termsHash,
            deliverableHash: bytes32(0),
            status: EscrowStatus.Funded
        });
        emit EscrowFunded(paymentId, workspaceId, agentId, payTo, asset, amount, evaluator, deadline, termsHash);
    }

    // ------------------------------------------------------------ delivery and release

    function submitDeliverable(bytes32 paymentId, bytes32 deliverableHash) external {
        EscrowRecord storage r = _escrows[paymentId];
        if (r.status != EscrowStatus.Funded) revert InvalidState(paymentId, r.status);
        if (msg.sender != r.payTo) revert NotDeliverer(msg.sender);
        if (block.timestamp > r.deadline) revert DeadlinePassed(paymentId);
        r.deliverableHash = deliverableHash;
        r.status = EscrowStatus.Submitted;
        emit DeliverableSubmitted(paymentId, deliverableHash);
    }

    function release(bytes32 paymentId) external whenNotPaused nonReentrant {
        EscrowRecord storage r = _escrows[paymentId];
        if (r.status != EscrowStatus.Funded && r.status != EscrowStatus.Submitted) {
            revert InvalidState(paymentId, r.status);
        }
        if (msg.sender != r.evaluator && !registry.isWorkspaceApprover(r.workspaceId, msg.sender)) {
            revert NotReleaser(msg.sender);
        }
        _settleToProvider(r, EscrowStatus.Released);
        emit EscrowReleased(paymentId, r.payTo, r.amount, msg.sender);
    }

    // ------------------------------------------------------------ disputes and refunds

    function dispute(bytes32 paymentId, bytes32 reasonHash) external {
        EscrowRecord storage r = _escrows[paymentId];
        if (r.status != EscrowStatus.Funded && r.status != EscrowStatus.Submitted) {
            revert InvalidState(paymentId, r.status);
        }
        bool allowed = msg.sender == r.evaluator || hasRole(PAUSER_ROLE, msg.sender)
            || registry.isWorkspaceApprover(r.workspaceId, msg.sender);
        if (!allowed) revert NotDisputer(msg.sender);
        r.status = EscrowStatus.Disputed;
        emit EscrowDisputed(paymentId, reasonHash, msg.sender);
    }

    function resolveDispute(bytes32 paymentId, bool releaseToProvider)
        external
        onlyRole(DISPUTE_RESOLVER_ROLE)
        nonReentrant
    {
        EscrowRecord storage r = _escrows[paymentId];
        if (r.status != EscrowStatus.Disputed) revert InvalidState(paymentId, r.status);
        if (releaseToProvider) {
            _settleToProvider(r, EscrowStatus.Released);
        } else {
            _refundToVault(r, EscrowStatus.Refunded);
        }
        emit DisputeResolved(paymentId, releaseToProvider);
    }

    /// @notice Permissionless refund after expiry. Funded escrows expire at `deadline`; submitted escrows
    ///         expire only after `deadline + SUBMITTED_GRACE_PERIOD` (gap 7).
    function refundExpired(bytes32 paymentId) external nonReentrant {
        EscrowRecord storage r = _escrows[paymentId];
        if (r.status == EscrowStatus.None) revert UnknownEscrow(paymentId);
        if (r.status == EscrowStatus.Funded) {
            if (block.timestamp <= r.deadline) revert DeadlineNotPassed(paymentId);
        } else if (r.status == EscrowStatus.Submitted) {
            if (block.timestamp <= uint256(r.deadline) + SUBMITTED_GRACE_PERIOD) revert DeadlineNotPassed(paymentId);
        } else {
            revert InvalidState(paymentId, r.status);
        }
        _refundToVault(r, EscrowStatus.Refunded);
        emit EscrowRefunded(paymentId, true);
    }

    // ------------------------------------------------------------ internal

    function _settleToProvider(EscrowRecord storage r, EscrowStatus next) internal {
        uint256 amount = r.amount;
        address to = r.payTo;
        address asset = r.asset;
        r.status = next;
        _totalEscrowed[asset] -= amount;
        IERC20(asset).safeTransfer(to, amount);
    }

    function _refundToVault(EscrowRecord storage r, EscrowStatus next) internal {
        uint256 amount = r.amount;
        address asset = r.asset;
        bytes32 agentId = r.agentId;
        r.status = next;
        _totalEscrowed[asset] -= amount;
        // Gap 3: the vault pulls via transferFrom, so this contract must approve it first.
        IERC20(asset).forceApprove(vault, amount);
        IAegoraSpendVault(vault).refundFromHook(agentId, asset, amount);
    }

    // ------------------------------------------------------------ views

    function getEscrow(bytes32 paymentId) external view returns (EscrowRecord memory) {
        return _escrows[paymentId];
    }

    function totalEscrowed(address asset) external view returns (uint256) {
        return _totalEscrowed[asset];
    }
}
```

`_settleToProvider` and `_refundToVault` take only the parameters they use (`r`, `next`). The events `EscrowReleased`, `DisputeResolved` and `EscrowRefunded` are emitted by the caller functions, so the helpers do not emit and nothing is duplicated.

- [ ] **Step 5: Run the tests**

```powershell
forge test --match-contract AegoraEscrowHookTest -vv
```

Expected: `15 passed`.

If `test_onSettledRejectsZeroEvaluatorAndPastDeadline` reverts with `ZeroEvaluator` but the test expects it through the vault, confirm the vault bubbles the hook's revert. It does (the call is a plain external call with no try/catch), so the expectation holds.

- [ ] **Step 6: Commit**

```powershell
git add src/hooks/AegoraEscrowHook.sol test/helpers/ProtocolFixture.sol test/unit/AegoraEscrowHook.t.sol
git commit -m "feat(v2): AegoraEscrowHook deliverable escrow with dispute and expiry"
```

---

## Task 11: Aegora7702Executor — EIP-7702 session keys with caps and kill switches

**Files:**
- Create: `src/accounts/Aegora7702Executor.sol`
- Create: `test/mocks/MockTarget.sol` (test call target)
- Test: `test/unit/Aegora7702Executor.t.sol`

**Interfaces:**
- Consumes: `IAegoraRegistry` (Task 3).
- Produces:
  - Storage: ERC-7201 namespaced struct (`Storage { uint64 sessionEpoch; mapping(address => SessionKey) sessionKeys; }`).
  - `struct SessionKeyConfig { bytes32 agentId; address registry; address target; bytes4 selector; address allowedRecipient; uint256 maxNativeValuePerCall; uint256 maxTokenAmountPerCall; uint256 maxCumulativeTokenAmount; uint64 validAfter; uint64 validUntil; }`
  - `struct SessionKey { bool active; uint64 epoch; bytes32 agentId; address registry; address target; bytes4 selector; address allowedRecipient; uint256 maxNativeValuePerCall; uint256 maxTokenAmountPerCall; uint256 maxCumulativeTokenAmount; uint256 cumulativeTokenSpent; uint64 validAfter; uint64 validUntil; }`
  - `struct Call { address target; uint256 value; bytes data; }`
  - `setSessionKey(address key, SessionKeyConfig calldata config)` (`onlySelf`)
  - `revokeSessionKey(address key)` (`onlySelf`)
  - `incrementSessionEpoch()` (`onlySelf`)
  - `execute(address target, uint256 value, bytes calldata data) external returns (bytes memory)` (self or active session key)
  - `executeBatch(Call[] calldata calls) external returns (bytes[] memory)` (`onlySelf` only, gap 2)
  - `getSessionKey(address key) external view returns (SessionKey memory)`, `sessionEpoch() external view returns (uint64)`
  - `receive() external payable`
  - Errors: `NotSelf()`, `InvalidKey()`, `ZeroAddress()`, `InvalidWindow()`, `SessionInactive(address key)`, `SessionOutsideWindow(address key)`, `TargetNotAllowed(address target)`, `SelectorNotAllowed(bytes4 selector)`, `NativeValueExceeded(uint256 value)`, `AgentNotActive(bytes32 agentId)`, `PolicyNotActive(bytes32 agentId)`, `MalformedTokenCall()`, `RecipientNotAllowed(address to)`, `TokenAmountExceeded(uint256 amount)`, `CumulativeCapExceeded(uint256 next)`, `CallFailed(bytes returndata)`

- [ ] **Step 1: Write the mock target**

Create `test/mocks/MockTarget.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

contract MockTarget {
    uint256 public counter;

    function bump(uint256 by) external returns (uint256) {
        counter += by;
        return counter;
    }

    function fail() external pure {
        revert("MockTarget: fail");
    }

    receive() external payable {}
}
```

- [ ] **Step 2: Write the failing tests**

Create `test/unit/Aegora7702Executor.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {AegoraTestBase} from "../helpers/AegoraTestBase.sol";
import {AegoraRegistry} from "../../src/AegoraRegistry.sol";
import {IAegoraRegistry} from "../../src/interfaces/IAegoraRegistry.sol";
import {Aegora7702Executor} from "../../src/accounts/Aegora7702Executor.sol";
import {MockERC20} from "../mocks/MockERC20.sol";
import {MockTarget} from "../mocks/MockTarget.sol";
import {Vm} from "forge-std/Vm.sol";

contract Aegora7702ExecutorTest is AegoraTestBase {
    Aegora7702Executor internal impl;
    Aegora7702Executor internal account; // the EOA with the executor code installed
    AegoraRegistry internal registry;
    MockERC20 internal usdc;
    MockTarget internal target;

    address internal owner;
    uint256 internal ownerKey = 0x0A11CE;
    address internal sessionKey = makeAddr("sessionKey");

    function setUp() public {
        owner = vm.addr(ownerKey);
        impl = new Aegora7702Executor();
        vm.etch(owner, address(impl).code);
        account = Aegora7702Executor(payable(owner));

        registry = new AegoraRegistry(admin);
        usdc = new MockERC20("Mock USDC", "mUSDC", 6);
        target = new MockTarget();
        vm.startPrank(admin);
        registry.grantRole(registry.REGISTRAR_ROLE(), registrar);
        registry.setAssetAllowed(address(usdc), true);
        vm.stopPrank();
        vm.prank(registrar);
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));
        vm.prank(registrar);
        registry.anchorPolicy(AGENT, POLICY_HASH, 1, 0);

        usdc.mint(owner, 1_000e6);
    }

    function _config(address t, bytes4 sel) internal view returns (Aegora7702Executor.SessionKeyConfig memory c) {
        c = Aegora7702Executor.SessionKeyConfig({
            agentId: AGENT,
            registry: address(registry),
            target: t,
            selector: sel,
            allowedRecipient: payTo,
            maxNativeValuePerCall: 1 ether,
            maxTokenAmountPerCall: 100e6,
            maxCumulativeTokenAmount: 250e6,
            validAfter: uint64(block.timestamp),
            validUntil: uint64(block.timestamp + 1 days)
        });
    }

    function _installSessionKey(address t, bytes4 sel) internal {
        vm.prank(owner);
        account.setSessionKey(sessionKey, _config(t, sel));
    }

    function test_storageSlotMatchesErc7201Formula() public {
        bytes32 expected = keccak256(abi.encode(uint256(keccak256("aegora.storage.7702Executor.v1")) - 1))
            & ~bytes32(uint256(0xff));
        vm.prank(owner);
        account.incrementSessionEpoch();
        vm.prank(owner);
        account.incrementSessionEpoch();
        assertEq(uint256(vm.load(owner, expected)), 2);
    }

    function test_sessionKeyCanCallAllowedTarget() public {
        _installSessionKey(address(target), MockTarget.bump.selector);
        vm.prank(sessionKey);
        account.execute(address(target), 0, abi.encodeWithSelector(MockTarget.bump.selector, 5));
        assertEq(target.counter(), 5); // the call targets `target`, so target's own storage is bumped
    }

    function test_onlySelfCanSetSessionKey() public {
        vm.prank(stranger);
        vm.expectRevert(Aegora7702Executor.NotSelf.selector);
        account.setSessionKey(sessionKey, _config(address(target), MockTarget.bump.selector));
    }

    function test_wrongTargetReverts() public {
        _installSessionKey(address(target), MockTarget.bump.selector);
        vm.prank(sessionKey);
        vm.expectRevert(abi.encodeWithSelector(Aegora7702Executor.TargetNotAllowed.selector, stranger));
        account.execute(stranger, 0, abi.encodeWithSelector(MockTarget.bump.selector, 1));
    }

    function test_wrongSelectorReverts() public {
        _installSessionKey(address(target), MockTarget.bump.selector);
        vm.prank(sessionKey);
        vm.expectRevert(abi.encodeWithSelector(Aegora7702Executor.SelectorNotAllowed.selector, MockTarget.fail.selector));
        account.execute(address(target), 0, abi.encodeWithSelector(MockTarget.fail.selector));
    }

    function test_erc20TransferRecipientAndCapsEnforced() public {
        _installSessionKey(address(usdc), IERC20.transfer.selector);
        vm.prank(sessionKey);
        vm.expectRevert(abi.encodeWithSelector(Aegora7702Executor.RecipientNotAllowed.selector, stranger));
        account.execute(address(usdc), 0, abi.encodeCall(IERC20.transfer, (stranger, 1e6)));

        vm.prank(sessionKey);
        vm.expectRevert(abi.encodeWithSelector(Aegora7702Executor.TokenAmountExceeded.selector, 101e6));
        account.execute(address(usdc), 0, abi.encodeCall(IERC20.transfer, (payTo, 101e6)));

        vm.startPrank(sessionKey);
        account.execute(address(usdc), 0, abi.encodeCall(IERC20.transfer, (payTo, 100e6)));
        account.execute(address(usdc), 0, abi.encodeCall(IERC20.transfer, (payTo, 100e6)));
        vm.expectRevert(abi.encodeWithSelector(Aegora7702Executor.CumulativeCapExceeded.selector, 300e6));
        account.execute(address(usdc), 0, abi.encodeCall(IERC20.transfer, (payTo, 100e6)));
        vm.stopPrank();
    }

    function test_registryPauseKillSwitchStopsSessionKey() public {
        _installSessionKey(address(target), MockTarget.bump.selector);
        vm.prank(registrar);
        registry.setAgentStatus(AGENT, IAegoraRegistry.EntityStatus.Paused);
        vm.prank(sessionKey);
        vm.expectRevert(abi.encodeWithSelector(Aegora7702Executor.AgentNotActive.selector, AGENT));
        account.execute(address(target), 0, abi.encodeWithSelector(MockTarget.bump.selector, 1));
    }

    function test_epochWipeRevokesEverySessionKey() public {
        _installSessionKey(address(target), MockTarget.bump.selector);
        vm.prank(owner);
        account.incrementSessionEpoch();
        vm.prank(sessionKey);
        vm.expectRevert(abi.encodeWithSelector(Aegora7702Executor.SessionInactive.selector, sessionKey));
        account.execute(address(target), 0, abi.encodeWithSelector(MockTarget.bump.selector, 1));
    }

    function test_sessionOutsideWindowReverts() public {
        _installSessionKey(address(target), MockTarget.bump.selector);
        vm.warp(block.timestamp + 2 days);
        vm.prank(sessionKey);
        vm.expectRevert(abi.encodeWithSelector(Aegora7702Executor.SessionOutsideWindow.selector, sessionKey));
        account.execute(address(target), 0, abi.encodeWithSelector(MockTarget.bump.selector, 1));
    }

    function test_sessionKeyCannotBatch() public {
        // executeBatch is owner-only (gap 2). A session key calling it hits the self check.
        Aegora7702Executor.Call[] memory calls = new Aegora7702Executor.Call[](0);
        vm.prank(sessionKey);
        vm.expectRevert(Aegora7702Executor.NotSelf.selector);
        account.executeBatch(calls);
    }

    function test_ownerSelfCallExecutes() public {
        vm.prank(owner);
        account.execute(address(target), 0, abi.encodeWithSelector(MockTarget.bump.selector, 3));
        assertEq(target.counter(), 3);
    }
}

```

Add this import to `test/unit/Aegora7702Executor.t.sol`:

```solidity
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
```

Use `IERC20.transfer.selector` for the selector and `abi.encodeCall(IERC20.transfer, (to, amount))` for the calldata. `abi.encodeCall` is type-checked by the compiler, so a wrong argument type fails at compile time.

- [ ] **Step 3: Run the tests to confirm they fail**

```powershell
forge test --match-contract Aegora7702ExecutorTest
```

Expected: compile failure, because `Aegora7702Executor` does not exist.

- [ ] **Step 4: Implement the executor**

Create `src/accounts/Aegora7702Executor.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {IAegoraRegistry} from "../interfaces/IAegoraRegistry.sol";

/// @notice Code installed on a delegating EOA via EIP-7702. Owner self-calls administer session keys.
///         Session keys may call exactly one configured target/selector, under value, recipient and
///         cumulative token caps, and only while the Registry agent is Active with an active policy.
/// @dev Non-upgradeable. No constructor state and no immutables: the code is copied to the EOA.
contract Aegora7702Executor {
    /// @dev ERC-7201 namespace. `forge test` verifies the slot against the formula (Task 11, Step 2).
    /// @custom:storage-location erc7201:aegora.storage.7702Executor.v1
    struct Storage {
        uint64 sessionEpoch;
        mapping(address key => SessionKey) sessionKeys;
    }

    struct SessionKeyConfig {
        bytes32 agentId;
        address registry;
        address target;
        bytes4 selector;
        address allowedRecipient;
        uint256 maxNativeValuePerCall;
        uint256 maxTokenAmountPerCall;
        uint256 maxCumulativeTokenAmount;
        uint64 validAfter;
        uint64 validUntil;
    }

    struct SessionKey {
        bool active;
        uint64 epoch;
        bytes32 agentId;
        address registry;
        address target;
        bytes4 selector;
        address allowedRecipient;
        uint256 maxNativeValuePerCall;
        uint256 maxTokenAmountPerCall;
        uint256 maxCumulativeTokenAmount;
        uint256 cumulativeTokenSpent;
        uint64 validAfter;
        uint64 validUntil;
    }

    struct Call {
        address target;
        uint256 value;
        bytes data;
    }

    /// @dev keccak256(abi.encode(uint256(keccak256("aegora.storage.7702Executor.v1")) - 1)) & ~bytes32(uint256(0xff))
    /// If solc rejects the formula as a constant initializer, hardcode its value (compute it once with
    /// `cast keccak`). `test_storageSlotMatchesErc7201Formula` recomputes the formula, so a drifted literal fails the test.
    bytes32 private constant _STORAGE_LOCATION =
        keccak256(abi.encode(uint256(keccak256("aegora.storage.7702Executor.v1")) - 1)) & ~bytes32(uint256(0xff));

    error NotSelf();
    error InvalidKey();
    error ZeroAddress();
    error InvalidWindow();
    error SessionInactive(address key);
    error SessionOutsideWindow(address key);
    error TargetNotAllowed(address target);
    error SelectorNotAllowed(bytes4 selector);
    error NativeValueExceeded(uint256 value);
    error AgentNotActive(bytes32 agentId);
    error PolicyNotActive(bytes32 agentId);
    error MalformedTokenCall();
    error RecipientNotAllowed(address to);
    error TokenAmountExceeded(uint256 amount);
    error CumulativeCapExceeded(uint256 next);
    error CallFailed(bytes returndata);

    event SessionKeySet(address indexed key, bytes32 indexed agentId, address target, bytes4 selector);
    event SessionKeyRevoked(address indexed key);
    event SessionEpochIncremented(uint64 newEpoch);

    modifier onlySelf() {
        if (msg.sender != address(this)) revert NotSelf();
        _;
    }

    receive() external payable {}

    function _s() private pure returns (Storage storage s) {
        bytes32 slot = _STORAGE_LOCATION;
        assembly {
            s.slot := slot
        }
    }

    // ------------------------------------------------------------ owner administration

    function setSessionKey(address key, SessionKeyConfig calldata c) external onlySelf {
        if (key == address(0) || key == address(this)) revert InvalidKey();
        if (c.target == address(0)) revert ZeroAddress();
        if (c.validAfter >= c.validUntil || c.validUntil <= block.timestamp) revert InvalidWindow();
        Storage storage s = _s();
        s.sessionKeys[key] = SessionKey({
            active: true,
            epoch: s.sessionEpoch,
            agentId: c.agentId,
            registry: c.registry,
            target: c.target,
            selector: c.selector,
            allowedRecipient: c.allowedRecipient,
            maxNativeValuePerCall: c.maxNativeValuePerCall,
            maxTokenAmountPerCall: c.maxTokenAmountPerCall,
            maxCumulativeTokenAmount: c.maxCumulativeTokenAmount,
            cumulativeTokenSpent: 0,
            validAfter: c.validAfter,
            validUntil: c.validUntil
        });
        emit SessionKeySet(key, c.agentId, c.target, c.selector);
    }

    function revokeSessionKey(address key) external onlySelf {
        _s().sessionKeys[key].active = false;
        emit SessionKeyRevoked(key);
    }

    function incrementSessionEpoch() external onlySelf {
        Storage storage s = _s();
        s.sessionEpoch += 1;
        emit SessionEpochIncremented(s.sessionEpoch);
    }

    // ------------------------------------------------------------ execution

    /// @notice Owner self-call or active session key. Session keys are limited to the single configured call.
    function execute(address target, uint256 value, bytes calldata data) external returns (bytes memory) {
        if (msg.sender != address(this)) {
            _validateSessionCall(msg.sender, target, value, data);
        }
        return _call(target, value, data);
    }

    /// @notice Owner-only batch (gap 2). Session keys cannot batch.
    function executeBatch(Call[] calldata calls) external onlySelf returns (bytes[] memory results) {
        results = new bytes[](calls.length);
        for (uint256 i; i < calls.length; ++i) {
            results[i] = _call(calls[i].target, calls[i].value, calls[i].data);
        }
    }

    function getSessionKey(address key) external view returns (SessionKey memory) {
        return _s().sessionKeys[key];
    }

    function sessionEpoch() external view returns (uint64) {
        return _s().sessionEpoch;
    }

    // ------------------------------------------------------------ internal

    function _validateSessionCall(address key, address target, uint256 value, bytes calldata data) internal {
        Storage storage s = _s();
        SessionKey storage k = s.sessionKeys[key];
        if (!k.active || k.epoch != s.sessionEpoch) revert SessionInactive(key);
        if (block.timestamp < k.validAfter || block.timestamp > k.validUntil) revert SessionOutsideWindow(key);
        if (target != k.target) revert TargetNotAllowed(target);
        if (data.length < 4) revert SelectorNotAllowed(bytes4(0));
        bytes4 sel = bytes4(data[:4]);
        if (sel != k.selector) revert SelectorNotAllowed(sel);
        if (value > k.maxNativeValuePerCall) revert NativeValueExceeded(value);

        if (k.registry != address(0)) {
            IAegoraRegistry.AgentRecord memory a = IAegoraRegistry(k.registry).getAgent(k.agentId);
            if (a.status != IAegoraRegistry.EntityStatus.Active) revert AgentNotActive(k.agentId);
            if (!IAegoraRegistry(k.registry).isPolicyActive(k.agentId)) revert PolicyNotActive(k.agentId);
        }

        if (sel == IERC20.transfer.selector || sel == IERC20.approve.selector) {
            if (data.length < 68) revert MalformedTokenCall();
            (address to, uint256 amount) = abi.decode(data[4:], (address, uint256));
            if (k.allowedRecipient != address(0) && to != k.allowedRecipient) revert RecipientNotAllowed(to);
            if (amount > k.maxTokenAmountPerCall) revert TokenAmountExceeded(amount);
            uint256 next = k.cumulativeTokenSpent + amount;
            if (next > k.maxCumulativeTokenAmount) revert CumulativeCapExceeded(next);
            k.cumulativeTokenSpent = next;
        }
    }

    function _call(address target, uint256 value, bytes memory data) internal returns (bytes memory) {
        (bool ok, bytes memory ret) = target.call{value: value}(data);
        if (!ok) revert CallFailed(ret);
        return ret;
    }
}
```

Note: `execute` takes `bytes calldata data`, and `_validateSessionCall` decodes it with `abi.decode(data[4:], ...)`. Passing calldata to `_call(address, uint256, bytes memory)` copies it to memory implicitly, so no extra variable is needed.

- [ ] **Step 5: Run the tests**

```powershell
forge test --match-contract Aegora7702ExecutorTest -vv
```

Expected: all tests pass. `test_sessionKeyCanCallAllowedTarget` asserts `target.counter() == 5`: the session key's call is made from the delegated account to `target`, so `MockTarget.bump` increments `target`'s own storage by 5.

- [ ] **Step 6: Commit**

```powershell
git add src/accounts/Aegora7702Executor.sol test/mocks/MockTarget.sol test/unit/Aegora7702Executor.t.sol
git commit -m "feat(v2): Aegora7702Executor session keys with caps, registry kill switch and epoch wipe"
```

---

## Task 12: AegoraPolicyModule — ERC-7579 hook with vault-only funding and daily caps

**Files:**
- Create: `src/modules/AegoraPolicyModule.sol`
- Create: `test/mocks/MockSmartAccount.sol`
- Test: `test/unit/AegoraPolicyModule.t.sol`

**Interfaces:**
- Consumes: `IAegoraRegistry` (Task 3), `IAegoraSpendVault` deposit selector (Task 8), OpenZeppelin ERC-7579 interfaces (Task 2 Step 4) or the local `src/interfaces/IERC7579.sol`.
- Produces:
  - `MODULE_TYPE_HOOK = 4` (constant)
  - `onInstall(bytes calldata data)` (data: `abi.encode(bytes32 agentId, address registry, address spendVault, bool enforceVaultOnly)`)
  - `onUninstall(bytes calldata)`
  - `isModuleType(uint256 moduleTypeId) external pure returns (bool)`
  - `isInitialized(address account) external view returns (bool)`
  - `preCheck(address msgSender, uint256 msgValue, bytes calldata msgData) external returns (bytes memory hookData)` (called by the account)
  - `postCheck(bytes calldata hookData) external` (called by the account)
  - `setDailyLimit(address asset, uint256 limit) external` (called by the account itself)
  - `configOf(address account) external view returns (AccountConfig memory)`, `dailyLimitOf(address account, address asset)`, `dailySpentOf(address account, address asset)` (current day)
  - `struct AccountConfig { bool initialized; bytes32 agentId; address registry; address spendVault; bool enforceVaultOnly; }`
  - Errors: `AlreadyInitialized(address)`, `NotInitialized(address)`, `InvalidConfig()`, `UnknownAgent(bytes32)`, `ModeNotSupported()`, `MalformedExecution()`, `NativeValueNotAllowed()`, `TargetNotAllowed(address)`, `VaultOnlyEnforced()`, `AssetNotAllowed(address)`, `LimitNotConfigured()`, `AboveHardLimit(uint256, uint256)`, `AboveAutonomousLimit(uint256, uint256)`, `AccountDailyCapExceeded(uint256 requested, uint256 remaining)`, `BalanceDrainDetected(uint256 before, uint256 after_, uint256 maxDelta)`
- Gap 1 rule (funding): `approve(spendVault, x)` requires `x <= hardLimit` and is not counted; `deposit(agentId, asset, x)` requires `x <= hardLimit`, is counted, and is balance-checked. Every other `approve` or `transfer` requires `x <= autonomousLimit` and is counted.
- Gap 4 rule: execution type must be `0x00`.

- [ ] **Step 1: Write the mock smart account**

Create `test/mocks/MockSmartAccount.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {IAegoraPolicyModuleHook} from "./IAegoraPolicyModuleHook.sol";

/// @dev Minimal ERC-7579-style account. Runs installed hooks around a single-call execution.
///      Only supports single-call mode (0x00) with default exec type (0x00), matching the module's rules.
contract MockSmartAccount {
    address public hook;
    address public owner;

    error HookNotInstalled();

    constructor(address owner_) {
        owner = owner_;
    }

    function installHook(address module, bytes calldata data) external {
        require(msg.sender == owner, "not owner");
        hook = module;
        IAegoraPolicyModuleHook(module).onInstall(data);
    }

    /// @dev Mirrors ERC-7579 `execute(bytes32 mode, bytes executionCalldata)`.
    function execute(bytes32 mode, bytes calldata executionCalldata) external returns (bytes memory) {
        require(msg.sender == owner, "not owner");
        bytes memory hookData = IAegoraPolicyModuleHook(hook).preCheck(msg.sender, 0, msg.data);
        (address target, uint256 value, bytes memory callData) = _decodeSingle(executionCalldata);
        (bool ok, bytes memory ret) = target.call{value: value}(callData);
        require(ok, "call failed");
        IAegoraPolicyModuleHook(hook).postCheck(hookData);
        mode;
        return ret;
    }

    function _decodeSingle(bytes calldata exec) internal pure returns (address target, uint256 value, bytes memory callData) {
        require(exec.length >= 52, "short exec");
        target = address(bytes20(exec[0:20]));
        value = uint256(bytes32(exec[20:52]));
        callData = exec[52:];
    }

    receive() external payable {}
}
```

Create `test/mocks/IAegoraPolicyModuleHook.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

interface IAegoraPolicyModuleHook {
    function onInstall(bytes calldata data) external;
    function preCheck(address msgSender, uint256 msgValue, bytes calldata msgData) external returns (bytes memory);
    function postCheck(bytes calldata hookData) external;
}
```

Note: `MockSmartAccount.execute` passes `msg.data` (the full calldata of the account's `execute` call) to `preCheck`. The module decodes `execute` from that. This matches ERC-7579 accounts that forward `msg.data`.

- [ ] **Step 2: Write the failing tests**

Create `test/unit/AegoraPolicyModule.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {AegoraTestBase} from "../helpers/AegoraTestBase.sol";
import {AegoraRegistry} from "../../src/AegoraRegistry.sol";
import {AegoraPaymentManager} from "../../src/AegoraPaymentManager.sol";
import {AegoraSpendVault} from "../../src/AegoraSpendVault.sol";
import {AegoraPolicyModule} from "../../src/modules/AegoraPolicyModule.sol";
import {MockERC20} from "../mocks/MockERC20.sol";
import {MockSmartAccount} from "../mocks/MockSmartAccount.sol";
import {MockTarget} from "../mocks/MockTarget.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";

contract AegoraPolicyModuleTest is AegoraTestBase {
    AegoraRegistry internal registry;
    AegoraPaymentManager internal pm;
    AegoraSpendVault internal vault;
    AegoraPolicyModule internal module;
    MockERC20 internal usdc;
    MockSmartAccount internal account;
    MockTarget internal other;
    address internal accountOwner = makeAddr("accountOwner");

    uint256 internal constant HARD = 1_000e6;
    uint256 internal constant AUTONOMOUS = 100e6;

    function setUp() public {
        registry = new AegoraRegistry(admin);
        pm = new AegoraPaymentManager(admin, address(registry));
        vault = new AegoraSpendVault(admin, address(registry), address(pm));
        module = new AegoraPolicyModule();
        usdc = new MockERC20("Mock USDC", "mUSDC", 6);
        other = new MockTarget();

        vm.startPrank(admin);
        registry.grantRole(registry.REGISTRAR_ROLE(), registrar);
        registry.setAssetAllowed(address(usdc), true);
        vm.stopPrank();
        vm.startPrank(registrar);
        registry.registerAgent(WORKSPACE, AGENT, keccak256("meta"));
        registry.setAgentAssetLimits(AGENT, address(usdc), HARD, AUTONOMOUS);
        registry.anchorPolicy(AGENT, POLICY_HASH, 1, 0);
        vm.stopPrank();

        account = new MockSmartAccount(accountOwner);
        usdc.mint(address(account), 10_000e6);
        vm.prank(accountOwner);
        account.installHook(
            address(module), abi.encode(AGENT, address(registry), address(vault), false)
        );
        // The account sets its own daily cap through the module.
        vm.prank(address(account));
        module.setDailyLimit(address(usdc), 500e6);
    }

    function _transferExec(address to, uint256 amount) internal view returns (bytes memory) {
        return abi.encodePacked(address(usdc), uint256(0), abi.encodeCall(IERC20.transfer, (to, amount)));
    }

    function _approveExec(address spender, uint256 amount) internal view returns (bytes memory) {
        return abi.encodePacked(address(usdc), uint256(0), abi.encodeCall(IERC20.approve, (spender, amount)));
    }

    function _exec(bytes memory exec) internal returns (bytes memory) {
        vm.prank(accountOwner);
        return account.execute(bytes32(0), exec);
    }

    function test_onInstall_setsConfigAndModuleType() public view {
        assertTrue(module.isInitialized(address(account)));
        assertEq(module.isModuleType(4), true);
        assertEq(module.isModuleType(1), false);
    }

    function test_autonomousTransferWithinCapsSucceeds() public {
        _exec(_transferExec(payTo, 50e6));
        assertEq(usdc.balanceOf(payTo), 50e6);
        assertEq(module.dailySpentOf(address(account), address(usdc)), 50e6);
    }

    function test_transferAboveAutonomousLimitReverts() public {
        bytes memory exec = _transferExec(payTo, AUTONOMOUS + 1);
        vm.prank(accountOwner);
        vm.expectRevert(abi.encodeWithSelector(AegoraPolicyModule.AboveAutonomousLimit.selector, AUTONOMOUS + 1, AUTONOMOUS));
        account.execute(bytes32(0), exec);
    }

    function test_infiniteApproveToNonVaultRevertsAboveAutonomous() public {
        bytes memory exec = _approveExec(stranger, type(uint256).max);
        vm.prank(accountOwner);
        vm.expectRevert();
        account.execute(bytes32(0), exec);
    }

    function test_accountDailyCapEnforced() public {
        vm.prank(address(account));
        module.setDailyLimit(address(usdc), 120e6);
        _exec(_transferExec(payTo, 100e6));
        bytes memory exec = _transferExec(payTo, 30e6);
        vm.prank(accountOwner);
        vm.expectRevert(abi.encodeWithSelector(AegoraPolicyModule.AccountDailyCapExceeded.selector, 30e6, 20e6));
        account.execute(bytes32(0), exec);
    }

    function test_approveToVaultIsCappedByHardLimitNotAutonomous() public {
        // Gap 1: approve(spendVault, x) may exceed autonomousLimit (up to hardLimit) and is not counted.
        bytes memory exec = _approveExec(address(vault), 500e6);
        _exec(exec);
        assertEq(usdc.allowance(address(account), address(vault)), 500e6);
        assertEq(module.dailySpentOf(address(account), address(usdc)), 0);
    }

    function test_approveToVaultAboveHardLimitReverts() public {
        bytes memory exec = _approveExec(address(vault), HARD + 1);
        vm.prank(accountOwner);
        vm.expectRevert(abi.encodeWithSelector(AegoraPolicyModule.AboveHardLimit.selector, HARD + 1, HARD));
        account.execute(bytes32(0), exec);
    }

    function test_depositToOwnAgentCountsAgainstDailyCap() public {
        // Gap 1: funding path. Approve first (uncounted), then deposit (counted).
        _exec(_approveExec(address(vault), 200e6));
        bytes memory deposit = abi.encodePacked(
            address(vault), uint256(0), abi.encodeCall(AegoraSpendVault.deposit, (AGENT, address(usdc), 200e6))
        );
        _exec(deposit);
        assertEq(vault.balanceOf(AGENT, address(usdc)), 200e6);
        assertEq(module.dailySpentOf(address(account), address(usdc)), 200e6);
    }

    function test_depositForAnotherAgentReverts() public {
        bytes memory deposit = abi.encodePacked(
            address(vault), uint256(0), abi.encodeCall(AegoraSpendVault.deposit, (OTHER_WORKSPACE, address(usdc), 1e6))
        );
        vm.prank(accountOwner);
        vm.expectRevert(AegoraPolicyModule.AgentMismatch.selector);
        account.execute(bytes32(0), deposit);
    }

    function test_nonSingleCallModeReverts() public {
        bytes32 batchMode = bytes32(uint256(0x01) << 248);
        bytes memory exec = _transferExec(payTo, 1e6);
        vm.prank(accountOwner);
        vm.expectRevert(AegoraPolicyModule.ModeNotSupported.selector);
        account.execute(batchMode, exec);
    }

    function test_tryModeReverts() public {
        // Gap 4: exec type 0x01 (try) is rejected because it would swallow failures while spend still counts.
        bytes32 tryMode = bytes32(uint256(0x01) << 240);
        bytes memory exec = _transferExec(payTo, 1e6);
        vm.prank(accountOwner);
        vm.expectRevert(AegoraPolicyModule.ModeNotSupported.selector);
        account.execute(tryMode, exec);
    }

    function test_nonAllowlistedTargetReverts() public {
        bytes memory exec = abi.encodePacked(address(other), uint256(0), abi.encodeCall(MockTarget.bump, (1)));
        vm.prank(accountOwner);
        vm.expectRevert(abi.encodeWithSelector(AegoraPolicyModule.TargetNotAllowed.selector, address(other)));
        account.execute(bytes32(0), exec);
    }

    function test_nativeValueRejected() public {
        bytes memory exec = abi.encodePacked(payTo, uint256(1 wei), bytes(""));
        vm.prank(accountOwner);
        vm.expectRevert(AegoraPolicyModule.NativeValueNotAllowed.selector);
        account.execute(bytes32(0), exec);
    }

    function test_pausedAgentBlocksAccount() public {
        vm.prank(registrar);
        registry.setAgentStatus(AGENT, IAegoraRegistry.EntityStatus.Paused);
        bytes memory exec = _transferExec(payTo, 1e6);
        vm.prank(accountOwner);
        vm.expectRevert(abi.encodeWithSelector(AegoraPolicyModule.AgentNotActive.selector, AGENT));
        account.execute(bytes32(0), exec);
    }

    function test_expiredPolicyBlocksAccount() public {
        vm.prank(registrar);
        registry.setAgentStatus(AGENT, IAegoraRegistry.EntityStatus.Active);
        vm.prank(registrar);
        registry.setPolicyExpiry(AGENT, uint64(block.timestamp + 1 days));
        vm.warp(block.timestamp + 2 days);
        bytes memory exec = _transferExec(payTo, 1e6);
        vm.prank(accountOwner);
        vm.expectRevert(abi.encodeWithSelector(AegoraPolicyModule.PolicyNotActive.selector, AGENT));
        account.execute(bytes32(0), exec);
    }

    function test_postCheckCatchesNestedBalanceDrain() public {
        // A transfer that moves more than the approved amount is caught by postCheck. Drive postCheck directly
        // with a hookData that claims a smaller maxDelta than the real delta.
        bytes memory fakeHookData = abi.encode(true, address(usdc), uint256(10_000e6), uint256(1e6));
        vm.prank(address(account));
        vm.expectRevert(abi.encodeWithSelector(AegoraPolicyModule.BalanceDrainDetected.selector, 10_000e6, 10_000e6 - 0, 1e6));
        module.postCheck(fakeHookData);
    }

    function test_onUninstallClearsInitialization() public {
        vm.prank(address(account));
        module.onUninstall("");
        assertFalse(module.isInitialized(address(account)));
    }

    function test_onInstallRejectsDoubleInstall() public {
        vm.prank(address(account));
        vm.expectRevert(abi.encodeWithSelector(AegoraPolicyModule.AlreadyInitialized.selector, address(account)));
        module.onInstall(abi.encode(AGENT, address(registry), address(vault), false));
    }
}
```

Note on `test_postCheckCatchesNestedBalanceDrain`: the expected arguments are computed as `(before, after, maxDelta)` where `after` is the real token balance of the caller (`address(account)`), which is `10_000e6` only if the account holds exactly that. Because `setUp` minted `10_000e6` and nothing moved, `after = 10_000e6` and `before - after = 0`, which does not exceed `maxDelta`. So this test would not revert. Fix it: set `before` to `10_000e6 + 5e6` so the real drop is `5e6`, and maxDelta `1e6`. Then the revert arguments are `(10_005e6, 10_000e6, 1e6)`. The module's `BalanceDrainDetected` error takes `(before, after_, maxDelta)`. Update the test to:

```solidity
    function test_postCheckCatchesNestedBalanceDrain() public {
        bytes memory fakeHookData = abi.encode(true, address(usdc), uint256(10_005e6), uint256(1e6));
        vm.prank(address(account));
        vm.expectRevert(
            abi.encodeWithSelector(AegoraPolicyModule.BalanceDrainDetected.selector, 10_005e6, 10_000e6, 1e6)
        );
        module.postCheck(fakeHookData);
    }
```

Also check: `postCheck` is called with `msg.sender == account`. The `vm.prank(address(account))` sets that. Good.

- [ ] **Step 3: Run the tests to confirm they fail**

```powershell
forge test --match-contract AegoraPolicyModuleTest
```

Expected: compile failure, because the module does not exist.

- [ ] **Step 4: Implement the module**

Create `src/modules/AegoraPolicyModule.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {IAegoraRegistry} from "../interfaces/IAegoraRegistry.sol";
import {AegoraSpendVault} from "../AegoraSpendVault.sol";

/// @notice ERC-7579 hook module. Attaches Aegora guardrails to any compliant smart account without custody
///         migration (spec §4.7). Enforces single-call, default-exec-type executions only.
/// @dev Non-upgradeable. Per-account state lives in this module's storage, keyed by `msg.sender` (the account).
contract AegoraPolicyModule {
    uint256 public constant MODULE_TYPE_HOOK = 4;
    bytes4 private constant EXECUTE_SELECTOR = bytes4(keccak256("execute(bytes32,bytes)"));

    struct AccountConfig {
        bool initialized;
        bytes32 agentId;
        address registry;
        address spendVault;
        bool enforceVaultOnly;
    }

    mapping(address account => AccountConfig) private _configs;
    mapping(address account => mapping(address asset => uint256)) private _dailyLimits;
    mapping(address account => mapping(address asset => mapping(uint256 day => uint256))) private _dailySpent;

    error AlreadyInitialized(address account);
    error NotInitialized(address account);
    error InvalidConfig();
    error UnknownAgent(bytes32 agentId);
    error ModeNotSupported();
    error MalformedExecution();
    error NativeValueNotAllowed();
    error TargetNotAllowed(address target);
    error VaultOnlyEnforced();
    error AssetNotAllowed(address asset);
    error LimitNotConfigured();
    error AboveHardLimit(uint256 amount, uint256 hardLimit);
    error AboveAutonomousLimit(uint256 amount, uint256 autonomousLimit);
    error AccountDailyCapExceeded(uint256 requested, uint256 remaining);
    error BalanceDrainDetected(uint256 balanceBefore, uint256 balanceAfter, uint256 maxDelta);
    error AgentNotActive(bytes32 agentId);
    error PolicyNotActive(bytes32 agentId);
    error AgentMismatch();

    event ModuleInstalled(address indexed account, bytes32 indexed agentId, address spendVault);
    event ModuleUninstalled(address indexed account);
    event AccountDailyLimitSet(address indexed account, address indexed asset, uint256 limit);

    // ------------------------------------------------------------ ERC-7579 module surface

    function onInstall(bytes calldata data) external {
        AccountConfig storage cfg = _configs[msg.sender];
        if (cfg.initialized) revert AlreadyInitialized(msg.sender);
        (bytes32 agentId, address registry_, address spendVault_, bool enforceVaultOnly_) =
            abi.decode(data, (bytes32, address, address, bool));
        if (agentId == bytes32(0) || registry_ == address(0) || spendVault_ == address(0)) revert InvalidConfig();
        if (IAegoraRegistry(registry_).getAgent(agentId).status == IAegoraRegistry.EntityStatus.None) {
            revert UnknownAgent(agentId);
        }
        _configs[msg.sender] = AccountConfig({
            initialized: true,
            agentId: agentId,
            registry: registry_,
            spendVault: spendVault_,
            enforceVaultOnly: enforceVaultOnly_
        });
        emit ModuleInstalled(msg.sender, agentId, spendVault_);
    }

    function onUninstall(bytes calldata) external {
        if (!_configs[msg.sender].initialized) revert NotInitialized(msg.sender);
        delete _configs[msg.sender];
        emit ModuleUninstalled(msg.sender);
    }

    function isModuleType(uint256 moduleTypeId) external pure returns (bool) {
        return moduleTypeId == MODULE_TYPE_HOOK;
    }

    function isInitialized(address account) external view returns (bool) {
        return _configs[account].initialized;
    }

    // ------------------------------------------------------------ account configuration

    /// @dev Called by the smart account itself (msg.sender is the account).
    function setDailyLimit(address asset, uint256 limit) external {
        if (!_configs[msg.sender].initialized) revert NotInitialized(msg.sender);
        _dailyLimits[msg.sender][asset] = limit;
        emit AccountDailyLimitSet(msg.sender, asset, limit);
    }

    // ------------------------------------------------------------ hooks

    /// @dev Called by the account before executing `msgData`. The account's own validation decides who may
    ///      call it; this hook only limits what the call may do.
    function preCheck(address, uint256 msgValue, bytes calldata msgData) external returns (bytes memory hookData) {
        AccountConfig storage cfg = _configs[msg.sender];
        if (!cfg.initialized) revert NotInitialized(msg.sender);
        if (msgValue != 0) revert NativeValueNotAllowed();
        if (msgData.length < 4 || bytes4(msgData[:4]) != EXECUTE_SELECTOR) revert ModeNotSupported();

        (bytes32 mode, bytes memory exec) = abi.decode(msgData[4:], (bytes32, bytes));
        if (bytes1(mode) != 0x00 || bytes1(mode << 8) != 0x00) revert ModeNotSupported();

        (address target, uint256 value, bytes memory callData) = _decodeSingle(exec);
        if (value != 0) revert NativeValueNotAllowed();
        if (callData.length < 4) revert MalformedExecution();

        IAegoraRegistry registry = IAegoraRegistry(cfg.registry);
        IAegoraRegistry.AgentRecord memory agent = registry.getAgent(cfg.agentId);
        if (agent.status != IAegoraRegistry.EntityStatus.Active) revert AgentNotActive(cfg.agentId);
        if (!registry.isPolicyActive(cfg.agentId)) revert PolicyNotActive(cfg.agentId);

        bytes4 sel = bytes4(callData);
        bytes memory args = _tail(callData);

        if (sel == AegoraSpendVault.deposit.selector) {
            // Path A: funding the vault. Counted against the cap; token balance is checked in postCheck.
            if (target != cfg.spendVault) revert TargetNotAllowed(target);
            (bytes32 depAgent, address asset, uint256 amount) = abi.decode(args, (bytes32, address, uint256));
            if (depAgent != cfg.agentId) revert AgentMismatch();
            if (!registry.isAssetAllowed(asset)) revert AssetNotAllowed(asset);
            AgentAssetLimitView memory lim = _limit(registry, cfg.agentId, asset);
            if (amount > lim.hard) revert AboveHardLimit(amount, lim.hard);
            _countDaily(msg.sender, asset, amount);
            return _snapshot(asset, amount);
        }

        if (sel == IERC20.approve.selector || sel == IERC20.transfer.selector) {
            if (cfg.enforceVaultOnly) revert VaultOnlyEnforced();
            (address to, uint256 amount) = abi.decode(args, (address, uint256));
            if (!registry.isAssetAllowed(target)) revert AssetNotAllowed(target);
            AgentAssetLimitView memory lim = _limit(registry, cfg.agentId, target);

            if (sel == IERC20.approve.selector && to == cfg.spendVault) {
                // Gap 1: funding approval is capped by the hard limit and is not counted (no funds move yet).
                if (amount > lim.hard) revert AboveHardLimit(amount, lim.hard);
                return bytes("");
            }

            if (amount > lim.autonomous) revert AboveAutonomousLimit(amount, lim.autonomous);
            _countDaily(msg.sender, target, amount);
            return _snapshot(target, amount);
        }

        revert TargetNotAllowed(target);
    }

    /// @dev Detects nested reentrant drains: the account's balance may fall by at most `maxDelta`.
    function postCheck(bytes calldata hookData) external {
        if (hookData.length == 0) return;
        (bool check, address token, uint256 balanceBefore, uint256 maxDelta) =
            abi.decode(hookData, (bool, address, uint256, uint256));
        if (!check) return;
        uint256 balanceAfter = IERC20(token).balanceOf(msg.sender);
        if (balanceAfter < balanceBefore && balanceBefore - balanceAfter > maxDelta) {
            revert BalanceDrainDetected(balanceBefore, balanceAfter, maxDelta);
        }
    }

    // ------------------------------------------------------------ views

    function configOf(address account) external view returns (AccountConfig memory) {
        return _configs[account];
    }

    function dailyLimitOf(address account, address asset) external view returns (uint256) {
        return _dailyLimits[account][asset];
    }

    function dailySpentOf(address account, address asset) external view returns (uint256) {
        return _dailySpent[account][asset][block.timestamp / 1 days];
    }

    // ------------------------------------------------------------ internal

    struct AgentAssetLimitView {
        uint256 hard;
        uint256 autonomous;
    }

    function _limit(IAegoraRegistry registry, bytes32 agentId, address asset)
        internal
        view
        returns (AgentAssetLimitView memory v)
    {
        IAegoraRegistry.AgentAssetLimit memory l = registry.getAgentAssetLimit(agentId, asset);
        if (!l.configured) revert LimitNotConfigured();
        v.hard = l.hardLimitBaseUnits;
        v.autonomous = l.autonomousLimitBaseUnits;
    }

    function _countDaily(address account, address asset, uint256 amount) internal {
        uint256 day = block.timestamp / 1 days;
        uint256 used = _dailySpent[account][asset][day];
        uint256 limit = _dailyLimits[account][asset];
        uint256 remaining = limit > used ? limit - used : 0;
        if (amount > remaining) revert AccountDailyCapExceeded(amount, remaining);
        _dailySpent[account][asset][day] = used + amount;
    }

    /// @dev `maxDelta` is the most the account may lose during this one call (the approved amount).
    function _snapshot(address token, uint256 maxDelta) internal view returns (bytes memory) {
        return abi.encode(true, token, IERC20(token).balanceOf(msg.sender), maxDelta);
    }

    /// @dev Single-call execution encoding: target (20 bytes) | value (32 bytes) | callData.
    function _decodeSingle(bytes memory exec) internal pure returns (address target, uint256 value, bytes memory callData) {
        if (exec.length < 52) revert MalformedExecution();
        assembly {
            target := shr(96, mload(add(exec, 32)))
            value := mload(add(exec, 52))
        }
        callData = new bytes(exec.length - 52);
        for (uint256 i; i < callData.length; ++i) {
            callData[i] = exec[52 + i];
        }
    }

    /// @dev Strips the 4-byte selector. Solidity cannot slice memory bytes, so copy explicitly.
    function _tail(bytes memory data) internal pure returns (bytes memory out) {
        out = new bytes(data.length - 4);
        for (uint256 i; i < out.length; ++i) {
            out[i] = data[4 + i];
        }
    }
}
```

Two things to check after writing this file:

1. The snapshot bound. For `deposit` and for counted transfers, `postCheck` may allow the account to lose at most `amount` during the call (`maxDelta = amount`). A standard ERC-20 drops by exactly `amount`. A fee-on-transfer token also drops by exactly `amount` from the sender, so it stays within the bound. A nested call that drains more than `amount` fails the check.

2. The approve-to-vault branch returns `bytes("")`. `postCheck` returns early on empty hookData, so no balance check runs. That is intended: an approve moves no funds.

3. Two spec items to confirm in the tests. `_decodeSingle`'s `value` is read from bytes 20..52. `test_nativeValueRejected` uses `abi.encodePacked(payTo, uint256(1 wei), "")`, which builds a 52-byte execution. Good.

4. `bytes1(mode << 8)` in `preCheck` extracts byte 1 of a `bytes32` ModeCode. Byte 0 is `bytes1(mode)`. Check the file against the `test_tryModeReverts` and `test_nonSingleCallModeReverts` expectations: batch is `0x01` in byte 0 (`uint256(0x01) << 248`), and try is `0x01` in byte 1 (`uint256(0x01) << 240`). Both are rejected.

- [ ] **Step 5: Run the tests**

```powershell
forge test --match-contract AegoraPolicyModuleTest -vv
```

Expected: all tests pass. Fix any failure by correcting the module logic or the test expectation after confirming which is wrong against the spec. Do not weaken an assertion just to pass.

- [ ] **Step 6: Commit**

```powershell
git add src/modules/AegoraPolicyModule.sol test/mocks/MockSmartAccount.sol test/mocks/IAegoraPolicyModuleHook.sol test/unit/AegoraPolicyModule.t.sol
git commit -m "feat(v2): AegoraPolicyModule ERC-7579 hook with vault-only funding and daily caps"
```

---

## Task 13: Deployment scripts, manifest, verification and size checks

**Files:**
- Create: `script/DeployProtocolV2.s.sol`
- Create: `script/VerifyDeployment.s.sol`
- Test: `test/integration/DeploymentVerification.t.sol`
- Test: `test/integration/ContractSize.t.sol`

**Interfaces:**
- Consumes: all seven contracts.
- Produces:
  - `DeployProtocolV2.run()`: reads env, deploys seven contracts with `new C{salt: s}(...)`, grants operational roles, allowlists assets and the escrow hook, writes `deployments/<networkName>-<chainId>.json`, returns the path.
  - `VerifyDeployment.verify(string memory manifestPath) public view returns (string[] memory failures)`; `run()` reads `MANIFEST_PATH` and reverts if any failure exists.
  - Env contract for `DeployProtocolV2`: `DEPLOYER_PRIVATE_KEY` (broadcast only), `ADMIN_ADDRESS`, `REGISTRAR_ADDRESS`, `AUTHORIZER_ADDRESS`, `EXECUTOR_ADDRESS`, `FUND_MANAGER_ADDRESS`, `PAUSER_ADDRESS`, `EVIDENCE_ANCHOR_ADDRESS`, `DISPUTE_RESOLVER_ADDRESS`. Local (31337) mocks `mUSDC` and `mEURC` are deployed by the script; Base Sepolia (84532) uses USDC `0x036CbD53842c5426634e7929541eC2318f3dCF7e`.
  - Refuses to run if `REGISTRAR`, `AUTHORIZER`, `EXECUTOR`, `FUND_MANAGER`, `PAUSER` and `EVIDENCE_ANCHOR` share an address (spec §3 separation).

- [ ] **Step 1: Write the failing integration test**

Create `test/integration/DeploymentVerification.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {Test} from "forge-std/Test.sol";
import {DeployProtocolV2} from "../../script/DeployProtocolV2.s.sol";
import {VerifyDeployment} from "../../script/VerifyDeployment.s.sol";
import {AegoraRegistry} from "../../src/AegoraRegistry.sol";

contract DeploymentVerificationTest is Test {
    address internal admin = makeAddr("admin");
    address internal registrar = makeAddr("registrar");
    address internal authorizer = makeAddr("authorizer");
    address internal executor = makeAddr("executor");
    address internal fundManager = makeAddr("fundManager");
    address internal pauser = makeAddr("pauser");
    address internal evidence = makeAddr("evidence");
    address internal dispute = makeAddr("dispute");
    uint256 internal deployerKey = 0xD3B0;

    string internal manifestPath;

    function _setEnv(address registrarAddr, address authorizerAddr) internal {
        vm.setEnv("DEPLOYER_PRIVATE_KEY", vm.toString(bytes32(deployerKey)));
        vm.setEnv("ADMIN_ADDRESS", vm.toString(admin));
        vm.setEnv("REGISTRAR_ADDRESS", vm.toString(registrarAddr));
        vm.setEnv("AUTHORIZER_ADDRESS", vm.toString(authorizerAddr));
        vm.setEnv("EXECUTOR_ADDRESS", vm.toString(executor));
        vm.setEnv("FUND_MANAGER_ADDRESS", vm.toString(fundManager));
        vm.setEnv("PAUSER_ADDRESS", vm.toString(pauser));
        vm.setEnv("EVIDENCE_ANCHOR_ADDRESS", vm.toString(evidence));
        vm.setEnv("DISPUTE_RESOLVER_ADDRESS", vm.toString(dispute));
    }

    function test_deployThenVerifyHasNoFailures() public {
        vm.chainId(31337);
        _setEnv(registrar, authorizer);
        DeployProtocolV2 script = new DeployProtocolV2();
        manifestPath = script.run();

        string[] memory failures = new VerifyDeployment().verify(manifestPath);
        assertEq(failures.length, 0);
    }

    function test_deployRefusesRoleCollision() public {
        vm.chainId(31337);
        _setEnv(registrar, registrar); // REGISTRAR == AUTHORIZER is forbidden
        DeployProtocolV2 script = new DeployProtocolV2();
        vm.expectRevert(DeployProtocolV2.RoleCollision.selector);
        script.run();
    }

    function test_verifyDetectsPostDeployRoleCollision() public {
        vm.chainId(31337);
        _setEnv(registrar, authorizer);
        manifestPath = new DeployProtocolV2().run();

        // Simulate an operator who later grants REGISTRAR to the authorizer. Verification must catch it.
        // The manifest's registry address is read from the file, so the mutation happens on that address.
        address registryAddr = _readAddress(manifestPath, "AegoraRegistry");
        AegoraRegistry registry = AegoraRegistry(registryAddr);
        vm.prank(admin);
        registry.grantRole(registry.REGISTRAR_ROLE(), authorizer);

        string[] memory failures = new VerifyDeployment().verify(manifestPath);
        assertGt(failures.length, 0);
    }

    function _readAddress(string memory path, string memory key) internal view returns (address) {
        string memory json = vm.readFile(path);
        return vm.parseJsonAddress(json, string.concat(".contracts.", key));
    }
}
```

The test key `0xD3B0` is a throwaway value that is never funded on a real network. Foundry's well-known anvil default key must not appear in any committed file.

Also, `DeployProtocolV2.RoleCollision.selector` must be declared in the script as an error.

Create `test/integration/ContractSize.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {Test} from "forge-std/Test.sol";
import {AegoraRegistry} from "../../src/AegoraRegistry.sol";
import {AegoraEvidenceRegistry} from "../../src/AegoraEvidenceRegistry.sol";
import {AegoraPaymentManager} from "../../src/AegoraPaymentManager.sol";
import {AegoraSpendVault} from "../../src/AegoraSpendVault.sol";
import {AegoraEscrowHook} from "../../src/hooks/AegoraEscrowHook.sol";
import {Aegora7702Executor} from "../../src/accounts/Aegora7702Executor.sol";
import {AegoraPolicyModule} from "../../src/modules/AegoraPolicyModule.sol";

/// @dev EIP-170: runtime bytecode must stay under 24,576 bytes.
contract ContractSizeTest is Test {
    uint256 internal constant EIP170_LIMIT = 24_576;

    function test_registrySize() public pure {
        assertLe(type(AegoraRegistry).runtimeCode.length, EIP170_LIMIT);
    }

    function test_evidenceRegistrySize() public pure {
        assertLe(type(AegoraEvidenceRegistry).runtimeCode.length, EIP170_LIMIT);
    }

    function test_paymentManagerSize() public pure {
        assertLe(type(AegoraPaymentManager).runtimeCode.length, EIP170_LIMIT);
    }

    function test_spendVaultSize() public pure {
        assertLe(type(AegoraSpendVault).runtimeCode.length, EIP170_LIMIT);
    }

    function test_escrowHookSize() public pure {
        assertLe(type(AegoraEscrowHook).runtimeCode.length, EIP170_LIMIT);
    }

    function test_executorSize() public pure {
        assertLe(type(Aegora7702Executor).runtimeCode.length, EIP170_LIMIT);
    }

    function test_policyModuleSize() public pure {
        assertLe(type(AegoraPolicyModule).runtimeCode.length, EIP170_LIMIT);
    }
}
```

- [ ] **Step 2: Run the tests to confirm they fail**

```powershell
forge test --match-contract ContractSizeTest
forge test --match-contract DeploymentVerificationTest
```

Expected: `ContractSizeTest` should pass once all contracts compile; `DeploymentVerificationTest` fails to compile until the script exists.

- [ ] **Step 3: Implement the deployment script**

Create `script/DeployProtocolV2.s.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {Script} from "forge-std/Script.sol";
import {AegoraRegistry} from "../src/AegoraRegistry.sol";
import {AegoraEvidenceRegistry} from "../src/AegoraEvidenceRegistry.sol";
import {AegoraPaymentManager} from "../src/AegoraPaymentManager.sol";
import {AegoraSpendVault} from "../src/AegoraSpendVault.sol";
import {AegoraEscrowHook} from "../src/hooks/AegoraEscrowHook.sol";
import {Aegora7702Executor} from "../src/accounts/Aegora7702Executor.sol";
import {AegoraPolicyModule} from "../src/modules/AegoraPolicyModule.sol";
import {MockERC20} from "../test/mocks/MockERC20.sol";

/// @notice Deploys Protocol V2 in dependency order with deterministic CREATE2 salts and writes a manifest.
/// @dev Run locally: `forge script script/DeployProtocolV2.s.sol --rpc-url local --broadcast`.
///      Run on Base Sepolia only after explicit approval (see docs/BASE_SEPOLIA_DEPLOY.md).
contract DeployProtocolV2 is Script {
    error RoleCollision();
    error UnsupportedChain(uint256 chainId);

    bytes32 internal constant SALT_REGISTRY = keccak256("aegora.v2.Registry");
    bytes32 internal constant SALT_EVIDENCE = keccak256("aegora.v2.EvidenceRegistry");
    bytes32 internal constant SALT_PAYMENT_MANAGER = keccak256("aegora.v2.PaymentManager");
    bytes32 internal constant SALT_SPEND_VAULT = keccak256("aegora.v2.SpendVault");
    bytes32 internal constant SALT_ESCROW_HOOK = keccak256("aegora.v2.EscrowHook");
    bytes32 internal constant SALT_7702_EXECUTOR = keccak256("aegora.v2.7702Executor");
    bytes32 internal constant SALT_POLICY_MODULE = keccak256("aegora.v2.PolicyModule");

    address internal constant BASE_SEPOLIA_USDC = 0x036CbD53842c5426634e7929541eC2318f3dCF7e;

    struct Roles {
        address admin;
        address registrar;
        address authorizer;
        address executor;
        address fundManager;
        address pauser;
        address evidenceAnchor;
        address disputeResolver;
    }

    function run() external returns (string memory manifestPath) {
        uint256 deployerKey = vm.envUint("DEPLOYER_PRIVATE_KEY");
        address deployer = vm.addr(deployerKey);
        Roles memory r = _readRoles();
        _assertSeparation(r);

        (string memory networkName, bool isLocal) = _network();

        vm.startBroadcast(deployerKey);

        AegoraRegistry registry = new AegoraRegistry{salt: SALT_REGISTRY}(deployer);
        AegoraEvidenceRegistry evidence = new AegoraEvidenceRegistry{salt: SALT_EVIDENCE}(deployer);
        AegoraPaymentManager pm = new AegoraPaymentManager{salt: SALT_PAYMENT_MANAGER}(deployer, address(registry));
        AegoraSpendVault vault =
            new AegoraSpendVault{salt: SALT_SPEND_VAULT}(deployer, address(registry), address(pm));
        AegoraEscrowHook escrow =
            new AegoraEscrowHook{salt: SALT_ESCROW_HOOK}(deployer, address(registry), address(vault));
        Aegora7702Executor executorImpl = new Aegora7702Executor{salt: SALT_7702_EXECUTOR}();
        AegoraPolicyModule module = new AegoraPolicyModule{salt: SALT_POLICY_MODULE}();

        // Grant operational roles while the deployer still holds DEFAULT_ADMIN_ROLE.
        registry.grantRole(registry.REGISTRAR_ROLE(), r.registrar);
        registry.grantRole(registry.PAUSER_ROLE(), r.pauser);
        evidence.grantRole(evidence.EVIDENCE_ANCHOR_ROLE(), r.evidenceAnchor);
        evidence.grantRole(evidence.PAUSER_ROLE(), r.pauser);
        pm.grantRole(pm.AUTHORIZER_ROLE(), r.authorizer);
        pm.grantRole(pm.SETTLER_ROLE(), address(vault));
        pm.grantRole(pm.PAUSER_ROLE(), r.pauser);
        vault.grantRole(vault.EXECUTOR_ROLE(), r.executor);
        vault.grantRole(vault.FUND_MANAGER_ROLE(), r.fundManager);
        vault.grantRole(vault.PAUSER_ROLE(), r.pauser);
        escrow.grantRole(escrow.DISPUTE_RESOLVER_ROLE(), r.disputeResolver);
        escrow.grantRole(escrow.PAUSER_ROLE(), r.pauser);

        registry.setHookAllowed(address(escrow), true);

        if (isLocal) {
            MockERC20 usdc = new MockERC20("Mock USDC", "mUSDC", 6);
            MockERC20 eurc = new MockERC20("Mock EURC", "mEURC", 6);
            registry.setAssetAllowed(address(usdc), true);
            registry.setAssetAllowed(address(eurc), true);
        } else {
            registry.setAssetAllowed(BASE_SEPOLIA_USDC, true);
        }

        // Hand admin to the final admin and renounce the deployer's admin role when they differ.
        if (r.admin != deployer) {
            _handOffAdmin(address(registry), r.admin, deployer);
            _handOffAdmin(address(evidence), r.admin, deployer);
            _handOffAdmin(address(pm), r.admin, deployer);
            _handOffAdmin(address(vault), r.admin, deployer);
            _handOffAdmin(address(escrow), r.admin, deployer);
        }

        vm.stopBroadcast();

        manifestPath = _writeManifest(
            networkName,
            deployer,
            r,
            registry,
            evidence,
            pm,
            vault,
            escrow,
            executorImpl,
            module
        );
    }

    function _readRoles() internal view returns (Roles memory r) {
        r.admin = vm.envAddress("ADMIN_ADDRESS");
        r.registrar = vm.envAddress("REGISTRAR_ADDRESS");
        r.authorizer = vm.envAddress("AUTHORIZER_ADDRESS");
        r.executor = vm.envAddress("EXECUTOR_ADDRESS");
        r.fundManager = vm.envAddress("FUND_MANAGER_ADDRESS");
        r.pauser = vm.envAddress("PAUSER_ADDRESS");
        r.evidenceAnchor = vm.envAddress("EVIDENCE_ANCHOR_ADDRESS");
        r.disputeResolver = vm.envAddress("DISPUTE_RESOLVER_ADDRESS");
    }

    /// @dev Spec §3: no two operational roles may share an address. REGISTRAR vs AUTHORIZER is the ADR-0011 gap.
    function _assertSeparation(Roles memory r) internal pure {
        address[6] memory ops = [r.registrar, r.authorizer, r.executor, r.fundManager, r.pauser, r.evidenceAnchor];
        for (uint256 i; i < ops.length; ++i) {
            for (uint256 j = i + 1; j < ops.length; ++j) {
                if (ops[i] == ops[j]) revert RoleCollision();
            }
        }
    }

    function _network() internal view returns (string memory name, bool isLocal) {
        if (block.chainid == 31337) return ("anvil", true);
        if (block.chainid == 84532) return ("baseSepolia", false);
        revert UnsupportedChain(block.chainid);
    }

    /// @dev Grants DEFAULT_ADMIN_ROLE (bytes32(0)) to the final admin, then the deployer renounces its own copy.
    ///      One function covers every contract because all five inherit OpenZeppelin AccessControl.
    function _handOffAdmin(address target, address finalAdmin, address deployer) internal {
        IAccessControl c = IAccessControl(target);
        c.grantRole(bytes32(0), finalAdmin);
        c.renounceRole(bytes32(0), deployer);
    }

    function _writeManifest(
        string memory networkName,
        address deployer,
        Roles memory r,
        AegoraRegistry registry,
        AegoraEvidenceRegistry evidence,
        AegoraPaymentManager pm,
        AegoraSpendVault vault,
        AegoraEscrowHook escrow,
        Aegora7702Executor executorImpl,
        AegoraPolicyModule module
    ) internal returns (string memory path) {
        string memory c = "contracts";
        vm.serializeAddress(c, "AegoraRegistry", address(registry));
        vm.serializeAddress(c, "AegoraEvidenceRegistry", address(evidence));
        vm.serializeAddress(c, "AegoraPaymentManager", address(pm));
        vm.serializeAddress(c, "AegoraSpendVault", address(vault));
        vm.serializeAddress(c, "AegoraEscrowHook", address(escrow));
        vm.serializeAddress(c, "Aegora7702Executor", address(executorImpl));
        string memory contractsJson = vm.serializeAddress(c, "AegoraPolicyModule", address(module));

        string memory regRoles = "AegoraRegistry";
        vm.serializeAddress(regRoles, "REGISTRAR_ROLE", r.registrar);
        vm.serializeAddress(regRoles, "PAUSER_ROLE", r.pauser);
        string memory regJson = vm.serializeAddress(regRoles, "DEFAULT_ADMIN_ROLE", r.admin);

        string memory pmRoles = "AegoraPaymentManager";
        vm.serializeAddress(pmRoles, "AUTHORIZER_ROLE", r.authorizer);
        vm.serializeAddress(pmRoles, "SETTLER_ROLE", address(vault));
        string memory pmJson = vm.serializeAddress(pmRoles, "PAUSER_ROLE", r.pauser);

        string memory vaultRoles = "AegoraSpendVault";
        vm.serializeAddress(vaultRoles, "EXECUTOR_ROLE", r.executor);
        vm.serializeAddress(vaultRoles, "FUND_MANAGER_ROLE", r.fundManager);
        string memory vaultJson = vm.serializeAddress(vaultRoles, "PAUSER_ROLE", r.pauser);

        string memory evRoles = "AegoraEvidenceRegistry";
        vm.serializeAddress(evRoles, "EVIDENCE_ANCHOR_ROLE", r.evidenceAnchor);
        string memory evJson = vm.serializeAddress(evRoles, "PAUSER_ROLE", r.pauser);

        string memory escrowRoles = "AegoraEscrowHook";
        vm.serializeAddress(escrowRoles, "DISPUTE_RESOLVER_ROLE", r.disputeResolver);
        string memory escrowJson = vm.serializeAddress(escrowRoles, "PAUSER_ROLE", r.pauser);

        string memory rolesJson = "rolesRoot";
        vm.serializeString(rolesJson, "AegoraRegistry", regJson);
        vm.serializeString(rolesJson, "AegoraPaymentManager", pmJson);
        vm.serializeString(rolesJson, "AegoraSpendVault", vaultJson);
        vm.serializeString(rolesJson, "AegoraEvidenceRegistry", evJson);
        string memory rolesFinal = vm.serializeString(rolesJson, "AegoraEscrowHook", escrowJson);

        string memory root = "root";
        vm.serializeUint(root, "schemaVersion", 2);
        vm.serializeUint(root, "chainId", block.chainid);
        vm.serializeString(root, "networkName", networkName);
        vm.serializeAddress(root, "deployer", deployer);
        vm.serializeUint(root, "deployedAt", block.timestamp);
        vm.serializeString(root, "contracts", contractsJson);
        string memory finalJson = vm.serializeString(root, "roles", rolesFinal);

        path = string.concat("deployments/", networkName, "-", vm.toString(block.chainid), ".json");
        vm.writeJson(finalJson, path);
    }
}
```

Checks you must run after writing the file:

1. The `vm.serializeString(root, "contracts", contractsJson)` line stores the nested contracts JSON as a string, not as an object. Confirm this produces an object. If it stores a quoted string, switch that line and the `roles` line to `vm.serializeJson(root, "contracts", contractsJson)` and `vm.serializeJson(root, "roles", rolesFinal)`, after confirming the cheatcode exists: `Select-String -Path lib\forge-std\src\Vm.sol -Pattern "serializeJson"`. Record which form works.
2. `_writeManifest` has no unused variables. If the compiler warns about one, remove it rather than silencing it.
3. `_writeManifest` writes the **roles** block with the `SETTLER_ROLE` on PaymentManager set to the vault address. The manifest must agree with the on-chain state. `VerifyDeployment` checks the on-chain state, not the manifest.
4. `_handOffAdmin(address target, ...)` casts the address to `IAccessControl`, so one function serves all five contracts. Add this import to `script/DeployProtocolV2.s.sol`: `import {IAccessControl} from "@openzeppelin/contracts/access/IAccessControl.sol";`.

- [ ] **Step 4: Implement the verification script**

Create `script/VerifyDeployment.s.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {Script} from "forge-std/Script.sol";
import {stdJson} from "forge-std/StdJson.sol";
import {AegoraRegistry} from "../src/AegoraRegistry.sol";
import {AegoraEvidenceRegistry} from "../src/AegoraEvidenceRegistry.sol";
import {AegoraPaymentManager} from "../src/AegoraPaymentManager.sol";
import {AegoraSpendVault} from "../src/AegoraSpendVault.sol";
import {AegoraEscrowHook} from "../src/hooks/AegoraEscrowHook.sol";

/// @notice Checks live chain state against a manifest. Callable from tests and from `forge script` on-chain.
contract VerifyDeployment is Script {
    using stdJson for string;

    function run() external view {
        string[] memory failures = verify(vm.envString("MANIFEST_PATH"));
        for (uint256 i; i < failures.length; ++i) {
            console2.log(failures[i]);
        }
        require(failures.length == 0, "VerifyDeployment: failures found");
    }

    function verify(string memory path) public view returns (string[] memory failures) {
        string memory json = vm.readFile(path);
        failures = new string[](48);
        uint256 n;

        address registryAddr = json.readAddress(".contracts.AegoraRegistry");
        address evidenceAddr = json.readAddress(".contracts.AegoraEvidenceRegistry");
        address pmAddr = json.readAddress(".contracts.AegoraPaymentManager");
        address vaultAddr = json.readAddress(".contracts.AegoraSpendVault");
        address escrowAddr = json.readAddress(".contracts.AegoraEscrowHook");

        // 1. Code exists at every address.
        address[5] memory addrs = [registryAddr, evidenceAddr, pmAddr, vaultAddr, escrowAddr];
        for (uint256 i; i < addrs.length; ++i) {
            if (addrs[i].code.length == 0) failures[n++] = string.concat("no code at ", vm.toString(addrs[i]));
        }

        // 2. Immutable wiring.
        AegoraPaymentManager pm = AegoraPaymentManager(pmAddr);
        AegoraSpendVault vault = AegoraSpendVault(vaultAddr);
        AegoraEscrowHook escrow = AegoraEscrowHook(escrowAddr);
        if (address(pm.registry()) != registryAddr) failures[n++] = "PaymentManager.registry mismatch";
        if (address(vault.registry()) != registryAddr) failures[n++] = "SpendVault.registry mismatch";
        if (address(vault.paymentManager()) != pmAddr) failures[n++] = "SpendVault.paymentManager mismatch";
        if (address(escrow.registry()) != registryAddr) failures[n++] = "EscrowHook.registry mismatch";
        if (escrow.vault() != vaultAddr) failures[n++] = "EscrowHook.vault mismatch";

        // 3. Role separation on live state.
        AegoraRegistry registry = AegoraRegistry(registryAddr);
        bytes32 registrar = registry.REGISTRAR_ROLE();
        bytes32 authorizer = pm.AUTHORIZER_ROLE();
        bytes32 settler = pm.SETTLER_ROLE();
        bytes32 executorRole = vault.EXECUTOR_ROLE();
        bytes32 fundManager = vault.FUND_MANAGER_ROLE();

        // Enumerate the holders via the JSON manifest so the check is deterministic.
        address registrarHolder = json.readAddress(".roles.AegoraRegistry.REGISTRAR_ROLE");
        address authorizerHolder = json.readAddress(".roles.AegoraPaymentManager.AUTHORIZER_ROLE");
        if (registrarHolder == authorizerHolder) failures[n++] = "REGISTRAR and AUTHORIZER share an address";

        if (registry.hasRole(registrar, authorizerHolder)) {
            failures[n++] = "AUTHORIZER holds REGISTRAR_ROLE on Registry";
        }
        if (pm.hasRole(settler, json.readAddress(".roles.AegoraPaymentManager.AUTHORIZER_ROLE"))) {
            failures[n++] = "AUTHORIZER holds SETTLER_ROLE on PaymentManager";
        }
        if (!pm.hasRole(settler, vaultAddr)) failures[n++] = "SpendVault is not SETTLER on PaymentManager";
        if (!vault.hasRole(executorRole, json.readAddress(".roles.AegoraSpendVault.EXECUTOR_ROLE"))) {
            failures[n++] = "EXECUTOR role missing on SpendVault";
        }
        if (vault.hasRole(fundManager, json.readAddress(".roles.AegoraSpendVault.EXECUTOR_ROLE"))) {
            failures[n++] = "EXECUTOR holds FUND_MANAGER on SpendVault";
        }

        // 3b. Operational holders are pairwise distinct (spec §3 matrix): REGISTRAR, AUTHORIZER, EXECUTOR,
        //     EVIDENCE_ANCHOR, FUND_MANAGER and PAUSER each need their own address.
        address[6] memory ops = [
            registrarHolder,
            authorizerHolder,
            json.readAddress(".roles.AegoraSpendVault.EXECUTOR_ROLE"),
            json.readAddress(".roles.AegoraEvidenceRegistry.EVIDENCE_ANCHOR_ROLE"),
            json.readAddress(".roles.AegoraSpendVault.FUND_MANAGER_ROLE"),
            json.readAddress(".roles.AegoraRegistry.PAUSER_ROLE")
        ];
        for (uint256 i; i < ops.length; ++i) {
            for (uint256 j = i + 1; j < ops.length; ++j) {
                if (ops[i] == ops[j]) {
                    failures[n++] = string.concat("operational roles share an address: indexes ", vm.toString(i), " and ", vm.toString(j));
                }
            }
        }

        // 3c. Once hand-off completes, the deployer holds no admin role and no operational role.
        address deployer = json.readAddress(".deployer");
        if (deployer != json.readAddress(".roles.AegoraRegistry.DEFAULT_ADMIN_ROLE")) {
            AegoraEvidenceRegistry evidence = AegoraEvidenceRegistry(evidenceAddr);
            bool stillHolds = registry.hasRole(bytes32(0), deployer) || registry.hasRole(registrar, deployer)
                || registry.hasRole(registry.PAUSER_ROLE(), deployer) || pm.hasRole(bytes32(0), deployer)
                || pm.hasRole(authorizer, deployer) || pm.hasRole(settler, deployer) || vault.hasRole(bytes32(0), deployer)
                || vault.hasRole(executorRole, deployer) || vault.hasRole(fundManager, deployer)
                || evidence.hasRole(bytes32(0), deployer) || escrow.hasRole(bytes32(0), deployer);
            if (stillHolds) failures[n++] = "deployer still holds an admin or operational role";
        }

        // 4. Allowlists.
        if (!registry.isHookAllowed(escrowAddr)) failures[n++] = "EscrowHook not allowlisted";

        // Trim to the number of recorded failures.
        assembly {
            mstore(failures, n)
        }
    }

}
```

Requirements to check after writing:
- Failure messages go through `console2.log` from `forge-std/console2.sol`. Do not write to `/dev/stderr`: it does not exist on Windows.
- `vm.readFile` and `vm.parseJson*` are view cheatcodes. Confirm `verify` compiles as `public view`. If the compiler rejects it, drop `view` from `verify` and the `run()` function, and record why.
- The `json.readAddress(".roles.AegoraSpendVault.EXECUTOR_ROLE")` line appears twice; that is intentional for clarity, but consider a local variable if the compiler warns.
- The verifier checks the spec §5 role-separation rules against the holders the manifest declares, and reads each holder's role on-chain. It cannot enumerate unlisted grants, because these contracts do not use `AccessControlEnumerable`. The manifest is generated only from the deployment script's own grants, so the declared holders are the full set.

- [ ] **Step 5: Run the integration and size tests**

```powershell
forge test --match-contract "DeploymentVerificationTest|ContractSizeTest" -vv
```

Expected: all tests pass. The `ContractSizeTest` results print the runtime size for each contract when run with `-vvv`. Record the sizes.

If the DeploymentVerification run fails because `deployments/` is not writable inside a test, check `fs_permissions` in `foundry.toml`. The path must be `./deployments`. Do not write to `deployments/anvil-31337.json` from tests long-term; the test should write to a temp path, but the script hard-codes `deployments/`. Accept the generated `deployments/anvil-31337.json` as a test artifact, and add `deployments/anvil-31337.json` to `.gitignore` so a test run does not dirty the tree.

- [ ] **Step 6: Commit**

```powershell
git add script/ test/integration/ .gitignore
git commit -m "feat(v2): CREATE2 deploy script, manifest, on-chain verification and size checks"
```

---

## Task 14: Stateless fuzz suite

**Files:**
- Create: `test/fuzz/AegoraFuzz.t.sol`

**Interfaces:**
- Consumes: `ProtocolFixture`, `AegoraPaymentManager`, `AegoraEvidenceRegistry`, `AegoraSpendVault`, `AegoraPolicyModule`, `AegoraEscrowHook`.
- Produces: randomized property tests that run 256 times in the default profile and 1000 times in the `ci` profile with seed `0x1`.

- [ ] **Step 1: Write the fuzz tests**

Create `test/fuzz/AegoraFuzz.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {ProtocolFixture} from "../helpers/ProtocolFixture.sol";
import {AegoraEvidenceRegistry} from "../../src/AegoraEvidenceRegistry.sol";
import {AegoraPaymentManager} from "../../src/AegoraPaymentManager.sol";
import {AegoraSpendVault} from "../../src/AegoraSpendVault.sol";
import {FeeOnTransferToken} from "../mocks/FeeOnTransferToken.sol";

contract AegoraFuzzTest is ProtocolFixture {
    function setUp() public {
        _deployCore();
        usdc.mint(address(this), 1e30);
        usdc.approve(address(vault), type(uint256).max);
    }

    /// @dev Autonomous path: payments at or below the autonomous limit succeed without signatures.
    function testFuzz_autonomousPaymentsNeedNoApprovals(uint128 rawAmount) public {
        uint256 amount = bound(uint256(rawAmount), 1, AUTONOMOUS_LIMIT);
        bytes32 id = keccak256(abi.encode("auto", rawAmount));
        _authorizeAutonomous(id, address(usdc), amount, address(0), bytes32(0));
        assertEq(uint8(pm.getAuthorization(id).status), 1);
    }

    /// @dev Above the autonomous limit, an unsigned authorization must always revert.
    function testFuzz_aboveAutonomousAlwaysRequiresApprovals(uint128 rawAmount) public {
        uint256 amount = bound(uint256(rawAmount), AUTONOMOUS_LIMIT + 1, HARD_LIMIT);
        bytes32 id = keccak256(abi.encode("gate", rawAmount));
        bytes[] memory none = new bytes[](0);
        vm.prank(authorizer);
        vm.expectRevert();
        pm.authorize(_params(id, address(usdc), amount, address(0), bytes32(0)), none);
    }

    /// @dev A signature over one amount must never authorize a different amount.
    function testFuzz_signatureBindsAmount(uint128 rawA, uint128 rawB) public {
        uint256 a = bound(uint256(rawA), AUTONOMOUS_LIMIT + 1, HARD_LIMIT);
        uint256 b = bound(uint256(rawB), AUTONOMOUS_LIMIT + 1, HARD_LIMIT);
        vm.assume(a != b);
        bytes32 id = keccak256(abi.encode("bind", rawA, rawB));
        IAegoraPaymentManager.AuthorizationParams memory pa = _params(id, address(usdc), a, address(0), bytes32(0));
        uint256[] memory keys = new uint256[](2);
        keys[0] = APPROVER_A_KEY;
        keys[1] = APPROVER_B_KEY;
        bytes[] memory sigs = _sortedApprovals(keys, pm.hashPaymentApproval(pa));
        IAegoraPaymentManager.AuthorizationParams memory pb = _params(id, address(usdc), b, address(0), bytes32(0));
        vm.prank(authorizer);
        vm.expectRevert();
        pm.authorize(pb, sigs);
    }

    /// @dev Daily cap: cumulative spend in one day never exceeds the cap, regardless of order.
    function testFuzz_dailyCapNeverExceeded(uint64 rawCap, uint64 rawA, uint64 rawB) public {
        uint256 cap = bound(uint256(rawCap), 1, 500e6);
        vm.prank(fundManager);
        vault.setDailyLimit(AGENT, address(usdc), cap);
        uint256 a = bound(uint256(rawA), 1, AUTONOMOUS_LIMIT);
        uint256 b = bound(uint256(rawB), 1, AUTONOMOUS_LIMIT);
        vault.deposit(AGENT, address(usdc), a + b);

        bytes32 id1 = keccak256(abi.encode("c1", rawA, rawB));
        bytes32 id2 = keccak256(abi.encode("c2", rawA, rawB));
        _authorizeAutonomous(id1, address(usdc), a, address(0), bytes32(0));
        _authorizeAutonomous(id2, address(usdc), b, address(0), bytes32(0));

        vm.prank(executor);
        try vault.executePayment(id1, AGENT, address(usdc), payTo, a, address(0), "") {} catch {}
        vm.prank(executor);
        try vault.executePayment(id2, AGENT, address(usdc), payTo, b, address(0), "") {} catch {}

        assertLe(vault.spentToday(AGENT, address(usdc)), cap);
    }

    /// @dev Deposits credit the balance delta, never the requested amount, for a fee-on-transfer token.
    function testFuzz_feeOnTransferDepositCreditsDelta(uint64 rawAmount, uint8 rawFee) public {
        uint256 fee = bound(uint256(rawFee), 0, 50);
        FeeOnTransferToken fot = new FeeOnTransferToken(fee);
        vm.prank(admin);
        registry.setAssetAllowed(address(fot), true);
        uint256 amount = bound(uint256(rawAmount), 100, 1e9);
        fot.mint(address(this), amount);
        fot.approve(address(vault), type(uint256).max);
        vault.deposit(AGENT, address(fot), amount);
        uint256 expected = amount - fee;
        assertEq(vault.balanceOf(AGENT, address(fot)), expected);
    }

    /// @dev Evidence: a receipt proof verifies for its leaf and fails for any tampered receipt hash.
    function testFuzz_receiptProofRejectsTampering(bytes32 p1, bytes32 r1, bytes32 p2, bytes32 r2, bytes32 tamper)
        public
    {
        vm.assume(p1 != p2 && r1 != r2 && r1 != tamper && tamper != bytes32(0));
        AegoraEvidenceRegistry ev = new AegoraEvidenceRegistry(admin);
        vm.prank(admin);
        ev.grantRole(ev.EVIDENCE_ANCHOR_ROLE(), evidenceAnchor);

        bytes32 l1 = ev.computeReceiptLeaf(p1, r1);
        bytes32 l2 = ev.computeReceiptLeaf(p2, r2);
        bytes32 root = l1 < l2 ? keccak256(abi.encodePacked(l1, l2)) : keccak256(abi.encodePacked(l2, l1));
        vm.prank(evidenceAnchor);
        ev.anchorReceiptBatch(keccak256("b"), WORKSPACE, root, 2, bytes32(0));

        bytes32[] memory proof = new bytes32[](1);
        proof[0] = l2;
        assertTrue(ev.verifyReceiptProof(keccak256("b"), p1, r1, proof));
        assertFalse(ev.verifyReceiptProof(keccak256("b"), p1, tamper, proof));
    }
}
```

This file imports `IAegoraPaymentManager` from `../../src/interfaces/IAegoraPaymentManager.sol`.

Also, `testFuzz_dailyCapNeverExceeded` deposits `a + b` in one call, but `_authorizeAutonomous` for id2 starts from a clean `pm` state, so both authorizations succeed. The `try ... {} catch {}` lets the cap revert without failing the test; the final assertion is the property. Confirm the assertion can fail: temporarily set the vault's `_spendDaily` check to a no-op and re-run. The test must then fail. Record the result. Restore the check.

- [ ] **Step 2: Run the fuzz suite**

```powershell
forge test --match-contract AegoraFuzzTest -vv
```

Expected: all five property tests pass with the default profile.

- [ ] **Step 3: Run with the CI profile**

```powershell
$env:FOUNDRY_PROFILE="ci"; forge test --match-contract AegoraFuzzTest -vv; Remove-Item Env:FOUNDRY_PROFILE
```

Expected: all tests pass with 1000 runs. Record the run time.

- [ ] **Step 4: Commit**

```powershell
git add test/fuzz/AegoraFuzz.t.sol
git commit -m "test(v2): stateless fuzz properties for approvals, caps, deltas and proofs"
```

---

## Task 15: Stateful invariant suite

**Files:**
- Create: `test/invariant/handlers/AegoraHandler.sol`
- Create: `test/invariant/AegoraProtocolInvariant.t.sol`

**Interfaces:**
- Consumes: `ProtocolFixture`, the vault, PaymentManager, Escrow hook, PolicyModule.
- Produces: six invariants from spec §6 checked after every random sequence.

- [ ] **Step 1: Write the handler**

Create `test/invariant/handlers/AegoraHandler.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {Test} from "forge-std/Test.sol";
import {ProtocolFixture} from "../../helpers/ProtocolFixture.sol";
import {AegoraSpendVault} from "../../../src/AegoraSpendVault.sol";
import {IAegoraRegistry} from "../../../src/interfaces/IAegoraRegistry.sol";
import {IAegoraPaymentManager} from "../../../src/interfaces/IAegoraPaymentManager.sol";

/// @dev Bounded random actions. Ghost variables record what actually happened so invariants can assert on it.
contract AegoraHandler is Test {
    ProtocolFixture internal f;

    uint256 public ghost_unapprovedAboveAutonomousSettled;
    uint256 public ghost_settledWhileRevoked;
    uint256 public ghost_maxSettledAmount;
    mapping(bytes32 => uint256) public ghost_consumedCount;
    uint256 public ghost_nextId;

    bytes32[] internal _paymentIds;
    bool public agentRevoked;
    bool public agentPaused;

    constructor(ProtocolFixture fixture_) {
        f = fixture_;
    }

    function deposit(uint64 rawAmount) external {
        uint256 amount = bound(uint256(rawAmount), 1, 1_000e6);
        f.usdc().mint(address(this), amount);
        f.usdc().approve(address(f.vault()), amount);
        f.vault().deposit(f.AGENT(), address(f.usdc()), amount);
    }

    function authorizeAutonomous(uint64 rawAmount) external {
        uint256 amount = bound(uint256(rawAmount), 1, f.AUTONOMOUS_LIMIT());
        bytes32 id = keccak256(abi.encode("inv", ghost_nextId++));
        _paymentIds.push(id);
        // Authorization may revert if the agent is paused or revoked. That is the intended behavior.
        try f.authorizeAutonomousPublic(id, amount) {} catch {}
    }

    function authorizeUnsignedAboveAutonomous(uint64 rawAmount) external {
        uint256 amount = bound(uint256(rawAmount), f.AUTONOMOUS_LIMIT() + 1, f.HARD_LIMIT());
        bytes32 id = keccak256(abi.encode("unsigned", ghost_nextId++));
        bytes[] memory none = new bytes[](0);
        vm.prank(f.authorizer());
        try f.pm().authorize(f.paramsPublic(id, amount), none) {
            // Success here would mean the approval gate was bypassed.
            ghost_unapprovedAboveAutonomousSettled += 1;
        } catch {}
    }

    function execute(uint256 index) external {
        if (_paymentIds.length == 0) return;
        bytes32 id = _paymentIds[index % _paymentIds.length];
        IAegoraPaymentManager.Authorization memory a = f.pm().getAuthorization(id);
        if (a.status != IAegoraPaymentManager.AuthStatus.Authorized) return;
        vm.prank(f.executor());
        try f.vault().executePayment(id, f.AGENT(), address(f.usdc()), f.payTo(), a.amountBaseUnits, address(0), "") {
            ghost_consumedCount[id] += 1;
            if (agentRevoked || agentPaused) ghost_settledWhileRevoked += 1;
            if (a.amountBaseUnits > ghost_maxSettledAmount) ghost_maxSettledAmount = a.amountBaseUnits;
        } catch {}
    }

    function replay(uint256 index) external {
        if (_paymentIds.length == 0) return;
        bytes32 id = _paymentIds[index % _paymentIds.length];
        IAegoraPaymentManager.Authorization memory a = f.pm().getAuthorization(id);
        vm.prank(f.executor());
        try f.vault().executePayment(id, f.AGENT(), address(f.usdc()), f.payTo(), a.amountBaseUnits, address(0), "") {
            ghost_consumedCount[id] += 1;
        } catch {}
    }

    function revokeAgent() external {
        if (agentRevoked) return;
        vm.prank(f.pauser());
        f.vault().revokeAgent(f.AGENT());
        agentRevoked = true;
    }

    function pauseAgent() external {
        if (agentPaused || agentRevoked) return;
        vm.prank(f.registrar());
        f.registry().setAgentStatus(f.AGENT(), IAegoraRegistry.EntityStatus.Paused);
        agentPaused = true;
    }

    function withdraw(uint64 rawAmount) external {
        uint256 balance = f.vault().balanceOf(f.AGENT(), address(f.usdc()));
        if (balance == 0) return;
        uint256 amount = bound(uint256(rawAmount), 1, balance);
        vm.prank(f.fundManager());
        f.vault().withdraw(f.AGENT(), address(f.usdc()), f.stranger(), amount);
    }

    function paymentIdCount() external view returns (uint256) {
        return _paymentIds.length;
    }
}
```

Add to `test/helpers/ProtocolFixture.sol` the public accessors the handler calls. These are thin wrappers so the handler does not have to inherit the whole fixture:

```solidity
    function authorizeAutonomousPublic(bytes32 id, uint256 amount) external {
        bytes[] memory none = new bytes[](0);
        vm.prank(authorizer);
        pm.authorize(_params(id, address(usdc), amount, address(0), bytes32(0)), none);
    }

    function paramsPublic(bytes32 id, uint256 amount)
        external
        view
        returns (IAegoraPaymentManager.AuthorizationParams memory)
    {
        return _params(id, address(usdc), amount, address(0), bytes32(0));
    }
```

The handler also calls getters such as `f.usdc()`, `f.vault()`, `f.pm()`, `f.registry()`, `f.AGENT()`, `f.AUTONOMOUS_LIMIT()`, `f.HARD_LIMIT()`, `f.executor()`, `f.authorizer()`, `f.fundManager()`, `f.pauser()`, `f.registrar()`, `f.payTo()`, `f.stranger()`. Those are internal in the fixture. Expose them with `public` getters on a fixture subclass, or change the fixture declarations from `internal` to `public` for the ones listed. Change the storage declarations in `ProtocolFixture` and `AegoraTestBase` that the handler needs to `public`. Using `public` on test-only state is acceptable here.

Constants: `AGENT`, `HARD_LIMIT`, `AUTONOMOUS_LIMIT` are `constant`s. Public constants are fine: change them to `public constant` in the fixture and base. Actors (`admin`, `registrar`, ...) are `address internal` in `AegoraTestBase`; change them to `public`.

- [ ] **Step 2: Write the invariant test**

Create `test/invariant/AegoraProtocolInvariant.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {StdInvariant} from "forge-std/StdInvariant.sol";
import {ProtocolFixture} from "../helpers/ProtocolFixture.sol";
import {AegoraHandler} from "./handlers/AegoraHandler.sol";

contract AegoraProtocolInvariantTest is StdInvariant, ProtocolFixture {
    AegoraHandler internal handler;

    function setUp() public {
        _deployCore();
        handler = new AegoraHandler(this);
        targetContract(address(handler));
        vm.prank(fundManager);
        vault.setDailyLimit(AGENT, address(usdc), 10_000e6);
    }

    /// @notice Invariant 1 (spec §6): vault solvency. Tracked balances never exceed what the vault holds.
    function invariant_vaultSolvency() public view {
        assertLe(vault.balanceOf(AGENT, address(usdc)), usdc.balanceOf(address(vault)));
    }

    /// @notice Invariant 2: daily spend never exceeds the cap. Refunds never reset spend.
    function invariant_dailyCapIntegrity() public view {
        assertLe(vault.spentToday(AGENT, address(usdc)), vault.dailyLimitOf(AGENT, address(usdc)));
    }

    /// @notice Invariant 3: no settled payment exceeds the hard limit.
    function invariant_hardLimitCeiling() public view {
        assertLe(handler.ghost_maxSettledAmount(), HARD_LIMIT);
    }

    /// @notice Invariant 4: no payment above the autonomous limit settles without valid approvals.
    function invariant_approvalGateIntegrity() public view {
        assertEq(handler.ghost_unapprovedAboveAutonomousSettled(), 0);
    }

    /// @notice Invariant 5: no revoked or paused agent settles through the vault.
    function invariant_killSwitchFinality() public view {
        assertEq(handler.ghost_settledWhileRevoked(), 0);
    }

    /// @notice Invariant 6: no payment ID is consumed more than once.
    function invariant_replayImpossible() public view {
        uint256 n = handler.paymentIdCount();
        for (uint256 i; i < n; ++i) {
            // The handler stores IDs internally; the ghost mapping records consumption counts per ID.
            // Any count above 1 is a replay. Sample by re-deriving the same deterministic ID sequence.
            bytes32 id = keccak256(abi.encode("inv", i));
            assertLe(handler.ghost_consumedCount(id), 1);
        }
    }
}
```

Invariant 6 uses a deterministic ID derivation (`keccak256(abi.encode("inv", i))`), which matches how the handler names authorizations, so it can check each ID. `authorizeUnsignedAboveAutonomous` uses a different prefix (`"unsigned"`), so it is not in this sample. Its authorizations always revert, so none exist to replay.

Important: `handler.ghost_consumedCount(id)` is a mapping getter on the handler. Declare the mapping as `public` (it already is in the handler code above).

Config: `foundry.toml` sets `[invariant] runs = 256`, `depth = 128`, `fail_on_revert = false`. Handler functions revert freely by design, so `fail_on_revert = false` is required.

- [ ] **Step 3: Run the invariant suite**

```powershell
forge test --match-contract AegoraProtocolInvariantTest -vv
```

Expected: all six invariants hold. If one fails, the printed counterexample sequence shows which handler actions produced it. Fix the contract or the handler, never the assertion. Record the run count and whether any call sequence was discarded.

- [ ] **Step 4: Run with the CI profile**

```powershell
$env:FOUNDRY_PROFILE="ci"; forge test --match-contract AegoraProtocolInvariantTest -vv; Remove-Item Env:FOUNDRY_PROFILE
```

Expected: all invariants hold at `runs = 256`, `depth = 128`.

- [ ] **Step 5: Commit**

```powershell
git add test/invariant test/helpers/ProtocolFixture.sol test/helpers/AegoraTestBase.sol
git commit -m "test(v2): stateful invariants for solvency, caps, approvals, kill switch and replay"
```

---

## Task 16: ABI export and artifact freshness

**Files:**
- Rewrite: `scripts/export-abis.mjs`
- Create: `artifacts-export/v2/` (generated, committed)
- Modify: `package.json` (add the `export:abis:v2` script; keep the V1 script untouched)

**Interfaces:**
- Consumes: Foundry `out/<Name>.sol/<Name>.json` artifacts.
- Produces: `artifacts-export/v2/<Name>.abi.json` for the seven runtime contracts, and `artifacts-export/v2/manifest.json`. The output is deterministic: no timestamps, sorted keys, LF line endings.

- [ ] **Step 1: Write the export script**

Replace `scripts/export-abis.mjs` with the V2 exporter. The V1 Hardhat exporter is removed in Task 19. Until then, keep both by writing the V2 exporter to a new file, `scripts/export-abis-v2.mjs`, and point `package.json` at it. Create `scripts/export-abis-v2.mjs`:

```javascript
#!/usr/bin/env node
// Exports Protocol V2 ABIs from Foundry artifacts. Deterministic: no timestamps, stable key order.
import { readFileSync, writeFileSync, mkdirSync, existsSync } from "node:fs";
import { createHash } from "node:crypto";
import { join, dirname } from "node:path";
import { fileURLToPath } from "node:url";

const root = join(dirname(fileURLToPath(import.meta.url)), "..");
const outDir = join(root, "out");
const exportDir = join(root, "artifacts-export", "v2");

const CONTRACTS = [
  "AegoraRegistry",
  "AegoraEvidenceRegistry",
  "AegoraPaymentManager",
  "AegoraSpendVault",
  "AegoraEscrowHook",
  "Aegora7702Executor",
  "AegoraPolicyModule",
];

const SOURCE_PATH = {
  AegoraRegistry: "src/AegoraRegistry.sol",
  AegoraEvidenceRegistry: "src/AegoraEvidenceRegistry.sol",
  AegoraPaymentManager: "src/AegoraPaymentManager.sol",
  AegoraSpendVault: "src/AegoraSpendVault.sol",
  AegoraEscrowHook: "src/hooks/AegoraEscrowHook.sol",
  Aegora7702Executor: "src/accounts/Aegora7702Executor.sol",
  AegoraPolicyModule: "src/modules/AegoraPolicyModule.sol",
};

function stableStringify(value) {
  return JSON.stringify(value, null, 2) + "\n";
}

function main() {
  if (!existsSync(outDir)) {
    console.error("out/ not found. Run `forge build` first.");
    process.exit(1);
  }
  mkdirSync(exportDir, { recursive: true });

  const manifest = { schemaVersion: 2, solc: "0.8.28", contracts: {} };

  for (const name of CONTRACTS) {
    const artifactPath = join(outDir, `${name}.sol`, `${name}.json`);
    if (!existsSync(artifactPath)) {
      console.error(`missing artifact: ${artifactPath}`);
      process.exit(1);
    }
    const artifact = JSON.parse(readFileSync(artifactPath, "utf8"));
    const abi = artifact.abi;
    if (!Array.isArray(abi)) {
      console.error(`artifact ${name} has no abi array`);
      process.exit(1);
    }
    const text = stableStringify(abi);
    writeFileSync(join(exportDir, `${name}.abi.json`), text);
    manifest.contracts[name] = {
      source: SOURCE_PATH[name],
      abiSha256: createHash("sha256").update(text).digest("hex"),
    };
  }

  writeFileSync(join(exportDir, "manifest.json"), stableStringify(manifest));
  console.log(`exported ${CONTRACTS.length} ABIs to artifacts-export/v2/`);
}

main();
```

Note: the export uses `artifact.abi` directly from Foundry's JSON. Foundry's artifacts are not timestamped, so repeated runs are byte-identical.

- [ ] **Step 2: Add a package script**

In `package.json`, add to `"scripts"` (keep existing V1 scripts for now):

```json
"export:abis:v2": "node scripts/export-abis-v2.mjs"
```

- [ ] **Step 3: Build, export, and check determinism**

```powershell
forge build
npm run export:abis:v2
npm run export:abis:v2
git status --short artifacts-export/v2
```

Expected: the second export produces no diff. `git status` shows the new `artifacts-export/v2/` files as untracked, with no modifications between the two runs. Run `git diff --exit-code` on the directory after the second run to confirm.

- [ ] **Step 4: Test the exporter**

The export determinism check runs as a CI step in Task 18. No extra Solidity test is needed for it.

- [ ] **Step 5: Commit**

```powershell
git add scripts/export-abis-v2.mjs package.json artifacts-export/v2
git commit -m "feat(v2): deterministic ABI export to artifacts-export/v2"
```

---

## Task 17: Slither static analysis and triage

**Files:**
- Create: `slither.config.json`
- Create: `slither-triage.md`

**Interfaces:**
- Produces: a zero-unresolved-High/Medium Slither result, and a triage record for every accepted finding.

- [ ] **Step 1: Install Slither**

Requires Python 3.10+:

```powershell
python --version
python -m pip install --upgrade pip
python -m pip install slither-analyzer==<pin>
```

Choose the Slither version available in the environment and record it. Pin the same version in Task 18. If Python is not available on Windows, run Slither from WSL, the same as the Foundry fallback in Task 0.

- [ ] **Step 2: Verify flags**

```powershell
slither --help | Select-String -Pattern "fail-"
```

Expected: `--fail-high`, `--fail-medium`, `--fail-low` flags. If the names differ, use the printed names everywhere below.

- [ ] **Step 3: Write the config**

Create `slither.config.json`:

```json
{
  "filter_paths": "lib/|test/|script/",
  "exclude_informational": false,
  "exclude_optimization": true,
  "exclude_low": false
}
```

- [ ] **Step 4: Run Slither**

```powershell
slither . --config-file slither.config.json --fail-medium
```

Expected: a report. Each High or Medium finding must be either fixed in code or recorded in `slither-triage.md` with a `// slither-disable-next-line <detector>: <reason>` comment at the exact line. Do not add a disable comment without a triage entry.

- [ ] **Step 5: Triage each finding**

Create `slither-triage.md`:

```markdown
# Slither Triage — Protocol V2

Version: <slither version used>
Command: `slither . --config-file slither.config.json --fail-medium`

| Detector | Location | Severity | Decision | Rationale |
| --- | --- | --- | --- | --- |
```

For each finding, add one row. Decision is one of `fixed`, `accepted`, or `false-positive`. Accepted findings need a rationale that names the invariant that makes the finding safe, and a test that exercises it.

Expected final state: `slither . --config-file slither.config.json --fail-medium` exits 0.

- [ ] **Step 6: Commit**

```powershell
git add slither.config.json slither-triage.md src
git commit -m "chore(v2): Slither config and triage for protocol contracts"
```

---

## Task 18: CI workflow and gas snapshot

**Files:**
- Modify: `.github/workflows/ci.yml` (replace the Hardhat job)
- Create: `.gas-snapshot` (generated, committed)

**Interfaces:**
- Consumes: the Foundry version from Task 0, the Slither version from Task 17.
- Produces: a CI pipeline that enforces every gate from spec §6.

- [ ] **Step 1: Generate the gas snapshot baseline**

```powershell
forge snapshot
forge snapshot --check
```

Expected: `.gas-snapshot` created; the check passes immediately after generation.

- [ ] **Step 2: Replace the workflow**

Replace `c:\Users\User\aegora-contracts\.github\workflows\ci.yml` with (substitute the pinned versions recorded in Tasks 0 and 17):

```yaml
name: contracts-ci

on:
  pull_request:
  push:
    branches: [main]

concurrency:
  group: contracts-ci-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  foundry:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - uses: foundry-rs/foundry-toolchain@v1
        with:
          version: "<FORGE_VERSION_FROM_TASK_0>"
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - name: Format check
        run: forge fmt --check
      - name: Build and sizes
        run: forge build --sizes
      - name: Tests (CI profile, fixed-seed fuzz and invariants)
        run: FOUNDRY_PROFILE=ci forge test -vvv
      - name: Gas snapshot
        run: forge snapshot --check
      - name: Export ABIs
        run: node scripts/export-abis-v2.mjs
      - name: Artifact freshness
        run: git diff --exit-code artifacts-export/v2

  slither:
    runs-on: ubuntu-latest
    needs: foundry
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - uses: foundry-rs/foundry-toolchain@v1
        with:
          version: "<FORGE_VERSION_FROM_TASK_0>"
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install Slither
        run: python -m pip install slither-analyzer==<SLITHER_VERSION_FROM_TASK_17>
      - name: Static analysis
        run: slither . --config-file slither.config.json --fail-medium
```

Replace each `<...>` placeholder with the actual pinned value before committing. Do not leave a placeholder in the workflow.

- [ ] **Step 3: Verify the workflow locally**

Run each step's command locally in the same order, and record the exact output of each:

```powershell
forge fmt --check
forge build --sizes
$env:FOUNDRY_PROFILE="ci"; forge test -vvv; Remove-Item Env:FOUNDRY_PROFILE
forge snapshot --check
node scripts/export-abis-v2.mjs
git diff --exit-code artifacts-export/v2
```

Expected: every command exits 0. If `forge fmt --check` fails, run `forge fmt` and commit the formatting change as its own commit. Do not add `forge fmt --check` exceptions.

- [ ] **Step 4: Commit**

```powershell
git add .github/workflows/ci.yml .gas-snapshot
git commit -m "ci(v2): Foundry and Slither gates with ABI freshness and gas snapshot"
```

---

## Task 19: Decommission the Hardhat toolchain

**Files:**
- Remove: `hardhat.config.ts`, `tsconfig.json`, `test/AegoraRegistry.ts`, `test/AegoraPaymentManager.ts`, `test/AegoraSpendVault.ts`
- Remove: `contracts/AegoraRegistry.sol`, `contracts/AegoraPaymentManager.sol`, `contracts/AegoraSpendVault.sol`, `contracts/test/MockERC20.sol`, `contracts/test/FeeOnTransferToken.sol`, `contracts/test/MaliciousERC20.sol`
- Remove: `scripts/deploy-local.mjs`, `scripts/seed-local.mjs`, `scripts/verify-deployment.mjs`, `scripts/export-abis.mjs` (replaced by `export-abis-v2.mjs`; rename in the same commit)
- Modify: `package.json`, `package-lock.json`, `.env.example`
- Keep (not moved; backend still references them): `artifacts-export/*.json` (V1), `deployments/hardhat-31337.json`

**Interfaces:**
- Consumes: the green V2 suite from Tasks 2–18.

- [ ] **Step 1: Find remaining V1 references before removing anything**

```powershell
rg -n "hardhat|contracts/AegoraRegistry|deploy-local|seed-local|verify-deployment|export-abis\.mjs" c:\Users\User\aegora-contracts --glob "!node_modules" --glob "!lib" --glob "!out"
```

Record every hit. Each one must be updated or removed in this task, except backend references, which stay until Sub-Project 2.

- [ ] **Step 2: Check the backend references**

```powershell
rg -n "artifacts-export|hardhat-31337|deployments/hardhat" c:\Users\User\aegora-backend --glob "!node_modules"
```

Expected hits: `README.md`, `src/infrastructure/blockchain/abi/README.md`, `src/infrastructure/blockchain/chain.integration.spec.ts`, `docs/HARDHAT_EVIDENCE.md`. These stay as they are. Record them in the commit message so Sub-Project 2 knows what to update.

- [ ] **Step 3: Remove the Hardhat files**

```powershell
git rm -r hardhat.config.ts tsconfig.json test/AegoraRegistry.ts test/AegoraPaymentManager.ts test/AegoraSpendVault.ts contracts scripts/deploy-local.mjs scripts/seed-local.mjs scripts/verify-deployment.mjs
git mv scripts/export-abis-v2.mjs scripts/export-abis.mjs
```

Then update `package.json` for the renamed script. Set `"export:abis": "node scripts/export-abis.mjs"`, and remove the `compile`, `test` and `export:abis:v2` entries. Remove the Hardhat, toolbox and ethers dependencies. Keep only what Node needs, which is nothing beyond the built-ins. Set `"type": "module"` if it is not already set.

Then regenerate the lock file:

```powershell
npm install --package-lock-only
```

- [ ] **Step 4: Update `.env.example`**

Remove Hardhat-only variables. Keep `BASE_SEPOLIA_RPC_URL`, `BASESCAN_API_KEY` (placeholders only, never real values), and `DEPLOYER_PRIVATE_KEY=` with an empty value and a comment that it must be set in the shell, not in this file.

- [ ] **Step 5: Confirm the V2 build still passes**

```powershell
forge build --sizes
$env:FOUNDRY_PROFILE="ci"; forge test -vvv; Remove-Item Env:FOUNDRY_PROFILE
npm run export:abis
git diff --exit-code artifacts-export/v2
```

Expected: all pass. Then confirm no Hardhat reference remains in the contracts repo, except the backend-facing V1 artifacts that were kept on purpose.

- [ ] **Step 6: Commit**

```powershell
git add -A
git commit -m "chore(v2): remove Hardhat toolchain; V1 artifacts kept for backend until Sub-Project 2"
```

The commit body must list the backend references from Step 2, so Sub-Project 2 can update them.

---

## Task 20: Documentation and command reference

**Files:**
- Modify: `README.md`, `ARCHITECTURE.md`, `deployments/README.md`, `AGENTS.md` (only if it lists commands), `.env.example` (verified in Task 19)
- Modify: `aegora-docs/adr/0014-onchain-protocol-v2.md` (add the verification record)

**Interfaces:**
- Consumes: final behavior from Tasks 2–19.

- [ ] **Step 1: Rewrite the command reference in `README.md`**

Replace any Hardhat commands with the Foundry commands that CI runs. Include:
- `forge build`
- `forge test` and `FOUNDRY_PROFILE=ci forge test`
- `forge fmt` and `forge fmt --check`
- `forge snapshot` and `forge snapshot --check`
- `slither . --config-file slither.config.json --fail-medium`
- `node scripts/export-abis.mjs`
- local deploy: `anvil`, then `forge script script/DeployProtocolV2.s.sol --rpc-url local --broadcast`
- verify: `MANIFEST_PATH=deployments/anvil-31337.json forge script script/VerifyDeployment.s.sol --rpc-url local`

- [ ] **Step 2: Update `ARCHITECTURE.md`**

Replace the V1 description with the seven-contract topology from spec §3 (the dependency diagram), the role matrix from spec §3, and the resolved spec gaps from the plan. Link the ADR and the spec by relative path.

- [ ] **Step 3: Update `deployments/README.md`**

Describe the manifest schema v2 fields. State that `anvil-31337.json` is generated by tests and local runs, and that `baseSepolia-84532.json` is written only by an approved broadcast.

- [ ] **Step 4: Record the verification in ADR-0014**

In `c:\Users\User\aegora-docs\adr\0014-onchain-protocol-v2.md`, replace the "Verification" section's placeholder text with the observed results: the `forge --version` output, the test counts from the CI-profile run, the Slither result, the gas snapshot file hash, and the Anvil verification output. Use the exact command output, not summaries.

- [ ] **Step 5: Commit both repos**

```powershell
git -C c:\Users\User\aegora-contracts add README.md ARCHITECTURE.md deployments/README.md
git -C c:\Users\User\aegora-contracts commit -m "docs(v2): Foundry command reference, architecture and manifest schema"
git -C c:\Users\User\aegora-docs add adr/0014-onchain-protocol-v2.md
git -C c:\Users\User\aegora-docs commit -m "docs: record verification results for ADR-0014"
```

---

## Task 21: Base Sepolia deployment runbook (human-gated, not executed by the agent)

**Files:**
- Create: `docs/BASE_SEPOLIA_DEPLOY.md` in `aegora-contracts`

**Interfaces:**
- Produces: a runbook a human operator follows to deploy to Base Sepolia. The agent writes the runbook and never runs a broadcast.

- [ ] **Step 1: Write the runbook**

Create `docs/BASE_SEPOLIA_DEPLOY.md` covering:

1. **Preconditions:** CI green on `main`; ADR-0014 accepted; the external audit status recorded (a testnet deployment does not imply audit clearance).
2. **Keys:** the deployer and each operational role use separate addresses. Operational keys are never committed or placed in backend `.env` (spec §3). Use a hardware wallet or `cast wallet` with an encrypted keystore. The human operator sets `DEPLOYER_PRIVATE_KEY` in their shell only.
3. **Environment:** set `BASE_SEPOLIA_RPC_URL`, `BASESCAN_API_KEY`, `ADMIN_ADDRESS`, `REGISTRAR_ADDRESS`, `AUTHORIZER_ADDRESS`, `EXECUTOR_ADDRESS`, `FUND_MANAGER_ADDRESS`, `PAUSER_ADDRESS`, `EVIDENCE_ANCHOR_ADDRESS`, `DISPUTE_RESOLVER_ADDRESS`.
4. **Simulation first:** `forge script script/DeployProtocolV2.s.sol --rpc-url base_sepolia` (no `--broadcast`). Expected: the script completes and reports the planned addresses. Record the output.
5. **Broadcast (human-approved):** `forge script script/DeployProtocolV2.s.sol --rpc-url base_sepolia --broadcast --verify`.
6. **Verify on chain:** `MANIFEST_PATH=deployments/baseSepolia-84532.json forge script script/VerifyDeployment.s.sol --rpc-url base_sepolia`. Expected: exit 0 with no failure lines.
7. **Commit the manifest:** `deployments/baseSepolia-84532.json` only, after step 6 passes.
8. **Rollback stance:** contracts are non-upgradeable. A failed deploy is replaced by a new deploy with new salts. Do not reuse a salt for a changed init code.

- [ ] **Step 2: Commit**

```powershell
git add docs/BASE_SEPOLIA_DEPLOY.md
git commit -m "docs(v2): Base Sepolia deployment runbook (human-gated)"
```

---

## Spec Coverage Check

| Spec section | Covered by |
| --- | --- |
| §1 Goal, differentiation, roadmap | Context in Task 1 ADR; roadmap is out of scope for this plan |
| §2 Toolchain (Pure Foundry + Slither) | Tasks 0, 2, 17, 18 |
| §2 Architecture (approach 1, CREATE2, no proxies) | Tasks 3–13; Global Constraints; decision on deployer |
| §2 Delegated spending (vault, 7702, 7579) | Tasks 8–9, 11, 12 |
| §2 Human approvals (EIP-712 m-of-n) | Task 7 |
| §2 Evidence and receipts (keyed + Merkle) | Task 6 |
| §2 Hooks and escrow | Task 10 |
| §2 Multi-asset and Base Sepolia | Tasks 13, 21 |
| §3 Topology and role matrix | Task 13 verifier steps 3, 3b and 3c: role separation, pairwise-distinct operational holders, deployer hand-off |
| §4.1 Registry | Tasks 4–5 |
| §4.2 Evidence Registry | Task 6 |
| §4.3 PaymentManager | Task 7 |
| §4.4 SpendVault | Tasks 8–9 |
| §4.5 Escrow hook | Task 10 |
| §4.6 7702 Executor | Task 11 |
| §4.7 PolicyModule | Task 12 |
| §5 CREATE2, foundry.toml, manifest, verification, ABI export | Tasks 2, 13, 16 |
| §6 V1 → V2 transition | Tasks 19, 20 |
| §6 Unit and integration tests | Tasks 4–13 |
| §6 Fuzz and invariants | Tasks 14–15 |
| §6 CI pipeline | Task 18 |
| §7 Non-goals | Not implemented; no task |

Known gaps this check found and the plan addresses: the Task 13 verifier originally covered only part of the role matrix. Steps 3b and 3c now cover pairwise-distinct operational holders and the deployer hand-off. Unlisted grants cannot be enumerated without `AccessControlEnumerable`, so Task 13 Step 4 states that limit. The spec's `refundExpired` and vault-funding behavior were ambiguous (resolved gaps 1 and 7; gap 7 is accepted by the user).

---

## Definition of Done for Sub-Project 1

All of these must hold, with observed output recorded in ADR-0014:
- `forge fmt --check`, `forge build --sizes`, `FOUNDRY_PROFILE=ci forge test -vvv`, `forge snapshot --check`, and the ABI freshness check pass on `feat/protocol-v2`.
- Slither reports no unresolved High or Medium findings, and every accepted finding has a triage entry.
- The Anvil deploy and verification succeed, and the verifier reports no failures.
- The Base Sepolia runbook exists. Its broadcast has not been run by the agent.
- The branch is reviewed by a human, and merge and push happen only after explicit approval.

Not claimed by this plan: an external security audit, production readiness, or a Base Sepolia deployment. The audit is a separate, required engagement before selling to enterprise customers.
