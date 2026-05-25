# Sources

All architectural claims in this repo trace back to one of these primary sources. Cited inline in each layer's README.

## Primary sources (canonical)

1. **Peak Ji** — [*Context Engineering for AI Agents: Lessons from Building Manus*](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) (July 2025, manus.im/blog)
   The single most important source. The eight context-engineering principles, the "Stochastic Graduate Descent" term, the 10× cache cost claim, restorable compression, todo.md recitation — all explicit.

2. **Lance Martin × Peak Ji webinar** — [Notes (Oct 2025)](https://rlancemartin.github.io/2025/10/15/manus/)
   The three-agent split (Planner / KM / Executor), the GoLang principle for sub-agents, the model-routing rationale, the "framework rebuilt 5 times" count, the "task tool" comparison for Mode-1 sub-agents.

3. **E2B case study** — [*How Manus uses E2B to provide agents with virtual computers*](https://e2b.dev/blog/how-manus-uses-e2b-to-provide-agents-with-virtual-computers)
   Tao Zhang (Manus co-founder) on Firecracker microVMs, 150ms boot, 14-day persistence, the Docker-vs-Firecracker decision.

4. **Leaked `manus_20250310` system prompt + tool.json** — [GitHub](https://github.com/jujumilk3/leaked-system-prompts/blob/main/manus_20250310.md)
   The full tool list (29 tools), the `<event_stream>` block describing the six event types, the `<agent_loop>` block describing one-tool-per-iteration, the `<sandbox_environment>` block.

## Secondary sources (corroborating)

5. **Manus blog** — [*Wide Research announcement*](https://manus.im/blog/manus-wide-research-solve-context-problem)
6. **VentureBeat** — [*Wide Research coverage*](https://venturebeat.com/ai/youve-heard-of-ai-deep-research-tools-now-manus-is-launching-wide-research-that-spins-up-100-agents-to-scour-the-web-for-you)
7. **MIT Technology Review** — [*Manus review*](https://www.technologyreview.com/2025/03/11/1113133/manus-ai-review/)
8. **The Decoder** — [*Manus uses Claude Sonnet and open-source tech*](https://the-decoder.com/chinese-ai-agent-manus-uses-claude-sonnet-and-open-source-technology/)
9. **HPCwire** — [skeptical take](https://www.hpcwire.com/aiwire/2025/03/11/chinas-manus-ai-a-game-changer-or-just-another-overhyped-agent/)
10. **Manus blog** — [Browser Operator post](https://manus.im/blog/manus-browser-operator)

## Academic / technical references

11. **Liu et al.** — [*Lost in the Middle: How Language Models Use Long Contexts*](https://arxiv.org/abs/2307.03172) — the paper behind principle #5 (recitation)
12. **Zheng et al.** — [*SGLang: Efficient Execution of Structured Language Model Programs* (RadixAttention)](https://arxiv.org/abs/2312.07104) — the cache-infra primitive Manus's model router relies on
13. **Agache et al.** — [*Firecracker: Lightweight Virtualization for Serverless Applications* (NSDI 2020)](https://www.usenix.org/conference/nsdi20/presentation/agache) — Firecracker's design paper

## Tooling sources

14. **Anthropic** — [Prompt caching docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
15. **browser-use** — [github.com/browser-use/browser-use](https://github.com/browser-use/browser-use)
16. **Outlines** — [github.com/outlines-dev/outlines](https://github.com/outlines-dev/outlines)
17. **Model Context Protocol** — [modelcontextprotocol.io](https://modelcontextprotocol.io/)
18. **LiteLLM** — [github.com/BerriAI/litellm](https://github.com/BerriAI/litellm)
19. **vLLM prefix caching** — [docs.vllm.ai/automatic_prefix_caching](https://docs.vllm.ai/en/latest/automatic_prefix_caching/apc.html)
20. **E2B SDK** — [e2b.dev](https://e2b.dev/)

## A note on inference

Where this repo makes claims not present in the sources above (e.g., the exact `forkpty/execve` flow for the shell subsystem, the directory layout under `/home/ubuntu/`, the precise function signature of `spawn_subagent`), the layer's README flags those as **inferred**. Inferences are based on standard practice for the subsystem in question. If you find a documented contradiction, please flag it.
