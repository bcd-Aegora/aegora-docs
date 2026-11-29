# R6 Local chain evidence

**Status:** M1 done (verified with `demo:smoke:chain`)  
**Objective:** Make PRD §10 “on-chain evidence” reproducible on local Hardhat without claiming testnet payments.

## M1 — Hardhat evidence path

- [x] Contracts: `npm run node` + `npm run deploy:localhost`; deploy script prints backend env hints
- [x] Backend: `npm run demo:env:hardhat` merges manifest → `.env` (`EVIDENCE_ANCHOR_MODE=rpc`)
- [x] Backend: `npm run demo:smoke:chain` asserts receipt `ANCHORED` (non-`inprocess` reference)
- [x] Docs: `aegora-backend/docs/HARDHAT_EVIDENCE.md` + DEMO §10 checklist update
- [x] Verified: `/health/ready` `blockchain_rpc=ok`; ALLOW receipt `anchorStatus=ANCHORED` with registry tx hash

## Honesty

- Settlement may remain stub/inprocess; only registry evidence is on-chain in this slice.
- Hardhat account #0 key is public/local-only.
- Manifest addresses are invalid after Hardhat node restart until redeploy + re-apply env.
