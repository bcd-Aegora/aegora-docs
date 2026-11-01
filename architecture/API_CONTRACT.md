# API Contract Standard

## Versioning

Public endpoints use `/v1`.

Do not silently introduce breaking behavior.

## Principles

- stable machine-readable error codes;
- correlation ID in errors/financial flows;
- no stack traces to clients;
- boundary validation;
- consistent IDs/timestamps.

## Example preflight result

```json
{
  "requestId": "prq_...",
  "decision": "REVIEW",
  "reasonCodes": ["APPROVAL_REQUIRED"],
  "policyVersion": 4,
  "approvalId": "apr_...",
  "correlationId": "cor_..."
}
```

## Example error

```json
{
  "error": {
    "code": "POLICY_NOT_FOUND",
    "message": "No active policy is available for this agent.",
    "correlationId": "cor_..."
  }
}
```

Backend owns OpenAPI. Frontend consumes generated or contract-validated types.
