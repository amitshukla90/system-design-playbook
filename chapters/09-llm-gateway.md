# 9. Designing an LLM gateway

> Once more than one team ships AI features, put one front door in front of every model call.

## Why

- One tenant burns the monthly budget in a day.
- A provider has a bad hour and every AI feature goes down.
- Nobody can say what a customer costs.
- Every team writes retries, slightly wrong.

## Request flow

```mermaid
flowchart TD
    A[Request: tenant, route, messages] --> Q{Budget?<br/>reserve estimate}
    Q -- no --> R[429 + Retry-After]
    Q -- yes --> C{Cache hit?}
    C -- yes --> H[Return, refund reservation]
    C -- no --> T1[Target 1]
    T1 -- retryable error --> T1
    T1 -- exhausted / breaker open --> T2[Target 2: fallback]
    T1 -- ok --> S[Settle real usage, record cost]
    T2 -- ok --> S
    T1 -- 4xx --> F[Fail fast]
```

## Components

| Component | Responsibility |
|---|---|
| Router | Logical routes (`default`, `cheap`, `reasoning`) → ordered list of provider:model targets |
| Quota manager | Per-tenant RPM, TPM, daily caps; reserve-then-settle |
| Resilience | Retries with jittered backoff for retryable errors only; circuit breaker per target |
| Cache | Exact-match, tenant-scoped, opt-in per request; semantic caching as a later step |
| Ledger | Tokens and cost per tenant, feature and model; feeds billing and dashboards |
| Policy | PII redaction, content filters, allowed models per tenant / region |
| Observability | Traces per call, latency percentiles per target, error rates, spend |

## Decisions

- **Reserve then settle**, otherwise ten concurrent large calls all pass a "used so far" check.
- **Fail fast on non-retryable errors**: a malformed request fails on every provider.
- **Breakers per target, not per vendor**: one model can be overloaded while another is fine.
- **Data residency**: route by tenant region; some tenants may only use certain providers.
- **Streaming**: account tokens as they stream; cut off when the budget runs out.

## Scaling the gateway itself

- Stateless instances; quotas in Redis with Lua (see [chapter 4](04-rate-limiting.md)), ledger written async to a durable store.
- Gateway latency budget: a few ms. Model calls take seconds; don't let the gateway become the problem.

Reference implementation: [llm-gateway](https://github.com/amitshukla90/llm-gateway).
