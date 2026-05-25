# Layer 02 — Planner Agent

**Color in HLD:** purple · **Position:** between ingress and the sub-agent pool · **Visibility:** hidden from the user

![Planner Agent architecture](./planner-agent.png)

## TL;DR

The Planner is the system's task-decomposer. It reads the user's task from the event stream, breaks it into typed `PlanStep`s, classifies each step's complexity, **defines a JSONSchema for each step's expected output**, and spawns sub-agents to execute them. The Planner never talks to the user directly — it lives behind the Executor. The output-schema-definition step is what separates Manus's multi-agent protocol from looser "swarm" approaches.

## What this layer does

A user task is unstructured natural language: *"compare the top 10 noise-cancelling headphones under $400, then write me a buying guide."*

The Planner turns that into something like:

```json
{
  "kind": "Plan",
  "steps": [
    {
      "id": 1,
      "goal": "find candidate headphones",
      "complexity": "simple",
      "return_schema": {
        "type": "object",
        "properties": {
          "candidates": {
            "type": "array",
            "items": {"type": "object", "properties": {
              "name": {"type": "string"},
              "price_usd": {"type": "number"},
              "source_url": {"type": "string"}
            }, "required": ["name", "price_usd", "source_url"]}
          }
        }
      },
      "spawn_kind": "simple"
    },
    {
      "id": 2,
      "goal": "for each candidate, extract full spec sheet",
      "complexity": "simple",
      "return_schema": { /* spec schema */ },
      "spawn_kind": "wide_research",
      "parallelism": 10
    },
    {
      "id": 3,
      "goal": "synthesize buying guide referencing artifacts from step 2",
      "complexity": "complex",
      "return_schema": { /* guide schema */ },
      "spawn_kind": "complex"
    }
  ]
}
```

This Plan event is appended to the event stream. Then the Spawn Controller iterates through the steps and dispatches them.

## Components

### Task Decomposer

Takes the user's task plus any prior context and produces a `PlanStep[]`. This is an LLM call — the model is shown the task and asked to produce a structured plan. The output is itself constrained-decoded against a `Plan` schema, so the result is always parseable.

### Complexity Classifier (diamond)

For each step, decide: **simple** (bounded, no parent context needed) or **complex** (needs the parent's trajectory or shared FS). This is sometimes part of the same LLM call as the decomposer; sometimes a separate pass.

### Schema Definer

The most underappreciated component. For each step, the Planner writes a **JSONSchema** describing what the sub-agent must return. This isn't optional — every spawned sub-agent has a return schema. The schema is used downstream for constrained decoding (see [Layer 03](../03-sub-agent-pool/#schema-enforcement-via-constrained-decoding)).

### Spawn Controller

Iterates the plan. For each step, calls `spawn_subagent(kind, instruction, schema, ctx?)` into the sub-agent pool.

### Result Aggregator

When sub-agents return with schema-validated JSON, the aggregator merges those results back into the parent's event stream as new `Plan` or `Knowledge` events that the Executor can consume.

## Why the Planner is a separate agent

In the earliest version of Manus, there was no separate Planner — the Executor itself rewrote a `todo.md` file each turn, and that was the "plan." Peak Ji has said publicly that about **one third of all tokens** were being spent on rewriting that todo. That's a lot of inference paid to maintain plan state.

Splitting the Planner out as a dedicated agent does two things:

1. **Reduces token spend in the main loop.** The Planner runs less often than the Executor (once per major task boundary, vs. once per ReAct iteration). Each Planner invocation is more expensive but happens rarely.
2. **Specializes context.** The Planner sees the high-level task and decomposition concerns. The Executor sees per-iteration tool-call concerns. Two different LLM contexts can be tuned for two different jobs.

## Data flows

```
Event Stream (read)
        │
        ▼
Task Decomposer ──→ Complexity Classifier ──→ Schema Definer ──→ Spawn Controller
                                                                       │
                                                                       ▼
                                                              [Sub-Agent Pool]
                                                                       │
                                                                       ▼
                                                            Result Aggregator
                                                                       │
                                                                       ▼
                                                       Event Stream (write Plan event)
```

## Key design decisions

- **The Planner is hidden from the user.** The user only ever sees the Executor. The Planner's outputs are internal infrastructure events.
- **The Planner defines schemas, not the sub-agents.** This is a contract: the *caller* specifies the shape of the return value. Sub-agents have no say in what they return — they must conform.
- **The Planner runs on a powerful model.** Decomposition is a high-leverage step. Even though it's expensive, it's worth using Claude Sonnet or Opus for it.
- **The Planner is stateless across sessions.** It re-derives the plan from the event stream each invocation. No separate "plan store."

## Open-Source Toolkit

| Tool | Role | Notes |
|---|---|---|
| **[DSPy](https://github.com/stanfordnlp/dspy)** | Programmatic prompt + module composition | Lets you express decomposition as a typed function rather than a long prompt. Great fit for the Planner. |
| **[Outlines](https://github.com/outlines-dev/outlines)** | Constrained decoding (Python) | Use to force the Planner's output to match the `Plan` schema. Compiles JSONSchema → FSM → token mask. |
| **[Instructor](https://github.com/jxnl/instructor)** | Pydantic + LLM structured outputs | Lighter than Outlines. Wraps OpenAI/Anthropic SDK to return Pydantic models. |
| **[LangGraph](https://github.com/langchain-ai/langgraph)** | Graph-based agent orchestration | If you want the Planner as a node in a larger graph. The `Send` API is good for fan-out to sub-agents. |
| **[pydantic-ai](https://ai.pydantic.dev/)** | Type-safe LLM tool-use | Pydantic-native alternative to Instructor. Modern, well-maintained. |
| **[guidance](https://github.com/guidance-ai/guidance)** | Templated/structured generation | Older alternative for constrained generation. Useful if you need fine control. |
| **Anthropic SDK tool-use** | Native structured outputs | Anthropic's `tool_use` API does constrained decoding internally. Often enough — you don't need a separate library. |

**Recommended starting stack:**

```python
# Using pydantic-ai (modern, simple)
from pydantic_ai import Agent
from pydantic import BaseModel

class PlanStep(BaseModel):
    id: int
    goal: str
    complexity: Literal["simple", "complex"]
    return_schema: dict  # JSONSchema as dict
    spawn_kind: Literal["simple", "complex", "wide_research"]

class Plan(BaseModel):
    steps: list[PlanStep]

planner = Agent(
    model="claude-sonnet-4-5",
    result_type=Plan,
    system_prompt="You are the Manus planner. Decompose user tasks into typed steps..."
)

result = await planner.run(user_task, message_history=event_stream_as_messages)
plan = result.data  # guaranteed to be a valid Plan
```

## What's documented vs inferred

- **Documented:** the three-agent split (Planner / Knowledge Manager / Executor), the existence of typed PlanSteps with schemas, the function-call style of `spawn_subagent`, Peak's "one third of tokens on todo rewrites" anecdote — all from the Lance Martin × Peak Ji interview.
- **Inferred:** the exact JSON shape of `Plan` events and the precise complexity classifier logic. Both are educated guesses based on standard structured-output patterns.

## Cross-references

- The Planner's output goes into [Layer 03 — Sub-Agent Pool](../03-sub-agent-pool/).
- The Planner reads from [Layer 00 — Event Stream](../00-event-stream/).
- Constrained decoding (how the schema is enforced) is detailed in [Layer 03](../03-sub-agent-pool/#schema-enforcement-via-constrained-decoding) and [Layer 08](../08-context-engineering/).

## References

1. Lance Martin × Peak Ji webinar — *[Notes on Manus](https://rlancemartin.github.io/2025/10/15/manus/)* — section on multi-agent split
2. Peak Ji, *Context Engineering for AI Agents* — anecdote about todo.md rewriting consuming 1/3 of tokens
