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