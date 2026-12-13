# On-Chain Protocol V2 — Hardened Multi-Asset Governance, EIP-712 Approvals, Account Abstraction & Escrow Hooks

Date: 2026-12-09
Repos: `aegora-contracts` (implementation), `aegora-docs` (spec & ADR update)
Related: [ADR-0002](../adr/0002-hybrid-onchain-offchain.md), [ADR-0010](../adr/0010-controlled-signer-payment-enforcement.md), [ADR-0011](../adr/0011-sync-lifecycle-to-registry.md), [PRD](../PRD.md)

---

## 1. Goal & Strategic Context

Upgrade Aegora's smart-contract layer (`aegora-contracts`) from a single-asset local Hardhat V1 prototype into an **industry-grade, wallet-agnostic on-chain financial governance protocol** built on **Foundry (`forge` / `anvil` / `cast`) + Slither** and deployable across local Anvil (`31337`) and Base Sepolia (`84532`) with deterministic CREATE2 addresses.

### Industry Differentiation

| Product / Reference | What They Do Best | How Aegora Protocol V2 Surpasses / Differentiates |
| --- | --- | --- |
| **Virtuals Protocol (ACP v2 / ERC-8183)** | Open agent-to-agent job escrow with pluggable `beforeAction`/`afterAction` hooks and evaluator release. | Brings optional deliverable escrow (`IAegoraSettlementHook` + `AegoraEscrowHook`) under **enterprise workspace governance** (deterministic policy versions, RBAC, spend caps, kill-switches, audit receipts) while keeping standard x402 API calls instant and zero-overhead. |
| **Crossmint Agent Wallets** | Non-custodial ERC-4337/7579 smart accounts with per-signer transfer caps, recipient whitelists, and expiry. | Aegora is **wallet-agnostic**: enterprises can use Aegora's native multi-asset `AegoraSpendVault`, delegate existing EOAs via `Aegora7702Executor`, or attach `AegoraPolicyModule` (ERC-7579 Hook) directly onto existing Safe/Kernel/Crossmint/Biconomy accounts — adding **cryptographically verified `m-of-n` EIP-712 human approvals**, live policy-version enforcement, and provider trust binding. |
| **Circle Agent Stack** | USDC programmable wallets, service marketplace, and Gateway Nanopayments for batched sub-cent x402. | Vendor- and asset-neutral governance control plane (`allowedAssets` supports USDC, EURC, and future stablecoins) with **Merkle-batched on-chain receipt verification** so high-frequency micropayments remain auditable at minimal gas cost. |
| **`bcd-veritas` (Web3 Engineering Benchmark)** | Foundry fuzz/tests, EIP-7702 relayer session keys, EIP-712 order verification, Merkle batch verification, Ponder indexer, Wagmi UX. | Matches and beats every Web3 primitive in Aegora's domain: adds ERC-20 calldata decoding, cumulative caps, ERC-7201 storage safety, live Registry kill-switches, and epoch-wipe to EIP-7702; adds ascending-signer `m-of-n` EIP-712 human approvals; replaces single `Ownable` admin with strict multi-role `AccessControl`. |

### Full-System Roadmap Context (4 Ordered Sub-Projects)

1. **Sub-Project 1 (This Spec) — On-Chain Protocol V2 (`aegora-contracts`):** Pure Foundry migration (ADR-0014), 7 modular contracts, EIP-712 `m-of-n` approvals, Merkle receipt batching, multi-asset SpendVault, EscrowHook, EIP-7702 Executor, ERC-7579 PolicyModule, CREATE2/Base Sepolia `forge script` deployment, fuzz + stateful invariant suites, gas snapshots, Slither CI, and Node ABI/manifest export bridge.
2. **Sub-Project 2 — Production Chain Infra, Indexer & Unified Payment Rails (`aegora-backend`):** Upgrade `EthersChainAdapter` to Protocol V2, finish ADR-0011 (atomic outbox, 3-key separation, workspace-scoped IDs, sync-pending gate), add Ponder GraphQL event indexer + drift monitor, Merkle receipt batcher worker, and unify x402 V2 with on-chain enforcement.
3. **Sub-Project 3 — Non-Custodial Web3 Console (`aegora-frontend`):** Add `wagmi` + `viem` for in-browser EIP-712 human approvals, non-custodial `FUND_MANAGER_ROLE` vault funding/caps, `PAUSER_ROLE` kill-switch, Merkle receipt verifier, and Base Sepolia explorer links.
4. **Sub-Project 4 — Ecosystem & Sellability (`aegora-docs` + SDK/CLI/MCP):** `aegora` CLI & MCP server, pluggable external wallet adapters (Crossmint / Circle / Safe), compliance evidence export, and updated ADRs.

---

## 2. Locked Decisions

| Topic | Decision |
| --- | --- |
| Toolchain & Security Testing | **Pure Foundry (`forge` / `anvil` / `cast`) + Slither** (justified in ADR-0014): native Solidity unit, stateless fuzz, and stateful invariant testing, `forge fmt`, `forge snapshot`, `forge script --broadcast --verify`, Slither static analysis in CI, plus a thin Node script (`scripts/export-abis.mjs`) to emit JSON ABIs and Manifest Schema V2 for TypeScript consumers (`aegora-backend`, Ponder, `aegora-frontend`). |
| Architecture | **Approach 1 — Modular Composable Protocol V2**: 7 small, non-upgradeable runtime contracts + deterministic CREATE2 deployer. No upgrade proxies (`aegora-contracts/AGENTS.md`). |
| Delegated Spending Model | Native multi-asset `AegoraSpendVault` + `Aegora7702Executor` (EIP-7702) + `AegoraPolicyModule` (ERC-7579 Hook). |
| Human Approvals | On-chain **EIP-712 `m-of-n` workspace approver signature verification** inside `AegoraPaymentManager`, enforced fail-closed whenever `requiresApproval == true` OR `amount > autonomousLimit`. |
| Evidence & Receipts | Dedicated `AegoraEvidenceRegistry` supporting both single keyed receipts and **OZ double-hash Merkle batch roots** with on-chain `verifyReceiptProof`. |
| Settlement Hooks & Escrow | Pluggable `IAegoraSettlementHook` + reference `AegoraEscrowHook` (instant ERC-20 transfer when `hook == address(0)`; deliverable/evaluator/dispute/expiry escrow when `hook == AegoraEscrowHook`). |
| Assets & Networks | Multi-asset allowlist (local: `MockERC20` mUSDC + mEURC; Base Sepolia: Circle testnet USDC `0x036CbD53842c5426634e7929541eC2318f3dCF7e`) + deterministic CREATE2 deployment. |
| Solidity Version | `^0.8.28` with OpenZeppelin Contracts `^5.4.0` (Foundry `foundry.toml` with `optimizer = true`, `optimizer_runs = 200`, `via_ir = true`). |

---

## 3. Contract Topology & Role Separation

### Acyclic Dependency Graph

```text
             ┌───────────────────────┐      ┌──────────────────────────┐
             │    AegoraRegistry     │      │  AegoraEvidenceRegistry  │
             │ (workspaces, agents,  │      │ (single receipts +       │
             │  providers, policies, │      │  Merkle batch roots)     │
             │  approvers, assets,   │      └──────────────────────────┘
             │  hooks)               │
             └───────────▲───────────┘
                         │ reads (view)
         ┌───────────────┼───────────────┬────────────────────┐
         │               │               │                    │
┌────────┴────────┐ ┌────┴────────────┐ ┌┴──────────────────┐ ┌┴──────────────────┐
│ AegoraPayment   │ │ AegoraSpendVault│ │ Aegora7702Executor│ │ AegoraPolicyModule│
│ Manager (EIP712)│◄┤ (multi-asset)   │ │ (EIP-7702 EOA     │ │ (ERC-7579 smart   │
└─────────────────┘ └────────┬────────┘ │  session keys)    │ │  account hook)    │
                             │ optional └───────────────────┘ └───────────────────┘
                    ┌────────▼────────┐
                    │ AegoraEscrowHook│ (IAegoraSettlementHook)
                    └─────────────────┘
```

- Zero circular dependencies.
- `AegoraRegistry` is pure governance state (no ERC-20 custody, no external calls).
- `AegoraEvidenceRegistry` is independent of settlement execution.

### Role & Key Separation Matrix (Closes ADR-0011 Security Gap)

| Role | Owning Contract(s) | Intended Holder | Explicit Prohibition |
| --- | --- | --- | --- |
| `DEFAULT_ADMIN_ROLE` | All RBAC contracts | Governance Multisig / Timelock (deployer during local setup only; operational roles revoked after grant) | Never placed in backend runtime `.env`. |
| `REGISTRAR_ROLE` | `AegoraRegistry` | Dedicated Chain-Sync Worker Key | Must **never** share an address with `AUTHORIZER_ROLE`, `EXECUTOR_ROLE`, `FUND_MANAGER_ROLE`, or `PAUSER_ROLE`. |
| `AUTHORIZER_ROLE` | `AegoraPaymentManager` | Dedicated Payment Authorizer Key | Cannot reactivate paused agents or edit limits in `AegoraRegistry`. |
| `SETTLER_ROLE` | `AegoraPaymentManager` | `AegoraSpendVault` only | Never granted to an EOA or any other contract in verified manifests. |
| `EXECUTOR_ROLE` | `AegoraSpendVault` | Controlled Settlement Signer (or `Aegora7702Executor` EOA) | Cannot authorize payments, change limits, or call `withdraw`. |
| `FUND_MANAGER_ROLE` | `AegoraSpendVault` | Non-custodial Workspace Treasury / Owner Wallet | Never held by any backend service key. |
| `PAUSER_ROLE` | `Registry`, `PaymentManager`, `SpendVault`, `EscrowHook` | Emergency Responder Wallet / Multisig | Never held by backend operator/executor keys. |
| `EVIDENCE_ANCHOR_ROLE` | `AegoraEvidenceRegistry` | Evidence / Merkle Batcher Worker Key | No financial or policy privileges. |
| `DISPUTE_RESOLVER_ROLE` | `AegoraEscrowHook` | Workspace Arbitration / Finance Ops Multisig | Cannot pull funds outside a `Disputed` escrow record. |

---

## 4. Contract Specifications

### 4.1 `AegoraRegistry`

Anchors workspace-scoped agents, providers, versioned policies, multi-asset limits, workspace approver sets, and asset/hook allowlists. Inherits `AccessControl`, `Pausable`.

#### Core Data Structures
- `enum EntityStatus { None, Active, Paused, Revoked }`
- `struct AgentRecord { bytes32 workspaceId; EntityStatus status; bytes32 metadataHash; }`
- `struct AgentAssetLimit { uint256 hardLimitBaseUnits; uint256 autonomousLimitBaseUnits; bool configured; }`
  - Invariant: `autonomousLimitBaseUnits <= hardLimitBaseUnits`. Any payment above `autonomousLimitBaseUnits` requires on-chain EIP-712 workspace approver signatures.
- `struct ProviderRecord { bytes32 workspaceId; EntityStatus status; address payTo; bytes32 metadataHash; }`
  - Keyed by `providerKey = keccak256(abi.encode(workspaceId, providerId))` via `computeProviderKey(bytes32 workspaceId, bytes32 providerId)` (or direct `(workspaceId, providerId)` mapping) so two workspaces using the same `externalKey` never collide.
- `struct PolicyAnchor { bytes32 workspaceId; bytes32 policyHash; uint64 version; bool exists; uint64 expiresAt; bool revoked; }`
- Workspace approvers:
  - `mapping(bytes32 workspaceId => mapping(address approver => bool)) private _workspaceApprovers;`
  - `mapping(bytes32 workspaceId => uint8) private _approvalThresholds;` (must be `>= 1` when configured; fails closed if `0` when approval is required)
- Allowlists:
  - `mapping(address asset => bool) private _allowedAssets;`
  - `mapping(address hook => bool) private _allowedHooks;`

#### Key Functions
- **Allowlists (`DEFAULT_ADMIN_ROLE`):** `setAssetAllowed(address asset, bool allowed)`, `setHookAllowed(address hook, bool allowed)`. Both reject `address(0)`.
- **Agents (`REGISTRAR_ROLE`, `whenNotPaused`):**
  - `registerAgent(bytes32 workspaceId, bytes32 agentId, bytes32 metadataHash)`
  - `setAgentStatus(bytes32 agentId, EntityStatus status)` — `Revoked` is terminal (irreversible).
  - `setAgentAssetLimits(bytes32 agentId, address asset, uint256 hardLimitBaseUnits, uint256 autonomousLimitBaseUnits)` — requires allowed asset, active/paused (non-revoked) agent, `autonomousLimitBaseUnits <= hardLimitBaseUnits`.
- **Providers (`REGISTRAR_ROLE`, `whenNotPaused`):**
  - `registerProvider(bytes32 workspaceId, bytes32 providerId, address payTo, bytes32 metadataHash)`
  - `setProviderStatus(bytes32 workspaceId, bytes32 providerId, EntityStatus status)` — `Revoked` is terminal.
  - `setProviderPayTo(bytes32 workspaceId, bytes32 providerId, address payTo)` — rejects `address(0)` and revoked providers.
- **Policies (`REGISTRAR_ROLE`, `whenNotPaused`):**
  - `anchorPolicy(bytes32 agentId, bytes32 policyHash, uint64 version, uint64 expiresAt)` — requires strictly increasing `version`, non-zero `policyHash`, and `expiresAt == 0 || expiresAt > block.timestamp`.
  - `setPolicyExpiry(bytes32 agentId, uint64 expiresAt)`
  - `revokePolicy(bytes32 agentId)`
- **Workspace Approvers (`REGISTRAR_ROLE`, `whenNotPaused`):**
  - `setWorkspaceApprover(bytes32 workspaceId, address approver, bool active)` — rejects `workspaceId == 0` or `approver == address(0)`.
  - `setWorkspaceApprovalThreshold(bytes32 workspaceId, uint8 threshold)` — requires `threshold >= 1`.
- **Views:** `getAgent`, `getAgentAssetLimit`, `getProvider`, `getPolicy`, `isPolicyActive`, `isAssetAllowed`, `isHookAllowed`, `isWorkspaceApprover`, `getWorkspaceApprovalThreshold`, `computeProviderKey`.

---

### 4.2 `AegoraEvidenceRegistry`

Standalone, tamper-evident receipt and Merkle batch commitment store. Inherits `AccessControl`, `Pausable`. Uses OpenZeppelin `MerkleProof`.

#### Core Data Structures
- `struct Receipt { bytes32 receiptHash; uint64 anchoredAt; address anchoredBy; }`
- `struct ReceiptBatch { bytes32 workspaceId; bytes32 merkleRoot; uint32 leafCount; bytes32 manifestHash; uint64 anchoredAt; address anchoredBy; }`

#### Key Functions
- `anchorReceipt(bytes32 paymentId, bytes32 receiptHash)` (`EVIDENCE_ANCHOR_ROLE`, `whenNotPaused`): rejects zero inputs, duplicate `paymentId`, or duplicate `receiptHash`. Emits `ReceiptAnchored`.
- `anchorReceiptBatch(bytes32 batchId, bytes32 workspaceId, bytes32 merkleRoot, uint32 leafCount, bytes32 manifestHash)` (`EVIDENCE_ANCHOR_ROLE`, `whenNotPaused`): rejects zero `batchId`/`workspaceId`/`merkleRoot`, `leafCount == 0`, or existing `batchId`. Emits `ReceiptBatchAnchored`.
- `computeReceiptLeaf(bytes32 paymentId, bytes32 receiptHash) public pure returns (bytes32)`:
  `keccak256(bytes.concat(keccak256(abi.encode(paymentId, receiptHash))))` (OZ standard double-hash preventing second-preimage attacks).
- `verifyReceiptProof(bytes32 batchId, bytes32 paymentId, bytes32 receiptHash, bytes32[] calldata proof) external view returns (bool)`: verifies leaf inclusion against `_batches[batchId].merkleRoot` (returns `false` if batch does not exist).

---

### 4.3 `AegoraPaymentManager`

Records bound payment authorizations, verifies `m-of-n` EIP-712 human approvals on-chain, and enforces single-use replay locks. Inherits `AccessControl`, `Pausable`, `EIP712("AegoraPaymentManager", "2")`.

#### EIP-712 Typed Approval Struct
```solidity
bytes32 public constant PAYMENT_APPROVAL_TYPEHASH = keccak256(
    "PaymentApproval(bytes32 paymentId,bytes32 workspaceId,bytes32 agentId,bytes32 providerId,address payTo,address asset,uint256 amountBaseUnits,bytes32 policyHash,uint64 policyVersion,bytes32 requestFingerprint,address hook,bytes32 hookDataHash,uint64 expiresAt)"
);
```

#### Core Data Structures
- `enum AuthStatus { None, Authorized, Consumed, Revoked }`
- `struct AuthorizationParams` (input struct to avoid stack-too-deep):
  `paymentId`, `workspaceId`, `agentId`, `providerId`, `payTo`, `asset`, `amountBaseUnits`, `policyHash`, `policyVersion`, `requestFingerprint`, `approvalRef`, `hook`, `hookDataHash`, `expiresAt`, `requiresApproval`.
- `struct Authorization` (stored): all bound fields + `status`, `chainId`, `consumedAt`, `approverCount`.

#### Key Functions
- `authorize(AuthorizationParams calldata params, bytes[] calldata approverSignatures)` (`AUTHORIZER_ROLE`, `whenNotPaused`):
  1. Validates all non-zero IDs/addresses, `amountBaseUnits > 0`, `expiresAt > block.timestamp`, and `_authorizations[paymentId].status == AuthStatus.None`.
  2. Reads `AegoraRegistry`:
     - Agent exists, belongs to `params.workspaceId`, and is `Active`.
     - Provider exists under `(params.workspaceId, params.providerId)`, is `Active`, and `provider.payTo == params.payTo`.
     - `registry.isAssetAllowed(params.asset)` is true.
     - If `params.hook != address(0)`: `registry.isHookAllowed(params.hook)` is true; if `params.hook == address(0)`: `params.hookDataHash == bytes32(0)` (rejects stray hook data).
     - Active, non-revoked, non-expired policy matching `params.policyHash` and `params.policyVersion`.
     - Agent asset limit is `configured` and `params.amountBaseUnits <= limit.hardLimitBaseUnits`.
  3. **Fail-Closed Human Approval Gate:**
     - `bool mustVerifyApprovals = params.requiresApproval || (params.amountBaseUnits > limit.autonomousLimitBaseUnits);`
     - If `mustVerifyApprovals`:
       - Fetches `uint8 threshold = registry.getWorkspaceApprovalThreshold(params.workspaceId);` — reverts if `threshold == 0` or `approverSignatures.length < threshold`.
       - Computes EIP-712 digest over `PAYMENT_APPROVAL_TYPEHASH` and `params`.
       - Iterates `approverSignatures`: recovers signer via `ECDSA.recover(digest, sig)`, requires `signer > lastSigner` (strictly ascending addresses guarantee zero duplicates without extra storage), and requires `registry.isWorkspaceApprover(params.workspaceId, signer)`.
       - Records `approverCount = uint8(approverSignatures.length)`.
     - If `!mustVerifyApprovals`: `approverSignatures` must be empty (or ignored) and `approverCount = 0`.
  4. Stores `Authorization` with `chainId = block.chainid` and emits `AuthorizationRecorded`.
- `consume(bytes32 paymentId, bytes32 agentId, address payTo, address asset, uint256 amountBaseUnits, address hook, bytes32 hookDataHash)` (`SETTLER_ROLE`, `whenNotPaused`):
  - Confirms `Authorized`, not expired, `chainId == block.chainid`, and exact match on `agentId`, `payTo`, `asset`, `amountBaseUnits`, `hook`, `hookDataHash`.
  - Re-verifies live Registry state: agent still `Active`, provider still `Active` with matching `payTo`, asset still allowed, hook still allowed (if non-zero), policy still active/matching, and `amountBaseUnits <= hardLimitBaseUnits`.
  - Sets `status = Consumed`, `consumedAt = uint64(block.timestamp)`, emits `AuthorizationConsumed`.
- `revoke(bytes32 paymentId)` (`AUTHORIZER_ROLE` or `PAUSER_ROLE`; **not** pause-gated — implementation gap 8): marks an unconsumed `Authorized` record `Revoked`.
- `isReadyForSettlement(...) external view returns (bool)` and `hashPaymentApproval(AuthorizationParams calldata params) external view returns (bytes32)`.

---

### 4.4 `AegoraSpendVault`

Multi-asset per-agent vault with daily spend caps, vault-level kill-switch, atomic `consume + settle`, and safe hook routing/refunds. Inherits `AccessControl`, `Pausable`, `ReentrancyGuard`. Uses `SafeERC20`.

#### Storage
- `mapping(bytes32 agentId => mapping(address asset => uint256)) private _balances;`
- `mapping(bytes32 agentId => mapping(address asset => uint256)) private _dailyLimits;`
- `mapping(bytes32 agentId => mapping(address asset => mapping(uint256 day => uint256))) private _spent;`
- `mapping(bytes32 agentId => bool) private _revokedAgents;`

#### Key Functions
- `deposit(bytes32 agentId, address asset, uint256 amount)` (`whenNotPaused`, `nonReentrant`):
  - Requires allowed asset, existing non-revoked agent in `AegoraRegistry`, not revoked in vault, `amount > 0`.
  - Fee-on-transfer safe balance-delta accounting (`received = balanceAfter - balanceBefore`).
- `setDailyLimit(bytes32 agentId, address asset, uint256 limit)` (`FUND_MANAGER_ROLE`): requires allowed asset and existing agent.
- `executePayment(bytes32 paymentId, bytes32 agentId, address asset, address payTo, uint256 amount, address hook, bytes calldata hookData)` (`EXECUTOR_ROLE`, `whenNotPaused`, `nonReentrant`):
  1. Checks `!_revokedAgents[agentId]`, `amount > 0`, `_balances[agentId][asset] >= amount`.
  2. Checks `day = block.timestamp / 1 days` and `_spent[agentId][asset][day] + amount <= _dailyLimits[agentId][asset]`.
  3. **Effects before interactions:** deducts `_balances[agentId][asset] -= amount` and increments `_spent[agentId][asset][day] += amount`.
  4. Computes `bytes32 hookDataHash = hook == address(0) ? bytes32(0) : keccak256(hookData)` (reverts if `hook == address(0) && hookData.length != 0`).
  5. Calls `paymentManager.consume(paymentId, agentId, payTo, asset, amount, hook, hookDataHash)`.
  6. **Settlement routing:**
     - If `hook == address(0)`: `IERC20(asset).safeTransfer(payTo, amount)`.
     - If `hook != address(0)`: verifies `registry.isHookAllowed(hook)`, snapshots `hookBalanceBefore = IERC20(asset).balanceOf(hook)`, calls `IERC20(asset).safeTransfer(hook, amount)`, computes `received = IERC20(asset).balanceOf(hook) - hookBalanceBefore` (requires `received > 0`), and invokes `IAegoraSettlementHook(hook).onSettled(paymentId, agent.workspaceId, agentId, payTo, asset, received, hookData)`.
  7. Emits `PaymentExecuted`.
- `refundFromHook(bytes32 agentId, address asset, uint256 amount)` (`nonReentrant`):
  - Caller must be an **allowlisted hook** (`registry.isHookAllowed(msg.sender)`) **or** a hook that has **settled through this vault** (vault records settlement after successful `onSettled` in `executePayment`). A never-settled, non-allowlisted hook reverts `CallerNotHook`.
  - Requires `amount > 0`, existing agent. Does **not** check `registry.isAssetAllowed(asset)` (same as `withdraw`): refunds may credit custody for de-listed assets; payouts still require `consume` → live allowlist checks.
  - Pulls `amount` via `safeTransferFrom(msg.sender, address(this), amount)` using balance-delta accounting and credits `_balances[agentId][asset] += received`.
  - **Security invariant:** Deliberately does **not** decrement `_spent[agentId][asset][day]`, preventing refund-cycling attacks against daily spend limits.
- `withdraw(bytes32 agentId, address asset, address to, uint256 amount)` (`FUND_MANAGER_ROLE`, `nonReentrant`): works even when paused or agent is revoked so treasury can always recover funds safely.
- `revokeAgent(bytes32 agentId)` (`PAUSER_ROLE`): permanent local kill-switch effective even if Registry sync lags.

---

### 4.5 `IAegoraSettlementHook` & `AegoraEscrowHook`

Provides ERC-8183 / Virtuals ACP-style deliverable escrow for high-value agent jobs while staying inside Aegora's enterprise governance rules.

#### `IAegoraSettlementHook` Interface
```solidity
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

#### `AegoraEscrowHook` (`AccessControl`, `Pausable`, `ReentrancyGuard`)
- `hookData` ABI-encodes `(address evaluator, uint64 deadline, bytes32 termsHash)`. Requires `evaluator != address(0)` and `deadline > block.timestamp`.
- `enum EscrowStatus { None, Funded, Submitted, Released, Disputed, Refunded }`
- **State transitions:**
  - `onSettled(...)`: callable **only** by immutable `vault`; verifies `IERC20(asset).balanceOf(address(this)) >= _totalEscrowed[asset] + amount` (solvency check against short-delivery), increments `_totalEscrowed[asset] += amount`, and stores `EscrowRecord` with status `Funded`. Decrements `_totalEscrowed[asset] -= amount` on every `Released` or `Refunded` transition.
  - `submitDeliverable(bytes32 paymentId, bytes32 deliverableHash)`: callable only by `record.payTo` while `Funded` and `block.timestamp <= deadline`. Transitions to `Submitted`.
  - `release(bytes32 paymentId)`: callable by `record.evaluator` (or any active workspace approver in `registry.isWorkspaceApprover(workspaceId, msg.sender)`) while `Funded` or `Submitted` (`whenNotPaused`). Transfers `amount` to `payTo`, transitions to `Released`.
  - `dispute(bytes32 paymentId, bytes32 reasonHash)`: callable by `record.evaluator`, `PAUSER_ROLE`, or active workspace approver while `Funded` or `Submitted`. Transitions to `Disputed` (freezes `release`).
  - `resolveDispute(bytes32 paymentId, bool releaseToProvider)`: callable by `DISPUTE_RESOLVER_ROLE` while `Disputed`. Either transfers to `payTo` (`Released`) or calls `vault.refundFromHook(agentId, asset, amount)` (`Refunded`).
  - `refundExpired(bytes32 paymentId)`: callable by anyone after `block.timestamp > record.deadline` while status is `Funded` (provider missed deadline). Approves `vault` for `amount` via `forceApprove` and calls `vault.refundFromHook(agentId, asset, amount)`, transitioning to `Refunded`.
    - Added in rc4: also callable on a `Disputed` escrow 14 days (`DISPUTE_TIMEOUT`) after `disputedAt`, so an absent resolver cannot lock funds.

---

### 4.6 `Aegora7702Executor` (EIP-7702 Delegated EOA Session Keys)

Upgrades `bcd-veritas`'s `Veritas7702RelayerAccount` with ERC-7201 namespaced storage, live Registry kill-switch checks, ERC-20 transfer/approve calldata parsing, cumulative spend caps, and instant epoch wipe.

#### Storage (ERC-7201 Namespaced)
Slot: `keccak256(abi.encode(uint256(keccak256("aegora.storage.7702Executor.v1")) - 1)) & ~bytes32(uint256(0xff))`
- `uint64 sessionEpoch;`
- `mapping(address key => SessionKey) sessionKeys;`

```solidity
struct SessionKey {
    bool active;
    uint64 epoch;
    bytes32 agentId;
    address registry;           // required (gap 11): agent Active + policy checks on every session call
    address target;
    bytes4 selector;            // transfer, approve, or bytes4(0) for a native value-only call
    address allowedRecipient;   // required (non-zero) for ERC-20 transfer/approve
    uint256 maxNativeValuePerCall;
    uint256 maxCumulativeNativeValue;
    uint256 cumulativeNativeSpent;
    uint256 maxTokenAmountPerCall;
    uint256 maxCumulativeTokenAmount;
    uint256 cumulativeTokenSpent;
    uint64 validAfter;
    uint64 validUntil;
}
```

`SessionKeyConfig` includes `maxCumulativeNativeValue` with the same semantics as the stored `SessionKey` fields above.

#### Key Functions
- `setSessionKey(address key, SessionKeyConfig calldata config)` (`onlySelf`): validates non-zero `key`/`target`, `key != address(this)`, `target != address(this)`, `selector` is `IERC20.transfer`, `IERC20.approve` or `bytes4(0)` (else `SelectorNotAllowed`), non-zero `allowedRecipient` for the two token selectors, `validAfter < validUntil`, `validUntil > block.timestamp`, and `config.maxCumulativeNativeValue >= config.maxNativeValuePerCall` (else `InvalidNativeCap`); stamps `epoch = storage.sessionEpoch`, `cumulativeTokenSpent = 0`, `cumulativeNativeSpent = 0`. Re-configuring the key or `incrementSessionEpoch()` resets or invalidates cumulative native accounting.
- `revokeSessionKey(address key)` (`onlySelf`)
- `incrementSessionEpoch()` (`onlySelf`): one-tx emergency revocation of **all** active session keys.
- `execute(address target, uint256 value, bytes calldata data)` & `executeBatch(Call[] calldata calls)`:
  - If `msg.sender == address(this)`, executes directly. `executeBatch` is owner-only; session keys use `execute`.
  - Otherwise validates `key.active`, `key.epoch == sessionEpoch`, `validAfter <= block.timestamp <= validUntil`, `target == key.target`, `selector == key.selector` (empty calldata counts as `bytes4(0)`; 1 to 3 bytes of calldata revert), `value <= key.maxNativeValuePerCall`, then `key.cumulativeNativeSpent + value <= key.maxCumulativeNativeValue` (cumulative native check after per-call cap; applies to every session call; increments before external call and rolls back on revert). Owner self-calls (`msg.sender == address(this)`) are not subject to session caps.
  - Requires non-zero `key.registry` (gap 11): `IAegoraRegistry(key.registry).getAgent(key.agentId).status == Active` AND `isPolicyActive(key.agentId)`. No other calldata is allowed, so `transferFrom` and arbitrary contract functions cannot be delegated to a session key.
  - If `selector == IERC20.transfer.selector` (`0xa9059cbb`) or `IERC20.approve.selector` (`0x095ea7b3`): requires `data.length >= 68`, decodes `(address to, uint256 amount)`:
    - Requires `to == key.allowedRecipient`.
    - Requires `amount <= key.maxTokenAmountPerCall` and `key.cumulativeTokenSpent + amount <= key.maxCumulativeTokenAmount`.
    - Increments `key.cumulativeTokenSpent += amount` before the external call.

---

### 4.7 `AegoraPolicyModule` (ERC-7579 Hook Module)

Allows enterprises to attach Aegora's on-chain Registry & PaymentManager guardrails onto *any* ERC-7579 smart account (Safe, Kernel, Crossmint, Biconomy) without migrating custody.

#### ERC-7579 Interface Compliance
- Implements `IERC7579Module` (`onInstall`, `onUninstall`, `isModuleType(4) == true`, `isInitialized(address)`) and `IERC7579Hook` (`preCheck`, `postCheck`).

#### Per-Account Configuration
```solidity
struct AccountConfig {
    bool initialized;
    bytes32 agentId;
    address registry;
    address spendVault;     // allowlisted vault for funding human-approved or escrow payments
    bool enforceVaultOnly;  // if true, disables direct ERC-20 transfers so all spend routes through spendVault
}
```
- Smart account configures per-asset daily caps via `setDailyLimit(address asset, uint256 limit)` (callable by the smart account itself, `msg.sender`).
- Tracks `mapping(address account => uint64) private _installEpoch;`, incremented on every successful `onInstall`.
- Tracks `mapping(address account => mapping(uint64 epoch => mapping(address asset => uint256))) private _dailyLimits;`
- Tracks `mapping(address account => mapping(uint64 epoch => mapping(address asset => mapping(uint256 day => uint256)))) private _dailySpent;`
- Every read and write of the daily limit and spend uses the account's current install epoch, so a reinstall starts from a zero limit and zero spend (open item C, resolved in `16263cb`). `onUninstall` clears `_configs` only; prior-epoch entries become unreachable.

#### `preCheck` & `postCheck` Enforcement
1. `preCheck(address msgSender, uint256 msgValue, bytes calldata msgData) external returns (bytes memory hookData)`:
   - Caller (`msg.sender`) is the smart account itself. Reverts if not initialized.
   - Verifies in `AegoraRegistry`: agent is `Active` and `isPolicyActive(agentId)` is true.
   - Decodes execution target & calldata from standard ERC-7579 `execute(bytes32 mode, bytes executionCalldata)` single-call mode (`0x00...`) — rejects batch/delegatecall modes fail-closed (`ModeNotSupported`).
   - **Path A — Funding `config.spendVault` (`deposit(agentId, asset, amount)`):** Allowed if `target == config.spendVault`, `selector == AegoraSpendVault.deposit.selector`, `depositAgentId == config.agentId`, and `registry.isAssetAllowed(asset)` is true. Returns `abi.encode(false, address(0), uint256(0), uint256(0))`. (This is the mandatory path for payments above `autonomousLimitBaseUnits` or requiring EIP-712 human approval / escrow.)
   - **Path B — Direct ERC-20 `transfer(to, amount)` or `approve(spender, amount)`:**
     - Reverts if `config.enforceVaultOnly` is true (`VaultOnlyEnforced`), **except** `approve(spendVault, x)` remains allowed up to `hardLimitBaseUnits` and is not counted against the daily cap (gap 10).
     - Requires `registry.isAssetAllowed(target)`.
     - Loads `AgentAssetLimit` for `(agentId, target)`: requires `configured == true`, `amount <= hardLimitBaseUnits`, AND `amount <= autonomousLimitBaseUnits` (explicitly blocks infinite `type(uint256).max` approvals and forces any spend above `autonomousLimit` through `SpendVault` + `PaymentManager` EIP-712 approval!).
     - Enforces smart-account daily cap: `_dailySpent[account][target][day] + amount <= _dailyLimits[account][target]`.
     - Increments `_dailySpent[account][target][day] += amount`.
     - Snapshots `uint256 balanceBefore = IERC20(target).balanceOf(account)` and returns `abi.encode(true, target, balanceBefore, amount)` as `hookData`.
   - **All other targets / selectors:** Reverts `TargetNotAllowed` (fail closed).
2. `postCheck(bytes calldata hookData) external`:
   - Decodes `(bool checkBalance, address token, uint256 balanceBefore, uint256 maxDelta)`.
   - If `checkBalance`: reads `balanceAfter = IERC20(token).balanceOf(msg.sender)` and requires `balanceBefore <= balanceAfter || (balanceBefore - balanceAfter) <= maxDelta` — proving no nested reentrant call drained more than the approved amount.

---

## 5. Deterministic CREATE2 Deployment, Base Sepolia & Manifest Schema V2

### CREATE2 Strategy
- Local Anvil (`31337`): deploy `AegoraCreate2Deployer` (thin wrapper around OpenZeppelin `Create2.deploy`) once, then deploy all 7 runtime contracts using fixed versioned salts:
  - `keccak256("aegora.v2.Registry")`
  - `keccak256("aegora.v2.EvidenceRegistry")`
  - `keccak256("aegora.v2.PaymentManager")`
  - `keccak256("aegora.v2.SpendVault")`
  - `keccak256("aegora.v2.EscrowHook")`
  - `keccak256("aegora.v2.7702Executor")`
  - `keccak256("aegora.v2.PolicyModule")`
- Base Sepolia (`84532`) & future EVM chains: `script/DeployProtocolV2.s.sol` deploys via deterministic CREATE2 (`AegoraCreate2Deployer` or canonical Nick's deployer `0x4e59b44847b379578588920cA78FbF26c0B4956C`) using `forge script --broadcast --verify` so contract addresses are predictable across networks and verified on Basescan.
- Constructor args use immutable admin/contract references computed deterministically up-front via `computeAddress` before deployment, ensuring zero address-order cycles.

### Foundry Configuration (`foundry.toml`)
- `src = "src"`, `test = "test"`, `script = "script"`, `out = "out"`, `solc_version = "0.8.28"`, `optimizer = true`, `optimizer_runs = 200`, `via_ir = true`.
- `[rpc_endpoints]`: `local = "http://127.0.0.1:8545"`, `base_sepolia = "${BASE_SEPOLIA_RPC_URL}"`.
- `[etherscan]`: `base_sepolia = { key = "${BASESCAN_API_KEY}", url = "https://api-sepolia.basescan.org/api" }`.
- `[profile.ci.fuzz]`: `runs = 1000`, `seed = "0x1"`; `[profile.ci.invariant]`: `runs = 256`, `depth = 128`.
- `fs_permissions = [{ access = "read-write", path = "./deployments" }]` so `script/DeployProtocolV2.s.sol` and `script/VerifyDeployment.s.sol` write and verify Manifest Schema V2 JSON directly.

### Manifest Schema V2 (`deployments/<network>-<chainId>.json`)
```json
{
  "schemaVersion": 2,
  "chainId": 84532,
  "networkName": "baseSepolia",
  "deployer": "0x...",
  "create2Deployer": "0x...",
  "deployedAt": "2026-12-09T...",
  "contracts": {
    "AegoraRegistry": "0x...",
    "AegoraEvidenceRegistry": "0x...",
    "AegoraPaymentManager": "0x...",
    "AegoraSpendVault": "0x...",
    "AegoraEscrowHook": "0x...",
    "Aegora7702Executor": "0x...",
    "AegoraPolicyModule": "0x..."
  },
  "allowedAssets": {
    "USDC": "0x036CbD53842c5426634e7929541eC2318f3dCF7e"
  },
  "allowedHooks": {
    "AegoraEscrowHook": "0x..."
  },
  "deploymentBlocks": { "...": 0 },
  "deploymentTransactions": { "...": "0x..." },
  "roles": {
    "AegoraRegistry": { "DEFAULT_ADMIN_ROLE": "...", "REGISTRAR_ROLE": "...", "PAUSER_ROLE": "..." },
    "AegoraEvidenceRegistry": { "DEFAULT_ADMIN_ROLE": "...", "EVIDENCE_ANCHOR_ROLE": "...", "PAUSER_ROLE": "..." },
    "AegoraPaymentManager": { "DEFAULT_ADMIN_ROLE": "...", "AUTHORIZER_ROLE": "...", "SETTLER_ROLE": "...", "PAUSER_ROLE": "..." },
    "AegoraSpendVault": { "DEFAULT_ADMIN_ROLE": "...", "EXECUTOR_ROLE": "...", "FUND_MANAGER_ROLE": "...", "PAUSER_ROLE": "..." },
    "AegoraEscrowHook": { "DEFAULT_ADMIN_ROLE": "...", "DISPUTE_RESOLVER_ROLE": "...", "PAUSER_ROLE": "..." }
  }
}
```

### Automated Post-Deploy Verification (`script/VerifyDeployment.s.sol`)
Verifies on-chain (callable both inside tests and against live Anvil / Base Sepolia via `forge script`):
1. Code exists at every contract address and immutable wiring (`vault.paymentManager()`, `vault.registry()`, `escrow.vault()`, etc.) matches the manifest.
2. Every asset in `allowedAssets` and hook in `allowedHooks` is allowlisted in `AegoraRegistry`.
3. **Strict role separation:** fails if `REGISTRAR_ROLE == AUTHORIZER_ROLE`, if any operational signer holds `FUND_MANAGER_ROLE` or `PAUSER_ROLE`, if `SETTLER_ROLE` on `PaymentManager` is granted to an EOA, or if the deployer still holds any operational role.

### ABI & Manifest Export Bridge (`scripts/export-abis.mjs`)
Thin zero-dependency Node ESM script reading Foundry's `out/<Contract>.sol/<Contract>.json` to export all 7 runtime contract ABIs (`artifacts-export/<Contract>.abi.json` + `<Contract>.json`) and a combined `artifacts-export/manifest.json` index so Sub-Project 2 (`aegora-backend` + Ponder) and Sub-Project 3 (`aegora-frontend` Wagmi) sync deterministically.

---

## 6. V1 → V2 Transition & Testing Matrix

### Transition Strategy
- Implement Protocol V2 in `aegora-contracts` on a dedicated feature branch (`feat/protocol-v2`), replacing Hardhat with pure Foundry (`foundry.toml`, `src/`, `test/`, `script/`, `lib/`).
- `aegora-backend` continues passing CI against its existing vendored V1 ABI files until Sub-Project 2 migrates `EthersChainAdapter` to Manifest Schema V2 and the new contract ABIs.
- Record an ADR (`aegora-docs/adr/0014-onchain-protocol-v2.md`) alongside implementation documenting both the Protocol V2 contract design and the Foundry + Slither toolchain migration.

### Foundry Unit & Integration Suite (`test/unit/*.t.sol`, `test/integration/*.t.sol`)
- `test/unit/AegoraRegistry.t.sol`: workspace-scoped provider collision isolation, multi-asset & hook allowlists, per-asset hard/autonomous limits, `m-of-n` approver registration, monotonic policies, pause/revoke finality, unauthorized role reverts.
- `test/unit/AegoraEvidenceRegistry.t.sol`: single keyed receipt idempotency/immutability, Merkle batch anchoring, valid/invalid/tampered/second-preimage `verifyReceiptProof` cases.
- `test/unit/AegoraPaymentManager.t.sol`: autonomous payments (`<= autonomousLimit`), mandatory EIP-712 `1-of-1` and `2-of-3` human approvals (`> autonomousLimit` or `requiresApproval`), rejection of duplicate signers, out-of-order signers, wrong signer, tampered amount/`payTo`/hook/`requestFingerprint`, expired authorization, mid-flight pause/revoke between `authorize` and `consume`, replay lock.
- `test/unit/AegoraSpendVault.t.sol`: multi-asset deposits/withdrawals, fee-on-transfer accounting, per-asset daily caps, local vault kill-switch, instant settlement (`hook == address(0)`), unauthorized calls.
- `test/unit/AegoraEscrowHook.t.sol`: full happy path (`Funded → Submitted → Released`), workspace approver release, `Disputed → resolveDispute` (both release and refund), `refundExpired` back to Vault balance while confirming `spentToday` does **not** decrease, unauthorized caller reverts.
- `test/unit/Aegora7702Executor.t.sol`: session key config/revoke, ERC-20 `transfer`/`approve` recipient & per-call & cumulative spend caps, live `AegoraRegistry` agent pause/revoke kill-switch, `incrementSessionEpoch()` global wipe, ERC-7201 slot verification (using `vm.signDelegation` / `vm.etch` for 7702 code delegation).
- `test/unit/AegoraPolicyModule.t.sol`: ERC-7579 `onInstall`/`onUninstall`/`isModuleType(4)`, mock smart account `execute` passing within limits, funding `AegoraSpendVault`, blocking over-limit transfers, blocking infinite `approve`, blocking paused agents/expired policies, blocking non-allowlisted targets, and `postCheck` catching malicious nested balance drains.
- `test/integration/DeploymentVerification.t.sol`: end-to-end CREATE2 deploy via `DeployProtocolV2.s.sol` + `VerifyDeployment.s.sol` pass + negative test proving role-collision detection fails verification.

### Foundry Fuzz & Stateful Invariant Suite (`test/fuzz/*.t.sol`, `test/invariant/*.t.sol`)
- **Stateless fuzz tests (`test/fuzz/AegoraFuzz.t.sol`):** randomized deposit/withdraw/payment amounts, fee-on-transfer deltas, Merkle proof trees, and EIP-712 signature fuzzing.
- **Stateful invariant tests (`test/invariant/AegoraProtocolInvariant.t.sol` + `test/invariant/handlers/AegoraHandler.sol`):** bounded handler executing random sequences of `deposit`, `setDailyLimit`, `authorize`, `executePayment` (instant + escrow), `escrowRelease`, `escrowRefund`, `withdraw`, `pauseAgent`, `revokeAgent`, asserting 6 invariants after every sequence:
  1. **Vault Solvency:** `sum_i vault.balanceOf(agent_i, asset) <= IERC20(asset).balanceOf(vault)` for every asset.
  2. **Daily Cap Integrity:** `vault.spentToday(agent, asset) <= vault.dailyLimitOf(agent, asset)` always (refunds never reset daily spend).
  3. **Hard Limit Ceiling:** No settled payment ever exceeds `hardLimitBaseUnits`.
  4. **Approval Gate Integrity:** No payment `> autonomousLimitBaseUnits` settles without valid `m-of-n` EIP-712 workspace approver signatures.
  5. **Kill-Switch Finality:** No paused or revoked agent settles via Vault, 7702 Executor, or 7579 PolicyModule.
  6. **Replay Impossibility:** No `paymentId` is ever consumed more than once.

### Industry CI/CD Pipeline (`.github/workflows/ci.yml`)
1. `forge fmt --check` (formatting gate)
2. `forge build --sizes` (compilation + EIP-170 24 KB contract-size check)
3. `FOUNDRY_PROFILE=ci forge test -vvv` (unit + integration + 1,000-run fixed-seed fuzz + stateful invariants)
4. `forge snapshot --check` (gas regression gate)
5. `slither . --config-file slither.config.json` (static security analysis — fail on High/Medium findings)
6. `node scripts/export-abis.mjs` + artifact freshness check

---

## 7. Non-Goals (Explicitly Deferred to Sub-Projects 2–4)

- Upgrading `aegora-backend`'s `EthersChainAdapter`, BullMQ outbox, or x402 adapter (Sub-Project 2).
- Deploying the Ponder GraphQL event indexer (Sub-Project 2).
- Adding `wagmi`/`viem` wallet connect or in-browser EIP-712 signing UI in `aegora-frontend` (Sub-Project 3).
- Building the `aegora` CLI, MCP server, or Circle/Crossmint SDK adapters (Sub-Project 4).
- Upgradeable proxies (UUPS / Transparent / Diamond) — intentionally excluded for security and auditability.
- Custom tokens, staking, or tokenomics (forbidden by PRD §4).
