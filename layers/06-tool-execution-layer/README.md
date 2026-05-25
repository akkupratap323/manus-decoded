# Layer 06 — Tool Execution Layer

**Color in HLD:** slate (with nested blue / slate / amber / yellow subsystems) · **Position:** the runtime inside the Firecracker microVM

![Tool Execution Layer architecture](./tool-execution-layer.png)

## TL;DR

The tool layer is where the agent's *intentions* turn into *actions*. It receives tool calls from the Executor and sub-agents, dispatches them by **prefix** to one of four subsystems (Browser / Shell / Filesystem / Deploy), executes them inside the Firecracker microVM, captures the observation, and returns. There are ~29 tools total. The prefix-based dispatch is what enables logit masking at decode time.

## What this layer does

Every tool call hits the dispatcher. Routing rules:

| Prefix | Subsystem | Examples |
|---|---|---|
| `browser_*` | Browser | `browser_navigate`, `browser_click`, `browser_view` |
| `shell_*` | Shell | `shell_exec`, `shell_view`, `shell_wait`, `shell_kill` |
| `file_*` | Filesystem | `file_read`, `file_write`, `file_find_in_content`, `file_find_by_name` |
| `message_*` | Messaging (to user) | `message_notify_user`, `message_ask_user` |
| `deploy_*` | Deploy | `deploy_expose_port`, `deploy_apply_deployment` |
| `info_search_web` | Web search | Single tool, prefix is the whole name |
| `make_manus_page` | Reporting | Builds a shareable artifact page |
| `idle` | Terminal | Marks the agent as done |

The tool definitions (the JSONSchemas the model sees) total ~29. The exact count has wobbled across Manus versions — leaked prompts say 29, Tao Zhang said 27, Peak said "< 20 atomic" in October 2025. The shape is stable across versions.

## Why prefix-based dispatch

Tool names aren't just identifiers — they're **routing keys**. Two reasons:

**1. Logit masking.** During inference, Manus uses a state machine that decides which tools are currently allowed (e.g., "browser is mid-navigation, only `browser_view` and `browser_wait` are valid"). The masking is implemented at the token level: forbid any token sequence starting with `shell_` or `file_` if those prefixes are disallowed in the current state. Because all tools in a category share a prefix, **the state machine can mask whole categories with a single rule**. Without prefixes, you'd need per-tool rules.

**2. Cache discipline.** Tool definitions are part of the static prompt prefix. Adding a new tool means appending one entry to the tool block — but if tool names are randomly ordered, the new tool might land in the middle of the list, shifting every byte after it and invalidating the cache. Prefixed groups are easy to keep in stable order: alphabetize by prefix first, then by name within prefix.

## The four subsystems

### Browser Subsystem (~13 tools)

The agent drives a headless Chromium instance via the **`browser-use` library** (open-source). Inside the VM:

- Chromium runs in headless mode listening on `:9222` (Chrome DevTools Protocol port).
- `browser-use` talks to it via playwright, which speaks CDP over WebSocket.
- The agent's tool calls (`browser_navigate`, `browser_click`, `browser_input`) get translated into CDP commands (`Page.navigate`, `Runtime.evaluate`, `Input.dispatchMouseEvent`).
- Observations come back as serialized DOM, screenshots, console logs.

**Anti-bot fallback:** when a site triggers anti-bot detection (CAPTCHA, Cloudflare challenge, etc.), there's a separate tool — **Browser Operator** — that hands the browsing over to the user's *local* Chrome via WebSocket. Because the user's local Chrome isn't headless and has the user's cookies, the anti-bot heuristics pass. This is a real-world resilience feature, not a clever architectural trick.

### Shell Subsystem (~5 tools)

A long-lived `bash` PTY. The agent's `shell_exec` calls go through:

- `forkpty(3)` creates a pseudo-terminal.
- `execve(2)` runs `/bin/bash`.
- The process is addressable by a `handle_id`, so long-running processes survive across iterations.
- `shell_view(handle)`, `shell_wait(handle, timeout)`, `shell_kill(handle)` all reference the same handle.

The shell is where **MCPs (Model Context Protocol servers)** live. Manus exposes MCPs as **CLI binaries** in the shell rather than as bound function-calls. This is a deliberate choice — it keeps the function-calling tool list small (which keeps the KV-cache prefix stable) while still letting the agent access arbitrary MCP capability via `shell_exec`.

### Filesystem Subsystem (~5 tools)

POSIX wrappers. The interesting ones are the retrieval tools:

- `file_find_by_name(pattern, base)` → glob.
- `file_find_in_content(pattern, base)` → grep (often `ripgrep` under the hood).
- `file_read(path, lines)` → reads only the requested line range, not the whole file.

The directory layout under `/home/ubuntu/` is well-defined:

```
/home/ubuntu/
├── todo.md
├── scratch/                  # large blobs spilled from compaction
├── artifacts/                # KM-promoted clean outputs
├── full_tool_results/        # raw observations over THRESHOLD
├── subagent_returns/         # each sub-agent's submit_results JSON
└── .manus_session/
    ├── event_stream.jsonl    # the WAL
    ├── plan.json
    └── kv_prefix_hash.txt    # last known good cache prefix
```

`/opt/.manus/` is mounted read-only and contains the tool server binaries.

### Deploy Subsystem (~2 tools)

- `deploy_expose_port(port)` → allocates a public URL.
- `deploy_apply_deployment(config)` → applies a richer deployment configuration.

Backed by a **Cloudflare Tunnel** that pierces the egress-only network policy of the Firecracker VM and exposes the requested port to the public internet. This is how Manus lets the agent show the user a live preview of a deployed app.

## Components

- **Tool Dispatcher** — single entry point. Reads the tool name's prefix and routes.
- **Tool Server** — long-lived Python process inside the VM that hosts the dispatcher and the four subsystem clients. Owns the connection to Chromium, the bash PTYs, the FS handles.
- **Per-subsystem clients** — `browser-use`, the shell PTY handles, the file API wrappers, the Cloudflare Tunnel client.

## Data flows

```
Executor / Sub-agent → ToolDispatcher (by prefix)
                              │
            ┌─────────────────┼─────────────────┬─────────────┐
            ▼                 ▼                 ▼             ▼
        Browser            Shell           Filesystem      Deploy
        Subsystem        Subsystem        Subsystem      Subsystem
            │                 │                 │             │
            ▼                 ▼                 ▼             ▼
        Chromium          bash PTY         ext4 on        cf tunnel
       (CDP :9222)       (forkpty)       Firecracker
            │                 │                 │             │
            └─────────────────┴─────────────────┴─────────────┘
                                  │
                                  ▼
                         Observation Compactor
                                  │
                                  ▼
                         Event Stream (write Observation event)
```

## Key design decisions

- **MCPs as CLIs, not function-calls.** Keeps the tool list small. The agent calls `shell_exec("mcp-tool --args ...")` instead of having every MCP tool be its own function definition.
- **One bash PTY per session, persistent.** Long-running processes survive across iterations.
- **Browser is real Chromium, not a scraper.** Means JS executes, SPAs work, and anti-bot fallback can be a real handover to user-Chrome.
- **No timeouts at the function-call layer.** Timeouts live inside the shell subsystem (`shell_wait`). This avoids cluttering the tool definitions with per-tool timeout fields, which would bloat the prompt.

## Open-Source Toolkit

| Tool | Role | Notes |
|---|---|---|
| **[E2B SDK](https://e2b.dev/)** | Sandbox itself + base tooling | What Manus actually uses. The Python SDK exposes `sandbox.filesystem`, `sandbox.commands`, `sandbox.browser`. |
| **[browser-use](https://github.com/browser-use/browser-use)** | LLM-driven browser automation | The actual library Manus uses. Wraps playwright with agent-friendly primitives. |
| **[Playwright](https://playwright.dev/)** | Lower-level browser automation | `browser-use` is built on this. Use directly if you want fine-grained control. |
| **[Stagehand](https://github.com/browserbase/stagehand)** (Browserbase) | Alternative to browser-use | Newer, also LLM-friendly. Worth comparing. |
| **[Playwright MCP](https://github.com/microsoft/playwright-mcp)** | MCP server for browsing | If you want browser-use through MCP instead of direct. |
| **[Model Context Protocol](https://modelcontextprotocol.io/)** (Anthropic) | The MCP spec itself | Read this before designing your own tool layer. |
| **[CDP (Chrome DevTools Protocol)](https://chromedevtools.github.io/devtools-protocol/)** | The underlying browser API | What both Playwright and browser-use eventually call. |
| **[Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)** | Public URL from a private VM | For the deploy subsystem. Free tier exists. |
| **[ngrok](https://ngrok.com/)** | Cloudflare Tunnel alternative | Easier setup but paid. |
| **[ptyprocess](https://github.com/pexpect/ptyprocess)** (Python) | Pseudoterminal handling | If you're building the shell subsystem yourself. |

**Recommended starting stack:**

```python
# pyproject.toml
dependencies = ["e2b>=1.0", "browser-use>=0.1", "anthropic"]

# tool_dispatcher.py
from e2b import Sandbox
from browser_use import Browser  # or use Sandbox's built-in browser

class ToolDispatcher:
    def __init__(self, sandbox: Sandbox):
        self.sbx = sandbox
        self.browser = Browser(cdp_url=f"ws://localhost:9222")

    async def execute(self, tool_name: str, input: dict) -> dict:
        prefix = tool_name.split("_")[0]
        match prefix:
            case "browser":
                return await self._dispatch_browser(tool_name, input)
            case "shell":
                return await self._dispatch_shell(tool_name, input)
            case "file":
                return await self._dispatch_file(tool_name, input)
            case "deploy":
                return await self._dispatch_deploy(tool_name, input)
            case _:
                raise ValueError(f"Unknown tool prefix: {prefix}")

    async def _dispatch_shell(self, tool_name, input):
        if tool_name == "shell_exec":
            result = await self.sbx.commands.run(input["cmd"], cwd=input.get("cwd", "/home/ubuntu"))
            return {"stdout": result.stdout, "stderr": result.stderr, "exit_code": result.exit_code}
        # ... etc

    async def _dispatch_file(self, tool_name, input):
        if tool_name == "file_read":
            content = await self.sbx.filesystem.read(input["path"])
            return {"content": content}
        if tool_name == "file_find_in_content":
            # use ripgrep inside the sandbox
            result = await self.sbx.commands.run(f"rg --json {input['pattern']} {input['base']}")
            return parse_rg_output(result.stdout)
        # ... etc
```

The E2B SDK does most of the heavy lifting — sandbox creation, filesystem, command exec, and (in newer versions) browser support are all built in. You're mainly writing the dispatcher and the prefix routing.

## What's documented vs inferred

- **Documented:** the ~29 tools, the prefix convention, the masking-vs-removing-tools rule, MCPs-as-CLI-binaries, the Cloudflare Tunnel for `deploy_*`, the browser-use library — all from the leaked system prompt, Peak's blog, and the E2B case study.
- **Inferred:** the exact CDP layering inside browser-use, the precise `forkpty`/`execve` flow for shell, the `ripgrep` usage for `file_find_in_content`. These are best-guess implementations following standard practice.

## Cross-references

- The Executor ([Layer 04](../04-executor-agent/)) is the primary caller.
- Sub-agents ([Layer 03](../03-sub-agent-pool/)) also call this dispatcher.
- Observations flow back into [Layer 00 — Event Stream](../00-event-stream/) via the Executor's Observation Compactor.

## References

1. Leaked `manus_20250310` system prompt — the full tool.json with all ~29 tools
2. E2B case study — sandbox internals
3. Peak Ji's Context Engineering blog — sections on tool masking and prefixed naming
4. browser-use library — [https://github.com/browser-use/browser-use](https://github.com/browser-use/browser-use)
