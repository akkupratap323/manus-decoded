# Layer 05 — Knowledge Manager

**Color in HLD:** orange · **Position:** async background loop, hidden from user

![Knowledge Manager architecture](./knowledge-manager.png)

## TL;DR

The Knowledge Manager is a background async loop that tails the event stream, decides which artifacts are worth promoting to durable storage, writes them to `/home/ubuntu/artifacts/`, and emits a `Knowledge` event back into the stream so the Executor knows the artifact exists. It is the agent that converts ephemeral observations into a structured session memory — without using a vectorstore.

## What this layer does

The Executor's job is to take actions. The KM's job is to **curate the trail of those actions** into useful artifacts. Concrete example:

The Executor calls `browser_navigate("https://amazon.com/.../qc45")`. The compacted observation goes into the event stream as a `{ref: "scratch/page_qc45.html", url: "...", summary: "..."}` triple. The full HTML lives in `scratch/`.

The KM, tailing the stream async, sees this Observation. It asks: *is this content worth promoting?* If yes (it's a key page in the user's research), it:

1. Reads the spill file.
2. Extracts the structured data (e.g., product spec table).
3. Writes a clean artifact: `artifacts/headphones/bose_qc45_spec.md`.
4. Appends a new `Knowledge` event: `{ref: "artifacts/headphones/bose_qc45_spec.md", kind: "spec_sheet"}`.

The Executor sees the Knowledge event on its next iteration. It now has a clean, structured reference to the spec sheet — instead of having to re-extract from raw HTML.

## Why a separate agent for this

The Executor *could* do this work inline — but it would pollute the main loop with curation logic and bloat the prompt with intermediate cleanup steps. Splitting the KM out is a separation-of-concerns move:

- **Executor** runs in the inference-cost-sensitive main loop. Every token it generates costs money. It should focus only on the next action.
- **Knowledge Manager** runs async, behind the loop. It can take its time. It doesn't block forward progress.

It's the same reason a database has a foreground query path and a background compaction path.

## Components

### Event Stream Tailer (async loop)

Polls or follows the event stream WAL. Implementation choices:

- **Naive:** poll `event_stream.jsonl` every N seconds, track last-read offset, process new lines.
- **Better:** use `inotify` or filesystem-watching to react to writes immediately.
- **Cleanest:** if you use SQLite for the WAL, use a trigger or a subscription pattern.

### Salience Filter (diamond)

The KM doesn't promote every observation. It picks the *salient* ones. Decision logic:

- Is this an Observation that wraps user-visible content (a page, a document, an extracted dataset)?
- Is it relevant to one of the open PlanSteps?
- Is it large enough to be worth curating but small enough to fit in a clean artifact?

Implementation: a lightweight LLM call (Haiku-class, or even a fine-tuned classifier) that takes the observation + the open plan and outputs `{promote: bool, artifact_kind: str, target_path: str}`.

### FS Persister

Writes the artifact. Handles:

- Path generation (e.g., `artifacts/headphones/bose_qc45_spec.md`).
- File-system-safe naming.
- Atomic writes (write to temp file, then rename) so a crash mid-write doesn't corrupt the artifact directory.

### Knowledge Logger

Appends a `Knowledge` event back into the main event stream. This is how the Executor finds out the artifact exists.

## Why no vectorstore

This is the KM's most contrarian design choice. Every other agent framework reaches for a vectorstore (Pinecone, Chroma, Weaviate, etc.) at this point. Manus deliberately doesn't.

The argument, from Peak Ji's writing:

1. **Grep is exact, embeddings are fuzzy.** For agent retrieval — "find me the spec for the Bose QC45 I extracted earlier" — exact wins. Semantic search will return the Sony WH-1000XM5 with high confidence because the embeddings think they're similar. That's wrong.

2. **Latency.** Filesystem grep over a 100 MB tree is <5 ms. Embedding lookup is 50–200 ms including the network round-trip.

3. **Operational complexity.** A vectorstore is a separate service. It needs to be running, kept in sync with the canonical store, monitored, and backed up. The filesystem is already running.

4. **Composability.** `file_find_in_content("Bose QC45", base="artifacts/") | grep "spec"` chains naturally with other tools. Vectorstore queries don't.

5. **The filesystem state is itself cached.** When the agent does `ls artifacts/` and the result enters the event stream, that result becomes part of the KV-cached prefix on the next turn. A vectorstore query result has no such caching.

This bet won't be right for every use case — semantic retrieval over unstructured text is genuinely hard with grep. But for agent workloads, which are heavily structured (extracted data, generated files, code), Manus claims it's the right call.

## Open-Source Toolkit

| Tool | Role | Notes |
|---|---|---|
| **POSIX `glob` + `grep`** | The actual retrieval mechanism | What Manus uses. No library needed. |
| **[ripgrep](https://github.com/BurntSushi/ripgrep)** | Faster grep | Drop-in for `grep` with much better performance. |
| **[fd](https://github.com/sharkdp/fd)** | Faster `find` | Use instead of `find` for filename matching. |
| **[DuckDB](https://duckdb.org/)** | If you want SQL over JSONL artifacts | Reads JSONL files directly. Great for ad-hoc analytics. |
| **[SQLite FTS5](https://www.sqlite.org/fts5.html)** | If you want full-text search | Bundled with SQLite. Works without a separate service. |
| **[watchdog](https://github.com/gorakhargosh/watchdog)** (Python) | Filesystem event monitoring | For the Event Stream Tailer. Cross-platform. |
| **[inotify-tools](https://github.com/inotify-tools/inotify-tools)** | Linux-native FS watching | Lightest weight option on Linux. |
| **Anthropic Haiku** | The Salience Filter LLM | Cheap and fast — perfect for "promote yes/no" decisions. |
| **[ChromaDB](https://www.trychroma.com/)** | If you decide you want vectors anyway | The lightest-weight option if you do go vectorstore. |

**Recommended starting stack:**

```python
# Knowledge Manager
import asyncio
from anthropic import AsyncAnthropic
from pathlib import Path

class KnowledgeManager:
    def __init__(self, event_stream, sandbox_fs):
        self.es = event_stream
        self.fs = sandbox_fs
        self.last_offset = 0
        self.classifier = AsyncAnthropic()  # uses Haiku

    async def run(self):
        while True:
            new_events = self.es.read_from(self.last_offset)
            for event in new_events:
                if event.kind == "Observation":
                    await self.maybe_promote(event)
                self.last_offset += 1
            await asyncio.sleep(0.5)  # or use inotify for instant reaction

    async def maybe_promote(self, event):
        decision = await self.classifier.messages.create(
            model="claude-haiku-4-5",
            max_tokens=200,
            tools=[salience_tool_def],  # constrained: {promote, artifact_kind, target_path}
            messages=[{"role": "user", "content": render_event(event)}],
        )
        d = decision.content[0].input
        if not d["promote"]:
            return

        # Read the spill, extract the artifact, write to artifacts/
        raw = self.fs.read(event.result["ref"])
        artifact = extract(raw, kind=d["artifact_kind"])
        artifact_path = Path("artifacts") / d["target_path"]
        self.fs.write_atomic(artifact_path, artifact)

        # Emit Knowledge event back into stream
        self.es.append({
            "kind": "Knowledge",
            "ref": str(artifact_path),
            "artifact_kind": d["artifact_kind"],
        })
```

## What's documented vs inferred

- **Documented:** the existence of a Knowledge Manager agent, the async-loop pattern, the FS-as-memory choice over vectorstore, the artifact promotion concept — all from the Lance Martin × Peak Ji interview and the Context Engineering blog.
- **Inferred:** the exact salience-filter implementation, the specific directory taxonomy under `artifacts/`, the precise event loop polling interval. These follow standard practice.

## Cross-references

- The KM tails [Layer 00 — Event Stream](../00-event-stream/).
- It writes into the filesystem subsystem of [Layer 06 — Tool Execution Layer](../06-tool-execution-layer/).
- The "why no vectorstore" rationale is also covered in [Layer 08 — Context Engineering](../08-context-engineering/).

## References

1. Lance Martin × Peak Ji webinar — section on the three-agent split
2. Peak Ji, *Context Engineering for AI Agents* — section on "filesystem as the ultimate context"
