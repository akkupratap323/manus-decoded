# Manus Architecture — 5-minute Video Script
*Word-for-word. ~720 words. Hot-take, technical, opinion-led.*
*Bracketed cues `[ ]` are stage directions / on-screen actions, not spoken.*

---

**[0:00 — HOOK · camera close, no diagram yet]**

Everyone keeps calling Manus a Claude wrapper. They're wrong — and they're missing what's actually interesting. I spent the weekend reverse-engineering Manus's architecture from their blog, the leaked system prompt, and Peak Ji's recent interview. The model isn't the breakthrough. The *harness* is. And most agent frameworks are doing the harness wrong. Here's what Manus built.

**[0:25 — DIAGRAM ON SCREEN · point to the loop]**

At the core, Manus runs a single ReAct-style agent loop — but the input isn't a chat transcript. It's an **event stream**. Messages, plans, actions, observations, knowledge, data-source events — all append-only, one tool call per iteration. A typical task takes around fifty tool calls. The token ratio is roughly one hundred to one, input versus output. This loop is *prefill-dominated*, and that single fact drives every other architectural decision Manus made.

Their team's bet — and this is the line I want every builder to hear — was *context engineering over fine-tuning*. Quote: "be the boat, not the pillar stuck to the seabed." Ship in hours, stay model-agnostic. They've rebuilt the framework five times. They call it "Stochastic Graduate Descent." Beautiful.

**[1:15 — MULTI-AGENT SECTION · zoom to planner/exec/sub-agents]**

Now — the part most takes get wrong: multi-agent orchestration. Manus is *not* an AutoGen swarm of designer-engineer-PM personas. Forget the LinkedIn screenshots showing little robot avatars trading messages. That's not what's happening here.

There are three real roles. A **Planner** that decomposes the task and assigns work. A **Knowledge Manager** that watches the trajectory and decides what gets persisted to the filesystem. And an **Executor** that actually does the work and talks to the user. The user only ever sees the executor. The other two are infrastructure.

Sub-agents in Manus exist for one reason — **context-window isolation**. Not role-playing. Peak Ji literally borrows from Go: *"share memory by communicating, don't communicate by sharing memory."* That's the GoLang concurrency principle, transplanted into an LLM stack. Think about that for a second. Sub-agents aren't characters. They're goroutines.

Two coordination patterns. Simple tasks: the planner sends an instruction, the sub-agent returns a result — basically Claude Code's `task` tool. Complex tasks: the planner shares its **full context** plus shared filesystem access. Either way, the planner defines the output schema, and Manus enforces it with **constrained decoding** on the sub-agent's `submit_results` call. No free-form return values.

And then there's **Wide Research** — they spin up *a hundred* parallel sub-agents. Not specialists. A hundred fully-general Manus instances, fanning out, returning results into a single matrix. That's architecturally the opposite of OpenAI's Deep Research, which runs sequentially. Bold call — and the right one, in my opinion. Parallelism is the cheapest scale axis you have.

**[2:25 — SANDBOX · zoom to bottom panel]**

Underneath every session: an **E2B Firecracker microVM**. Boots in 150 milliseconds. Persists for fourteen days. Full Ubuntu — Python, Node, sudo, a headless Chromium. About 29 typed tools at the function-calling layer — `browser_`, `shell_`, `file_`, `message_`, `deploy_`. Everything else is delegated to the shell.

Critical detail: those prefixes aren't cosmetic. They let Manus steer the model with **logit masking**. Tools get *masked*, never *removed*. Why? Removing a tool mid-task invalidates the KV-cache and triggers hallucinated calls to tools that no longer exist. Most frameworks get this wrong.

**[3:10 — FILESYSTEM]**

Memory. Manus has **no vectorstore**. No embeddings. The filesystem *is* the memory — accessed with `glob` and `grep`. Compression is **restorable**: drop a web page's body, keep its URL. And that `todo.md` they keep rewriting? It's a recitation trick — shoving the global plan back into recent attention to defeat lost-in-the-middle.

**[3:45 — KV-CACHE]**

Here's the line that should change how you build agents. Cached Claude tokens cost thirty cents per million. Uncached, three dollars. **Ten-x difference.** One precise timestamp in your system prompt can quietly burn ninety percent of your inference budget. Append-only context. Stable JSON keys. Never mutate prior observations. If you only optimize one metric in production, optimize **KV-cache hit rate.**

**[4:20 — ERRORS-IN-CONTEXT]**

And while every other framework clean-retries on failure, Manus does the opposite. Keeps the stack trace in. Quote: *"erasing failure removes evidence; without evidence, the model can't adapt."* Errors become priors for the next step. *This* is where the word "agentic" earns its rent.

**[4:40 — CLOSE · camera back, lean in]**

Three takeaways. One: optimize for the cache, not the prompt. Two: multi-agent is context isolation, not personas. Three: your filesystem is a better memory than your vector DB.

Manus's whole bet, in one line: *"the agentic future will be built one context at a time."* Engineer them well.

Drop your hottest agent-architecture take below.

---

**[END · ~5:00]**

---

### Cadence notes
- Word count: ~720 words. At a natural 140–150 wpm this lands at 4:55–5:10.
- Mark beats at: "the model isn't the breakthrough" / "share memory by communicating" / "ten-x difference" / "one context at a time."
- If you go long, cut the "Stochastic Graduate Descent" aside in the second paragraph.
