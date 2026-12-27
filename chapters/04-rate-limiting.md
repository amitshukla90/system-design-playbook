# 4. Rate limiting and quotas

> Rate limits protect your system. Quotas protect your business model. Build both, and don't confuse them.

## Algorithms

| Algorithm | Behaviour | Memory | Notes |
|---|---|---|---|
| Fixed window | Count per minute | 1 counter | Allows 2× bursts at window edges |
| Sliding log | Timestamp per request | O(requests) | Exact, expensive |
| Sliding window counter | Weighted current + previous window | 2 counters | Good approximation, cheap |
| **Token bucket** | Refill at rate r, burst up to b | 2 numbers | Default choice: explicit burst |
| Leaky bucket | Constant outflow | Queue | Smooths traffic to a downstream |

## Distributed token bucket (Redis + Lua)

```lua
-- KEYS[1] = bucket key, ARGV = capacity, refill_per_ms, now_ms, cost
local b = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local cap, rate, now, cost = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3]), tonumber(ARGV[4])
local tokens = tonumber(b[1]) or cap
local ts = tonumber(b[2]) or now
tokens = math.min(cap, tokens + (now - ts) * rate)
local allowed = tokens >= cost
if allowed then tokens = tokens - cost end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(cap / rate) * 2)
return { allowed and 1 or 0, tokens }
```

One round trip, atomic, and the key expires when idle.

## Where to enforce

```mermaid
flowchart LR
    C[Client] --> E[Edge / CDN<br/>per-IP, bot protection]
    E --> G[API gateway<br/>per-tenant, per-API-key]
    G --> S[Service<br/>per-tenant concurrency]
    S --> D[(Dependency<br/>client-side limiter)]
```

- **Edge**: coarse, per IP, against abuse.
- **Gateway**: per tenant and per plan; returns `429` with `Retry-After` and `RateLimit-*` headers.
- **Service**: concurrency limits (bulkheads) per tenant so one tenant's slow queries can't take every thread.
- **Client side**: limit your own calls to fragile dependencies; adaptive limits (AIMD) based on their latency.

## Quotas are different

- Measured over days or months, tied to billing, must survive restarts: store in a database, not only Redis.
- **Reserve, then settle** when the cost isn't known up front (LLM tokens, query scans): reserve the worst case, refund the difference after. See [chapter 9](09-llm-gateway.md).

## Interview angles

- *"Redis is a single point of failure for limits."* Fail open for rate limits (with local fallback limits per pod), fail closed for paid quotas.
- *"Global limits across regions?"* Usually per-region limits with budget split by traffic share; exact global limits cost a cross-region round trip per request.
