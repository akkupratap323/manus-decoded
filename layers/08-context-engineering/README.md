# Layer 08 — Context Engineering Principles

**Color in HLD:** red border (warning/important) · **Position:** cross-cutting — these are the rules the other layers obey

![Context Engineering Principles](./context-engineering.png)

## TL;DR

Context engineering is the set of rules Manus's team derived after five rewrites of the framework (their term for the process: **Stochastic Graduate Descent**). Every other layer's design is a consequence of these rules. If you internalize this layer, the rest of the architecture becomes inevitable. Eight principles, all about preserving KV-cache hit rate, preventing model drift, and turning the filesystem into externalized memory.

## What this layer is

This isn't an executable layer — there's no code to write here. These are **invariants** that the layers below it must maintain. Think of them as the type system of the architecture: violate one and the system silently degrades.

## The eight principles, with mechanics

### 1. Maximize KV-cache hit rate (the 10× rule)

Cached Claude Sonnet tokens cost $0.30/Mtok. Uncached cost $3.00/Mtok. That's a **10× cost gap**. In a 50-iteration task with 100:1 prefill:output, this is the difference between $1 and $10 per task.

The cache hits when the **prompt prefix is bit-identical** to a previous request within the cache TTL (5 minutes for Anthropic by default). Bit-identical means *every byte*. One character off — and the rest of the prompt has to be re-prefilled at full cost.

What kills the cache:

- Timestamps with high precision in the system prompt
- Reordering of JSON keys by your serializer
- Adding or removing tools mid-task (changes the tool block, shifts everything after it)
- Mutating prior observations (rewriting history)
- Switching model endpoints (different providers don't share caches)

Manus's whole event-stream-driven architecture is in service of this rule.

### 2. Append-only context, stable JSON keys

Corollary of #1. **The event stream is append-only by religious discipline.** If you need to "correct" a previous event, append a new one that supersedes it — don't edit history.

JSON serialization must use stable key ordering. In Python: `json.dumps(obj, sort_keys=True)` or use Pydantic v2 with `model_dump_json()` which sorts by field declaration order. Different serializers produce different orderings — pick one and stick with it.

### 3. Mask tools, don't remove them

When the agent enters a state where some tools shouldn't be used (e.g., the user has just been asked a question and only `message_*` and `idle` are valid), the naive move is to remove the irrelevant tool definitions from the prompt. **Don't.** That changes the tool block, shifts the cache prefix, and costs 10×.

Instead, **mask the logits**. At decode time, set the logits of any token that would emit a disallowed tool name to negative infinity. The tool definitions remain in the prompt (cached), but the model can't pick them. This is why all tool names have prefixes (`browser_*`, `shell_*`) — the masking rule is just "block all tokens that start with `shell_`" in the relevant state.

### 4. Use the filesystem as externalized memory

The agent's context window is finite (200k for Claude Sonnet, more for Gemini, but always finite). Tasks that take 50 iterations easily exceed it.

The fix: spill to disk. When a tool returns a large observation, write the full content to `/home/ubuntu/scratch/`, keep a `{summary, ref: path, url: source}` triple in the event stream. The agent can re-read the file later if it needs the full content.

This makes the filesystem an **unbounded extension of the context window**. Retrieval is via `glob` and `grep` — exact, fast, cacheable.

No vectorstore. No embeddings. Just files.

### 5. Recite goals — rewrite todo.md every turn

LLM attention isn't uniform across the context. Tokens near the beginning (the system prompt) and near the end (recent observations) get more attention than tokens in the middle. This is the "lost-in-the-middle" effect.

The agent's *current goal* is often determined many iterations ago — it's "in the middle" by iteration 30. To prevent drift, Manus rewrites `todo.md` every iteration with the current plan + status, and **appends it to the end of the prompt**. The model sees the goal in its high-attention zone every turn.

This isn't a memory trick — it's an attention trick.

### 6. Keep errors in context — no clean retries

When a tool call fails, the standard pattern is to suppress the error, try a clean retry, and only surface success. Manus does the opposite: failed actions, stack traces, and error observations all go into the event stream unchanged.

Quote (Peak Ji): *"Erasing failure removes evidence. Without evidence, the model can't adapt."*

The model sees the failure on its next turn, updates its implicit beliefs about which approaches work, and tries something different. The stack trace itself becomes a prior. This is one of the clearest behavioral signals of an "agentic" system vs. a "scripted retry" system.

### 7. Don't get few-shotted by your own history

A subtle failure mode: if the event stream contains 20 similar `{Action, Observation}` pairs, the model will tend to produce action #21 in the same pattern — even if a different action would be better at this point. The history *acts like a few-shot prompt*, biasing the model toward continuing the pattern.

Mitigation: **inject small amounts of structured variation** into action and observation formatting. Different field orderings, slightly different summary lengths, occasional inclusion of metadata that doesn't strictly matter. Enough to break the pattern-matching but not enough to look noisy.

### 8. Datasources via Python import, not tools

If you expose every datasource API as a separately-defined function-call tool, the tool block balloons. With 20 datasources, you have 20 extra tool definitions in the prompt — bloating the cache prefix and giving the model more options to confuse.

Manus's approach: expose the datasource as a Python module that the agent imports inside a `shell_exec("python -c '...')`. The function-calling tool list stays small. Datasource discovery is via `pip list | grep manus_` or similar. The agent learns the available datasources from a `Datasource` event written to the stream.

## "Stochastic Graduate Descent"

Peak Ji's term for the process of arriving at these rules. The Manus framework has been **rebuilt from scratch 5 times** (publicly stated count as of October 2025). Each rewrite was driven by empirical observation of failure modes in production — not theory. The principles above are the residue.

It's a fitting name. There's no closed-form derivation here. You discover these rules by running thousands of agent traces, watching failures, and iterating on the architecture until the failures stop. The discovery process is gradient-descent-like, but the gradients are noisy human judgments.

## Open-Source Toolkit

These principles aren't a layer to build — they're a discipline to follow. But these libraries enforce or support them:

| Tool | Principle supported | Notes |
|---|---|---|
| **Anthropic prompt-cache** | #1 (KV-cache) | The provider does the caching; you just shape the prompt right. Use `cache_control` markers. |
| **[OpenAI prompt caching](https://platform.openai.com/docs/guides/prompt-caching)** | #1 | Available on GPT-4o-mini and newer. Less mature than Anthropic's. |
| **[vLLM `--enable-prefix-caching`](https://docs.vllm.ai/en/latest/automatic_prefix_caching/apc.html)** | #1 (self-hosted) | If you're running open models. |
| **[SGLang RadixAttention](https://arxiv.org/abs/2312.07104)** | #1 (self-hosted, better) | Designed for agent workloads. Significantly better than vLLM's prefix cache for branching contexts. |
| **[Outlines](https://github.com/outlines-dev/outlines)** | #3 (tool masking via logits) | Compile your tool-state machine into a logit processor. |
| **[Pydantic v2](https://docs.pydantic.dev/)** | #2 (stable serialization) | Use `model_dump_json()` for deterministic ordering. |
| **[ripgrep](https://github.com/BurntSushi/ripgrep)** + **[fd](https://github.com/sharkdp/fd)** | #4 (FS-as-memory) | Fast grep and glob. The retrieval primitives. |
| **[DuckDB](https://duckdb.org/)** | #4 (FS-as-memory, structured) | If your "files" are JSONL/CSV and you want SQL over them. |
| **[Helicone](https://helicone.ai/)** / **[LangSmith](https://www.langchain.com/langsmith)** | observability of #1 | Track your cache hit rate over time. If you can't measure it, you can't optimize it. |

## A KV-cache-hit-rate dashboard you should build

If you take *one* operational thing from this layer, it's this: instrument your cache hit rate and watch it like a hawk. Manus's whole architecture is in service of this number.

```python
# Wrap every inference call
async def instrumented_inference(prompt, **kwargs):
    resp = await client.messages.create(prompt=prompt, **kwargs)

    # Anthropic returns cache_read_input_tokens and cache_creation_input_tokens
    cached = resp.usage.cache_read_input_tokens
    uncached = resp.usage.input_tokens - cached

    hit_rate = cached / (cached + uncached) if (cached + uncached) else 0

    metrics.gauge("kv_cache.hit_rate", hit_rate)
    metrics.counter("kv_cache.cached_tokens", cached)
    metrics.counter("kv_cache.uncached_tokens", uncached)

    return resp
```

A healthy production agent should sustain 80%+ cache hit rate after warmup. If you're under 50%, you have a discipline violation somewhere — usually a timestamp in the prompt or a tool list that mutates.

## What's documented vs inferred

- **Documented:** all eight principles are explicitly enumerated and explained in Peak Ji's Context Engineering blog post. The "Stochastic Graduate Descent" term is his.
- **Inferred:** the specific framing of "cache-hit-rate dashboard" is my own recommendation. The exact mitigation for principle #7 (the form of structured variation) is also a reconstruction.

## Cross-references

- The Event Stream ([Layer 00](../00-event-stream/)) is shaped by principles #1, #2, #6.
- The Executor's prompt assembler ([Layer 04](../04-executor-agent/)) implements #1, #2, #5.
- The Tool Execution Layer ([Layer 06](../06-tool-execution-layer/)) implements #3.
- The Knowledge Manager ([Layer 05](../05-knowledge-manager/)) implements #4.
- The Model Router ([Layer 07](../07-model-router/)) lives or dies by #1.

## References

1. Peak Ji, *[Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)* — the primary source for every principle in this layer
2. Lance Martin × Peak Ji webinar — the "five rewrites" count
3. *[Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)* — the academic paper behind principle #5
4. Anthropic — [prompt caching docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
