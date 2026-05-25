# Manus Architecture — Diagram Walkthrough Script
*For screen-share narration of the Eraser end-to-end flow diagram.*
*~6 minutes at natural pace · hot-take, technical · all visual cues marked in italics.*

---

## How to use this script

1. Open the Eraser diagram **full-screen** before recording (hit `F` in Eraser, or zoom to fit).
2. Have your **mouse cursor visible** — every italic `[POINT AT …]` cue tells you what to point at next.
3. Speak in **complete sentences** while moving the cursor — don't pause-then-talk; the movement and the talk should overlap.
4. If you go long, cut the **optional** paragraphs marked `(CUT IF LONG)`.

---

### 0:00 — HOOK *(no diagram yet — face camera)*

Most agent architectures are messy. Manus's is the cleanest I've seen — and once you understand it, you understand why every other "AI agent" framework feels like it's fighting itself. I reverse-engineered the whole thing from their blog, the leaked system prompt, and the team's recent interviews — and put it in one diagram. Let me walk you through it.

*[CUE: switch to screen share, show full diagram]*

---

### 0:20 — OVERVIEW *(zoom out, show the whole canvas)*

What you're looking at is Manus's end-to-end request flow. A task comes in on the left, exits on the right. In between, there are **ten color-coded subsystems** doing very specific jobs. The thing that makes Manus special isn't any single component — it's the **protocol** between them.

*[POINT AT the pink box on the far left]* — pink is ingress. *[Point at purple]* — purple is the Planner. *[Point at the dark blue]* — that's the Knowledge Manager. *[Point at cyan]* — Executor. *[Point at the big green block in the middle]* — that's the sub-agent system, and **that's where the actual innovation is**. *[Point at the slate/yellow/amber row]* — tool layer. *[Point at red at bottom]* — model router. *[Point at the green ovals on the right]* — exits. Got it? Good.

---

### 0:55 — INGRESS *(point at pink Central Router group)*

A task hits the HTTPS gateway. Auth and rate limit checks fire. The session allocator picks a fresh **Firecracker microVM** — *[point at "Boot Firecracker microVM"]* — and boots it in roughly **150 milliseconds**. That's important — it means every Manus session gets a hardware-isolated Linux VM, not a shared container.

The last thing the router does *[point at the cylinder shape]* is initialize the **Event Stream** — an append-only write-ahead log. Everything that happens next gets recorded as a typed event into this log. The whole architecture is built around the rule: **the event stream is the source of truth**. No agent stores state internally — everyone reads from the log.

---

### 1:25 — PLANNER *(point at purple group)*

Here's the Planner. It's the first agent to see the user's task. Its job has four parts.

*[Point at "Task Decomposer"]* — break the task into typed PlanSteps.
*[Point at the diamond "Step Complexity?"]* — for each step, classify it as simple or complex.
*[Point at "Schema Definer"]* — and this is the part everyone misses — the Planner defines the **JSONSchema** for what each sub-agent must return.
*[Point at "Spawn Controller"]* — then it spawns the right kind of sub-agent.

Note that the Planner is **hidden from the user**. The user never talks to it. The Planner is infrastructure.

---

### 1:55 — THE SUB-AGENT SYSTEM (CENTERPIECE) *(zoom in slightly on the green box)*

Okay — this is where 90% of the architectural cleverness lives. Slow down here.

Peak Ji — Manus's chief scientist — said something that flipped my understanding of multi-agent systems. Quote: *"sub-agents exist for context-window isolation, not for role-playing personas."*

Translation: sub-agents in Manus are **not** the AutoGen pattern of "here's the designer, here's the engineer, here's the PM." That's anthropomorphism cosplay. In Manus, sub-agents are **goroutines** — concurrent units whose purpose is to *isolate context*, full stop.

*[Point at the diamond "spawn mode?"]* Look at the spawn. There are two modes.

*[Point at "Simple Sub-agent"]* **Mode one** — instruction-only. The sub-agent gets just the instruction and the return schema. No parent context, no parent filesystem. Pure isolation. This is basically Claude Code's `task` tool.

*[Point at "Complex Sub-agent"]* **Mode two** — context-inheriting. The sub-agent gets the parent's full event stream **plus shared filesystem access**. This is for deep follow-on work where you need continuity.

*[Point at "Wide Research Fan-Out"]* And then there's **Wide Research** — Manus spawns **a hundred sub-agents in parallel**, all general-purpose. Not specialists. A hundred fully-general Manus instances fanning out across a problem. This is the opposite of OpenAI Deep Research, which is sequential. Bold call.

*[Point at the red diamond "Schema valid?"]* All three modes return through this red diamond. The sub-agent emits `submit_results`, and the LLM is **constrained character-by-character** to produce valid JSON matching the planner's schema. Invalid JSON literally **cannot** be emitted. This eliminates a whole class of parse failures by construction.

*[Point at the arrow from ComplexSubAgent to Filesystem]* And right here — see this bidirectional arrow? — complex sub-agents have a **second communication channel**: the shared filesystem. So there are exactly two ways for a sub-agent to talk back to its parent. **Channel A** is the schema-validated return value. **Channel B** is files written to `/home/ubuntu/`. That's it. No direct chat. No message-passing protocol. No RPC.

---

### 3:30 — EXECUTOR LOOP *(point at cyan group)*

The Executor is the only agent the user ever sees. It runs the main ReAct loop — one tool call per iteration, about fifty iterations per task, prefill-dominated by roughly **a hundred to one** input-to-output tokens.

*[Point at "Prompt Assembler"]* Each turn, it assembles the prompt — static system prompt, tool definitions, the full event stream, and **`todo.md` recited at the end** — *[point at the dashed arrow from todo.md]* see this dotted line? — that's a recitation trick. By rewriting the global plan at the end of every prompt, Manus shoves it back into the model's recent attention span and beats the "lost-in-the-middle" problem.

*[Point at the diamond "KV-cache hit?"]* This diamond is the most expensive decision in the entire system. A cached prefix costs **30 cents per million tokens**. Uncached, **three dollars**. **Ten-x.** One precise timestamp in your system prompt invalidates this cache and burns ninety percent of your inference budget. That's why Manus is religious about append-only contexts and stable JSON keys.

*[Point at "Tool Call Parser"]* — the model emits a single tool_call. *[Point at "Observation Compactor"]* — the observation comes back, large ones get spilled to disk and replaced with a `{ref, url, summary}` triple. *[Point at "Event Appender"]* — append to the WAL. *[Point at "Task complete?"]* — completion check, loop or exit.

---

### 4:30 — TOOL LAYER *(point at the slate/blue/amber/yellow row)*

When the Executor emits a tool_call, it hits the dispatcher right here. The dispatcher routes by prefix.

*[Point at "browser_use" / "Chromium"]* — `browser_*` goes through the open-source browser-use library, then through CDP, into a headless Chromium running on port 9222 inside the VM. *[Point at "Browser Operator"]* — and when anti-bot detection fires, Manus has this fallback: hand the browsing over to **the user's local Chrome** so the bot detectors don't see a headless instance.

*[Point at "Shell Subsystem"]* — `shell_*` goes to a bash PTY. Long-lived processes are addressable by handle. MCPs — and this is a great detail — are exposed as **CLI binaries inside the shell**, not as bound function-calls. That keeps the tool definition list small, which keeps the KV-cache prefix stable.

*[Point at "Filesystem"]* — and this — *(point at todo.md, scratch, artifacts, subagent_returns)* — is the memory. **No vectorstore. No embeddings.** Retrieval is `glob` and `grep`. Manus's bet here is that exact, fast filesystem access beats fuzzy semantic search for agent workloads. I think they're right.

---

### 5:15 — KNOWLEDGE MANAGER *(point at the orange / dark blue group)*

The Knowledge Manager is the quiet one. It's an async loop tailing the event stream. *[Point at "Salience Filter" diamond]* — it asks, for each event: is this worth persisting? If yes, *[point at "FS Persister"]* it writes a clean artifact into `/home/ubuntu/artifacts/`. *[Point at "Knowledge Logger"]* — then logs a `Knowledge` event back into the stream so the Executor knows it's there.

It's the agent that turns ephemeral tool output into durable session memory.

---

### 5:40 — MODEL ROUTER *(point at the red group at bottom-left)*

Every LLM call — Executor, Planner, sub-agents — goes through this router. *[Point at "Task class?" diamond]* It classifies the task: coding goes to Claude Sonnet, multi-modal to Gemini, math to OpenAI, cheap sub-tasks to a fine-tuned Qwen.

But here's the contrarian take Peak made publicly: model choice is driven by **prompt-cache infrastructure quality**, not raw model price. Open-source models look cheaper per token but their distributed KV-cache implementations are immature — which means they end up **more expensive** in long-horizon agent loops. The 10× cached-vs-uncached gap is so large that infra dominates.

*(CUT IF LONG)* This is the most heretical claim in the Manus design and the one I'd argue most. The hidden cost of self-hosted models for agent workloads is the KV-cache infra you have to build yourself.

---

### 6:10 — CLOSE *(face camera again)*

Three takeaways from this diagram.

**One:** the event stream is the architecture. Once you commit to a typed, append-only log as the single source of truth, everything else — sub-agents, knowledge management, KV-caching — falls out naturally.

**Two:** sub-agents are for context isolation, not personas. Stop spinning up "PM agents" and "engineer agents." Start spinning up isolated context windows.

**Three:** your filesystem is a better memory than your vector DB. Grep is exact. Embeddings are fuzzy. For agents, exact wins.

Peak Ji's closing line is the one I keep coming back to: *"the agentic future will be built one context at a time."*

Drop your hottest agent-architecture take in the comments. I'll respond to the spiciest ones.

---

## Cadence notes

- Total runtime at 145 wpm: **5:55–6:10** — gives you 4–5 minutes if you cut the optional paragraphs and rush slightly.
- Hit these beats with a one-second pause: *"goroutines, not personas"* · *"a hundred sub-agents in parallel"* · *"ten-x"* · *"the filesystem is the memory"* · *"one context at a time."*
- Always point **first**, then talk. Don't talk into a static cursor.
- If a section feels rushed in practice, the easiest cut is **Knowledge Manager (5:15)** — collapse it to one sentence: *"there's also a Knowledge Manager that runs async and persists important artifacts to the filesystem."*

## Optional 3-minute super-cut

If you want a shorter version: keep sections **0:00 hook**, **0:20 overview**, **1:55 sub-agent system** (entire), and **6:10 close**. Drop everything else. The sub-agent system alone is enough material for a strong 3-minute video and the rest of the diagram becomes visual context behind your voice.

## What to do in post

- Add **subtitle text** at each section transition (e.g., "Sub-Agent System — Mode 1 / Mode 2 / Wide Research") so silent scrollers still get the structure.
- **Zoom in** on each colored group as you discuss it. Eraser exports are high-resolution — you can crop hard on each section without it looking pixelated.
- **Hold on the green sub-agent box** for a full 30 seconds while you're talking through Mode 1 / Mode 2 / Wide Research. That's the visual moment.
- End frame: zoom out to show the **whole diagram** while you're saying "one context at a time."
