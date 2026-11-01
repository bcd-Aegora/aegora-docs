# Observability

## Structured logs

Financial flows should carry:
- correlation ID;
- request ID;
- workspace ID;
- agent ID;
- provider/service ID when available;
- decision;
- non-sensitive reason codes.

Never log secrets/private keys.

## Metrics

Recommended:
- preflight count by decision;
- policy evaluation latency;
- payment success/failure;
- duplicate/replay blocks;
- approval wait time;
- worker retries/failures;
- provider latency.

## Tracing

When deployed, use OpenTelemetry-compatible tracing across:

`API -> policy/risk/trust -> payment -> provider/chain`

## Health

Separate:
- liveness;
- DB readiness;
- Redis readiness;
- blockchain RPC status;
- payment/facilitator dependency status where practical.
