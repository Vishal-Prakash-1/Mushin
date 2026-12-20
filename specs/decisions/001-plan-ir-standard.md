# ADR 001: Plan IR standard

- **Status:** Accepted (2026-10-03). Answers: schema-conformant with mushin-specific semantics is OK; data flow uses explicit refs internally, lowered to a jq subset.
- **Date:** 2026-10-03
- **Requirements:** IR-01..04, COMP-01..04, SAFE-01/02/06, MAS-01..03, TOOL-05/08/10, TRIG-01/03, RUN-04/08
- **Survey date:** facts below were checked against the sources linked, on 2026-10-03, unless marked **[unverified]**.

## Context

The `compiler` turns a canonical SOP plus a tool map into a plan IR, which the local runtime executes. IR-02 asks the IR to conform to an existing open standard where one fits, with documented extensions. This ADR surveys the candidates and picks a base for each layer: flow IR, tool descriptors and agent interop.

Two constraints from elsewhere in specs/requirements.md shape the choice:

- **COMP-03:** a 7–14B local model must emit the IR under grammar or schema-constrained decoding. A compact, mostly linear document with few indirections works better here than a graph built from cross-references.
- **IR-03:** the IR must be human-readable and diffable, with stable IDs and ordering.

## Requirements checklist

| # | Need | Source |
|---|---|---|
| N1 | Node kinds: tool call (MCP-shaped), LLM call, agentic step (Claude Code), branch, loop/foreach, approval, sub-automation, wait/timer | IR-01, TOOL-10, MAS-01 |
| N2 | Typed data flow, with JSON Schema for each step's input and output | IR-01 |
| N3 | Per-node metadata: risk class, frozen or dynamic, idempotency, provenance, fallback path used | SAFE-01, COMP-02, RUN-04, IR-04, TOOL-08 |
| N4 | Plan versioning | IR-01, COMP-04 |
| N5 | YAML rendering, stable IDs, diffable | IR-03 |
| N6 | Triggers: cron and file watch | TRIG-01/03 |
| N7 | Multi-agent composition, A2A-compatible | MAS-01..03 |
| N8 | A validator usable from Python (JSON Schema or an SDK) | IR-02 acceptance |
| N9 | Open, neutral governance, permissive license, active | IR-02 |
| N10 | Friendly to small-model constrained decoding | COMP-03 |

## Candidates

### 1. Oracle Open Agent Specification ("Agent Spec")

- **What it is:** a declarative configuration language for agents and "LLM fixed-flows", serialized to JSON or YAML. Its positioning doc calls it "an intermediate representation that abstracts away implementation details of specific agentic frameworks". [positioning.rst](https://github.com/oracle/agent-spec/blob/main/docs/pyagentspec/source/agentspec/positioning.rst)
- **Version and governance:**
  - Spec 26.3.1 is the latest released language spec. A 26.4.0 JSON schema already sits in the repo. [json_spec dir](https://github.com/oracle/agent-spec/tree/main/docs/pyagentspec/source/agentspec/json_spec)
  - `pyagentspec` 26.3.1 shipped 2026-09-11 and is still classified "3 - Alpha". [PyPI](https://pypi.org/project/pyagentspec/)
  - License is Apache-2.0 OR UPL-1.0.
  - Governance is Oracle-owned. The README describes no foundation and no neutral TSC. About 436 stars, last pushed 2026-10-01. [repo](https://github.com/oracle/agent-spec)
- **Model:** a `Flow` holds nodes, `ControlFlowEdge`s and `DataFlowEdge`s, and cycles are allowed. The node library is LlmNode, APINode, AgentNode, FlowNode, CatchExceptionNode, MapNode, ParallelMapNode, ParallelFlowNode, BranchingNode, ToolNode, InputMessageNode, OutputMessageNode, StartNode and EndNode. Tools are ServerTool, ClientTool, RemoteTool, BuiltinTool, MCPTool and MCPToolBox, and every tool carries a `requires_confirmation` flag. The spec also defines `A2AAgent`, `RemoteAgent`, `Swarm` and `ManagerWorkers`, plus an `OllamaConfig` LLM config. [language spec 26.3.1](https://github.com/oracle/agent-spec/blob/main/docs/pyagentspec/source/agentspec/language_spec_26_3_1.rst)
- **Fit:**
  - **N1:** tool ✓, LLM ✓, agentic ✓ (AgentNode), branch ✓, loop ✓ (cycles and MapNode), sub-automation ✓ (FlowNode). Approval ~ (InputMessageNode or `requires_confirmation`, both conversation-oriented). Wait/timer ✗.
  - **N2:** ✓. Inputs and outputs are JSON Schema properties, wired with explicit data edges.
  - **N3:** ~. Every component has a free-form `metadata` dict. Nothing is standardized for risk, provenance and the rest.
  - **N4:** ~. `agentspec_version` versions the spec, not the plan, so the plan version must go in `metadata`.
  - **N5:** ~. It is YAML, but the serializer emits random UUID ids and `$component_ref` indirection through `$referenced_components`. That is legal but noisy to diff and harder for a small model to emit. IDs can be set explicitly.
  - **N6:** ✗. No triggers.
  - **N7:** ✓. A2AAgent, Swarm and ManagerWorkers.
  - **N8:** ~. See the test results below.
- **Gaps:** no wait node, no triggers, no plan version, and single-vendor governance. Extension has two paths, and both have costs:
  - *Plugin* custom components (`howto_plugin.rst`) need custom serializer plugins and fail the official JSON schema. Node schemas set `additionalProperties: false`, and unknown `component_type`s are not in the `anyOf`.
  - *`metadata`* is the only validator-safe extension point.
- **Python tooling:**
  - `pyagentspec` provides Pydantic models, a (de)serializer and adapters for LangGraph, AutoGen, CrewAI, OpenAI Agents, Microsoft Agent Framework and WayFlow.
  - `wayflowcore` 26.3.0 is the reference runtime.
  - Tested here: a 5-node flow built with pyagentspec 26.3.1 round-tripped through YAML. **But the SDK's own output failed the published 26.3.1 JSON schema under `jsonschema` Draft 2020-12.** The top-level `agentspec_version` key is rejected because `BaseFlow` sets `additionalProperties: false` inside an `anyOf`. It passed once that key was removed. This looks like an upstream schema bug and is worth reporting.

### 2. CNCF Serverless Workflow, now branded "Open Workflow Specification"

- **What it is:** a vendor-neutral YAML/JSON workflow DSL.
- **Version and governance:**
  - DSL v1.0.3 was released 2026-07-31; v1.0.0 was 2025-01-27. [releases](https://github.com/serverlessworkflow/specification/releases)
  - It became a CNCF Sandbox project on 2020-07-14. Whether it has since moved to Incubation is **[unverified]**.
  - License is Apache-2.0, with a GOVERNANCE.md and consensus-based maintainers. Schema `$id` is `https://open-workflow-specification.org/schemas/1.0.3/workflow.yaml`.
- **Model:** a `do` list of named tasks. Task types are `call`, `do`, `emit`, `for`, `fork`, `listen`, `raise`, `run`, `set`, `switch`, `try` and `wait`.
  - Built-in calls are `http`, `grpc`, `openapi`, `asyncapi`, `a2a` and `mcp`. `mcp` covers stdio and HTTP and defaults to protocol version `2025-06-18`.
  - Custom functions are declared under `use.functions` or come from versioned **catalogs**.
  - `run` supports container, script, shell and `workflow` (a nested workflow by namespace, name and version).
  - Every task supports `input.schema`, `output.schema` (JSON Schema) and `metadata`.
  - `document` requires `dsl`, `namespace`, `name` and `version`.
  - `schedule` supports `cron`, `every`, `after` and `on` (events). Events are CloudEvents.
  - `use.extensions` injects `before`/`after` tasks around matching tasks, for example around every `call`.
  - Sources: [dsl-reference.md](https://github.com/serverlessworkflow/specification/blob/main/dsl-reference.md), [schema/workflow.yaml](https://github.com/serverlessworkflow/specification/blob/main/schema/workflow.yaml)
- **Fit:**
  - **N1:** tool ✓ (`call: mcp`), branch ✓, loop ✓, sub-automation ✓, wait ✓. LLM ✗ and agentic ✗: there is no native task, so each is a custom function. Approval ~ (`listen` for an approval event).
  - **N2:** ✓ at the I/O boundaries, but data flow between steps uses implicit jq runtime expressions (`${ .x }`), not typed edges.
  - **N3:** ~. The `metadata` object is free-form.
  - **N4:** ✓. `document.version` is required.
  - **N5:** ✓. An ordered list of named tasks in plain YAML.
  - **N6:** cron ✓. File watch ~: mushin's watcher would emit a CloudEvent consumed by `schedule.on`.
  - **N7:** ~. `call: a2a` calls agents. There are no multi-agent constructs.
  - **N8:** ✓. Tested here, see below.
  - **N10:** ✓. The shape is compact and linear, with no cross-reference indirection.
- **Gaps:**
  - No LLM or agent primitive. Proposal [#1184 "agent characteristics extension"](https://github.com/serverlessworkflow/specification/issues/1184) (opened 2026-08-10, milestone v1.2.0, no maintainer comments yet) would add an optional `agent` object on tasks, with its own versioned schema.
  - No human-task primitive.
  - Every task uses `unevaluatedProperties: false`, so **`metadata` is the only place to put mushin fields**. Tested: an `x-mushin` key on a task is rejected.
- **Python tooling:**
  - The official Python SDK, now [open-workflow-specification/sdk-python](https://github.com/serverlessworkflow/sdk-python) (PyPI `serverlessworkflow-sdk` 1.0.0, 2022), **only supports spec v0.8**. Its last commit was 2025-11-04.
  - Validation is therefore plain `jsonschema` against `workflow.yaml`. Tested here: a mushin-style plan validated with 0 errors under `jsonschema` 4.23 Draft 2020-12. It used cron, `call: mcp`, a custom `mushin.llm` function, `listen` for approval, `wait`, `for` and `run: workflow`, with `metadata.mushin` on tasks. Negative cases (an unknown task field, a malformed `wait`) were rejected.
  - Conformance: a Gherkin CTK exists. No Python runtime exists; the runtimes are SonataFlow (Java), Synapse (.NET) and Lemline. That doesn't matter, because mushin is its own runtime.

### 3. OpenAPI Initiative Arazzo

- **What it is:** deterministic sequences of API calls over OpenAPI and AsyncAPI descriptions.
- **Version and governance:** v1.1.0, dated 2026-05-17, Apache-2.0, OpenAPI Initiative (Linux Foundation). [spec](https://spec.openapis.org/arazzo/latest.html), [repo](https://github.com/OAI/Arazzo-Specification)
- **Model:**
  - A step references `operationId`, `operationPath`, `workflowId` or (new in 1.1) `channelPath`, with AsyncAPI `send`/`receive`.
  - `onSuccess` supports `end` and `goto`. `onFailure` supports `end`, `retry` and `goto`.
  - Workflow inputs are JSON Schema 2020-12. Extensions use `x-`.
- **Fit:**
  - **N1:** tool ~ (HTTP operations only, no MCP), branch ~ (`goto`), sub-workflow ✓. LLM, agentic, approval, wait and foreach ✗. There is no loop construct beyond `goto`.
  - **N6:** ✗. No triggers.
  - **N3:** ~ (`x-`). **N2:** ✓ for inputs.
- **Gaps:** it is API-call choreography, not an agent or automation IR.
- **Python tooling:** `arazzo-runner` 0.9.6 (Jentic) and `pyarazzo` 0.0.6. JSON Schemas are published (a v1.0 schema folder is visible). The 1.1 schema in Python is **[unverified]**.
- **Use in mushin:** at most an import format for HTTP adapter recipes. Not the IR.

### 4. A2A protocol (Agent Cards)

- **What it is:** a wire protocol for agent-to-agent task delegation. The AgentCard is its discovery document. It is not a flow format.
- **Version and governance:**
  - Spec v1.0.0 is the latest release (earlier: 0.3.0, 0.2.6, 0.1.0). Google donated it to the Linux Foundation. Its TSC includes AWS, Cisco, Google, IBM Research, Microsoft, Salesforce, SAP and ServiceNow.
  - On 2026-08-27 it was accepted as a Growth Stage project at the **Agentic AI Foundation (AAIF)**, which also hosts MCP.
  - Normative definition: `a2a.proto` (package `lf.a2a.v1`). License Apache-2.0.
  - Sources: [spec](https://a2a-protocol.org/latest/specification/), [repo](https://github.com/a2aproject/A2A), [AAIF projects](https://aaif.io/projects/)
- **Model:**
  - `AgentCard` has `name`, `description`, `supported_interfaces`, `provider`, `version`, `capabilities`, `security_schemes`, `default_input_modes`, `default_output_modes`, `skills`, `signatures` and `icon_url`.
  - `AgentSkill` has `id`, `name`, `description`, `tags`, `examples`, input/output modes and security. There are **no JSON Schemas for skill I/O**.
  - `AgentExtension` is `{uri, description, required, params}`.
  - Bindings: JSON-RPC, gRPC and HTTP+JSON.
- **Fit:** N7 ✓ as the interop layer. N1–N6 ✗, since it describes agents, not plans.
- **Python tooling:** `a2a-sdk` 1.2.1 (2026-09-30).
- **Use in mushin:** export each automation as an AgentCard skill (MAS-03, v2), and call remote agents via `call: a2a`.

### 5. Model Context Protocol (MCP)

- **What it is:** a tool, resource and prompt protocol.
- **Version and governance:** spec 2026-07-28 is the latest. It is an LF Projects series under AAIF, founded 2025-12-09 with MCP, goose and AGENTS.md. Spec and code are Apache-2.0 (the earlier SDK is MIT). Sources: [spec](https://modelcontextprotocol.io/specification/latest), [governance](https://modelcontextprotocol.io/community/governance), [LF press](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)
- **Model:**
  - A `Tool` has `name`, `title`, `description`, `inputSchema` and `outputSchema` (JSON Schema 2020-12), `annotations` and `icons`.
  - `ToolAnnotations` are `readOnlyHint`, `destructiveHint` (default true), `idempotentHint` and `openWorldHint`. The spec says clients "MUST consider tool annotations to be untrusted unless they come from trusted servers", which matches SAFE-02 and TOOL-09.
  - `_meta` carries vendor fields. Optional extensions include **Tasks** (long-running work), elicitation and `InputRequiredResult`.
- **Fit:** the tool layer, TOOL-05. Not a plan IR: there are no workflow constructs. The "Skills over MCP" working group is instructions, not plans.
- **Python tooling:** `mcp` 2.3.0 (2026-10-02).
- **Use in mushin:** the canonical tool-descriptor schema. Mushin risk metadata goes in `_meta` (`dev.mushin/risk`, …), alongside the standard annotations.

### 6. Other agent-representation standards (brief)

| Standard | What it is | Why it is not the IR |
|---|---|---|
| **AGNTCY OASF** ([repo](https://github.com/agntcy/oasf)) | Agent *records* (skills, domains, modules) for discovery, derived from OCSF. Apache-2.0. The AGNTCY site shows Linux Foundation branding; formal status **[unverified]**. | Describes agents for directories, not executable flows. No Python tooling listed (Go and Elixir). Possibly useful for TOOL-07 marketplace manifests later. |
| **Microsoft Agent Framework declarative workflows** ([docs](https://learn.microsoft.com/en-us/agent-framework/workflows/declarative), updated 2026-10-01) | YAML with `kind:` actions (`InvokeAzureAgent`, `InvokeMcpTool`, `Question`, `RequestExternalInput`, `If`/`ConditionGroup`, `Foreach`, …), PowerFx expressions, Python 3.10–3.13. | Vendor-specific, with no neutral spec or governance. PowerFx ties it to the Microsoft stack. A good *design reference* for agent and human-input node shapes. |
| **BPMN 2.0** (OMG / ISO 19510) | XML process models with user tasks, timers and gateways. Python: SpiffWorkflow 3.2.0 (2026-08-10). | XML-first, verbose, no LLM or agent semantics, and hostile to small-model decoding. |
| **Amazon States Language** | JSON state machines (Task, Choice, Map, Parallel, Wait). | Not neutrally governed. A Python validator is **[unverified]**. Not surveyed further, given PRIN-01's spirit. |
| **LangGraph, Temporal, Argo** | Code-first graphs or durable-execution SDKs (LangGraph 1.2.12). Argo is a Kubernetes CRD. | No portable declarative spec for plans. |
| **Agent Protocol (LangChain/AI Engineer Foundation), ANP, NLWeb, ACP** | Agent *serving*, network or identity protocols. `agent-protocol` PyPI was last released 2023-11. BeeAI's ACP is cited by Agent Spec. Its reported merger into A2A is **[unverified]**. | Transport and discovery, not plan IR. |

## Comparison table

✓ = native, ~ = expressible via generic metadata or extension, or partial, ✗ = absent.

| Need | Agent Spec 26.3.1 | Serverless WF 1.0.3 | Arazzo 1.1 | A2A 1.0 | MCP 2026-07-28 |
|---|---|---|---|---|---|
| N1 tool call | ✓ (ToolNode/MCPTool) | ✓ (`call: mcp`, functions) | ~ (HTTP only) | ✗ | ✓ (descriptor only) |
| N1 LLM call | ✓ | ~ (custom fn) | ✗ | ✗ | ✗ |
| N1 agentic step | ✓ (AgentNode) | ~ (custom fn; #1184 pending) | ✗ | ~ (remote agent) | ✗ |
| N1 branch | ✓ | ✓ (`switch`) | ~ (`goto`) | ✗ | ✗ |
| N1 loop/foreach | ✓ (MapNode, cycles) | ✓ (`for`) | ✗ | ✗ | ✗ |
| N1 approval | ~ (InputMessageNode, `requires_confirmation`) | ~ (`listen` event) | ✗ | ✗ | ~ (elicitation) |
| N1 sub-automation | ✓ (FlowNode) | ✓ (`run: workflow`) | ✓ (`workflowId`) | ✗ | ✗ |
| N1 wait/timer | ✗ | ✓ (`wait`) | ✗ | ✗ | ✗ |
| N2 typed I/O | ✓ (explicit data edges) | ✓ (schemas; jq wiring) | ✓ (inputs) | ✗ (modes only) | ✓ |
| N3 per-node metadata | ~ (`metadata`) | ~ (`metadata`) | ~ (`x-`) | ~ (extensions) | ~ (`_meta`, annotations) |
| N4 plan versioning | ~ | ✓ (`document.version`) | ✓ (`info.version`) | ✓ (card `version`) | ✗ |
| N5 YAML / diffable | ~ (UUIDs, `$component_ref`) | ✓ | ✓ | ✗ | ✗ |
| N6 triggers | ✗ | ✓ cron / ~ file watch | ✗ | ✗ | ✗ |
| N7 multi-agent / A2A | ✓ | ~ (`call: a2a`) | ✗ | ✓ | ✗ |
| N8 Python validator | ~ (SDK ok; JSON schema bug) | ✓ (jsonschema; SDK stale) | ~ | ✓ (SDK) | ✓ (SDK) |
| N9 neutral governance | ✗ (Oracle) | ✓ (CNCF) | ✓ (OAI/LF) | ✓ (LF/AAIF) | ✓ (LF/AAIF) |
| N10 small-model friendly | ~ | ✓ | ✓ | n/a | n/a |

## Recommendation

**Adopt a layered approach. Serverless Workflow 1.0.x is the base for the flow IR, MCP is the base for tool descriptors, and A2A is the base for agent interop. Agent Spec is an export target only, not the base.**

Why Serverless Workflow over Agent Spec for the base:

- It covers more of the *automation* needs natively: wait, triggers, plan versioning, and readable diffable YAML.
- It is neutrally governed.
- Its strict published JSON Schema works with stock `jsonschema` today, which gives IR-02 its conformance test.
- Its linear task list suits constrained decoding by small models.

Agent Spec is stronger on *agent* primitives. But those are the parts mushin replaces with its own semantics anyway: frozen vs dynamic, the risk guard, and Claude Code as the agentic step. And Agent Spec lacks wait and triggers outright.

### Layer assignment

| Layer | Standard | Conformance test |
|---|---|---|
| Plan IR (`ir`) | Serverless Workflow DSL **1.0.3**, pinned | Every compiled plan validates against `workflow.yaml` 1.0.3, then against the mushin overlay schema |
| Tool descriptors (`toolmap`, TOOL-05) | MCP `Tool` (2026-07-28), with mushin fields in `_meta` | Built-in adapters validate against the MCP schema |
| Agent interop (MAS-03, v2) | A2A 1.0 AgentCard; outbound `call: a2a` | `a2a-sdk` model validation |
| Portability export (optional) | Agent Spec 26.x via `pyagentspec` | Round-trip export test; only once the upstream schema bug is fixed |

### Exact extensions mushin needs, all validator-safe

All of these live inside fields the base schema already allows (`metadata`, `use.functions`, `use.extensions`, CloudEvent types). Nothing is added at a level that `unevaluatedProperties: false` would reject.

1. **`document.metadata.mushin`** (plan level):
   - `ir_version` (the mushin overlay schema version)
   - `plan_version` (mirrors `document.version`; bumped by COMP-04 repairs)
   - `sop_ref` (hash and path)
   - `compiler` (`{version, model, model_digest}`)
   - `allowlist` (SAFE-06)
   - `max_wait` (RUN-08, default 24h)
   - `triggers[]`, for file-watch entries that `schedule` can't express directly: `{kind: file_watch, path, glob}`. The runtime emits a CloudEvent `dev.mushin.fs.created`, and `schedule.on` listens for it.
2. **Task-level `metadata.mushin`**, required by the overlay schema on every task:
   - `node_kind`, one of `tool | llm | agent | branch | loop | approval | sub_automation | wait`. Needed because SW kinds don't map one-to-one.
   - `risk`, one of `low | spend_money | send_as_user | delete_outside_workspace | credentials` (SAFE-01)
   - `frozen: bool` and `frozen_at_version` (COMP-02)
   - `idempotent: bool` (RUN-04)
   - `provenance`: `{sop_step, compiler_version, model, compiled_at}` (IR-04)
   - `tool_resolution`: `{path: adapter | native | browser, reason}` (TOOL-08)
   - `stable_id` (IR-03, if the task name isn't enough)
3. **Custom functions** under `use.functions` (later, a `mushin` catalog):
   - `mushin.llm`: `with: {prompt, model_policy, output_schema}`
   - `mushin.agent`: the Claude Code adapter (TOOL-10). `with: {instructions, allowed_tools, settings_ref}`
   - Built-in adapters are called as `call: mcp` against in-process servers, or as named functions that wrap them.
4. **Approval** is a `listen` task on CloudEvent type `dev.mushin.approval.{granted,denied}`, with `metadata.mushin.node_kind: approval`. SAFE-02's runtime guard is modeled as a `use.extensions` entry that extends `call` with a `before` approval check. The runtime enforces this regardless of what the plan says.
5. **Data-flow discipline:** restrict runtime expressions to a documented jq subset that references prior task outputs by name. Require `input.schema` and `output.schema` on every `call`. This gives typed I/O despite the implicit jq wiring.
6. **Overlay schema:** `mushin/ir/schema/mushin-overlay-<v>.json` constrains the `metadata.mushin` shapes and the allowed custom function names. Validation runs in two passes: base SW schema first, then the overlay.
7. **Upstream tracking:** if SW #1184 (agent extension) lands in 1.2, migrate `mushin.agent` and `mushin.llm` to it.

## Risks

- **No Python SDK for SW 1.0.** mushin owns parsing models (Pydantic generated from `workflow.yaml`) and the whole runtime. Mitigation: we were building our own runtime regardless. The schema is the contract.
- **Semantic drift:** a plan can be schema-valid SW yet only meaningful to mushin, because of custom functions and the approval event convention. Third-party SW runtimes would not run it unchanged. This is acceptable: IR-02 asks for conformance, not portability.
- **jq dependency and expression complexity** for constrained decoding. Mitigation: a restricted subset, plus a grammar. The `jq` PyPI binding is 1.12.0 (2026-07-10); macOS arm64 wheel availability is **[unverified]**.
- **SW AI direction is unsettled.** #1184 has no maintainer feedback yet. The agent task we invent may diverge from upstream.
- **SW governance momentum:** the Python SDK is stale, and Sandbox status since 2020 has not been re-verified.
- **Agent Spec could win the "agent IR" space.** It has adapters for LangGraph, CrewAI, AutoGen, MS Agent Framework and OpenAI Agents. Keeping an export path hedges this.
- **The MCP `mcp` call default protocol version (`2025-06-18`)** lags MCP 2026-07-28. Pin `protocolVersion` explicitly.

## Open questions for the user

1. **Portability vs. fit:** are you OK with "schema-conformant but mushin-specific semantics" (custom functions and the approval event)? Or do you want plans that run unchanged on another SW runtime? The latter is not achievable for LLM or agent steps today.
2. **Agent Spec export:** build it in v1, or defer to v2? It is cheap with `pyagentspec` but blocked on the schema bug for a clean conformance test.
3. **Approval modeling:** an explicit `listen` approval task emitted by the compiler (visible in diffs), or only the runtime `use.extensions` guard? The proposal above uses both.
4. **Expression language:** accept a jq subset? Or forbid expressions and wire data by explicit `{from: <task>.<field>}` references inside `metadata`? The second is easier for small models but less standard.
5. **Upstream engagement:** should we file the Agent Spec schema bug, and comment on SW #1184 with mushin's needs (risk, frozen, provenance)?
