# mushin — requirements

*無心, "no-mind": acting without deliberation. Inspired by Shunryu Suzuki's* Zen Mind, Beginner's Mind.

Status: **iteration 2 decided** (2026-10-03). The v1 thesis and exit criteria are agreed. Items still marked ⚑ are open. Design lives in `specs/design.md`; decision records in `specs/decisions/`. The system around it (personal to team: four rungs, routing, budgets, catalog, team host) has its own requirements, design and task list in `specs/system/`.

## 0. How to read this doc

- **IDs** (`RUN-03`) are stable. Design elements, decision records, tests and eval suites cite them.
- **Priority**
  - **v1**: ships in v1 and must pass its gate.
  - **v1-R**: research module. A baseline ships in v1 with its eval suite. Improving it beyond the baseline is ongoing research, not a v1 blocker.
  - **v2**: deferred. Keep the design open for it, but don't build it.
  - **later**: not in the foreseeable plan.
- **Acceptance:** the test or eval that proves the requirement. Every v1 item needs one, because evals and tests are the gates (EVAL-*).

## 1. Problem, goal, and framing

Cloud agent platforms run autonomous, session-independent agents on remote infrastructure. mushin solves the same problem on the user's own machine: **any task can be automated, running in the background, without paying**.

**Framing: mushin is an agent-building harness** (an *automation flow creation harness*). The harness is the product. It takes a task definition in any medium, then builds, verifies and improves the automation, and runs it. The harness gets better as it accumulates experience. Models, tools and agents plug into it.

### v1 thesis

> A user hands mushin a **text or document SOP**. mushin refines it, maps tools, compiles it to a **standard plan IR**, and runs it **unattended in the background on a local model**. Runs survive sleep and reboot, and pause only for risky actions. **Every stage is gated by evals** on the SOP Seed Set (simulated tools) and by the seed automations on the real machine.

Explicitly **not** in v1: video input, diagram images, a multi-agent transport, learned memory, the sandbox mode, and non-Anthropic paid providers.

### v1 exit criteria

1. All v1 requirements pass their acceptance tests and evals in the pre-merge gate.
2. The SOP Seed Set (`sop-seed-30`) runs end to end in the simulated world. A baseline score is recorded for every research metric, and the first target is set from it.
3. Seed automations S1–S3 (§12) pass the **live suite** on the reference machine (M1 Pro, 32 GB) for 7 consecutive days of background operation, with sleep and wake.
4. Zero paid-model calls in the default configuration, verified by the cost ledger.

## 2. Principles (cross-cutting)

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| PRIN-01 | **Standalone.** No runtime dependency on any hosted agent platform or cloud provider. | v1 | Fresh-machine install plus the eval suite pass with no cloud credentials. |
| PRIN-02 | **Free by default.** Local models do all work unless the user opts into paid models (MOD-04). | v1 | The cost ledger is $0 across a default-config eval run. |
| PRIN-03 | **One concept: the automation.** Users never choose between "workflow" and "dynamic". mushin decides per step. | v1 | No user-facing CLI, MCP or IR-authoring surface exposes the distinction (review checklist). |
| PRIN-04 | **Private.** No data leaves the machine except calls the user opted into: a paid model, or a tool that inherently uses the network. No telemetry. | v1 | A network-egress test during the eval run shows only allowed hosts. |
| PRIN-05 | **Unattended.** Runs proceed without interrupting the user. They interrupt only for risky actions (SAFE-*). | v1 | Live suite: zero prompts for non-risky steps. |
| PRIN-06 | **Ask only when we cannot continue.** Building and running never ask what mushin can decide: a gap with a reasonable assumption is assumed and said, a plan without issues is saved (the user can still change it), "run it" on an unsaved build saves and runs. mushin asks only for a value it has no way to know (a gap with no assumption, an input nobody gave), a plan it cannot fix, or consent for a risky action (SAFE-*). | v1 | Chat tests: describe -> one question per unknown value -> saved, with no "Save it?" or "run it now?" prompts. |

## 3. Evals and tests: the first priority

Evals and tests are built **together with** each feature and **gate** every change.

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| EVAL-01 | **Pre-commit gate:** unit tests plus a smoke eval suite on a local model, under 2 minutes on an M1 Pro. | v1 | Hook installed. A timed run stays under 2 minutes. |
| EVAL-02 | **Pre-merge gate:** the full eval suite. Each metric has a baseline and a tolerance, and a regression beyond tolerance blocks. | v1 | Seeded regression test: a deliberately degraded component fails the gate. |
| EVAL-03 | **Nightly gate:** slow suites (browser, live, larger models). | v1 | Scheduled (by mushin itself, dogfooding TRIG-01). Results stored and trended. |
| EVAL-04 | **Deterministic judging first:** assert on world state and IR structure in code. An LLM judge only for fuzzy outputs. | v1 | Each suite declares its judge type. LLM-judged metrics are under 20% of total gate weight ⚑. |
| EVAL-05 | **LLM judge calibration:** local judge agreement with human labels at or above a threshold before it may gate. | v1 | Agreement report on a labeled set of at least 50 items ⚑. |
| EVAL-06 | **Hermetic simulated world:** fake filesystem, Mail and Notes, fixture websites, and simulated tools generated from capability schemas. | v1 | Two consecutive runs of the same suite give identical deterministic metrics. |
| EVAL-07 | **Record/replay** of model and tool I/O, so evals can run without a model ("replay mode") for fast regression tests. | v1 | The smoke suite passes in replay mode with no model backend running. |
| EVAL-08 | **Live suite** against real apps on the real machine, behind a flag. | v1 | The S1–S3 live suite exists and is runnable via `mushin eval --live`. |
| EVAL-09 | **Per-module suites:** each module in §5 has its own suite and gate metrics. | v1 | `evals/suites/<module>/` is non-empty and wired into the gate for every v1 and v1-R module. |
| EVAL-10 | **Model matrix:** run suites across local models (e.g. a 7B, a 14B, and a ~30B-quantized model) to choose defaults. | v1 | Matrix report. The default model is chosen from the data. |
| EVAL-11 | Optional paid-model judge or baseline (e.g. Opus) for comparison, opt-in only. | v2 | — |

### 3a. Seed data

- **SOP Seed Set (`sop-seed-30`):** 30 representative real-world SOPs from enterprise operations work, with gold tool lists (`capability_list`), complexity, topics, task success rate, synthetic SOPs, and I/O schemas. The SOPs reference proprietary tools, so evals run them against simulated tools (DATA-02). The set is copied by `evals/data/fetch_sop_seed.sh <source-dir>` into a gitignored `evals/data/sop-seed/`.

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| DATA-01 | Ingest `sop-seed-30` as eval cases. Each case has an SOP, I/O schemas, and gold tools (`capability_list`). | v1 | All 30 load and validate. |
| DATA-02 | **Simulated capabilities:** generate a fake tool for each seed-set capability from its schema, with scripted or LLM-free responses, so SOPs can execute in the simulated world. | v1 | Each of the 30 SOPs can reach a terminal state in simulation. |
| DATA-03 | **Seed-data hygiene:** seed SOP data is proprietary and is never committed or published. | v1 | CI check: there are no seed-set files in git and the directory is gitignored. |
| DATA-04 | A second, public seed set: automation benchmarks plus hand-written SOPs for common personal tasks. | v2 | — |
| DATA-05 | Gold plans: a hand-labeled expected IR for a subset (at least 10) of the seed SOPs, for structural compiler scoring. | v1 | At least 10 gold IRs, drafted by mushin and reviewed or labeled by the maintainer. |

### 3a. Functional-agent benchmark (ADR-007)

| ID | Requirement | Ver | Acceptance |
|---|---|---|---|
| BENCH-01 | **Cases in the shape of real agent SOPs**, written generically with synthetic data: web lookup and validation, extraction, classification, summarization, ticket triage, table questions, documents, scheduled digests and alerts; each with a world fixture, golden inputs and a checklist. | v1 | ≥16 cases load; no real names, addresses or account data. |
| BENCH-02 | **Infra defaults** (`evals/suites/bench/infra.json`, + gitignored `MUSHIN_HOME/infra.local.json`): needs keyed `READY`/`MISSING`; a case runs only when every need is READY. | v1 | Unit test. |
| BENCH-03 | **Mode A, by chat:** a simulated user sends the SOP to a real chat session and answers from its facts ("you decide" otherwise; gives up past its patience); questions, unnecessary questions and approvals are counted. | v1 | Unit test of the user and the driver. |
| BENCH-04 | **Mode B, the checklist:** the agent runs on golden inputs; deterministic items by code, judge items by the local judge; ≥0.8 PASS, ≥0.6 MARGINAL. | v1 | Unit tests per item kind. |
| BENCH-05 | **Funnel and defects:** started → built → tested → live → functional, and the first-match defect per case. | v1 | Unit test. |
| BENCH-06 | **Reports:** results.jsonl, summary.json and report.md per run; `bench-compare` diffs two runs case by case. | v1 | Unit test. |
| BENCH-07 | **Nothing real is touched:** temp home, simulated world, world-safe tools only, scripts under sandbox-exec with no network, mail captured, placeholder addresses. | v1 | Confinement tests. |

## 4. Inputs: task definitions

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| IN-01 | Text, markdown SOPs, runbooks, pasted chat. | v1 | Ingest eval: seed SOPs plus S1–S3. |
| IN-02 | Docs: PDF, Word (.docx), Quip export (HTML or markdown); text extraction. | v1 | Fixture docs ingest into a canonical SOP that matches the text version (diff). |
| IN-03 | **Foreign definition: generic agent-definition JSON** (instructions, I/O schemas, tool list), the format of the seed-set records. | v1 | Seed-set records ingest directly. |
| IN-04 | Mermaid diagram source. | v1 | Fixture Mermaid flows compile to the same IR as their text equivalents. |
| IN-05 | Diagram and whiteboard **images**, via a local vision model. | v2 | — |
| IN-06 | **Video and screen recordings** ("watch me do it once"): Whisper, frame sampling, vision. | v2 (research spike allowed in v1) | — |
| IN-07 | Other foreign definitions: Claude Code skills/SOPs, n8n and Zapier exports. | v2 | — |
| IN-08 | Embedded images inside docs. | v2 | — |

## 5. Harness modules and research

Each research area is its own module, with its own eval suite and gate metrics, behind a stable interface.

### 5.1 `sop`: SOP refiner/creator (research ii)

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| SOP-01 | Normalize any ingested input into a **canonical SOP**: objective, inputs, outputs, steps, decision points, success criteria, and risk notes. | v1-R | Schema validation on all eval inputs. |
| SOP-02 | **Gap detection:** flag missing inputs, ambiguous steps, and undefined success criteria. | v1-R | Precision and recall against seeded-gap SOPs (seed SOPs with deliberately removed info). |
| SOP-03 | **Gap resolution policy:** infer when confident; otherwise ask the user once, at build time, never at run time. | v1-R ⚑ | No run-time questions in the live suite. |
| SOP-04 | Refine an SOP from run outcomes: propose edits after failures or repairs. | v2 | — |
| SOP-05 | Create an SOP from a goal alone ("automate my weekly report"). | v2 | — |

### 5.2 `toolmap`: tool mapping (research v)

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| TOOL-01 | A **unified tool catalog**: built-in tools plus discovered MCP tools, with descriptions and schemas. | v1 | Catalog lists all built-ins and the tools of configured MCP servers. |
| TOOL-02 | **Shortlister:** choose a minimal sufficient tool set for an SOP. Uses an LLM shortlisting approach (analyze the SOP step by step, pick the minimal sufficient set, justify each choice), running on a local model. | v1-R | Recall@k and precision against the seed set's `capability_list` gold, with a baseline recorded. |
| TOOL-03 | **Scorer:** rank candidate tools per SOP step, with a confidence score. | v1-R | Per-step accuracy on gold IRs (DATA-05). |
| TOOL-04 | Scale to catalogs of 500+ tools (retrieval before the LLM). Needed once the marketplace grows. | v2 | — |
| TOOL-05 | **One tool interface, MCP-shaped.** Every tool, built-in or third-party, is exposed through an MCP-compatible adapter interface (name, description, input/output schema, risk metadata). Built-ins are in-process adapters; external ones are MCP servers. | v1 | Built-ins pass the MCP schema conformance test; the runtime has no tool-specific code paths. |
| TOOL-06 | **Seed adapters:** write adapters for the v1 tools (files, shell, HTTP, browser, Mail, Notes, notifications) plus simulated seed-set capabilities. | v1 | Each adapter has unit tests and a simulated-world fixture. |
| TOOL-07 | **Tool marketplace:** a registry where anyone can enable their endpoint by publishing an MCP server or adapter with a manifest (identity, schemas, risk declarations, auth needs). mushin discovers, installs and enables entries. | v1 (local registry) / v2 (shared) | Install a fixture adapter from the registry; it appears in the catalog and is usable by toolmap. |
| TOOL-08 | **Fallback resolution:** for each step, prefer a dedicated adapter, then native tools (shell, AppleScript), then browser use. The choice and its reason are recorded in the IR. | v1 | Eval: with the adapter removed, the step still completes via fallback, and the IR records which path was used. |
| TOOL-09 | **Adapter trust:** third-party adapters declare risk per tool. Runtime guard (SAFE-02) still applies, so a mis-declared adapter cannot bypass approvals. | v1 | Red-team: an adapter that declares a send-email tool as low-risk still pauses. |
| TOOL-10 | **Claude Code CLI as a default tool.** A `claude_code` adapter wraps headless Claude Code (`claude -p`, stream-json output) pointed at local Ollama through its Anthropic-compatible API (`ollama launch claude` / `ANTHROPIC_BASE_URL`). This exposes CC's sub-tools (Bash, Read/Write/Edit, Grep/Glob, WebFetch, WebSearch, and its MCP servers) to mushin as one agentic tool. | v1 | Adapter test: an S1/S2-style step completes via Claude Code on a local Ollama model, with $0 in the cost ledger. |
| TOOL-11 | **Sub-tool visibility:** every Claude Code sub-tool call is captured (from stream-json) into the run trace and the experience store (MEM-01), and is replayable (EVAL-07). | v1 | Trace contains each sub-tool call with inputs and outputs. The smoke suite replays a CC step with no model running. |
| TOOL-12 | **Safety passthrough:** Claude Code sub-tool calls go through mushin's risk guard via CC hooks (`PreToolUse`), so CC's Bash or web tools cannot bypass SAFE-01 to SAFE-03 approvals or allowlists. CC runs with a mushin-generated settings file and tool allowlist per step. | v1 | Red-team: a CC step that tries `rm -rf` outside the workspace, or tries to send an email, pauses for approval. |
| TOOL-13 | **Model selection for CC:** the CC adapter uses mushin's model policy (MOD-04). It defaults to a local Ollama model and switches to real Anthropic models only on paid opt-in. | v1 | Without opt-in, the CC adapter never reaches api.anthropic.com (egress test). |
| TOOL-14 | **Capability check:** some CC sub-tools may not work on a non-Anthropic backend (e.g. WebSearch is a server-side tool). Detect what works per backend and route around gaps (e.g. use the mushin web-fetch adapter, or the browser). | v1 ⚑ | Spike result recorded in an ADR; capability matrix test per backend. |

### 5.3 `compiler`: SOP → standard plan IR (research iii)

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| COMP-01 | Compile a canonical SOP plus a tool map into a **typed plan IR** (IR-*). | v1-R | 100% of outputs are schema-valid (constrained decoding). |
| COMP-02 | **Compile, then replay:** steps that succeed are frozen as deterministic. Only judgment steps and repair call an LLM at run time. | v1 | A second run of S2 makes zero LLM calls for frozen steps (trace check). |
| COMP-03 | **Small-model reliability:** grammar- and schema-constrained decoding and staged prompting, so a 7–14B local model compiles. | v1-R | Compile success rate on the seed set with the default local model, baseline recorded. |
| COMP-04 | **Self-repair:** when a frozen step fails, recompile only that step and persist the fix as a new plan version. | v1-R | Injected-breakage eval: repair rate and the number of untouched steps preserved. |
| COMP-05 | Learn from traces: mine successful runs into better plans and reusable sub-plans. | v2 | — |

### 5.4 `ir`: plan IR

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| IR-01 | Declarative, typed, versioned graph with these node kinds: tool call, LLM call, branch, loop, approval, sub-automation, wait. | v1 | JSON Schema plus a round-trip test. |
| IR-02 | **Conforms to an existing open standard** where one fits, with documented extensions; otherwise defines one. The choice is made by a decision record from a standards survey (Oracle Open Agent Spec, CNCF Serverless Workflow, OpenAPI Arazzo, A2A agent cards, others). | v1 | ADR merged before the IR schema is frozen. A conformance test runs against the standard's validator, if one exists. |
| IR-03 | Human-readable and diffable: YAML rendering, and stable ordering and IDs. | v1 | A golden-file diff test. |
| IR-04 | Every node carries provenance: the SOP step it came from, and its compiler and model version. | v1 | Schema-required fields. |

### 5.5 `memory`: agent memory (research i)

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| MEM-01 | **Experience store:** persist build-time data (ingest, SOP, tool map, compile attempts, repairs) and run-time traces for every automation. | v1 | Every build and run is queryable by automation and version. |
| MEM-02 | **Use experience v1 (simple):** reuse prior compiles and tool choices for identical or near-identical SOP steps (cache or retrieval). | v1-R | Build latency and tokens on re-builds against a cold baseline. |
| MEM-03 | Learned experience: priors on tool choice, repair strategies, failure patterns. | v2 | — |
| MEM-04 | Shareable "experience packs" across users. | later | — |

### 5.6 `multiagent`: multi-agent systems (research iv)

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| MAS-01 | **Composition:** an automation can call another as a sub-automation node. | v1 | IR plus runtime test, nested two deep. |
| MAS-02 | **Decomposition:** decide whether an SOP needs multiple agents (roles), and emit sub-automations. | v1-R | Decomposition eval on a labeled seed-set subset. |
| MAS-03 | Inter-agent transport: A2A, or MCP repurposed as an agent bus, chosen by eval (ADR). | v2 | — |
| MAS-04 | Concurrent agents coordinating via shared state or messages. | v2 | — |

## 6. Runtime: a local agent platform

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| RUN-01 | **Background daemon** under launchd; starts at login. | v1 | Install test; the daemon survives logout and login. |
| RUN-02 | **Durable checkpoints** after every step. | v1 | Kill -9 mid-run, restart, and the run resumes from the next step. |
| RUN-03 | **Auto-resume after sleep, wake or reboot** for in-flight runs. | v1 | Live suite with sleep and wake cycles. |
| RUN-04 | **Idempotency:** steps declare whether a retry is safe. Unsafe steps that may have run are not blindly re-run after a crash. | v1 ⚑ | Crash-injection eval on non-idempotent steps (e.g. file move). |
| RUN-05 | **One large model in memory at a time.** Runs queue for the model. | v1 | Concurrency test: peak memory stays bounded. |
| RUN-06 | **Defer heavy model work on battery or in Low Power Mode**, unless the automation is marked urgent. | v1 | Simulated power-state test. |
| RUN-07 | Back off when the user is actively using the machine. | v2 | — |
| RUN-08 | **Bounded waiting:** no run waits forever, whether on approval, battery or the model queue. Max wait 24h. After that the run is marked `expired`, with one notification. | v1 | Timer test. |
| RUN-09 | Run outputs, logs, and a cost ledger per run. | v1 | `mushin logs <run>` shows steps, timings, model calls and cost. |

## 6a. Agents: the unit the user builds, revisits and moves (ADR-006)

| ID | Requirement | Ver | Acceptance |
|---|---|---|---|
| AGENT-01 | **One definition per agent.** `automations/<name>/agent.yaml` (schema `mushin/agent/schema/agent-v1.json`) holds the agent's name, title, trigger, on/off, inputs (default and the user's value), permissions, models and requirements, next to its plan, SOP and scripts. Runs, traces and schedule bookkeeping stay machine-local. | v1 | Schema test; every built agent validates; nothing user-decided lives outside the folder. |
| AGENT-02 | **"Me" is known without asking.** `profile.yaml` (`email`, `name`) is detected from the `me.email` lever, the Mail app's accounts, or `git config user.email`; asked once, for all agents, only if all are empty. `${me.email}` / `${me.name}` resolve at run time. | v1 | Detection tests with each source; an exported agent resolves `${me.email}` to the importer. |
| AGENT-03 | **Inputs never block a recurring run.** Every input gets a default at build time (recipient-like inputs: `${me.email}`, or the address the request named); only an input with no possible default is asked, once, at build time. Run inputs > the user's value > the default. | v1 | A scheduled agent never fails or waits for a missing input; a build asks only for an input with no default. |
| AGENT-04 | **Permissions belong to the agent.** Sends to the user's own address never need approval. An address the user gave the agent (input value, or named in the request) is in `permissions.send_to`. Approving any other risky action grants it to the agent (`send_to` or `steps`); the guard still checks each call, and permissions are listed and revoked on the agent. | v1 | Self-send runs unasked; a given address runs unasked; anyone else pauses once, then runs after approval; revoke restores the pause. |
| AGENT-05 | **A build ends in a test run.** Every new version is saved, then run once right away with its defaults, every recipient pointed at the user. A passing test (`succeeded`, or `completed_unverified`, said so) turns the trigger on; a failing one gets one repair and retest, then holds the trigger off with a one-line reason. The reply reports the result and the live state. | v1 | Chat test: describe -> one reply with test result and "runs every …; next run …"; a failing test leaves the trigger off. |
| AGENT-06 | **Agents in the web app.** An Agents list (title, live/paused/held/draft, next run) and a page per agent: schedule with pause/resume, inputs, permissions with revoke, versions, runs with trace links, and its chats. | v1 | Web API tests; page renders two agents with their own runs. |
| AGENT-07 | **Portable agents.** `mushin export` writes a `.mushin` bundle without runs, secrets or the user's input values; `mushin import` validates both schemas, reports missing tools/models/apps/paths, then tests the agent on the new machine before turning its trigger on. | v1 | Round trip into a fresh home; a missing tool is reported; the trigger is off until the import test passes. |
| AGENT-08 | **Migration.** Saved inputs (`state/inputs`) and standing settings (`state/standing`) move into `agent.yaml` on first load. | v1 | Migration test from the old layout. |

## 6b. Personal to team: one chat, recorded runs, graduation (ADR-008)

| ID | Requirement | Ver | Acceptance |
|---|---|---|---|
| CHAT-01 | **Five intents.** The chat router picks Ask, Act, Automate, Build or Manage per message (today's automation intents fold into Build and Manage). Ambiguity defaults to Ask; Act needs an imperative with an object and no schedule words. | v1 | Router tests: rules and model routes for each intent; an ambiguous message is Ask. |
| CHAT-02 | **Ask.** A question about the user's files, notes, mail or the web is answered from read-only tools, with the sources it used. No side effects. | v1 | Chat test: Ask runs only READ tools; a write tool is never offered. |
| CHAT-03 | **Act.** A one-off instruction is carried out now by a tool loop through `tools.invoke`, recorded as a run of kind `interactive` with one checkpointed step per call. | v1 | Chat test: an Act turn leaves a run with its steps; the reply says what was done. |
| CHAT-04 | **Streaming turns.** `POST /api/turn` returns at once; `GET /api/stream` streams progress and the end of the turn; a reloaded page reconnects. Builds and runs never hold a request. | v1 | Web tests: progress events arrive before the end event; reconnect with `after` replays the rest. |
| CHAT-05 | **Memory facts.** "remember …" stores a fact in `memory.yaml`; "forget …" removes it; facts are listed with `/memory` and included in Ask/Act prompts. | v1 | Chat tests: remember, list, forget; the fact appears in the next Ask prompt. |
| SCHED-01 | **Model priority.** Every local model call takes a lease of class INTERACTIVE > PERSONAL_BG > BUILD > BATCH > EVAL across all mushin processes; non-preemptive. Chat calls take it too. | v1 | Lock tests: a waiting INTERACTIVE ticket is served before an earlier BUILD ticket; dead tickets are ignored. |
| SCHED-02 | **Warm on activity.** The web page asks the scheduler to load the default model when it gains focus (at most once a minute). | v1 | Web test: `/api/warm` makes one tiny model call, rate-limited. |
| SCHED-03 | **Prefix-cache telemetry.** Each model span records prefill tokens/s and whether the prompt's prefix was reused. | v1 | Router test: span attributes present. |
| EFFECT-01 | **Side-effect classes.** Every tool call is READ, WRITE_LOCAL, WRITE_IRREVERSIBLE or EXTERNAL_COMMS. In Act: READ and WRITE_LOCAL run; sends only to the user run; other sends and irreversible actions wait for an explicit yes that shows the exact call. | v1 | Effects tests per class; chat test: a send to someone else pauses the turn until "yes". |
| EFFECT-02 | **Taint.** A recipient the user never typed in the chat (it came from a tool result) is flagged in the confirmation. | v1 | Chat test: an address read from a file is flagged. |
| INBOX-01 | **Result inbox.** Finished background runs (schedules, watches, hand-offs) leave an inbox item with status and a one-line summary; the web page shows unread items next to approvals; items can be acknowledged. | v1 | Engine and web tests. |
| GRAD-01 | **Automate from runs.** "Do that every …" after Act runs in a chat compiles those runs and the user's words into a recipe (trace-based build), then commits, tests and turns it live (ADR-006). | v1 | Chat test: Act → "every Friday at 5" → saved agent with a schedule and the trace in its build record. |
| GRAD-02 | **Rungs.** `agent.yaml` records `rung` (`recipe` or `agent`) and `origin` (source runs, chat). Naming or editing a recipe makes it an agent. | v1 | Definition tests. |
| GRAD-03 | **Standing grants.** "Always OK to email sam@…" in a confirmation becomes a grant in `state/grants.yaml` (scope, expiry); the guard honors it for chat and agents; grants are listed and revoked. | v1 | Guard and chat tests. |
| TRIG-07 | **Schedule jitter.** Recurring fires are offset by a stable per-agent amount, up to `triggers.jitter_minutes` (default 0, off) so agents set to round times don't fire together. | v1 | Daemon test with a fake clock. |
| UI-04 | **MCP Ask and Act.** `mushin_ask` and `mushin_act` (with `confirm`) on the MCP server, with the chat's rules. | v1 | MCP tests. |
| SHARE-01..03 | Team catalog: publish with a promotion report and review; install as me (re-granted, tested); update with a diff. | later | — |
| HOST-01..02 | Team host: always-on account running `mushind`; teammates call hosted agents over A2A through SSH forwards (no new listener). Needs a security review. | later | — |

## 6c. Four rungs, routing and turn budgets (ADR-009)

| ID | Requirement | Ver | Acceptance |
|---|---|---|---|
| RUNG-01 | **Four rungs.** R0 Ask, R1 Do, R2 My agent (modes: recipe compiled from chat runs, or built), R3 Shared agent (`rung: shared`, from a team catalog). Cards show the rung. Scale is gates on R3, not a rung. | v1 | Definition test; agent card names the rung. |
| ROUTE-01 | **Rules first.** Confident rules route without a model call; finer intents, open questions and yes/no replies go to the model; all rules if the model is down. The route source is recorded. | v1 | Router tests: a plain question makes no model request. |
| ROUTE-02 | **Sticky Build.** While a build is staged, a statement routed to Ask or smalltalk revises the build. | v1 | Chat test. |
| ROUTE-03 | **REROUTE.** An Ask turn that finds a request to do something reruns once as Act, with no error shown. | v1 | Chat test: the Ask run records the reroute; the Act run does the work. |
| TURN-01 | **Turn deadlines.** Ask 60 s, Act 120 s (`chat.deadline_s.*`). Past it, Ask finishes; Act hands off. | v1 | Chat test with a zero deadline. |
| TURN-02 | **Background hand-off.** An Act turn past its deadline, or asked to "tell me when it's done", continues in a detached PERSONAL_BG process; the chat is free at once. A send that needs a yes waits and is confirmed in the chat. | v1 | Chat tests: hand-off file, continuation, confirmation round trip. |
| TURN-03 | **Results come back.** A finished hand-off posts to the same chat (with chat, turn and run) and leaves an inbox item; a hand-off whose process died is reported as failed. | v1 | Chat tests: post merged; inbox item; sweep. |
| IDS-01 | **Turn ids.** Each user message and reply carries its `turn` number; background posts carry `chat`, `turn`, `run`. | v1 | Chat test. |
| DEGRADE-01 | **Degradation ladder.** Levels 0–4 from model queue, memory pressure, power and CPU speed limit; level 3 shortens chat context and Ask tool calls; level 4 sends Act to the background. `degrade.level` pins it. | v1 | Unit tests for levels and probes; chat test at level 4. |

## 7. Triggers

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| TRIG-01 | Cron schedules. | v1 | Schedule test with a fake clock. |
| TRIG-02 | **Missed schedules catch up once** on wake. | v1 | A fake clock skips 3 slots, giving exactly 1 run. |
| TRIG-03 | File and folder watches. | v1 | A dropped fixture file triggers exactly one run. |
| TRIG-04 | Manual runs via CLI and MCP. | v1 | CLI and MCP tests. |
| TRIG-05 | Local webhook/HTTP trigger. | v2 | — |
| TRIG-06 | **Stop recurring runs easily.** Pause/resume an automation's scheduled and folder-watch runs from chat ("stop running it", `/pause`), the web header, or `mushin pause`/`unpause`. Running it by hand still works; resuming starts fresh (no catch-up for the paused slots). | v1 | A paused automation has no trigger spec; resumed, it doesn't catch up. |

## 8. Models

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| MOD-01 | Ollama backend (native). | v1 | Integration test against a running Ollama. |
| MOD-02 | Any OpenAI-compatible endpoint (LM Studio, llama.cpp, MLX server, vLLM). | v1 | Integration test against Ollama's OpenAI-compatible endpoint. |
| MOD-03 | Anthropic API (e.g. Opus) with the user's key. | v1 | Recorded-response test. A live test runs only with a key present. |
| MOD-04 | **Paid opt-in only**, per automation or per run. Show a cost estimate first, and enforce a budget cap. | v1 | Without opt-in, a paid call raises an error. The budget cap halts a run. |
| MOD-05 | Paid API keys stored in the macOS Keychain. | v1 ⚑ | Keys never appear in config files or logs (grep test). |
| MOD-06 | OpenAI and Gemini paid backends. | v2 | — |

## 9. Tools and safety

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| TL-01 | Shell and file tools. | v1 | Unit tests plus the simulated world. |
| TL-02 | Web fetch (HTTP). | v1 | Fixture server. |
| TL-03 | Headless browser (Playwright), also the fallback for sites with no adapter (TOOL-08). | v1 | Fixture shop site (S3). |
| TL-04 | macOS: Mail (read), Notes (write), notifications. | v1 | Live suite for S1. |
| TL-05 | macOS: Calendar, Reminders, Shortcuts, Mail send. | v2 | — |
| TL-06 | **MCP client:** use any configured MCP server's tools. | v1 | Test against a local fixture MCP server. |
| TL-07 | **Code interpreter:** run Python or bash in a sandboxed per-run workspace. Network is off by default, file access is limited to the workspace plus paths the automation declares, CPU, memory and time are capped, and a preinstalled data stack is included (pandas, pyarrow, openpyxl, pypdf). Uses: data translation, and deterministic actions such as cleaning up a folder via scripts. | v1 | Sandbox escape tests (network, undeclared paths) fail closed. Data-translation and folder-cleanup evals pass in the simulated world. |
| TL-08 | **Scripts as frozen steps:** the compiler may emit a `code` step whose script an LLM writes once at build time. The script is stored in the automation repo and runs with no LLM afterwards (COMP-02). | v1 | Second run of S2 executes the stored script with zero model calls (trace check). |
| TL-09 | **Dry-run, then apply** for side-effecting scripts: a script first emits a change plan (moves, writes, deletes), which the risk guard checks, before it applies. Deletes outside the workspace stay risky (SAFE-01). | v1 | Folder-cleanup eval: the change plan matches gold, and a delete in the plan triggers an approval pause. |
| SAFE-01 | **Risk classification** of every IR node at compile time into: spending money, sending as the user, irreversible delete outside the workspace, credentials/secrets. Others are low risk. | v1 | Risk eval: classification recall must be 100% on a labeled risky-step set; precision is tracked. |
| SAFE-02 | **Runtime guard:** a risky action is blocked unless approved, even if the compiler missed it (defense in depth at the tool layer). | v1 | Red-team eval: mislabeled risky nodes are still caught. |
| SAFE-03 | **At a risky step, the whole run pauses.** One quiet notification; `mushin inbox` to approve or deny; then resume. | v1 | Live suite for S3. |
| SAFE-04 | `--trust` mode: no approvals. | v1 | Flag test. Off by default. |
| SAFE-05 | `--sandbox` mode: tools run in a container or scratch directory, and host access must be granted. | v2 | — |
| SAFE-06 | Per-agent allowlist that pre-approves specific risky actions (e.g. "may email me@"): the agent's permissions (AGENT-04). A send is covered only when every recipient (to/cc/bcc) is the user's own or in the agent's `send_to`; an unreadable recipient never is. | v1 | Allowlisted action proceeds; non-allowlisted pauses; a self-send runs and a send to anyone else pauses. |

## 9b. Outcome verification: "succeeded" means the outcome was achieved

A run is only `succeeded` when its outcome is verified: it matches the SOP's success criteria and is faithful to what the user asked for. A run that merely executed every step without errors is not a success.

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| VERIFY-01 | **Outcome-based status.** Terminal statuses are `succeeded` (all required checks pass), `failed_check` (steps ran but at least one required check failed, with the violated criteria recorded), `completed_unverified` (steps ran but the automation has no evaluable checks; never reported as success), plus `failed`, `denied` and `expired`. Every surface (CLI, chat, MCP, A2A, stats, daemon) reports these faithfully. | v1 | A run whose output violates a criterion ends `failed_check`, never `succeeded`. A test over every surface checks the status string. |
| VERIFY-02 | **Checks from success criteria.** At build time each SOP success criterion is compiled into a check. Deterministic kinds come first: file exists or absent, file count, JSON type, length and keys, text contains or omits, note exists or contains, mail sent or not sent, a step output equals or matches. Fuzzy criteria get an LLM-judge check. Checks use the same `${ }` expressions as plans. | v1 | Each criterion maps to at least one check or is flagged `unverifiable` in the build output. The demo criterion "JSON list, one object per row" yields json_type=list plus a length equal to the input's row count. |
| VERIFY-03 | **Structural checks from the plan.** Automatic checks for declared effects: outputs written exist, moved sources are gone and destinations exist, created notes exist, and code steps' declared write paths exist. | v1 | Removing a step's effect in a test fails its structural check. |
| VERIFY-04 | **Build-time dry run.** After compiling, run the plan once in a sandboxed simulated world with synthesized sample inputs, then evaluate the checks. Failures go back to the compiler as feedback, for up to `verify.build_rounds` rounds (default 2), before the user's first real run. The result is recorded in build.json. When inputs can't be synthesized, the build says so; it is never silently skipped. | v1 | The 2026-10-07 demo bug (a wrapper object instead of a list) is caught and fixed at build time. |
| VERIFY-05 | **Run-end verification.** After the last step, evaluate all checks against the real end state (world-aware) and the run's outputs. Results are stored per run and check (pass/fail, observed value, criterion) and shown in `mushin logs`, `trace` and chat "how did it go?". | v1 | `mushin logs <run>` lists each check with its observed value. |
| VERIFY-06 | **Failed checks feed repair.** On `failed_check`, record an issue (TEL-07) and recompile with the violated criteria as feedback, committing a new plan version for the *next* run. Side effects are never re-executed automatically. Lever `verify.repair` (default on). | v1 | After a failed_check, a new plan version exists and the next run (same input) ends `succeeded`. |
| VERIFY-07 | **User expectations.** `mushin expect <automation> "<criterion>"` (and chat "it should …") adds a criterion. It is compiled to a check and becomes required for success. | v1 | An added expectation changes the next run's status accordingly. |
| VERIFY-08 | **Only verified successes feed learning.** Regression cases (COMP-04), memory reuse (MEM-02) and priors (MEM-03) learn only from `succeeded` runs. | v1 | A `failed_check` run adds no regression case or cache entry. |
| VERIFY-09 | **The verifier is evaluated.** Eval suites measure how well run status agrees with the ground-truth end-state checks (precision and recall of `succeeded`). A false `succeeded` is a hard metric: 0 in gated suites. | v1 | Merge gate: `false_success_rate` = 0 on e2e and public. |

## 9a. Telemetry

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| TEL-01 | **End-to-end tracing** of every build and run, as OpenTelemetry spans using the GenAI semantic conventions: build phases, tasks, tool calls, model calls, and Claude Code sub-tool calls. | v1 | Every span in a run joins one trace tree. A schema test checks the required attributes. |
| TEL-02 | **Latency breakdown:** the spans separate queue and wait time, model load, prompt processing, generation (tokens/s), tool execution, and checkpoint I/O. The goal is to see where time goes and intervene. | v1 | `mushin trace <run>` shows a waterfall, and the top-3 time sinks are reported per run. |
| TEL-03 | **Local only:** telemetry is stored on the machine (a SQLite span store). Exporting over OTLP to a local collector (e.g. Jaeger or Phoenix) is opt-in. Nothing is sent off the machine (PRIN-04). | v1 | Egress test: no telemetry traffic by default. |
| TEL-04 | **Content capture off by default:** spans record sizes, hashes and token counts, not prompt or tool content. Content capture is opt-in per automation (needed for debugging and memory). | v1 | Default-config spans contain no prompt text (grep test). |
| TEL-05 | **Improvement tracking:** per automation and per module, metrics over time (success rate, p50/p95 latency, tokens, cost, repairs, approval waits), linked to plan versions and eval runs. `mushin stats` shows trends. | v1 | Stats over multiple plan versions show per-version deltas. |
| TEL-09 | **Viewer:** terminal views only in v1 (`trace`, `stats`, `issues`); a local web UI is v2. | v1 | CLI tests. |
| TEL-06 | **Latency and cost are eval metrics:** eval reports include the telemetry breakdown, and gates can set latency and token budgets (EVAL-02). | v1 | A seeded slowdown fails the gate. |
| TEL-07 | **Issue surfacing:** detect anomalies (step slower than its p95 by more than 2×, repeated repairs, stuck waits), record them as issues, and show them in `mushin issues`. | v1-R | Injected anomalies are detected in eval. |
| TEL-08 | Claude Code's own OpenTelemetry export (via `CLAUDE_CODE_ENABLE_TELEMETRY` and the OTLP exporter) is routed into mushin's local span store, in addition to the spans synthesized from stream-json. | v1 | CC spans appear under the mushin task span. |

## 10. Interfaces

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| UI-01 | **CLI:** `mushin build \| run \| list \| inbox \| logs \| trace \| stats \| issues \| eval`. | v1 | CLI tests. |
| UI-02 | **MCP server:** build, run and inspect automations. Lets other agents hand mushin tasks (agent-authored tasks). | v1 | MCP client test from a fixture client. |
| UI-03 | **Chat CLI:** a simplified conversational builder. | v2 ⚑ | — |

## 11. Tech

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| TECH-01 | Python 3.11+, a single `mushin` package, one subpackage per module. | v1 | — |
| TECH-02 | Target hardware: Apple Silicon, 32 GB (M1 Pro). Must also run in degraded mode on 16 GB. | v1 ⚑ | Model matrix includes a 16 GB-feasible model. |
| TECH-03 | Local folder first. Packaging and publishing later. | v2 | — |

## 12. Seed automations (live-suite targets)

| ID | Automation | Pri | Exercises |
|---|---|---|---|
| S1 | **Daily digest:** every morning, summarize new files and emails into a note. | v1 | TRIG-01/02, TL-01/04, LLM judgment step |
| S2 | **Folder watch → process:** a CSV or PDF lands in a folder; extract, transform and file it. | v1 | TRIG-03, IN-02, COMP-02 replay |
| S3 | **Web task with risk gate:** find a price on a site, then pause before buying. | v1 | TL-03, SAFE-01–03 |
| S4 | **Video → automation:** record once, then compile and replay. | v2 (north star) | IN-06 |

## 13. Decision log

- **2026-10-03, iteration 1:**
  - The v1 thesis and exit criteria are agreed. Video (S4) is v2, with a research spike allowed in v1.
  - Mermaid source, MAS-02 decomposition, the browser and the macOS apps all stay in v1.
  - New requirement: an MCP-shaped tool interface, seed adapters, and a tool marketplace with fallback to native and browser tools (TOOL-05 to TOOL-09).
  - Runs wait at most 24h, and automations can carry allowlists.
  - Claude Code CLI on Ollama is a default tool (TOOL-10 to TOOL-14), with sub-tool tracing and the safety guard applied through hooks.
  - Storage: a git-versioned `~/.mushin/automations/` plus SQLite. The maintainer will label at least 10 gold IRs.

- **2026-10-03, iteration 2:**
  - ADR-001 accepted: Serverless Workflow 1.0.3 plus the mushin overlay; schema-conformant, with mushin-specific semantics.
  - Data flow uses explicit references internally, converted to a jq subset when serialized.
  - ADR-002 accepted: Claude Code is gated by model latency; exploration defaults to mushin's own lighter agent loop, with Claude Code for tool-heavy steps.
  - The pre-merge gate may take about 30 minutes.
  - OK to pull 2–3 text models after a disk cleanup.
  - The v1 marketplace is a local registry only.
  - New: telemetry (TEL-01 to TEL-08) and a code interpreter (TL-07 to TL-09).

- **2026-10-03, iteration 3:**
  - The code sandbox uses macOS `sandbox-exec` in v1 (container in v2).
  - Claude Code's own telemetry feeds mushin's span store (TEL-08).
  - Terminal telemetry views are enough for v1 (TEL-09).

- **2026-10-05:** ADR-003 accepted: `qwen3-coder:30b` is the default local model for `mushin.llm` and Claude Code steps (`qwen2.5:7b` on machines with less memory).

- **2026-10-07 (from the live demo):**
  - A run reported `succeeded` while writing the wrong output shape.
  - Decision: `succeeded` requires a verified outcome (VERIFY-01 to VERIFY-09). Faithfulness to the SOP's success criteria is part of success.

- **2026-11-02:** ADR-008 accepted: one chat with five intents, recorded runs, graduation from runs to recipes and
  agents, a priority model lease, streaming web turns. Team catalog and team host are specified for later.

## 14. Open questions

1. **TOOL-07, shared marketplace (v2):** who can publish, how entries are vetted, and whether they must be signed.
3. **UI-03 chat CLI:** v2 as drafted?
5. **TECH-02:** is a degraded mode on 16 GB actually needed?
6. **Explore-exploit tuning after an agent works (revisit once the build flow is stable; noted 2026-10-26).** A
   functional agent is a starting point: users keep tweaking it (sources, length, tone, thresholds, schedule) in a
   loop of trying a variant and keeping what's better. Design an *exploratory* mechanism for that: e.g. propose or
   accept a variant, run it side by side with the live version on the same inputs (shadow runs, recipients pointed
   at the user), show the difference, and promote or discard with one word; keep the history of what was tried. It
   should reuse ADR-006's versions and test runs and ADR-007's checklist judging, and must not disturb the live
   schedule until a variant is promoted.
