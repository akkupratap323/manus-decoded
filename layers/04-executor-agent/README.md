# Layer 04 — Executor Agent

**Color in HLD:** cyan · **Position:** the only user-facing agent · **Drives:** the main ReAct loop

![Executor Agent architecture](./executor-agent.png)

## TL;DR

The Executor is the agent the user actually talks to. It runs the main ReAct loop — one tool call per iteration, roughly 50 iterations per task, with a 100:1 input-to-output token ratio. Every iteration assembles a prompt from the event stream, runs constrained-logit inference, parses a single tool call, dispatches it to the sandbox, compacts the observation, and appends to the stream. The interesting machinery is in **how the prompt is assembled** to maximize KV-cache hits.

## What this layer does

The Executor is the ReAct loop. In pseudo-code:

```python
async def executor_loop(session_id):
    while True:
        # 1. Assemble prompt deterministically from event stream
        prompt = assemble_prompt(event_stream.read_all())

        # 2. Check KV-cache state (Anthropic prompt-cache or similar)
        cache_state = check_kv_cache(prompt)  # HIT or MISS

        # 3. Inference with logit masking on allowed tools
        tool_call = await llm.generate(
            prompt=prompt,
            logit_processor=mask_disallowed_tools(state_machine),
            cache_control={"type": "ephemeral"},  # for Anthropic
        )

        # 4. Single tool call per iteration
        if tool_call.name == "message_notify_user":
            return tool_call.input.text  # ← task complete
        if tool_call.name == "message_ask_user":
            return await block_until_user_replies()

        # 5. Dispatch to sandbox
        observation_full = await tool_dispatcher.execute(tool_call)

        # 6. Restorable compression
        observation_compact = compact(observation_full)  # spill big stuff to FS

        # 7. Append to event stream
        event_stream.append(Action(tool=tool_call.name, input=tool_call.input))
        event_stream.append(Observation(tool=tool_call.name, result=observation_compact))

        # 8. Loop back
```

That's the entire loop. The cleverness is in `assemble_prompt`, `mask_disallowed_tools`, and `compact`. The rest is plumbing.

## Components

### Prompt Assembler

Reads the event stream and renders each event into the prompt. The structure of the assembled prompt:

```
[SYSTEM PROMPT, static, exactly the same every iteration]
[TOOL DEFINITIONS, static, exactly the same every iteration]

[EVENT 0: rendered]
[EVENT 1: rendered]
[EVENT 2: rendered]
...
[EVENT N-1: rendered]   ← most recent observation

[todo.md content]       ← recited at the END
```

Two critical disciplines:

1. **The first two blocks must be bit-identical across iterations.** Any change (a timestamp, a reordered JSON key, a tool added or removed) shifts every byte after it and kills the KV-cache.

2. **`todo.md` goes at the very end.** This is deliberate — it shoves the global plan into the model's recent attention span, fighting "lost-in-the-middle." It's also at the end because it changes most often, so only the last few hundred bytes of the prompt are uncached on each turn.

### KV-Cache Lookup (diamond)

Not a literal lookup the agent performs — the LLM provider does this transparently. But the Executor's job is to make sure the prompt is *cacheable*. The lookup either:

- **HIT** → cached prefix loaded, only the tail re-prefilled, $0.30/Mtok on the cached portion.
- **MISS** → full re-prefill, $3.00/Mtok, 10× cost.

Manus's documented obsession with the KV-cache hit rate ("the single most important metric for a production-stage AI agent" — Peak Ji) is what justifies every other piece of discipline in this layer.

### LLM Inference (masked logits)

Standard LLM call with one twist: the logits are post-processed by a **state machine** that masks tokens which would emit currently-disallowed tools. Why mask instead of remove? Because removing a tool means deleting its definition from the prompt prefix, which invalidates the cache.

State examples:
- "User has been asked a question, so only `message_*` and `idle` are allowed"
- "Browser is in a navigation, so only `browser_view` and `browser_wait` are allowed"
- "Default state, all tools allowed"

### Tool Call Parser

The model emits exactly one tool call per iteration. The parser extracts `{name, input}` and routes to the dispatcher. This is the most boring component but it's also the only one that returns deterministically — there's a strict invariant that exactly one tool call comes back per turn.

### Observation Compactor

When a tool returns a large result (a 200KB DOM snapshot, a 50MB JSON), the compactor:

1. Writes the full result to `/home/ubuntu/scratch/obs_N.json`.
2. Builds a compact representation: `{summary: first_n_lines(40), ref: file_path, url: source_url, bytes_dropped: N}`.
3. Only the compact form is appended to the event stream.

This is "restorable compression." If the agent later needs the full content, it can `file_read` the spill. The compact form keeps the event stream small, which keeps the prompt small, which keeps inference cheap.

### Event Appender

Appends `Action` and `Observation` events. Stable JSON key order, no timestamps in the rendered events, no mutation of prior events. This is the discipline that keeps the KV-cache prefix bit-stable.

### Completion Check (diamond)

After each iteration, check: did the model emit `message_notify_user(complete=true)` or `idle`? If yes, terminate. If no, loop.

## Why one tool call per iteration

This is a discipline choice. The alternative is "let the model emit a batch of tool calls and execute them in parallel" — which is what Anthropic's tool-use API natively supports. Manus rejects that.

Reasons:

1. **The model can't react to observations it hasn't seen yet.** Batching makes the agent commit to a multi-step plan before knowing if step 1 succeeded.
2. **Observation-driven control flow.** With one tool call per turn, the model sees the result before choosing the next action. This is the "Re" in ReAct — Reason, then Act, repeat.
3. **Cache discipline.** Each turn appends a small, deterministic delta to the prompt. Batched parallel tools would produce a less predictable prompt structure.

## Open-Source Toolkit

| Tool | Role | Notes |
|---|---|---|
| **Anthropic SDK** | The inference client itself | `anthropic.AsyncAnthropic` with `cache_control={"type": "ephemeral"}` for prompt caching. |
| **OpenAI SDK** | If using GPT models | Also supports prompt caching (`prompt_cache_key` parameter). |
| **[smolagents](https://github.com/huggingface/smolagents)** (HuggingFace) | Minimal ReAct loop | If you want a reference implementation of "one tool call per iteration." |
| **[pydantic-ai](https://ai.pydantic.dev/)** | Type-safe agent loop | Modern Python agent library, much cleaner than LangChain. |
| **[vLLM](https://docs.vllm.ai/)** | Self-hosted inference with prompt cache | If you're running open-source models. Has `--enable-prefix-caching`. |
| **[SGLang](https://github.com/sgl-project/sglang)** | Better KV-cache than vLLM | Built specifically for agentic workloads. RadixAttention is the key feature. |
| **[Outlines](https://github.com/outlines-dev/outlines)** | Logit masking for tools | Compile your tool-state machine into a logit processor. |
| **[LangChain](https://github.com/langchain-ai/langchain)** | Don't use it for this | Heavy abstraction, poor cache discipline. Listed only to warn you off. |

**Recommended starting stack:**

```python
# pyproject.toml
dependencies = ["anthropic>=0.40", "pydantic>=2"]

# executor.py
from anthropic import AsyncAnthropic
import json

SYSTEM_PROMPT_STATIC = """You are Manus's executor. Follow ReAct loop discipline..."""
TOOL_DEFS = [...]  # list of tool definitions, ORDER STABLE

async def executor_loop(event_stream, tool_dispatcher):
    client = AsyncAnthropic()
    while True:
        events = event_stream.read_all()
        messages = render_events_to_messages(events)
        todo_md = read_todo_md()

        # Recite todo.md at the end of the LATEST message (not in system)
        # so the static prefix stays cacheable.
        messages[-1]["content"] += f"\n\n<todo>{todo_md}</todo>"

        resp = await client.messages.create(
            model="claude-sonnet-4-5",
            max_tokens=4096,
            system=[{
                "type": "text",
                "text": SYSTEM_PROMPT_STATIC,
                "cache_control": {"type": "ephemeral"},  # ← cache the static prefix
            }],
            tools=[{**t, "cache_control": {"type": "ephemeral"}} for t in TOOL_DEFS],
            messages=messages,
        )

        # Single tool_use block expected
        tool_use = next(b for b in resp.content if b.type == "tool_use")

        if tool_use.name == "message_notify_user":
            return tool_use.input["text"]  # task complete

        # Dispatch and observe
        observation_full = await tool_dispatcher.execute(tool_use.name, tool_use.input)
        observation_compact = compact(observation_full)

        # Append both events
        event_stream.append({"kind": "Action", "tool": tool_use.name, "input": tool_use.input})
        event_stream.append({"kind": "Observation", "tool": tool_use.name, "result": observation_compact})
```

The `cache_control` markers on the system prompt and tools are what unlock the 10× cost saving. Anthropic caches up to those marker points.

## What's documented vs inferred

- **Documented:** the ReAct loop with one tool call per iteration, ~50 iterations per task, 100:1 token ratio, KV-cache as the #1 metric, masking-vs-removing tools, restorable compression, todo.md recitation — all explicit in Peak Ji's Context Engineering blog post.
- **Inferred:** the exact rendering function for events and the precise structure of "state machine for tool masking" — these are reconstructions following standard practice.

## Cross-references

- The Executor reads from and writes to [Layer 00 — Event Stream](../00-event-stream/).
- All tool dispatch goes through [Layer 06 — Tool Execution Layer](../06-tool-execution-layer/).
- Every inference call passes through [Layer 07 — Model Router](../07-model-router/).
- The KV-cache discipline is detailed in [Layer 08 — Context Engineering](../08-context-engineering/).

## References

1. Peak Ji, *[Context Engineering for AI Agents](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)* — main reference, this layer is essentially documented in that blog post
2. Leaked `manus_20250310` system prompt — the `<agent_loop>` block
3. Anthropic — [Prompt caching docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
