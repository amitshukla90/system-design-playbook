# 1. Multi-tenancy at scale

> How do you serve tens of thousands of customers from one platform without one of them hurting the others, and without one bug leaking data between them?

## The three models

| Model | Isolation | Cost per tenant | Ops burden | Good for |
|---|---|---|---|---|
| **Shared schema** (`tenant_id` column) | Logical only | Lowest | Lowest | Many small tenants, SaaS free tiers |
| **Schema / database per tenant** on shared servers | Strong logical | Medium | Medium (migrations × N) | B2B SaaS with compliance needs |
| **Dedicated server per tenant** | Physical | Highest | Highest | Regulated or very large customers |

Real platforms run **all three at once**: the free tier on a shared schema, most customers in a database per tenant, and the biggest enterprise or FedRAMP customers on dedicated hardware. The design question is how to make that invisible to application code.

## Reference architecture

```mermaid
flowchart LR
    U[Request] --> GW[API gateway<br/>verifies token]
    GW -->|tenant from token claim| APP[Service]
    APP --> CTX[Tenant context]
    CTX --> DIR[(Tenant directory<br/>tenant → location)]
    CTX --> ROUTER[Routing DataSource]
    ROUTER --> P1[(Pool: shard-1<br/>schemas t1..t5000)]
    ROUTER --> P2[(Pool: shard-2)]
    ROUTER --> P3[(Pool: dedicated<br/>enterprise tenant)]
```

## Decisions that matter

1. **Tenant identity comes from authentication**, never from a request body or a URL the client controls. The gateway puts it in a verified claim; services read it from there.
2. **Pool per server, not per tenant.** 60,000 tenants × 10 connections is 600,000 connections; no database survives that. Pool per server and switch schema on checkout.
3. **No default tenant.** If a request arrives without a tenant, fail loudly. A silent fallback to "tenant 0" is how cross-tenant leaks happen.
4. **Context propagation is explicit.** Thread-locals don't follow work onto executors, virtual threads you didn't create, Kafka consumers or scheduled jobs. Wrap every hand-off.
5. **The directory is hot and must be cached** with single-flight loading, or a cold start turns into a thundering herd on the control plane.
6. **Noisy neighbours need a budget**: per-tenant rate limits at the edge, per-tenant connection caps in the router, and per-tenant query timeouts.

## Migrations across thousands of schemas

- Run migrations as a **fleet job**, not at app start-up: a controller fans out to N workers, each takes a batch of tenants, records per-tenant version in the directory.
- Code must be compatible with **both** schema versions during the rollout (expand → migrate → contract, see [chapter 10](10-zero-downtime-migrations.md)).
- Canary on internal tenants first, then 1%, 10%, 100%, with an automatic halt on error rate.

## Moving a tenant (rebalancing)

1. Mark tenant `migrating` in the directory; writes continue on the source.
2. Copy a snapshot, then stream changes (CDC) to the target.
3. Briefly block writes for that tenant only (seconds), drain the CDC lag to zero.
4. Flip the directory entry; invalidate caches; unblock.
5. Keep the source read-only for a rollback window, then drop.

## Interview angles

- *"What breaks first at 10× tenants?"* Connection counts, migration duration, directory load, and per-tenant metrics cardinality.
- *"How do you prove isolation?"* Tenant-scoped credentials where possible, row-level security as a second line on shared schemas, automated cross-tenant access tests in CI, and audit logs keyed by tenant.

Reference implementation: [tenant-router](https://github.com/amitshukla90/tenant-router).
