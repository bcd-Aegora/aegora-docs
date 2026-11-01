# ADR-0005: Separate editor ACP, AHP and commerce ACP

- Status: Accepted for architecture documentation
- Date: 2026-10-25
- Owners: Aegora engineering team

## Context

Two unrelated standards share the acronym ACP: Agent Client Protocol for editor/agent communication and Agentic Commerce Protocol for buyer/merchant checkout. AHP is multi-client session-state coordination for coding agents.

## Decision

Keep coding infrastructure protocols outside the Aegora runtime product architecture. Document editor ACP as optional developer tooling and AHP as an optional team collaboration tool; neither is a payment adapter. Agentic Commerce ACP is a distinct future commerce adapter inside the Aegora product roadmap.

## Consequences

- No custom ACP/AHP daemon in the course deliverable.
- Developers may choose their supported client/agent without changing product code.
- x402 V2 remains the primary assessment implementation.
- ACP-Commerce feature claims require a real eligible integration or explicitly labeled simulation.
- Review compatibility/security before enabling any multi-user remote AHP host.
