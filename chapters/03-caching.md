# 3. Caching without lying to users

> There are two hard problems: invalidation, and remembering which of your caches is the one that's stale.

## Where caches live

```mermaid
flowchart LR
    B[Browser cache] --> CDN[CDN edge]
    CDN --> GW[Gateway cache]
    GW --> APP[Service]
    APP --> L1[In-process L1<br/>Caffeine]
    APP --> L2[(Distributed L2<br/>Redis)]
    APP --> DB[(Database)]
```

Each layer cuts latency and load by an order of magnitude and adds one more place where data can be stale.

## Patterns

| Pattern | Read path | Write path | Use when |
|---|---|---|---|
| **Cache-aside** | Miss → load DB → fill | Write DB → delete key | Default choice |
| **Read-through** | Cache loads on miss | — | Library handles loading |
| **Write-through** | — | Write cache + DB together | Read-after-write must be fresh |
| **Write-behind** | — | Write cache, flush async | Counters, high write rates, loss tolerable |

**Delete, don't update, on write.** Two concurrent writers updating the cache can leave the older value last. Deleting means the next reader loads the truth.

## Failure modes and fixes

- **Stampede** (hot key expires, 10,000 requests hit the DB): single-flight loading per key, plus *early probabilistic refresh* before expiry.
- **Penetration** (requests for keys that don't exist): cache negative results briefly; a Bloom filter in front for very large key spaces.
- **Avalanche** (many keys expire together after a deploy or warm-up): add jitter to TTLs.
- **Hot keys** (one celebrity / one big tenant): replicate the key with suffixes across shards, or keep it in L1.
- **Stale after write** in L1 across many pods: publish invalidations on Redis pub/sub or Kafka; keep L1 TTLs short (seconds).

## Multi-tenant caching

- Always put the tenant in the key: `t:{tenant}:order:{id}`. Never let a cache key be derivable without the tenant.
- Give big tenants memory quotas or separate clusters so one tenant can't evict everyone else's working set.

## Sizing and metrics

- Track **hit ratio per keyspace**, p99 latency, evictions, memory, and the DB QPS saved.
- A cache that falls over takes the DB with it. Load-test the DB at "cache empty" traffic or protect it with a rate limiter and serve degraded responses.

## Interview angles

- *"Redis is down. What happens?"* Circuit-break the cache client, fall back to DB behind a limiter, shed non-critical reads.
- *"How fresh does it need to be?"* Ask this first. Most "real-time" requirements are actually "within a few seconds."
