# Protocol V2 Production Operations & Incident Response Runbook

**Scope:** Operating Aegora Protocol V2 (`aegora-contracts` + `aegora-backend`) on Base Sepolia (`84532`) and preparing for mainnet.

---

## 1. Key Management (No Raw `.env` Keys in Production)

Every operational role is separated on-chain and must use its own dedicated KMS/HSM key:

| Role | Contract | Backend Signer | Production Custody |
| --- | --- | --- | --- |
| `DEFAULT_ADMIN_ROLE` | All 5 core contracts | `TimelockController` (2-day delay on non-local chains) | Multisig (Safe) as `PROPOSER_ROLE` + `EXECUTOR_ROLE` |
| `REGISTRAR_ROLE` | `AegoraRegistry` | Registry admin service | Dedicated AWS KMS / HSM key via `KmsEthersSigner` |
| `AUTHORIZER_ROLE` | `AegoraPaymentManager` | Payment authorizer | Dedicated AWS KMS / HSM key via `KmsEthersSigner` |
| `EXECUTOR_ROLE` | `AegoraSpendVault` | Settlement executor | Dedicated AWS KMS / HSM key via `KmsEthersSigner` |
| `EVIDENCE_ANCHOR_ROLE` | `AegoraEvidenceRegistry` | Evidence anchor worker | Dedicated AWS KMS / HSM key via `KmsEthersSigner` |
| `FUND_MANAGER_ROLE` | `AegoraSpendVault` | Treasury ops | Multisig / HSM (never hot-keyed in backend) |
| `PAUSER_ROLE` | All core contracts | Incident response / automated breaker | Dedicated hardware key or break-glass KMS key |
| `DISPUTE_RESOLVER_ROLE` | `AegoraEscrowHook` | Operations / arbitration | Multisig (14-day `DISPUTE_TIMEOUT` permissionless fallback) |

**Backend wiring:** `aegora-backend` provides `KmsEthersSigner` and the `KmsSigningClient` port (`src/infrastructure/blockchain/v2/kms-signer.ts`). Implement `KmsSigningClient` against AWS KMS `GetPublicKeyCommand` (SPKI DER) + `SignCommand` (`ECDSA_SHA_256`, `MessageType: 'DIGEST'`) and pass the signer into `connectProtocolV2`.

---

## 2. Emergency Incident Response (Playbooks)

### A. Compromised AI Agent or Prompt Injection
1. **Immediate (seconds):** Call `AegoraSpendVault.revokeAgent(agentId)` with `PAUSER_ROLE` (works even while paused; permanent local kill switch).
2. **Revoke pending authorizations:** Call `AegoraPaymentManager.revoke(paymentId)` with `PAUSER_ROLE` or `AUTHORIZER_ROLE` (never pause-gated).
3. **Registry sync:** Call `AegoraRegistry.setAgentStatus(agentId, Revoked)` with `REGISTRAR_ROLE`.
4. **Recover funds:** Call `AegoraSpendVault.withdraw(agentId, asset, treasurySafe, amount)` with `FUND_MANAGER_ROLE` (works for revoked agents and while paused).

### B. Suspected Protocol Bug or Signer Compromise
1. **Global pause:** Call `pause()` on `AegoraPaymentManager`, `AegoraSpendVault`, and `AegoraEscrowHook` with `PAUSER_ROLE`.
   - New authorizations and spends are halted immediately.
   - `revoke`, `revokeAgent`, `withdraw`, and `refundFromHook` remain operational for recovery.
2. **Rotate compromised operational key:** Queue a `grantRole` + `revokeRole` batch via `TimelockController` (2-day delay on testnet/mainnet).
3. **Escrow recovery:** If `DISPUTE_RESOLVER_ROLE` is unavailable, any party can call `AegoraEscrowHook.refundExpired(paymentId)` after `DISPUTE_TIMEOUT` (14 days) to return escrowed funds to `AegoraSpendVault`.

---

## 3. Monitoring & Alerting Targets

Alert on any of the following conditions:
- **Solvency drift:** `IERC20(asset).balanceOf(spendVault) < spendVault.totalAccountedOf(asset)` (critical — must never occur).
- **Direct-transfer dust / griefing:** `balanceOf(spendVault) > totalAccountedOf(asset)` (informational; no longer blocks deposits since Residual S fix).
- **Pause / Revoke events:** Any `Paused`, `AgentRevokedLocallyEvent`, or `AuthorizationRevoked` event.
- **Timelock activity:** Any `CallScheduled` event on `TimelockController` (gives 48-hour review window before execution).
- **Backend settlement uncertainty:** Any `ChainUncertainError` log or pending nonce gap on `AUTHORIZER_ROLE` / `EXECUTOR_ROLE`.

---

## 4. Base Sepolia (`84532`) Launch Checklist (Human-Gated, Plan Task 21)

Agents must never handle testnet/mainnet private keys or broadcast live transactions. Run these steps from your local terminal:

1. **Fund wallets:** Ensure the deployer wallet and each distinct role wallet have Base Sepolia ETH (`84532`).
2. **Set environment variables in your shell** (never commit to `.env`):
   - `BASE_SEPOLIA_RPC_URL`, `BASESCAN_API_KEY`, `DEPLOYER_PRIVATE_KEY`
   - 8 distinct non-zero role addresses: `ADMIN_ADDRESS`, `REGISTRAR_ADDRESS`, `AUTHORIZER_ADDRESS`, `EXECUTOR_ADDRESS`, `FUND_MANAGER_ADDRESS`, `PAUSER_ADDRESS`, `EVIDENCE_ANCHOR_ADDRESS`, `DISPUTE_RESOLVER_ADDRESS`.
3. **Broadcast & verify** (from `aegora-contracts` on `main` `>= ca1fff7`; this is for a full deployment, to replace only the executor see `docs/BASE_SEPOLIA_DEPLOY.md` there):
   ```powershell
   forge script script/DeployProtocolV2.s.sol:DeployProtocolV2 `
     --rpc-url $env:BASE_SEPOLIA_RPC_URL `
     --broadcast --verify --etherscan-api-key $env:BASESCAN_API_KEY -vvvv
   $env:MANIFEST_PATH = "deployments/baseSepolia-84532.json"
   forge script script/VerifyDeployment.s.sol:VerifyDeployment --rpc-url $env:BASE_SEPOLIA_RPC_URL
   ```
4. **Verify backend wiring:** Point `AEGORA_V2_MANIFEST_PATH` to `deployments/baseSepolia-84532.json`, set `CHAIN_ID=84532`, and run a smoke test.
