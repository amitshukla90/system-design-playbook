# 2. Reliable events: outbox, idempotency and exactly-once *effects*

> "Save to the database and publish to Kafka" is two writes. One of them will eventually fail without the other.

## The dual-write problem

```mermaid
sequenceDiagram
    participant S as Service
    participant DB as Database
    participant K as Kafka
    S->>DB: COMMIT order
    S--xK: publish OrderPlaced (network blip)
    Note over DB,K: Order exists, nobody downstream knows
```

Reversing the order is no better: the event goes out, the commit fails, and downstream acts on an order that doesn't exist.

## Transactional outbox

```mermaid
flowchart LR
    S[Service] -->|one transaction| DB[(orders + outbox)]
    DB -->|CDC: Debezium / poller| R[Relay]
    R --> K[Kafka topic]
    K --> C1[Consumer A]
    K --> C2[Consumer B]
```

```sql
BEGIN;
INSERT INTO orders (id, tenant_id, total) VALUES (:id, :tenant, :total);
INSERT INTO outbox (id, aggregate_id, type, payload, created_at)
VALUES (gen_random_uuid(), :id, 'OrderPlaced', :json, now());
COMMIT;
```

- The relay reads the outbox (CDC from the WAL/binlog is best; polling with `FOR UPDATE SKIP LOCKED` works) and publishes.
- Delivery is **at least once**. The relay can crash after publishing and before marking the row, so consumers *will* see duplicates.
- Key the Kafka message by aggregate id so events for one order stay ordered within a partition.

## Idempotent consumers

Exactly-once *delivery* across systems doesn't exist; exactly-once *effects* does. Two common patterns:

**Processed-messages table** (same transaction as the side effect):

```java
@Transactional
public void on(OrderPlaced event) {
    if (processed.insertIfAbsent(event.id()) == 0) {
        return;                       // duplicate: already applied
    }
    ledger.credit(event.customerId(), event.total());
}
```

**Natural idempotency**: make the operation itself safe to repeat (`UPSERT ... ON CONFLICT DO NOTHING`, set-state instead of increment, version checks).

## Idempotency keys for APIs

For payments and anything a client might retry:

1. Client sends `Idempotency-Key: <uuid>`.
2. Server stores `(tenant, key) → status, request hash, response` with a TTL (24 h is typical).
3. Same key + same request → return the stored response. Same key + different request → `422`.
4. A request still in flight → `409`, so two retries don't both execute.

## Retries, DLQs and poison messages

- Retry with exponential backoff and jitter; cap attempts.
- After N failures, move to a **dead-letter topic** with the error and original headers. Alert on DLQ depth, not on each failure.
- Separate *retryable* (timeouts, 5xx, lock contention) from *non-retryable* (validation, schema) errors. Retrying a bad payload forever blocks the partition.

## Interview angles

- *"Why not Kafka transactions?"* They give exactly-once within Kafka (read-process-write between topics). They don't cover your database.
- *"How do you clean up the outbox?"* Delete or partition-drop rows older than the relay's committed position; keep a short window for replays.
