# Layer 03 — Sub-Agent Pool

**Color in HLD:** green · **Position:** the centerpiece · **Spawned by:** Planner

![Sub-Agent Pool architecture](./sub-agent-pool.png)

## TL;DR

Sub-agents in Manus exist for **one reason only: to isolate context windows**. They are not characters. They are not personas. They are **goroutines in an LLM stack** — concurrent execution units whose purpose is to do work that shouldn't share a context window with the parent. Three modes (Simple / Complex / Wide Research), two communication channels (`submit_results` + shared filesystem), and one rule: every return value is schema-enforced via constrained decoding. That's the entire multi-agent protocol.

## What this layer does

The Planner emits `spawn_subagent(kind, instruction, schema, ctx?)`. This layer receives that call, picks the right execution mode, gives the sub-agent its own LLM context window and tool set, lets it run an inner ReAct loop until it emits `submit_results`, validates the output against the schema (via constrained decoding — see below), and returns the result to the parent.

Sub-agents are **ephemeral**: spawn, run, return, terminate. No state survives termination except files written to the shared filesystem in complex mode.

## The three coordination modes

### Mode 1 — Simple / Instruction-Only

```python
spawn_subagent(
    kind="simple",
    instruction="extract pricing from this product page",
    schema=PriceSchema,
    ctx=None,        # ← no parent context
    fs_share=None,   # ← no shared filesystem
)
```

The sub-agent gets the instruction and the return schema. **Nothing else.** Its LLM context window starts empty. It runs its own ReAct loop (with its own tool set), figures out the task, emits `submit_results` matching the schema, and terminates.

**Use case:** bounded, well-scoped tasks. "Summarize this URL." "Extract spec sheet for this product." "Classify these reviews by sentiment."

**Cost profile:** cheap — small context, small inference cost, fully parallelizable.

**Analog:** this is functionally identical to Claude Code's `task` tool. Peak Ji called this out explicitly.

### Mode 2 — Complex / Context-Inheriting

```python
spawn_subagent(
    kind="complex",
    instruction="continue this analysis but go deeper on item 3",
    schema=AnalysisSchema,
    ctx=parent_event_stream.snapshot(),  # ← FULL parent trajectory
    fs_share="/home/ubuntu",              # ← shared filesystem
)
```

The sub-agent gets the instruction + schema + the parent's full event stream as starting context + read/write access to `/home/ubuntu/`. It can see what the parent has done so far and can pick up where it left off.

**Use case:** deep follow-on work that needs continuity. "Continue analyzing." "Now write the report referencing all the data we've gathered."

**Cost profile:** expensive — inherits the parent's entire token history. But unlocks tasks that would be impossible with isolation alone.

**Critical detail:** the sub-agent can write to the shared FS. The parent will see those writes on its next iteration. This is **Channel B** — the side-channel for results too large to fit in a return value.

### Mode 3 — Wide Research / Parallel Fan-Out

```python
results = await asyncio.gather(*[
    spawn_subagent(
        kind="simple",
        instruction=f"deep-dive on candidate: {c}",
        schema=DeepDiveSchema,
    )
    for c in candidates[:100]  # ← 100 in parallel
])
```

The Planner fans out 100+ simple sub-agents at once. Each one is a fully-general Manus instance — not a specialist. Each takes one item from a list, does the deep work, and returns. The results aggregate into a matrix the parent can sort, filter, or summarize.

**Use case:** any "for each item in a large set, do this same task" workload. Comparing products, screening résumés, summarizing many documents.

**Cost profile:** wall-clock fast, total-cost high. Bottlenecked by API rate limits, not by architecture.

**Why this is bold:** OpenAI Deep Research and Google's Deep Research both run sequentially. Manus's Wide Research goes parallel. The architectural choice is the difference between a 5-minute task and a 50-minute task.

## Schema enforcement via constrained decoding

This is the load-bearing primitive. When a sub-agent emits `submit_results`, the output is **not** validated after the fact. Instead, the LLM's token-level logits are constrained at decode time so that **malformed JSON cannot be produced**.

How it works:

1. The Planner provides a JSONSchema for the return value.
2. The schema is compiled into a finite-state machine that tracks "what tokens would keep this output valid?"
3. At each generation step, tokens that would violate the schema have their logits set to negative infinity. The sampler physically cannot pick them.
4. The output is, by construction, parseable JSON that matches the schema. No parse errors are possible.

Compare this to validate-and-retry (the LangChain pattern):

| Pattern | Parse failures | Retries | KV-cache | Latency |
|---|---|---|---|---|
| Validate-and-retry | Possible | Yes (and unbounded without a cap) | Mutated (broken) | 2–3× normal |
| Constrained decoding | Impossible by construction | None | Preserved | 1× normal |

With 100 parallel Wide Research sub-agents, even a 1% parse-failure rate means one worker per run fails and needs recovery logic. Constrained decoding drives that rate to zero.

## Sub-agent lifecycle

```
spawn → own LLM ctx + own tools → inner ReAct loop → emit submit_results
   → constrained-decode against schema → return JSON to parent → terminate
```

Ephemeral. No state persists. The only way a sub-agent leaves a trace is by writing to the shared filesystem in complex mode.

## The two communication channels

| Channel | Mechanism | Used by |
|---|---|---|
| **A — return value** | `submit_results` JSON, schema-validated | Simple, Complex, Wide Research |
| **B — side effect** | Files written to `/home/ubuntu/` | Complex only |

There is **no third channel**. No direct agent-to-agent chat. No message bus. No RPC between sub-agents. This is the GoLang concurrency principle in an LLM: *"share memory by communicating, don't communicate by sharing memory."*

## Components

- **Mode Selector** (diamond) — routes based on the `kind` parameter.
- **Inner ReAct Loop** — each sub-agent runs a stripped-down version of the Executor's ReAct loop. Same tool dispatcher, smaller event stream (its own).
- **Submit Results** — the call that triggers schema enforcement.
- **Schema Validator** (diamond) — runs the constrained decode. Bias toward `submit_results` increases as required schema fields fill up.
- **Sub-Agent Terminator** — frees the LLM context, releases the worker.

## Open-Source Toolkit

| Tool | Role | Notes |
|---|---|---|
| **[asyncio](https://docs.python.org/3/library/asyncio.html) + Anthropic SDK** | Simplest fan-out | `await asyncio.gather(*[spawn(...) for _ in items])`. This is the entire Wide Research pattern. |
| **[LangGraph Send API](https://langchain-ai.github.io/langgraph/concepts/low_level/#send)** | Map-reduce style fan-out in a graph | If you want the Planner as a graph node. |
| **[Ray](https://docs.ray.io/)** | Distributed compute | If you want 1000+ parallel workers across machines. |
| **[Outlines](https://github.com/outlines-dev/outlines)** | Constrained decoding | The technical backbone of `submit_results` enforcement. Compiles JSONSchema → token mask. |
| **[jsonformer](https://github.com/1rgs/jsonformer)** | Simpler constrained JSON | Lighter-weight alternative to Outlines for plain JSON. |
| **Anthropic SDK `tool_use`** | Built-in constrained outputs | Anthropic's tool-use API does this for you. Often the simplest path. |
| **[CrewAI](https://github.com/joaomdmoura/crewAI)** | Multi-agent framework | **Avoid for Manus-style work** — it's built around the persona pattern Manus rejects. |
| **[AutoGen](https://github.com/microsoft/autogen)** | Microsoft multi-agent | Same caveat as CrewAI. |

**Recommended starting stack:**

```python
# pyproject.toml
dependencies = ["anthropic>=0.40", "pydantic>=2", "asyncio"]

# sub_agent.py
from anthropic import AsyncAnthropic
from pydantic import BaseModel

class SubAgentResult(BaseModel):
    payload: dict  # constrained to schema

async def spawn_subagent(
    kind: str,
    instruction: str,
    schema: dict,
    ctx: list[dict] | None = None,
    fs_share: str | None = None,
) -> dict:
    client = AsyncAnthropic()

    # Build messages
    messages = ctx if ctx else []
    messages.append({"role": "user", "content": instruction})

    # Use Anthropic's tool_use to enforce the schema — it constrained-decodes for you
    tool_def = {
        "name": "submit_results",
        "description": "Return your work matching this exact schema",
        "input_schema": schema,
    }

    resp = await client.messages.create(
        model="claude-sonnet-4-5",
        max_tokens=4096,
        tools=[tool_def],
        tool_choice={"type": "tool", "name": "submit_results"},
        messages=messages,
    )

    # The tool_use block is guaranteed schema-valid
    return resp.content[0].input


# Wide Research = fan-out
async def wide_research(items: list, instruction_template: str, schema: dict):
    return await asyncio.gather(*[
        spawn_subagent(
            kind="simple",
            instruction=instruction_template.format(item=item),
            schema=schema,
        )
        for item in items
    ])
```

That's it. 30 lines of Python and you have the Manus sub-agent protocol, including Wide Research.

## What's documented vs inferred

- **Documented:** the three coordination modes, the GoLang quote, the constrained-decoding-at-submit_results discipline, Wide Research's parallel general-purpose pattern, the "sub-agents for context isolation not personas" framing — all explicitly from Peak Ji's writing and interviews.
- **Inferred:** the exact `spawn_subagent` function signature is a reconstruction. The lifecycle states are inferred from how ephemeral sub-agents must work.

## Cross-references

- The Planner ([Layer 02](../02-planner-agent/)) is what spawns sub-agents.
- Sub-agents share the Tool Execution Layer ([Layer 06](../06-tool-execution-layer/)) with the Executor.
- Constrained decoding background is explained in [Layer 08 — Context Engineering](../08-context-engineering/).
- All sub-agent LLM calls go through the [Model Router](../07-model-router/).

## References

1. Lance Martin × Peak Ji — *[Webinar notes on Manus](https://rlancemartin.github.io/2025/10/15/manus/)* — multi-agent section
2. Manus blog — *[Wide Research announcement](https://manus.im/blog/manus-wide-research-solve-context-problem)*
3. VentureBeat — *[Wide Research coverage](https://venturebeat.com/ai/youve-heard-of-ai-deep-research-tools-now-manus-is-launching-wide-research-that-spins-up-100-agents-to-scour-the-web-for-you)*
4. Peak Ji, *Context Engineering for AI Agents* — section quoting the GoLang principle
