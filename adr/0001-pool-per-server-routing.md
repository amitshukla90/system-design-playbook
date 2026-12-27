# ADR-0001: Route tenants through one connection pool per database server

- **Status**: accepted
- **Date**: 2026-12-27
- **Deciders**: example

## Context

60,000 tenant schemas across 40 database servers. A pool per tenant (min 1, max 10 connections) means up to 600,000 connections; each server accepts a few thousand. Idle tenants still hold connections.

## Options considered

| Option | Pros | Cons |
|---|---|---|
| Pool per tenant | Simple, strong isolation | Connection explosion, slow cold starts |
| External pooler (PgBouncer) per server | Offloads pooling | Another tier; transaction mode breaks session features |
| **Pool per server, switch schema on checkout** | Connections bounded by servers | Must reset schema reliably; noisy neighbours share a pool |

## Decision

One pool per server, keyed by the tenant directory's `poolKey`; set the schema/catalog on each checkout; bounded LRU of pools with idle eviction; per-tenant concurrency caps against noisy neighbours.

## Consequences

- Connections scale with servers, not tenants.
- Schema switching must be on every checkout and covered by tests; a missed reset is a cross-tenant bug.
- Measure pool wait time per tenant; revisit if large tenants need dedicated pools.
