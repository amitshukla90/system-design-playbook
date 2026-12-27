# 11. Case studies: end-to-end designs

Each case lists requirements, the numbers that drive the design, a diagram and the key trade-offs. Practise by covering the "Design" column and talking through it out loud in 35 minutes.

---

## A. Last-mile delivery dispatch (quick commerce)

**Requirements**: assign orders to riders within seconds; ETAs; live tracking; promises like "delivered in 15 minutes".

**Numbers**: 50k orders/hour peak in a city, 5k active riders sending GPS every 3–5 s → ~1.5k location writes/s per city.

```mermaid
flowchart LR
    APP[Rider app] -->|GPS| ING[Location ingest] --> GEO[(Geo index<br/>Redis GEO / H3 cells)]
    ORD[Order service] -->|OrderReady| K[Kafka]
    K --> DISP[Dispatcher<br/>batching + scoring]
    GEO --> DISP
    DISP --> ASSIGN[Assignment + rider push]
    ASSIGN --> TRACK[Tracking for customer]
```

**Trade-offs**: batch assignment every few seconds beats greedy first-come matching; partition by city/zone so one city's peak can't hurt another; latest location only in hot store, history to cold storage.

---

## B. Multi-tenant SaaS search

**Requirements**: full-text search over each tenant's content with permission filtering; new content searchable within seconds.

```mermaid
flowchart LR
    W[Writes] --> CDC[CDC / events] --> IX[Indexer] --> ES[(Search cluster<br/>routing by tenant)]
    Q[Query] --> API[Search API] --> ES
    API --> AZ[Authz: filter / post-check]
```

**Trade-offs**: index-per-tenant doesn't scale to 100k tenants (shard overhead) → shared indices with routing by tenant id, dedicated indices for the largest tenants; permission filters as indexed ACL fields plus post-check on the result page.

---

## C. Payment ledger

**Requirements**: never lose or double-count money; auditable; reconcilable with banks.

**Design**: double-entry ledger (every transaction = balanced debit and credit entries), append-only, idempotency keys on every API, outbox for events, daily reconciliation jobs against provider statements, balances as projections.

**Trade-offs**: strong consistency within an account (serialise per account via partitioning or row locks), eventual consistency for reporting.

---

## D. Notification platform

**Requirements**: email, SMS, push, in-app; user preferences; templates; 100M notifications/day.

```mermaid
flowchart LR
    P[Producers] --> API[Notify API<br/>idempotency key] --> K[Kafka by channel]
    K --> PREF[Preferences + quiet hours + dedupe]
    PREF --> CH1[Email workers] & CH2[SMS workers] & CH3[Push workers]
    CH1 & CH2 & CH3 --> PROV[Providers with fallback]
    PROV --> ST[(Delivery status)]
```

**Trade-offs**: per-channel queues so a slow SMS provider doesn't block push; per-tenant rate limits; priority lanes for OTPs vs marketing.
