# Layer 00 — Event Stream

**Color in HLD:** amber · **Position:** cross-cutting (lives inside the Firecracker VM, every other layer reads/writes here)

![Event Stream architecture](./event-stream.png)

## TL;DR

The event stream is an **append-only, typed write-ahead log** that lives at `/home/ubuntu/.manus_session/event_stream.jsonl` inside each session's Firecracker VM. It is the single source of truth for every agent in the system. No agent stores state internally — they all read from this log. Commit to this design choice first, and the rest of the architecture falls out naturally.

## What this layer does

When you submit a task to Manus, the first thing the ingress layer does after booting your VM is initialize an empty JSONL file. From that moment on, **every meaningful thing that happens in the session is appended as a typed event to this file** — the user's message, the planner's decomposition, every tool call, every observation that comes back, every artifact the Knowledge Manager promotes, every sub-agent's `submit_results`. Nothing is mutated, nothing is deleted. New rows only.

Each event has a strict type. There are six:

| Event | Author | Payload |
|---|---|---|
| `Message` | user or assistant | role + text |
| `Plan` | planner | list of `PlanStep`s |
| `Action` | executor or sub-agent | `{tool, input}` |
| `Observation` | executor or sub-agent | `{tool, result, exit_code, latency_ms}` |
| `Knowledge` | knowledge manager | `{ref: file_path}` |
| `Datasource` | executor | `{api, schema_id}` |

When the Executor needs to build a prompt for the next LLM call, it reads this log sequentially, renders each event into a textual form, and concatenates. Same for sub-agents in "context-inheriting" mode — they get a snapshot of the parent's stream as starting context.

## Why an event stream and not a chat history

This is the single design choice that everything else depends on. Compare:

- **Chat history pattern (LangChain agents, most early frameworks):** maintain a list of `{role, content}` messages. Mutating, rewriting, or removing messages mid-session is common. The "context" is implicit — whatever ends up in the message list.

- **Event stream pattern (Manus):** maintain a typed, append-only log. Mutations are not allowed by convention. The context is explicit — every prompt is built deterministically by reading the log from the start.

The event stream pattern unlocks four things at once:

**1. KV-cache stability.** Because the log is append-only and rendered deterministically, the prompt prefix is **bit-stable** across iterations. Anthropic's prompt-cache (or any provider's) hits 99% of the time. This is the difference between $0.30/Mtok and $3.00/Mtok — a 10× cost gap (see [Layer 08](../08-context-engineering/)).

**2. Sub-agent coordination without a message bus.** A sub-agent in "context-inheriting" mode just gets a snapshot of the parent's stream. No RPC, no chat protocol, no orchestrator daemon. The stream *is* the protocol.

**3. Crash recovery.** If the VM is paused or crashes, the JSONL file on disk is the source of truth. On resume, the agent rebuilds its in-memory state by replaying the log. No separate checkpointing system.

**4. Auditability.** Every action and every observation is there in chronological order. Debugging, post-mortems, and evals all work over the same artifact.

## Components

There are essentially no "components" inside this layer — it's a file plus a small library for reading/writing it. The interesting design is in the **discipline** of using it.

- `event_stream.jsonl` — the WAL itself. One JSON object per line. Newline-delimited.
- `event_stream_writer` — a thin wrapper that appends events. Crucially, **JSON keys are emitted in stable order**, because reordering them invalidates the KV-cache prefix.
- `event_stream_reader` — reads the file sequentially and yields parsed events. Used by the prompt assembler.

## Data flows

```
Knowledge Manager   ─┐
Executor           ──┼──→  Event Stream  ──→  Prompt Assembler  ──→  LLM
Sub-agents         ──┘                  
                                         ──→  Knowledge Manager (async tail)
                                         ──→  Crash recovery (replay on resume)
```

Everyone writes via append. The Prompt Assembler and Knowledge Manager both *read* from the stream. The Knowledge Manager additionally tails the stream asynchronously and emits new `Knowledge` events back into it.

## Key design decisions and why

- **JSONL not JSON.** A JSON array would require rewriting the file (or seeking and inserting) for every append. JSONL is `O(1)` append with a single `write()` syscall — and the file remains parseable line-by-line.
- **Stable key ordering.** Many JSON serializers don't guarantee key order. Manus uses a serializer that does (Python's `json.dumps(sort_keys=True)` or equivalent), because any reordering breaks the KV-cache.
- **No mutation, ever.** If you need to "correct" a previous event, you append a new event that supersedes it. The Planner's prompt is structured to read the most recent event of each kind.
- **No timestamps in rendered events.** Or, if timestamps are present, they're truncated to a stable granularity (e.g., bucket by minute). Per-call precise timestamps kill the cache.

## Open-Source Toolkit

If you want to build your own event-stream layer:

| Tool | Use case | Notes |
|---|---|---|
| **JSONL + Python `json`** | Simplest possible WAL | This is literally what Manus does. `with open(path, 'a') as f: f.write(json.dumps(event, sort_keys=True) + '\n')`. |
| **[SQLite with WAL mode](https://sqlite.org/wal.html)** | If you want indexed queries | `PRAGMA journal_mode=WAL`. Insert events as rows. Query by type/author. ACID for free. |
| **[NATS JetStream](https://docs.nats.io/nats-concepts/jetstream)** | If you want network-distributable streams | Append-only by design. Subscribe for tailing. Lightweight (single binary). |
| **[Redpanda](https://redpanda.com/)** | Kafka-compatible, lighter | Better than Kafka for single-node setups. Use only if you outgrow JSONL. |
| **[EventStoreDB](https://www.eventstore.com/)** | Purpose-built event-sourcing DB | Overkill for a single-session agent. Useful if you have a fleet. |
| **[Apache Kafka](https://kafka.apache.org/)** | At scale | Don't reach for this until you have hundreds of concurrent sessions. |
| **[Pydantic](https://docs.pydantic.dev/)** (Python) | Type-safe event schemas | Define each event variant as a Pydantic model and use `model_dump_json()` for stable serialization. |

**Recommended starting stack for a personal build:**

```python
# pyproject.toml
dependencies = ["pydantic>=2.0", "anthropic>=0.40"]

# event_stream.py
from pydantic import BaseModel
from typing import Literal, Union
import json

class Message(BaseModel):
    kind: Literal["Message"] = "Message"
    role: str
    text: str

class Plan(BaseModel):
    kind: Literal["Plan"] = "Plan"
    steps: list[dict]

class Action(BaseModel):
    kind: Literal["Action"] = "Action"
    tool: str
    input: dict

# ...etc

Event = Union[Message, Plan, Action]  # tagged union by `kind`

class EventStream:
    def __init__(self, path: str):
        self.path = path

    def append(self, event: Event) -> None:
        # `mode_dump_json` sorts keys deterministically in pydantic v2
        with open(self.path, 'a') as f:
            f.write(event.model_dump_json() + '\n')

    def read_all(self) -> list[Event]:
        with open(self.path) as f:
            return [self._parse(line) for line in f]
```

That's the entire layer. ~30 lines of Python and you have the foundation of a multi-agent architecture.

## What's documented vs inferred

- **Documented:** the event stream pattern and the six event types are explicitly described in the leaked `manus_20250310` system prompt and in Peak Ji's Context Engineering blog post.
- **Inferred:** the exact path (`/home/ubuntu/.manus_session/event_stream.jsonl`) is named for clarity but the precise filename in production is not publicly disclosed. The `sort_keys=True` discipline is inferred from Peak's quote about JSON key reordering breaking caches.

## Cross-references

- Read [Layer 08 — Context Engineering](../08-context-engineering/) immediately after this one. The rules in 08 are what enforce this layer's discipline.
- The Executor ([Layer 04](../04-executor-agent/)) is the primary consumer.
- The Knowledge Manager ([Layer 05](../05-knowledge-manager/)) tails the stream asynchronously.

## References

1. Peak Ji, *Context Engineering for AI Agents: Lessons from Building Manus* — section on "Append-only context"
2. Leaked `manus_20250310` system prompt — `<event_stream>` block
