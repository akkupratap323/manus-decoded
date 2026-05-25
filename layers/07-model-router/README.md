# Layer 07 — Model Router

**Color in HLD:** red · **Position:** sits between every agent and the actual LLM API · **Consulted by:** Executor, Planner, every sub-agent

![Model Router architecture](./model-router.png)

## TL;DR

The Model Router is a thin layer that picks which LLM to call for each request. It routes by **task class** (coding / multi-modal / math / cheap parallel) and enforces a **hard requirement** that the chosen endpoint supports prompt-caching. The most contrarian claim in the Manus design lives here: open-source models are *not* cheaper in practice because their distributed KV-cache infrastructure is immature.

## What this layer does

Every inference call in the system — from the Executor, the Planner, every sub-agent — passes through the router. The router takes the task context and outputs `(provider, model, endpoint)`. Then the caller actually makes the API request.

Routing rules (publicly documented):

| Task class | Model | Why |
|---|---|---|
| Coding / main ReAct loop | Claude Sonnet | Best-in-class for tool-use and long-horizon reasoning |
| Multi-modal | Gemini | Strong on images and document understanding |
| Math / symbolic reasoning | OpenAI o-series | Reasoning-tuned, good for math-heavy tasks |
| Cheap parallel sub-tasks | Fine-tuned Qwen (self-hosted) | Costs less for high-volume Wide Research |

## Components

### Task Classifier (diamond)

Decides the task class. Implementation can be as simple as a switch on event metadata (e.g., the `PlanStep.kind` field set by the Planner) or as elaborate as another LLM call. In practice, Manus likely uses the step kind from the Planner as the primary signal.

### Per-provider clients

Standard SDK clients for Anthropic, Google, OpenAI, and (for Qwen) a vLLM/SGLang-served inference endpoint.

### KV-Cache Store (cylinder)

Not a thing Manus operates directly — it's the provider's prompt cache. Anthropic's prompt-cache has a 5-minute TTL on cached prefixes by default. The router's job is to ensure the prompt is *shaped* such that the cache hits (see [Layer 04](../04-executor-agent/) and [Layer 08](../08-context-engineering/)).

## The contrarian claim — KV-cache infra dominates per-token price

This is Peak Ji's most heretical public position, and the one engineers will push back on hardest.

The naive calculation: open-source models served via vLLM cost $0.10/Mtok. Claude Sonnet costs $3/Mtok uncached, $0.30/Mtok cached. So self-hosted Qwen is 30× cheaper, right?

The actual calculation: in a long-horizon agent loop, **most of your tokens are cached prefix**. A typical Manus iteration:

- Static system prompt: ~5,000 tokens (cached every iter)
- Tool definitions: ~3,000 tokens (cached)
- Event stream history: ~30,000 tokens by iteration 30 (mostly cached, growing slowly)
- New event delta: ~500 tokens (uncached)
- Output: ~300 tokens (uncached, but generation-cost not prefill-cost)

So per iteration: roughly 38,000 cached + 500 uncached input tokens.

At Anthropic rates: `38000 * 0.30 + 500 * 3.00 = $11.40 + $1.50 = $12.90` per million tokens consumed (effective).

At naive open-source rates (no prompt cache): `38500 * 0.10 = $3.85` if you're paying market vLLM rates — *but* you're now responsible for running the vLLM cluster, the KV-cache storage, the eviction policy, and dealing with the fact that distributed prefix-matching across GPUs is an unsolved engineering problem.

In practice, most open-source serving setups achieve **single-digit-percent prefix cache hit rates** in production multi-tenant scenarios because their KV-cache implementations weren't built with long-horizon agent loops in mind. Without prefix caching, you pay full prefill on every iteration: `38500 * full_uncached_rate`. That's not 30× cheaper — it's often *more expensive* than Claude.

This is why Manus uses frontier APIs for the main loop despite the obvious cost narrative. **Cache hit rate dominates.** And the frontier providers have invested in distributed prefix caching that small teams running vLLM cannot match.

The exception is Wide Research with 100+ parallel sub-agents, where each worker has its own short context and there's less prefix to cache. There, a fine-tuned Qwen is genuinely cheaper.

## Why every agent passes through the router

You might think the Executor would call Claude and the Planner would call Claude separately, with no shared layer. The reason for the centralized router:

1. **Single point of routing logic.** When you decide to add a new task class or swap a model, you change one file.
2. **Unified instrumentation.** Token usage, latency, cache hit rates — all logged at the router.
3. **Fallback policy.** If Anthropic returns 529 (overloaded), the router can transparently fall back to Bedrock or Vertex.
4. **Sub-agents inherit routing.** A Wide Research worker doesn't decide its own model — the router does, based on the parent task class.

## Open-Source Toolkit

| Tool | Role | Notes |
|---|---|---|
| **[LiteLLM](https://github.com/BerriAI/litellm)** | Multi-provider abstraction | This is the closest open-source equivalent to Manus's router. Routes across Anthropic, OpenAI, Bedrock, Vertex, etc. with one API. |
| **[OpenRouter](https://openrouter.ai/)** | Hosted multi-provider gateway | If you don't want to manage provider keys yourself. Pay-per-use. |
| **[Portkey](https://portkey.ai/)** | LLM gateway with observability | Adds caching, fallbacks, retries, and logging on top of LiteLLM-style routing. |
| **[Helicone](https://helicone.ai/)** | Observability + caching proxy | If you mainly want metrics + a simple cache layer. |
| **[vLLM](https://docs.vllm.ai/)** | Self-hosted inference (for Qwen) | `--enable-prefix-caching` is the flag to know. Still inferior to provider-side caching for long contexts. |
| **[SGLang](https://github.com/sgl-project/sglang)** | Better self-hosted KV-cache | Built specifically for agent workloads. RadixAttention is the key innovation. |
| **[TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)** | NVIDIA's serving framework | Production-grade prefix caching, but operationally heavy. |
| **Anthropic SDK** | Direct provider client | Just use it directly if you're only on Claude. Skip the router. |

**Recommended starting stack:**

```python
# pyproject.toml
dependencies = ["litellm>=1.40"]

# router.py
import litellm
from typing import Literal

TaskClass = Literal["coding", "multimodal", "math", "cheap_parallel"]

ROUTING_TABLE = {
    "coding":        ("anthropic", "claude-sonnet-4-5"),
    "multimodal":    ("google",    "gemini-2.5-pro"),
    "math":          ("openai",    "o4-mini"),
    "cheap_parallel":("self",      "qwen-ft-v3"),  # routed to local vLLM
}

class ModelRouter:
    async def call(self, task_class: TaskClass, messages, tools=None):
        provider, model = ROUTING_TABLE[task_class]

        # litellm gives a uniform interface regardless of provider
        resp = await litellm.acompletion(
            model=f"{provider}/{model}" if provider != "self" else f"hosted_vllm/{model}",
            messages=messages,
            tools=tools,
            # Anthropic prompt-caching markers passed through verbatim
            cache_control=[{"type": "ephemeral"}] if provider == "anthropic" else None,
        )
        return resp


# Hard requirement: every call goes through here
router = ModelRouter()

# Executor side
response = await router.call("coding", messages, tools=tool_defs)

# Wide Research workers (called in parallel)
responses = await asyncio.gather(*[
    router.call("cheap_parallel", build_messages(item), tools=tool_defs)
    for item in items
])
```

That's the whole layer. Most of the engineering is in the *routing table*, not the *router*.

## What's documented vs inferred

- **Documented:** Claude Sonnet for coding, Gemini for multi-modal, OpenAI for math, fine-tuned Qwen for cheap parallel work, "KV-cache infra is the bottleneck not raw price" — all explicit from Peak Ji's Oct 2025 interview.
- **Inferred:** the specific routing-table format and the fallback chain. These follow standard practice.

## Cross-references

- The Executor ([Layer 04](../04-executor-agent/)) is the main caller.
- Sub-agents ([Layer 03](../03-sub-agent-pool/)) also route through here.
- The prompt-caching discipline this layer relies on is in [Layer 08 — Context Engineering](../08-context-engineering/).

## References

1. Lance Martin × Peak Ji webinar — section on model routing and KV-cache infra
2. The Decoder — *[Manus uses Claude Sonnet and open-source tech](https://the-decoder.com/chinese-ai-agent-manus-uses-claude-sonnet-and-open-source-technology/)*
3. [Anthropic prompt caching docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
4. [SGLang RadixAttention paper](https://arxiv.org/abs/2312.07104)
