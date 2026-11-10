# Cross-Repository Interfaces and Ownership

**Status:** proposed contract; confirm against existing source code before implementing.

| Boundary | Producer | Consumer | Artifact / rule |
|---|---|---|---|
| HTTP API | backend | frontend / SDK | OpenAPI; generated or validated TS client |
| DB schema | backend | backend only | versioned SQL/ORM migrations |
| Solidity | contracts | backend / frontend | tagged ABI + network addresses; never import source by path across repos |
| x402 V2 | backend payment adapter | paid API service | x402 V2 library and documented wire format |
| Aegora policy decisions | backend governance | payments/approvals | structured ALLOW/REVIEW/BLOCK and reason codes ([NAMING.md](NAMING.md)) |
| Solidity surface | contracts | backend / frontend | `AegoraRegistry` + `AegoraPaymentManager` ABIs/manifests ([ADR-0010](../adr/0010-controlled-signer-payment-enforcement.md)) |
| Product acceptance | docs PRD | all repos | issue criteria and linked release plan |

## Backend service boundaries

`agent -> preflight -> (risk + trust + policy) -> [BLOCK | REVIEW | ALLOW] -> payment adapter -> settlement/response -> receipt/audit`

The policy engine is deterministic and must be tested without external HTTP/DB/chain dependencies. `REVIEW` cannot be silently treated as `ALLOW`.

## Financial authorization warning

Anchoring a policy **hash** on-chain does not, by itself, prevent an external wallet from spending. Aegora must ensure the actual signer/payment path enforces authorized limits and destinations (or treat off-chain checks as advisory only). Document custody and trust boundaries honestly in the README and demo.

## Cross-repo coordination

Use one integration issue per cross-repo feature and link the companion PRs. Recommended sequence: backend OpenAPI draft -> frontend client stub -> contract interface/ABI -> integration tests -> end-to-end demo. Do not independently invent DTOs in each repository.
