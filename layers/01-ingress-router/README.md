# Layer 01 — Ingress / Central Router

**Color in HLD:** pink · **Position:** the very first layer the user's request hits

![Ingress / Router architecture](./ingress-router.png)

## TL;DR

The ingress layer is responsible for **everything that happens before any agent sees the task**: auth, rate-limiting, allocating a session, booting a fresh Firecracker microVM in ~150 ms, and initializing the event stream WAL. It's "boring infrastructure" — but the choice of Firecracker over Docker is the single decision that makes the rest of the architecture viable.

## What this layer does

Walk through the flow:

1. **API Trigger** — User POSTs a task to `/tasks`. HTTPS gateway terminates TLS.
2. **Auth + Rate Limit** — Check API key / cookie / OAuth, enforce per-user quotas.
3. **Session Allocator** — Either resume an existing session (if the user provided a `session_id`) or allocate a new one.
4. **VM Boot** — Boot a Firecracker microVM with the agent's standard Ubuntu image. Cold-boot in ~150 ms; resume from snapshot is faster.
5. **Event Stream Init** — Create the empty `event_stream.jsonl` file in the VM, write the first `Message` event from the user's task.

The Planner picks up from there.

## Why Firecracker (and not Docker)

This is the architectural fork that matters. Per Tao Zhang (Manus co-founder, in the E2B case study):

- **Docker container spin-up**: 10–20 seconds, doesn't expose a full OS, hard to install packages cleanly inside.
- **Firecracker microVM spin-up**: ~150 ms, full Linux kernel, hardware-virtualized isolation (KVM-backed), agent has `sudo` and can install whatever it wants.

Firecracker is the same technology that powers AWS Lambda. It gives you VM-level isolation at near-container speed. For an agent that needs to safely execute arbitrary code, drive a browser, install Python packages, and potentially run for hours — Docker just doesn't cut it.

Firecracker microVMs have these properties Manus relies on:

- **Hardware isolation.** Each session is a real VM with its own kernel. No cross-tenant data leakage possible at the syscall level.
- **Boot speed.** 150 ms means the user doesn't perceive a "warmup" delay.
- **Snapshot/resume.** Idle sessions can be snapshotted to disk and resumed in tens of milliseconds when the user returns. Paid Manus sessions persist for up to 14 days this way.
- **Tiny memory overhead.** ~5 MiB per VM at idle. You can fit thousands of paused sessions on one host.

Manus delegates the Firecracker management to **E2B**, who runs them as a service. E2B handles the host-side: KVM tuning, virtio devices, snapshot storage, the API for "give me a new sandbox."

## Components

- **HTTPS Gateway** — TLS termination. Could be nginx, Traefik, or a managed load balancer.
- **Auth + Rate Limit** — Standard API-gateway concerns. Validates the user's credentials, checks per-plan quotas, enforces concurrent-session limits.
- **Session Allocator** — Maps the user to an existing VM (resume) or allocates a fresh one (new task).
- **VM Boot** — Calls E2B's `Sandbox.create()` (or equivalent). Returns a session handle.
- **Event Stream Init** — Writes the first event into the freshly mounted filesystem.

## Data flows

```
User → HTTPS Gateway → IngressGuard → SessionAlloc → VMBoot → EventStreamInit
                                                                     │
                                                                     ▼
                                                             [Planner Agent]
                                                          (reads first Message)
```

The ingress layer doesn't talk to any LLM. It's pure infrastructure. Once the VM is up and the event stream is initialized, control passes to the Planner.

## Key design decisions

- **One VM per session, not per task.** A session might span many tasks. The VM lives across the conversation; only the WAL grows.
- **VM is *not* shared between users.** Hardware isolation is the security boundary.
- **Snapshot-on-idle.** Manus pauses VMs aggressively when the user isn't interacting; resuming is cheap. This is what makes "persist for 14 days" affordable.
- **Network egress only by default.** No inbound traffic to the VM unless the agent explicitly calls `deploy_expose_port` (see [Layer 06](../06-tool-execution-layer/)).

## Open-Source Toolkit

| Tool | Role | Notes |
|---|---|---|
| **[Firecracker](https://github.com/firecracker-microvm/firecracker)** | The microVM hypervisor | AWS's open-source Rust VMM. Use this if you want to self-host. |
| **[E2B](https://e2b.dev/)** | Managed Firecracker sandboxes | What Manus actually uses. Python SDK: `from e2b import Sandbox; sbx = Sandbox.create()`. |
| **[Modal Labs](https://modal.com/)** | Alternative serverless sandbox | Different API, similar capabilities. Python-first. |
| **[Daytona](https://www.daytona.io/)** | Open-source dev sandboxes | Self-hostable, container + VM hybrid. |
| **[KubeVirt](https://kubevirt.io/)** | Firecracker on Kubernetes | If you already run K8s and want VM workloads on the same fleet. |
| **[Cloud Hypervisor](https://www.cloudhypervisor.org/)** | Intel's Firecracker alternative | Slightly heavier, more features. |
| **[Kata Containers](https://katacontainers.io/)** | OCI-compatible VM-backed containers | Bridges the Docker-vs-VM tradeoff. |
| **[FastAPI](https://fastapi.tiangolo.com/)** | The ingress API itself | What you'd write in front of the sandbox provider. |
| **[Traefik](https://traefik.io/traefik/)** / **[Caddy](https://caddyserver.com/)** | HTTPS termination + routing | Either works. Traefik integrates well with K8s. |

**Recommended starting stack:**

```python
# pyproject.toml
dependencies = ["fastapi", "uvicorn", "e2b", "pydantic"]

# main.py
from fastapi import FastAPI, Depends, HTTPException
from e2b import Sandbox

app = FastAPI()

@app.post("/tasks")
async def submit_task(task: TaskRequest, user = Depends(auth)):
    if rate_limit_exceeded(user):
        raise HTTPException(429)

    # 150 ms boot — async friendly
    sbx = await Sandbox.create(template="ubuntu-22.04-agent")

    # Initialize event stream WAL
    await sbx.filesystem.write(
        "/home/ubuntu/.manus_session/event_stream.jsonl",
        json.dumps({"kind": "Message", "role": "user", "text": task.text}) + "\n",
    )

    return {"session_id": sbx.sandbox_id, "status": "ready"}
```

That's the entire ingress layer in 15 lines. The hard work — making microVMs boot in 150 ms — is done by E2B / Firecracker.

## What's documented vs inferred

- **Documented:** Firecracker microVM use, 150ms boot, 14-day persistence (paid), per-session isolation — all explicitly stated by Tao Zhang in the E2B case study.
- **Inferred:** The specific gateway/auth/rate-limit choices (FastAPI, exact quota model) are inferred from standard practice for AI-agent API products.

## Cross-references

- The Event Stream this layer initializes is described in [Layer 00](../00-event-stream/).
- The Planner ([Layer 02](../02-planner-agent/)) is the first consumer after ingress.

## References

1. E2B case study — *[How Manus uses E2B to provide agents with virtual computers](https://e2b.dev/blog/how-manus-uses-e2b-to-provide-agents-with-virtual-computers)*
2. Firecracker design paper — [Firecracker: Lightweight Virtualization for Serverless Applications (NSDI 2020)](https://www.usenix.org/conference/nsdi20/presentation/agache)
3. Peak Ji's X confirmation of per-session VM isolation
