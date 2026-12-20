# ADR 005: Inter-agent transport (A2A vs MCP as an agent bus)

- **Status:** Proposed (2026-10-06)
- **Requirements:** MAS-03 (choose the transport by eval), MAS-01/04, UI-02, SAFE-02/03, PRIN-04
- **Related:** ADR-001 (automations export as A2A AgentCard skills; `call: a2a` for remote agents)

## Context

mushin automations need to call other agents (remote services, or another mushin) and to be callable *as agents*.
Two open protocols fit, both now under the Agentic AI Foundation:

- **A2A 1.0** (`a2a-sdk` 1.2.2 installed): agent-to-agent task delegation. Discovery via an AgentCard; a task has a
  lifecycle (`submitted → working → completed | failed | canceled | rejected`, and the interrupted states
  `input-required` and `auth-required`); results come back as artifacts; status and artifacts can stream over SSE.
- **MCP** (`mcp` 2.3.0), used as an agent bus: each agent is an MCP server, and "run the agent" is a tool call.
  mushin already exposes itself this way: `mushin mcp` (UI-02) serves `mushin_build`, `mushin_run`,
  `mushin_inbox`, `mushin_approve` and others over stdio.

mushin runs are long-running and can pause for a person's approval for up to 24h (SAFE-03, RUN-08). The transport
has to carry that pause honestly, without moving the approval itself to the remote caller.

## Experiment

Both prototypes run in one process on 127.0.0.1 ephemeral ports. The harness uses a fake tool box, so there is no
model and no network beyond loopback: `.venv/bin/python -m evals.suites.multiagent.transport_bench --n 20`.

- **A2A side:** `mushin/multiagent/a2a_server.py` with the `send_message` client in `mushin/tools/a2a.py`.
- **MCP side:** mushin's existing `make_server(...)` mounted as `streamable_http_app()`, with the `mcp.Client`.

Each call includes connection setup, plus the card fetch (A2A) or session initialize (MCP), since that is what one
agent calling another pays. Results are from an M-series laptop, n=20, and indicate scale only:

| | A2A (SSE stream) | A2A (unary) | MCP streamable HTTP |
|---|---|---|---|
| Round trip "run automation, get result", p50 / p95 | 103 / 168 ms | 162 / 196 ms | 72 / 121 ms |
| Status events during one run | 3 (working, step done, completed) | final task only | 0 (one tool result) |
| Approval-paused run | task `input-required`, with a task id and an inbox hint; a follow-up message on the same task reports `completed` after a local approval | same | ad hoc JSON `status: "waiting"` with a run id; the caller polls `mushin_runs` / `mushin_logs`; the protocol has no task handle |
| Auth | the card declares an HTTP bearer `securityScheme`; enforced by our ASGI guard (token in `MUSHIN_HOME/state/a2a.token`, loopback Host only) | same | stdio: process boundary, no auth. HTTP: OAuth 2.1 resource-server model (`TokenVerifier`); not wired in mushin |
| Discovery | AgentCard per automation: description, skill, input/output modes | same | `tools/list` on one server: every automation behind one generic `mushin_run(name)` |

The first A2A prototype was slower (p50 278 ms) because the executor polled the run every 200 ms. It now waits on
the run itself, and the remaining gap (~30 ms) is the card fetch plus SDK overhead. A gap that size is negligible
next to a model step (seconds) or an approval wait (minutes to hours).

## Decision

1. **A2A is mushin's agent-to-agent transport (MAS-03).**
   - **Serve:** `mushin agents serve` exposes the selected automations, one AgentCard each, over the JSON-RPC
     binding with SSE streaming. It binds loopback only, requires a bearer token, and checks the Host header.
   - **Call:** the `a2a` adapter (`a2a.list_agents`, `a2a.call`) makes any A2A agent a plan step.
     - Risk: `a2a.call` is low for loopback URLs and `send_as_user` for any other host, so the runtime guard pauses
       a remote call for approval (SAFE-02).
   - **Why:** A2A's task lifecycle maps one-to-one onto mushin run states:
     - running → `working`
     - waiting for approval → `input-required`
     - succeeded → `completed` plus a `result` artifact
     - failed, denied or expired → `failed`

     The task id is a durable handle to come back to (it is stored as the run's trigger, `a2a:<task id>`). MCP
     tool calls have no equivalent, short of the still-experimental Tasks extension.
2. **Approvals never travel over A2A.** An `input-required` task tells the caller that a person must decide on the
   serving machine (`mushin inbox`, `mushin approve <run>`). A follow-up message only reports the run's state. This
   keeps SAFE-03 intact: a remote agent can't approve its own risky request.
3. **MCP stays the tool and control plane:**
   - tools come in through MCP-shaped adapters (TOOL-05) and configured MCP servers (TL-06);
   - other agents *drive* mushin through `mushin mcp`: build, run, inspect, and approve with `confirm: true`
     (UI-02).

   Exposing mushin over MCP needs nothing new: `mushin mcp` (stdio) is the way. An HTTP MCP endpoint is a few lines
   (`make_server(...).streamable_http_app()`, as in the bench), but don't ship it until it has a token verifier.
4. **Revisit** if MCP's Tasks extension (long-running calls with an input-required result) stabilizes and gets
   SDK support. Its answer to the approval question would then be as good as A2A's, and one protocol could serve
   both planes.

## Consequences

- `a2a-sdk` stays an optional extra (`mushin[a2a]`). Everything imports it lazily, and the a2a tests skip without it.
- **Engine gap:**
  - A remote task that ends `input-required` is currently a *failed* step whose message names the remote task. The
    engine has no "waiting on a remote task" state.
  - Hook needed in `runtime/engine.py`: a `ToolResult.meta["wait"] = {"kind": "remote", "poll": {...}}` convention
    that pauses the run (`Paused("remote", ...)`) and re-polls on `tick_waiting`, the same way timers are re-checked.
- **Not done:**
  - push notifications, the gRPC and HTTP+JSON bindings, signed cards, and multi-tenant serving;
  - the v0.3 compatibility mode (off);
  - the served task store is in memory. Run state is durable in the run store, but task history before a server
    restart is not.
