# 7. RAG pipelines in production

> Retrieval-augmented generation is a search problem first and a model problem second.

## Architecture

```mermaid
flowchart TB
    subgraph Ingest
        SRC[Sources: docs, tickets, wikis] --> PARSE[Parse + clean]
        PARSE --> CHUNK[Chunk<br/>structure-aware]
        CHUNK --> EMB[Embed]
        EMB --> IDX[(Vector + keyword index<br/>with tenant and ACL metadata)]
    end
    subgraph Query
        Q[User question] --> REW[Rewrite / expand]
        REW --> HYB[Hybrid search<br/>BM25 + vectors]
        HYB --> FILT[Filter by tenant + permissions]
        FILT --> RR[Re-rank]
        RR --> CTX[Assemble context<br/>with citations]
        CTX --> LLM[LLM via gateway]
        LLM --> A[Answer + sources]
    end
    IDX --> HYB
```

## Decisions that move quality the most

1. **Chunking**: split on document structure (headings, sections, code blocks), not fixed character counts. Keep titles and breadcrumbs in each chunk. 300–800 tokens with small overlap is a sane start; measure.
2. **Hybrid retrieval**: keyword search catches exact identifiers (error codes, ticket ids) that embeddings miss. Fuse with reciprocal rank fusion.
3. **Re-ranking**: a cross-encoder over the top 50–100 candidates is usually the single biggest quality gain.
4. **Permissions at retrieval time**: filter by tenant and ACL *in the index query*. Never retrieve then filter in the prompt; never rely on the model to withhold.
5. **Citations**: return source ids with every chunk and require the answer to cite them. Makes answers checkable and hallucinations visible.

## Freshness and scale

- Ingest via change events (webhooks, CDC), not nightly full rebuilds. Track a per-document version; re-embed only changed chunks.
- Deletions and permission changes must propagate fast (minutes): they're security events.
- Embedding model upgrades mean re-indexing everything: version the index and dual-write during migration.

## Evaluation

- Build a **golden set**: real questions with expected source documents and reference answers.
- Measure retrieval separately (recall@k, MRR) from generation (faithfulness to context, answer correctness).
- LLM-as-judge is useful for scale; calibrate it against human labels.
- Run evals in CI on every chunking, prompt or model change.

## Interview angles

- *"Answers are wrong. Where do you look?"* First check whether the right chunk was retrieved at all. Most failures are retrieval failures.
- *"Cost?"* Cache embeddings, cache answers for repeated questions (tenant-scoped), route simple questions to smaller models.
