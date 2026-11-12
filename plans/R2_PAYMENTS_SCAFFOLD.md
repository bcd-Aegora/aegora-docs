# R2 Payments Scaffold

**Status:** M1 done · M2 in progress (authorization gate + fail-closed x402 wiring)  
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

## M2 in progress

- [x] Off-chain bound `PaymentAuthorization` gate before adapter execute (ADR-0010 precursor)
- [x] `PAYMENT_ADAPTER=stub|x402` selection; x402 adapter fail-closed without facilitator / signer mode / PaymentManager address
- [x] On-chain `AegoraRegistry` + `AegoraPaymentManager` (Hardhat, tests, `artifacts-export/` ABIs)
- [ ] Real x402 V2 sandbox settlement (facilitator + controlled signer + on-chain `consume`)
- [ ] Provider/service catalog `payTo` binding for paid resources

## Honesty

- M1 stub adapter is **not** a payment claim. No RPC, facilitator, or signing keys.
- M2 x402 adapter is **wired and fail-closed**; selecting it without sandbox config yields `FAILED`, never a fake on-chain receipt. Signing is not enabled in this build.
