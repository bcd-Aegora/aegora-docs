# R2 Payments Scaffold (M1)

**Status:** Implemented (stub adapter)  
**Objective:** Transaction ledger + fail-closed settle API before real x402.

## M1 done

- [x] `transactions` table + `TransactionStatus` enum
- [x] `POST /v1/payments/settle` and `GET /v1/payments/transactions/:id`
- [x] RBAC: `payments:read` / `payments:execute`
- [x] Gates: never settle `BLOCK`; `REVIEW` only with `APPROVED` approval
- [x] Idempotent settle on `paymentRequestId`
- [x] `PaymentPort` + stub adapter (`stub:<uuid>`; force fail via `stub_fail` in provider id)
- [x] Unit + e2e coverage

## M2 (next)

- Real x402 V2 sandbox adapter (facilitator + controlled signer)
- `AegoraPaymentManager` authorization gate (ADR-0010)
- Provider/service catalog as needed for paid resources
- FE OpenAPI sync for payment DTOs

## Honesty

The stub adapter is **not** a payment claim. No RPC, facilitator, or signing keys are used in M1.
