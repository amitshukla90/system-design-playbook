# 6. Authorization at scale: RBAC, ABAC and ReBAC

> Authentication tells you who someone is. Authorization is the part that's hard to get right across 50 services.

## Models

| Model | Rule shape | Example | Weakness |
|---|---|---|---|
| RBAC | user → role → permission | "Admins can delete projects" | Role explosion with per-resource roles |
| ABAC | policy over attributes | "Allow if user.dept == doc.dept and time < 18:00" | Hard to answer "who can see X?" |
| **ReBAC** | graph of relationships | "Can view if member of a group that owns the folder containing the doc" | Needs a dedicated, fast graph store |

Collaboration products (docs, issue trackers, wikis) end up with ReBAC because sharing is relational: inherited permissions through spaces, folders, teams and groups.

## Zanzibar-style architecture

```mermaid
flowchart LR
    S1[Service A] -->|check user, relation, object| AZ[Authz service]
    S2[Service B] --> AZ
    AZ --> C[(Cache)]
    AZ --> T[(Relationship tuples<br/>object#relation@subject)]
    W[Writes: share, join group] --> T
```

Tuples look like `doc:42#viewer@group:eng#member` and `folder:7#parent@doc:42`. A schema defines how relations compose (`viewer = direct viewer + editor + viewer of parent`).

## Hard problems

- **New-enemy problem**: you remove Bob from a doc, then add a secret. A stale cache must not let Bob see the secret. Zanzibar solves it with consistency tokens ("zookies"): the content write records a snapshot, and checks must be evaluated at least that fresh.
- **List filtering**: "show the 50 docs this user can see" can't be 10,000 checks. Use reverse indexes (lookup resources), pre-filter by coarse scope, then check the page.
- **Latency**: checks sit on every request. Target p99 under 10 ms with caching and denormalised group membership.

## Practical guidance

- Centralise the **decision**, distribute the **enforcement**: every service calls the same authz API and fails closed.
- Keep policy in code review (policy as code, tested like code).
- Log every deny with enough context to debug, and sample allows for audit.
- Multi-tenancy: tenant is part of every object id; cross-tenant relations are rejected at write time.

## Interview angles

- *"Why not put permissions in the JWT?"* Tokens go stale and get huge; fine for coarse roles, wrong for per-resource sharing.
- Open-source options worth naming: OpenFGA, SpiceDB, Cerbos, OPA (policy, not relationships).
