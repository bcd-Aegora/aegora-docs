# F15 Developer SDK

**Status:** Done for V1 P1 slice  
**Objective:** Ship `@aegora/agent-sdk` so agents call preflight (and settle only on ALLOW) with typed errors — without putting secrets into LLM prompts (PRD F15).

## Recommended slice (accepted)

1. Typed `AegoraClient` for `preflight` / `settle` / receipt / audit timeline  
2. `runGuardedPaymentIntent` — validate → preflight → settle **only on ALLOW**  
3. Typed `AegoraApiError` + `ReasonCodes`  
4. Testnet/demo defaults (`eip155:84532`, USDC)  
5. Idempotency helpers; never accept signing keys in the client  

Out of first slice: full OpenAPI codegen package publish to npm, HTTP middleware that wraps arbitrary third-party URLs, settle on approved REVIEW (console/approvals own that path).

## Done

- [x] `packages/aegora-agent-sdk` under `aegora-backend`  
- [x] Unit tests for request build + idempotency rotation + `safeForPrompt`  
- [x] README honesty (stub adapter / no signing keys)  
- [x] Backend root README points at the package  
- [x] Developers console SDK code snippet tab  
- [x] CI runs package tests (`packages/aegora-agent-sdk`)  
- [x] `safeForPrompt` helper (strip bearer tokens / private-key shaped fields)  

## Honesty

- Policy remains server-authoritative.  
- Successful SDK settle reflects whatever the **server** adapter is configured to do.  
