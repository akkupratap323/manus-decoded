# ARCHITECTURE.md — End-to-End Walkthrough

The single-document version of the per-layer breakdowns. Read this if you want the whole system in one sitting. Read `layers/` if you want depth on any one piece.

## The 30-second version

Manus is a multi-agent system with three core roles (Planner / Knowledge Manager / Executor) and a pool of spawned sub-agents. All four agent types share one append-only event stream as their source of truth. The system runs inside a per-session Firecracker microVM, dispatches ~29 tools by prefix, and routes every LLM call through a task-class router. The whole thing is engineered around one metric: **KV-cache hit rate**.

## End-to-end flow

A user submits a task. The HTTPS gateway authenticates and rate-limits the request. The session allocator boots a fresh Firecracker microVM (~150 ms) and initializes an empty event stream at `/home/ubuntu/.manus_session/event_stream.jsonl`. The user's task is appended as the first `Message` event.

The **Planner** (purple) wakes up. It reads the event stream, calls an LLM to decompose the task into typed `PlanStep`s, classifies each step's complexity, and — critically — defines a **JSONSchema** for each step's expected return value. It writes a `Plan` event back to the stream. Then it calls `spawn_subagent(kind, instruction, schema, ctx?)` for each step.

The **Sub-Agent Pool** (green) routes each spawn through a mode selector. **Simple** sub-agents get the instruction and schema, run an isolated inner ReAct loop, and return. **Complex** sub-agents additionally receive the parent's full event stream snapshot and shared filesystem access. **Wide Research** spawns 100+ simple sub-agents in parallel. All three modes converge on `submit_results`, where **constrained decoding** at the token level enforces schema validity — invalid JSON literally cannot be produced. Results return to a Result Aggregator that merges them into the parent event stream.

The **Executor** (cyan) now drives the main user-facing loop. Each iteration: the Prompt Assembler reads the event stream and renders it deterministically, appending `todo.md` at the end. The LLM inference call hits the model provider's KV-cache — if the prompt prefix matches a prior call within 5 minutes, the cached portion costs 10× less. The model emits exactly one tool call. The Tool Dispatcher routes it by prefix to one of four subsystems.

The **Tool Execution Layer** (slate) is the runtime inside the microVM. `browser_*` tools drive a headless Chromium via browser-use → playwright → CDP, with anti-bot fallback to the user's local Chrome (Browser Operator). `shell_*` tools execute in long-lived bash PTYs where MCPs live as CLI binaries. `file_*` tools wrap POSIX operations, with `file_find_in_content` (grep) and `file_find_by_name` (glob) as the retrieval primitives — no vectorstore. `deploy_*` tools expose ports via Cloudflare Tunnel for live previews.

The observation comes back. The **Observation Compactor** applies restorable compression — large results spill to `/home/ubuntu/scratch/`, only a `{summary, ref, url}` triple enters the event stream. The Event Appender writes the new `Action` and `Observation` events to the WAL and notifies the **Knowledge Manager** (orange) asynchronously.

The KM tails the stream. For each new event, a salience filter (often a Haiku-class LLM call with constrained output) decides whether to promote it. Salient observations get extracted into clean artifacts under `/home/ubuntu/artifacts/`, and a `Knowledge` event is appended so the Executor sees the new artifact on its next iteration.

The Executor checks for completion. If not done, it loops. If done, it emits `message_notify_user` and the user gets the result plus any downloaded artifacts. If at any point the model emits `message_ask_user`, the loop blocks until the user replies.

Cutting across all of this:

The **Model Router** (red) intercepts every LLM call from every agent. Claude Sonnet for coding and the main loop. Gemini for multi-modal. OpenAI o-series for math. Fine-tuned Qwen for cheap parallel sub-tasks. Hard requirement: the chosen endpoint must support prompt-caching, because KV-cache infrastructure quality dominates per-token price.

The **Context Engineering Principles** are the eight rules every layer obeys: maximize KV-cache hit rate, append-only context with stable JSON keys, mask tools don't remove them, use the filesystem as externalized memory, recite goals via `todo.md`, keep errors in context, don't get few-shotted by your own history, expose datasources as Python modules not tools. The team calls the process of deriving these "Stochastic Graduate Descent" — five framework rewrites driven by empirical failure observation.

## The architectural lessons

The event stream is the architecture. Once you commit to a typed append-only log as the single source of truth, multi-agent coordination, knowledge persistence, and crash recovery all reduce to "read from the log."

Sub-agents are for context isolation, not role specialization. They're goroutines, not personas. The two communication channels (schema-validated return + shared filesystem) replace the message-bus pattern most agent frameworks use.

Tool dispatch by prefix enables logit masking. Logit masking preserves the KV-cache. The KV-cache is the difference between a $1 task and a $10 task. Every architectural choice traces back to this number.

Memory is files, retrieved by exact-match grep and glob. Embeddings are slower, fuzzier, and add operational complexity. For structured agent workloads, files win.

Models are routed by task class but constrained by cache infrastructure. Frontier APIs win not because of model quality but because of cache infra maturity. This is the most contrarian claim in the design.

## Where to read deeper

| If you want… | Read… |
|---|---|
| The single most important primitive | `layers/00-event-stream/` |
| The multi-agent protocol | `layers/03-sub-agent-pool/` |
| The cost mechanics | `layers/04-executor-agent/` and `layers/08-context-engineering/` |
| What to actually build with | The "Open-Source Toolkit" section of any layer |
| Why every layer is shaped this way | `layers/08-context-engineering/` |
