# 8. Running AI agents in production

> An agent is a loop: the model picks a tool, you run it, you feed the result back, repeat. Production is everything around that loop.

## Architecture

```mermaid
flowchart LR
    T[Trigger: user, event, schedule] --> Q[Durable queue]
    Q --> W[Agent workers<br/>stateless]
    W --> ST[(Run state store<br/>steps, messages, checkpoints)]
    W --> GW[LLM gateway<br/>budgets, routing]
    W --> TOOLS[Tool executor<br/>sandboxed, permissioned]
    TOOLS --> APIs[Internal APIs]
    W --> HITL[Human approval<br/>for risky actions]
    W --> OBS[Tracing + evals]
```

## Principles

1. **Runs are durable workflows**, not request handlers. A run may take minutes or hours, wait for a human, or survive a deploy. Checkpoint after every step (Temporal, Step Functions, or a state table + queue).
2. **Tools are APIs with contracts**: typed inputs, validation, timeouts, idempotency keys. The agent proposes; the executor enforces.
3. **Least privilege**: the agent acts *as* the user (or a scoped service identity) with only the permissions the task needs. Tools check authorization themselves; the prompt is not a security boundary.
4. **Budgets per run**: max steps, max tokens, max wall time, max spend. Kill runs that exceed them.
5. **Human in the loop** for irreversible or external actions (sending, paying, deleting): pause the run, ask, resume.
6. **Treat tool output as untrusted**: web pages and documents can contain injected instructions. Keep instructions and data separate, and gate sensitive tools behind approvals.

## Scaling

- Workers are stateless and scale on queue depth; the bottleneck is usually LLM rate limits, so concurrency is set by provider quota, not CPU.
- Use a gateway for fair sharing between tenants and fallback between providers ([chapter 9](09-llm-gateway.md)).
- Parallelise independent sub-tasks (fan-out/fan-in), but cap fan-out per run.
- Cache deterministic tool calls and retrieval results within a run.

## Observability and quality

- Trace every run: each model call, tool call, inputs, outputs, tokens, latency, cost (OpenTelemetry GenAI conventions).
- Track task success rate, steps per task, cost per task, human-override rate.
- Replay failed runs from their checkpoints against new prompts or models: that's your regression suite.

## Interview angles

- *"An agent loops forever."* Step and spend budgets, loop detection on repeated tool calls with the same args, and a final "give up and report" path.
- *"How do you roll out a new model?"* Shadow runs on a sample, compare success and cost on the eval set, then a percentage rollout via the gateway route.
