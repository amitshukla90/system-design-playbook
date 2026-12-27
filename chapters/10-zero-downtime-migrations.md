# 10. Zero-downtime migrations

> Every schema change, data move and system replacement can be done without downtime. It just takes more, smaller steps.

## Expand → migrate → contract

```mermaid
flowchart LR
    E[Expand<br/>add new column/table,<br/>nullable, no reads] --> D[Dual write<br/>app writes old + new]
    D --> B[Backfill<br/>batched, throttled]
    B --> V[Verify<br/>compare old vs new]
    V --> R[Switch reads<br/>behind a flag]
    R --> C[Contract<br/>stop old writes, drop old]
```

Each step is a separate deploy and can be rolled back on its own. The application must work with both shapes at every point.

## Rules for schema changes

- Never rename in place: add new, migrate, drop old.
- Add columns as nullable or with a constant default (cheap in modern Postgres/MySQL); avoid table rewrites on big tables.
- Build indexes concurrently (`CREATE INDEX CONCURRENTLY`); use online schema-change tools (gh-ost, pt-osc) on MySQL.
- Backfills run in small batches with sleeps, keyed by primary key range, resumable, and watched against replica lag.

## Replacing a system (strangler fig)

1. Put a facade/router in front of the old system.
2. Build the new system for one slice of functionality or one cohort of tenants.
3. **Shadow traffic**: send copies to the new system, compare responses, don't serve them.
4. Shift traffic gradually with a flag, per tenant; keep rollback one flag flip away.
5. Retire the old path when traffic is zero and the rollback window passes.

## Data store migrations (e.g. self-managed → cloud)

- Snapshot + CDC to keep the target in sync; measure lag.
- Dual-read verification on a sample before cutover.
- Cut over per tenant or per shard, not big bang. Short write freeze per unit, not for everyone.

## Interview angles

- *"Kafka consumers and a new event schema?"* Schema registry with compatibility rules; producers add optional fields; consumers ignore unknown ones; breaking changes go to a new topic.
- *"How do you know it worked?"* Row counts and checksums per partition, sampled deep comparisons, and business metrics unchanged after each step.
