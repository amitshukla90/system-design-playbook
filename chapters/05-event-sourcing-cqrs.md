# 5. Event sourcing and CQRS: when it pays, when it hurts

## The idea

Store **what happened** (`FundsDeposited`, `FundsWithdrawn`) instead of **current state** (`balance = 70`). State is a fold over events. Reads use separate projections built for each query (CQRS).

```mermaid
flowchart LR
    CMD[Command] --> AGG[Aggregate<br/>validates]
    AGG -->|append| ES[(Event store)]
    ES --> P1[Projection: balances]
    ES --> P2[Projection: statements]
    ES --> P3[Search index]
    Q[Queries] --> P1
    Q --> P2
```

## When it pays

- Audit is a requirement, not a nice-to-have (payments, ledgers, healthcare, compliance).
- You need to answer "what did we believe at time T?"
- Many different read models over the same facts.
- The domain is naturally a sequence of events (orders, workflows, bookings).

## When it hurts

- CRUD domains with little behaviour: you've built a database inside a database.
- Teams new to it: event schema versioning, projection rebuilds and eventual consistency all land at once.
- Ad-hoc reporting: needs another projection or a warehouse.

## Practicalities

- **Optimistic concurrency**: append with `expectedVersion`; reject if another writer got there first.
- **Snapshots** every N events to keep aggregate loads fast.
- **Versioning**: events are immutable. Add fields with defaults, write upcasters for old shapes, never rename in place.
- **Projections** are disposable: rebuild them from the log. Track their position so they resume after a crash.
- **Read-your-writes**: return the new version from the command; the UI waits until the projection reaches it, or reads from the aggregate.

## Interview angles

- *"GDPR delete with immutable events?"* Crypto-shredding: encrypt personal fields with a per-subject key; delete the key.
- *"Is CQRS without event sourcing OK?"* Yes, and more common: one write model, read replicas or denormalised read tables fed by CDC.
