# ADR-0019: Gate x402 URL service payments in the backend on testnet

- Status: Proposed
- Date: 2026-12-14
- Decision owners: Aegora team
- Related: amends [ADR-0010](0010-controlled-signer-payment-enforcement.md) for URL services only

## Context

ADR-0010 has the controlled signer sign only after `AegoraPaymentManager` confirms the bound
fields. x402 `exact` services expect an EIP-3009 signature from a wallet, and the SpendVault
pays by contract transfer, so a third-party x402 service cannot be paid from the vault.

## Decision

For x402 services that Aegora calls through a registered URL, on Base Sepolia only, the
backend alone gates the signer. Preflight, approval, the paid-service gate and the option
checks must all pass before it signs. Settlement is read from the token contract.

Only an Owner or Admin can register a URL service, and each has a maximum price. All other
payments keep the ADR-0010 path.

## Options considered

### Keep the on-chain gate for these payments

Pros:
- Matches ADR-0010.

Cons:
- The contract cannot restrict what the key signs, so the gate would be a record, not a limit.

### Backend gate with a small wallet (chosen)

Pros:
- Real third-party services work.

Cons:
- A leaked key or backend bug can spend the wallet balance.

## Consequences

Positive:
- Aegora can buy from third-party x402 services.

Trade-offs:
- No on-chain spending claim for this path. Exposure is the wallet balance.
- Vault top-up (planned, not built) would bound what reaches the wallet by the on-chain daily
  limit. Until then the wallet is funded by hand.
- Mainnet is out of scope until that bound exists.
- The production compose file passes no payment signer, so this path is off in deployment.
  Turning it on needs a separate, deliberate change.

## Validation

- Tests: wrong recipient, price, asset or network signs nothing; only one caller can send.
- One payment on Base Sepolia, made 2026-12-13 UTC: 0.001 test USDC,
  [transaction `0x53d53fe1…62232`](https://sepolia.basescan.org/tx/0x53d53fe1ec42693c2e408824de4f48da3c412e8d369f95c68976fea838162232).
  The run record is `aegora-backend/docs/X402_TESTNET_RUN.md`.
