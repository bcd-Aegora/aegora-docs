# R6 Local chain evidence

**Status:** M1 wiring done · end-to-end smoke blocked on host disk (ENOSPC) after Hardhat deploy  
**Objective:** Make PRD §10 “on-chain evidence” reproducible on local Hardhat without claiming testnet payments.

## M1 — Hardhat evidence path

- [x] Contracts: `npm run node` + `npm run deploy:localhost`; deploy script prints backend env hints
- [x] Backend: `npm run demo:env:hardhat` merges manifest → `.env` (`EVIDENCE_ANCHOR_MODE=rpc`)
- [x] Backend: `npm run demo:smoke:chain` asserts receipt `ANCHORED` (non-`inprocess` reference)
- [x] Docs: `aegora-backend/docs/HARDHAT_EVIDENCE.md` + DEMO §10 checklist update
- [ ] Operator: free disk → Hardhat node + deploy:localhost → `demo:env:hardhat` → restart API → `demo:smoke:chain`

## Honesty

- Settlement may remain stub/inprocess; only registry evidence is on-chain in this slice.
- Hardhat account #0 key is public/local-only.
- Manifest addresses are invalid after Hardhat node restart until redeploy + re-apply env.
- Observed: Hardhat node + deploy succeeded on this machine; chain smoke then failed when the volume filled (API `/health/ready` / bootstrap 500).
