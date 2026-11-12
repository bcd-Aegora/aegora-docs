# ADR-0010: Enforce spending with a controlled signer gated by AegoraPaymentManager

- Status: Accepted
- Date: 2026-11-10
- Decision owners: Aegora team

## Context

Aegora must demonstrate delegated spending authority: an AI agent may request payment but must not bypass governance through unrestricted signing authority.

x402 V2 exact EVM settlement typically uses client-signed EIP-3009 / Permit2 authorizations broadcast by a facilitator. If an agent-held key can sign those payloads freely, custom Solidity limits never execute.

Anchoring a policy hash alone does not prevent spending.

## Decision

V1 payment enforcement uses this trust boundary:

1. Off-chain deterministic preflight produces `ALLOW` | `REVIEW` | `BLOCK` (ADR-0009).
2. `BLOCK` never creates payment authorization. `REVIEW` requires a valid human approval before authorization.
3. The backend records a bound authorization through `AegoraPaymentManager` (amount, recipient/`payTo`, asset, chain/network, agent, policy hash/version, approval reference if any, expiry, unique payment id / nonce).
4. A **controlled payment signer** (environment/secret manager; never stored in PostgreSQL, prompts, logs, or the frontend) signs or submits settlement **only after** PaymentManager state confirms the exact bound fields.
5. x402 remains the machine-payment adapter for HTTP 402 requirement normalization and facilitator interaction. It does not become an ungated wallet API for the agent.
6. `AegoraRegistry` anchors agent/provider/policy references, status, and hard-limit commitments. Compact receipt/evidence hashes may be anchored after settlement.

V1 public Solidity surface:

- `AegoraRegistry`
- `AegoraPaymentManager`

## Options considered

### Agent-held hot wallet + advisory off-chain policy only

Pros:

- Simplest x402 demo wiring

Cons:

- Fails the critical security requirement
- Cannot honestly claim on-chain spending enforcement

### Escrow / allowance-pull PaymentManager as sole spender

Pros:

- Strong on-chain custody story

Cons:

- Fits poorly with standard x402 client-signed exact flows
- Higher contract and UX complexity for the assessed prototype

### Controlled signer + PaymentManager authorization gate (chosen)

Pros:

- Honest about the x402 settlement path
- Agent never receives unrestricted org spending keys
- Hard limits and replay status can be checked on-chain before signing

Cons:

- Backend signer privilege is security-critical and must be operationally protected
- Not a fully non-custodial end-user wallet product (acceptable for sandbox/testnet V1)

## Consequences

Positive:

- Clear split: policy/risk/trust off-chain; hard payment authorization on-chain; settlement via governed signer
- README and demo language can state exactly what is enforced where

Trade-offs:

- Facilitator choice, test ERC-20 addresses, and local vs Base Sepolia manifests must be documented per environment
- Human approval may be dashboard RBAC first; optional on-chain approver role is a later hardening step if needed

## Validation

- Negative contract tests: unauthorized execute, amount/recipient mismatch, replay, paused agent/contract, expired authorization
- Integration test: preflight `BLOCK`/`REVIEW` without approval cannot produce a signed settlement
- No raw private keys in DB schema, fixtures committed to git, or API responses
- Architecture docs state that policy-hash anchoring alone is insufficient
