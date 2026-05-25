# Manus Architecture — 5-min LinkedIn Video
## Talking-points outline (hot-take, technical)

### 00:00–00:25  HOOK
- "Everyone calls Manus a Claude wrapper. They're wrong — and missing the point."
- The model isn't the breakthrough. The harness is.
- Show diagram on screen.

### 00:25–01:15  THE CORE BET — context engineering over fine-tuning
- Single ReAct-style agent loop driven by an **event stream**, not a chat transcript (Message, Plan, Action, Observation, Knowledge, Datasource).
- One tool call per iteration. ~50 tool calls per task. ~100:1 input-to-output token ratio. The loop is **prefill-dominated**.
- Their explicit bet: *"Be the boat, not the pillar stuck to the seabed."* Ship in hours, stay model-agnostic.
- Framework has been **rebuilt 5 times** — they call it "Stochastic Graduate Descent."

### 01:15–02:25  MULTI-AGENT ORCHESTRATION (emphasis)
- **Not** an AutoGen swarm of designer/engineer/PM personas.
- Three real roles: **Planner**, **Knowledge Manager**, **Executor**.
- Sub-agents exist for **context-window isolation** — *not* role-playing. Quoting Peak Ji: *"Share memory by communicating, don't communicate by sharing memory."* GoLang principle, in an LLM stack.
- Two coordination modes: simple (instruction-in / result-out, like Claude Code's `task` tool) vs. complex (planner shares its full context + shared FS access).
- Output schemas defined by planner, enforced via **constrained decoding** on the sub-agent's `submit_results` call.
- **Wide Research:** 100+ parallel sub-agents — all general-purpose Manus instances, not specialists. Fan-out / fan-in. Architecturally bold, opposite of OpenAI Deep Research's sequential approach.

### 02:25–03:10  SANDBOX + TOOL LAYER
- Every session = one **E2B Firecracker microVM**. Boots in ~150 ms. Persists up to 14 days. Ubuntu 22.04, Python, Node, headless Chromium, sudo.
- **Layered action space:** ~29 typed tools at the function-calling layer (browser_*, shell_*, file_*, message_*, deploy_*). Everything else lives in the Linux shell.
- Tool names are **prefixed deliberately** so the agent can be steered by **logit masking** — they *mask*, never *remove*, tools mid-task. Removing tools kills KV-cache and triggers hallucinated calls.
- MCPs exposed as CLI binaries in the shell, not as bound function-calls. Keeps the tool list small.

### 03:10–03:45  FILESYSTEM AS MEMORY
- No vectorstore. No embeddings. The agent uses **glob + grep** over `/home/ubuntu/`.
- Compression is **restorable**: drop the body of a web page, keep the URL.
- `todo.md` rewriting is a **recitation trick** — pushes the goal into recent attention to fight lost-in-the-middle.

### 03:45–04:20  KV-CACHE IS THE METRIC
- Cached Claude tokens: $0.30/Mtok. Uncached: $3.00/Mtok. **10× delta.**
- One precise timestamp in your system prompt can torch 90% of your cost budget.
- Append-only context. Stable JSON key ordering. Never mutate prior observations.

### 04:20–04:40  KEEP THE WRONG STUFF IN
- Most frameworks clean retries. Manus does the opposite.
- *"Erasing failure removes evidence. Without evidence the model can't adapt."*
- Errors-in-context = priors for the next step. This is where "agentic" actually shows up.

### 04:40–05:00  CLOSING / CTA
- Three lessons most builders are missing:
  - Optimize for the cache, not the prompt.
  - Multi-agent = context isolation, not personas.
  - Your filesystem is a better memory than your vector DB.
- *"The agentic future will be built one context at a time. Engineer them well."*
- CTA: Drop your favorite agent-architecture insight in the comments.

---

### Sources to mention on-screen
- manus.im/blog — "Context Engineering for AI Agents: Lessons from Building Manus" (Peak Ji)
- Lance Martin × Peak Ji webinar, Oct 2025
- E2B case study (sandbox details)
- Leaked `manus_20250310` system prompt + tool.json

### Delivery notes
- Pace: ~145 wpm — natural, slightly punchy.
- Hold the diagram on screen from 00:30 onward; zoom into each section as you cover it.
- Land the quote drops with a one-beat pause.
- End on the "boat / pillar" or "one context at a time" line — pick one, not both.
