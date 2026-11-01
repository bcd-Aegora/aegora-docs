# ADR-0007: Implement x402 V2 first; defer ACP-Commerce integration

- Status: Accepted as scope decision
- Date: 2026-10-25

## Context

Aegora's assessment must demonstrate automated governance around paid digital APIs with Solidity evidence. Agentic Commerce ACP targets checkout/merchant/PSP flows with different eligibility and financial semantics.

## Decision

Implement a working x402 V2 paid-resource flow in V1, normalize requests through a protocol-neutral governance core, and preserve a possible future commerce adapter boundary without implementing checkout/PSP credentials now.

## Consequences

- Strong end-to-end demo without protocol sprawl.
- Documentation distinguishes real capability from extension architecture.
- Future commerce work requires its own merchant/PSP feasibility and security review.
