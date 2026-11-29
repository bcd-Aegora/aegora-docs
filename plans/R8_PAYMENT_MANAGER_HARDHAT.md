# R8 PaymentManager on local Hardhat

**Status:** M1 done (verified with `demo:env:hardhat:pm` + `demo:smoke:chain`)  
**Objective:** Optional local `PAYMENT_MANAGER_MODE=rpc` so ADR-0010 authorize/consume runs on Hardhat without claiming live payments.

## M1 — Operator path

- [x] `npm run demo:env:hardhat:pm` sets PaymentManager rpc + authorizer/settler keys + asset map
- [x] Default `demo:env:hardhat` remains evidence-only (inprocess PaymentManager)
- [x] Docs: `HARDHAT_EVIDENCE.md` dual-mode table; DEMO §10 checklist updated
- [x] Verified: smoke ALLOW settle + ANCHORED evidence with `PAYMENT_MANAGER_MODE=rpc` and stub adapter

## Honesty

- `PAYMENT_ADAPTER=stub` — no ERC-20 transfer
- Asset map address is a field-binding placeholder
- Deploy admin (Hardhat #0) already holds AUTHORIZER_ROLE + SETTLER_ROLE
