# R2 Payments Scaffold

**Status:** M1 done · M2 complete · FE catalog + settle/list + decision join done  

**Objective:** Transaction ledger + fail-closed settle API before real x402 settlement.

## M1 done

- [x] `transactions` table + `TransactionStatus` enum
- [x] `POST /v1/payments/settle` and `GET /v1/payments/transactions/:id`
- [x] RBAC: `payments:read` / `payments:execute`
- [x] Gates: never settle `BLOCK`; `REVIEW` only with `APPROVED` approval
- [x] Idempotent settle on `paymentRequestId`
- [x] `PaymentPort` + stub adapter (`stub:<uuid>`; force fail via `stub_fail` in provider id)
- [x] Unit + e2e coverage
- [x] FE OpenAPI sync for payment DTOs (`ApiSettlePayment`, `ApiTransaction`)

## M2 done

- [x] Off-chain bound `PaymentAuthorization` gate before adapter execute (ADR-0010 precursor)
- [x] `PAYMENT_ADAPTER=stub|x402` selection; x402 adapter fail-closed without facilitator / signer mode / PaymentManager address
- [x] On-chain `AegoraRegistry` + `AegoraPaymentManager` (Hardhat, tests, `artifacts-export/` ABIs)
- [x] Backend `PaymentManagerPort` wired into settle (`authorize` → adapter → `consume`); default `PAYMENT_MANAGER_MODE=inprocess`
- [x] `payTo` / asset address resolvers (`AEGORA_PAYTO_MAP`, `AEGORA_ASSET_ADDRESS_MAP`, synthetic in inprocess)
- [x] RPC-backed PaymentManager (`PAYMENT_MANAGER_MODE=rpc` + ethers; needs RPC URL, contract address, authorizer key)
- [x] Persisted provider/service catalog for `payTo` (`providers` + `paid_services`; settle resolves via catalog)
- [x] Real x402 V2 sandbox settlement path (`@x402/core` + `@x402/evm` exact scheme; controlled signer + facilitator verify/settle)
- [x] Provider/service catalog pause/resume + bootstrap seed (`prov_demo`)
- [x] FE live service catalog (list + pause/resume)
- [x] `GET /v1/payments/transactions` workspace list
- [x] FE preflight live settle (ALLOW / approved REVIEW) + Payments page live ledger
- [x] Transaction responses include joined decision / reasonCodes / policyVersion / approvalId

## Honesty

- M1 stub adapter is **not** a payment claim. No RPC, facilitator, or signing keys.
- Default runtime remains stub + inprocess PaymentManager unless explicitly configured.
- `PAYMENT_ADAPTER=x402` signs and calls the facilitator only when `X402_FACILITATOR_URL`, `PAYMENT_SIGNER_MODE=env`, `PAYMENT_SIGNER_PRIVATE_KEY`, and `AEGORA_PAYMENT_MANAGER_ADDRESS` are set. Keys must never be committed or logged.
- Facilitator/network/token EIP-3009 support still determine whether settlement succeeds on a given sandbox.
- `PAYMENT_MANAGER_MODE=inprocess` exercises authorize/consume **rules locally**; it is not an on-chain transaction.
- `PAYMENT_MANAGER_MODE=rpc` submits real `authorize`/`consume` txs when configured.
