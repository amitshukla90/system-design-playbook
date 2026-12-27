# System Design Playbook

Field notes on designing large backend and AI platforms, from 14 years of building them: multi-tenant SaaS, high-throughput APIs, event-driven systems, payments and, more recently, LLM and agent infrastructure.

Each chapter is short and practical: the problem, a diagram, the decisions that actually matter, failure modes, and the questions that come up in design reviews and staff-level interviews.

## Chapters

| # | Topic | You'll learn |
|---|---|---|
| 1 | [Multi-tenancy at scale](chapters/01-multi-tenancy.md) | Shared vs schema vs dedicated, routing, fleet migrations, moving tenants |
| 2 | [Outbox and idempotency](chapters/02-outbox-and-idempotency.md) | Dual writes, transactional outbox, idempotent consumers, idempotency keys, DLQs |
| 3 | [Caching](chapters/03-caching.md) | Cache layers, patterns, stampedes, hot keys, tenant-safe keys |
| 4 | [Rate limiting and quotas](chapters/04-rate-limiting.md) | Token buckets in Redis/Lua, where to enforce, quotas vs limits |
| 5 | [Event sourcing and CQRS](chapters/05-event-sourcing-cqrs.md) | When it pays, when it hurts, versioning, projections |
| 6 | [Authorization: RBAC, ABAC, ReBAC](chapters/06-authorization.md) | Zanzibar-style design, new-enemy problem, list filtering |
| 7 | [RAG pipelines in production](chapters/07-rag-pipelines.md) | Chunking, hybrid search, re-ranking, permissions, evals |
| 8 | [Running AI agents in production](chapters/08-scaling-ai-agents.md) | Durable runs, tools, budgets, human approval, tracing |
| 9 | [Designing an LLM gateway](chapters/09-llm-gateway.md) | Routing, fallback, budgets, caching, cost tracking |
| 10 | [Zero-downtime migrations](chapters/10-zero-downtime-migrations.md) | Expand/contract, backfills, strangler fig, CDC cutovers |
| 11 | [Case studies](chapters/11-case-studies.md) | Delivery dispatch, SaaS search, payment ledger, notifications |

Also: an [ADR template](adr/0000-template.md) and a [worked example](adr/0001-pool-per-server-routing.md).

## How to use it

- **Preparing for a design interview**: pick a case study, set a 35-minute timer, talk through requirements → numbers → high-level design → deep dive → trade-offs. Then compare with the chapter.
- **Preparing a design review**: use the "decisions that matter" and "interview angles" sections as a checklist of questions reviewers will ask.
- **Teaching**: every diagram is Mermaid, so it renders on GitHub and can be pasted into docs.

## Companion code

- [tenant-router](https://github.com/amitshukla90/tenant-router): multi-tenant connection routing for Java / Spring Boot (chapter 1).
- [llm-gateway](https://github.com/amitshukla90/llm-gateway): multi-tenant LLM gateway in plain Java 21 (chapters 4, 8, 9).

## Contributing

Corrections, war stories and new chapters are welcome. Open an issue to discuss a topic first; keep chapters practical, vendor-neutral and under ~10 minutes to read.

## License

MIT, see [LICENSE](LICENSE). Content reflects personal experience and public knowledge; it contains nothing proprietary to any employer.
