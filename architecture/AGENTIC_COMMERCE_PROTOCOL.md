# Agentic Commerce ACP and x402: Two Distinct Product Adapters

**Decision:** Aegora V1 implements x402 V2 payment governance; Agentic Commerce Protocol (ACP-Commerce) is a documented **future commerce/checkout integration**, not an implemented V1 payment path.

## 1. Do not conflate ACP-Commerce and x402

| | x402 V2 | Agentic Commerce Protocol |
|---|---|---|
| Typical purchase | Paid API/resource request | Product/cart/checkout/order |
| Integration | HTTP 402 challenge + payment proof | Merchant checkout API/catalog, delegated payment/PSP flows |
| Main workflow | Request resource → payment required → sign/settle → retry resource | Discover item → checkout → user/agent authorization → PSP/merchant processing → order |
| V1 status | Build | Research/design interface only |
| Example | Agent buys a $0.05 data API response | Agent purchases a digital software license from a merchant |

ACP-Commerce does not mean 'any x402 payment can use the ACP delegated-payment API.' It has its own merchant/PSP eligibility and implementation requirements. The Delegated Payment Spec is intended for eligible PSPs / qualifying merchant integrations; an unsupported integration should remain a simulation until partnership/access is confirmed.

## 2. Shared Aegora governance core

```mermaid
flowchart TB
    Agent[Agent Purchase Intent] --> Normalize[Normalize intent into common governance input]
    Normalize --> Policy[Deterministic Policy Engine]
    Trust[Provider / Merchant evidence] --> Policy
    Risk[Risk snapshot] --> Policy
    Policy --> Decision{ALLOW / REVIEW / BLOCK}
    Decision -->|BLOCK| Audit[Audit / Denial]
    Decision -->|REVIEW| Human[Human Approval]
    Human -->|approved| Adapter[Protocol-specific Execution Adapter]
    Decision -->|ALLOW| Adapter
    Adapter --> X402[x402 V2 Paid API Adapter: V1]
    Adapter -. future .-> Commerce[ACP Commerce Checkout Adapter: Future]
    X402 --> Ledger[Off-chain Transaction + Receipt]
    Commerce -. future .-> Ledger
    Ledger --> Hash[On-chain Evidence Commitment]
```

## 3. Common governance contract (conceptual, not a concrete SDK)

Normalized purchase intent fields:
- actor / workspace / agent ID;
- provider or merchant identity;
- service or order item identity;
- amount, currency/asset and network if applicable;
- permitted purpose/context summary;
- expiry;
- idempotency/correlation identifier;
- required evidence level;
- request/offer fingerprint.

Governance result:
- `ALLOW | REVIEW | BLOCK`;
- policy ID/version;
- machine-readable reason codes;
- risk/trust snapshots;
- approval reference when required;
- validity window;
- request fingerprint.

After `ALLOW` or approved `REVIEW`, each adapter MUST independently validate **price, payee, currency, asset, destination, expiry and request fingerprint** before any commitment of funds. Approval must be bound to an immutable quote/request snapshot to prevent substitution.

## 4. x402 V2 implementation in V1

Flow:
1. Call paid resource endpoint.
2. Parse the `402 Payment Required` requirements using a **version-appropriate x402 library**.
3. Normalize the payment requirement and compare against agent intent.
4. Preflight: agent status, policy, risk, trust and idempotency.
5. If REVIEW, wait for human approval bound to the exact payment requirement.
6. Execute a tightly scoped/testnet payment via a permitted wallet signing adapter.
7. Send the proof with the correct x402 V2 header.
8. Record settled/failed/uncertain transaction states and reconcile retries.
9. Verify resource response and persist hash/evidence.

**Version warning:** V2 uses `PAYMENT-REQUIRED`, `PAYMENT-SIGNATURE` and `PAYMENT-RESPONSE` headers; older references showing `X-PAYMENT`/`X-PAYMENT-RESPONSE` refer to V1-style fields. Confirm the selected SDK version rather than manually fabricating headers.

## 5. Future Agentic Commerce ACP feasibility milestone

Research/POC acceptance before deciding to implement:
- confirmed merchant checkout endpoint/protocol support;
- legal/eligibility and PSP requirements understood;
- delegated payment allowed by actual integration;
- customer approval and wallet/PSP scope clear;
- tax, refunds, order status and fulfillment modeled;
- idempotent order creation and reconciliation validated;
- no raw card credentials or unbounded delegated tokens in app DB;
- test with mock merchant first; clearly label demo simulated unless it is a real supported flow.

An ACP-Commerce adapter should be introduced only after V1 x402 end-to-end tests pass.

## 6. Product-security invariant

**Policy approval is not a signature.** A backend saying ALLOW does not enforce a limit against a wallet that still allows unrestricted signing. For stronger enforcement, use a constrained signer/allowance or an enforcement-capable smart-account/contract mechanism, and verify execution stays within the approved scope. An on-chain policy hash alone is only evidence, not a spending guard.

## Sources

- https://agentic-commerce-protocol.com/
- https://agentic-commerce-protocol.com/docs/commerce/specs/payment
- https://github.com/agentic-commerce-protocol/agentic-commerce-protocol
- https://developers.openai.com/commerce/guides/key-concepts
- https://solana.com/docs/payments/agentic-payments/x402
- https://www.coinbase.com/developer-platform/discover/launches/x402
