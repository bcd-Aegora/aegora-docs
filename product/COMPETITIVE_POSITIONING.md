# Aegora Competitive Positioning & Ecosystem Integration Blueprint

**Core thesis:** Do **not** compete head-to-head as "another AI agent wallet" or stablecoin rail. Compete and win as the **two-layer financial governance and guardrails control plane** that plugs into the wallets, multisigs, and payment rails enterprises already trust.

---

## 1. Landscape: Partner vs. Differentiator

| Category | Players | What they own | How Aegora wins |
| --- | --- | --- | --- |
| **Stablecoin rails** | Circle (USDC) | Regulatory licenses, liquidity, fiat on/off-ramps | **Build on top of USDC.** Aegora governs *when* and *how much* USDC an agent can move. |
| **Agent wallets & SDKs** | Coinbase AgentKit, Crossmint, Privy, Turnkey | Developer distribution, embedded wallet creation, key UX | **Plug into them.** Developers keep their wallet and wrap payment tools with `@aegora/agent-sdk` (`guardToolExecution`) in ~5 lines of code. |
| **Institutional custody** | Safe, Fireblocks | Years of battle-tested custody, enterprise security sign-off | **Integrate as approvers.** `AegoraPaymentManager.authorizeWithApprovers` natively verifies **ERC-1271** smart-wallet/Safe signatures for m-of-n human approval. |

---

## 2. Aegora's Defensible Wedge: Two-Layer Enforcement

Wallet-only competitors make it easy for an AI agent to spend. CFOs and CISOs reject them because **a single prompt injection or model hallucination can drain the wallet**.

Aegora enforces **two independent layers**:

1. **Off-chain control plane (`aegora-backend`):**
   - Deterministic policy engine (`ALLOW` / `REVIEW` / `BLOCK`) — never trusts LLM output as payment authorization.
   - Atomic budget holds, velocity/duplicate protection, human `REVIEW` workflows, and immutable audit timelines.
   - Drop-in SDK guard (`guardToolExecution` / `wrapMcpTool`) that halts `REVIEW`/`BLOCK` calls *before* the underlying wallet is ever invoked.

2. **On-chain enforcement (`aegora-contracts` Protocol V2):**
   - **Bound single-use authorizations (`AegoraPaymentManager`):** Every payment binds `workspaceId`, `agentId`, `providerId`, `payTo`, `asset`, `amount`, `policyHash`, `policyVersion`, `hook`, `expiresAt`, and `chainId`.
   - **Per-agent hard/daily caps & TVL cap (`AegoraSpendVault`):** Enforced in Solidity even if the backend or LLM is compromised.
   - **m-of-n EIP-712 + ERC-1271 approvals:** Safe multisigs and human approvers sign exact payment fields.
   - **Scoped AA surfaces:** `Aegora7702Executor` (EIP-7702 session keys with per-call & cumulative caps) and `AegoraPolicyModule` (ERC-7579 hook with vault-only funding and reentrant drain detection).
   - **Unstoppable kill switches:** `revoke`, `revokeAgent`, and treasury `withdraw` work even while paused.

---

## 3. "Works With" Integration Patterns

### A. Drop-in Guard for Coinbase AgentKit / Crossmint / Privy / MCP
```ts
import { AegoraClient, createPaymentGuard } from '@aegora/agent-sdk';

const guard = createPaymentGuard(new AegoraClient({ baseUrl, token, workspaceId }));

// Wrap any existing wallet tool in 5 lines:
const outcome = await guard.guard(paymentIntent, async () => {
  return existingWallet.sendUsdc(to, amount); // Never called on REVIEW or BLOCK
});
```

### B. Safe Multisig as On-Chain Human Approver
- Configure the workspace's Safe address via `AegoraRegistry.setWorkspaceApprover(workspaceId, safeAddress, true)`.
- High-value payments (`amount > autonomousLimit`) require `authorizeWithApprovers`, verifying the Safe's ERC-1271 signature on-chain before `AegoraSpendVault.executePayment` can settle.

### C. Deliverable Escrow for Agent-to-Agent Commerce
- Route untrusted vendor or agent-to-agent jobs through `AegoraEscrowHook`.
- Funds release only on evaluator/approver sign-off; disputed jobs have a 14-day `DISPUTE_TIMEOUT` permissionless refund so capital can never lock permanently.

---

## 4. Target First Wedge (Go-to-Market)

- **Buyer:** Head of Finance / CFO + Security / Platform Engineering at AI-native companies running autonomous procurement, SaaS/API spend, or agentic treasury ops.
- **Demo hook (2 minutes):** Run `npm run demo:prompt-injection` in `aegora-backend` to show a prompt-injected agent getting stopped cold on unauthorized recipient, over-limit spend, and replay.
