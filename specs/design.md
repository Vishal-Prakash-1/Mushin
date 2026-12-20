# mushin — design

Status: **iteration 2 decided** (2026-10-03); iteration 3 adds telemetry (§6a) and the code interpreter (§5.5);
iteration 4 (2026-10-26) makes the agent the unit — build, test, trigger (§4a, ADR-006) — and adds the
functional-agent benchmark (§7.7, ADR-007); iteration 5 (2026-11-02) adds one chat with recorded runs and
graduation (§4b, ADR-008). It covers the core architecture, the module contracts, the plan IR, the tool layer, the Claude Code adapter, and the eval harness. Requirement IDs refer to `specs/requirements.md`. Decisions are in `specs/decisions/`. Items marked ⚑ are open.

## 0. Abbreviations

| Term | Stands for / means |
|---|---|
| **IR** | Intermediate representation: the plan format the compiler produces from an SOP and the runtime executes (ADR-001: CNCF Serverless Workflow 1.0.3 + the mushin overlay) |
| **SOP** | Standard operating procedure: the task as the user describes it; normalized into a *canonical SOP* |
| **ADR** | Architecture decision record (`specs/decisions/`) |
| **DSL** | Domain-specific language (the workflow language the IR is written in) |
| **CNCF** | Cloud Native Computing Foundation (stewards of Serverless Workflow) |
| **LLM** | Large language model (local via Ollama by default) |
| **MCP** | Model Context Protocol: how tools are described and called (adapters are MCP-shaped servers) |
| **A2A** | Agent-to-Agent protocol (ADR-005) |
| **CC** | Claude Code, used as the agentic step executor (ADR-002) |
| **OTel / OTLP** | OpenTelemetry / its wire protocol, for traces (§6a) |
| **WAL** | Write-ahead log (SQLite journal mode for run checkpoints) |
| **FIFO** | First in, first out (model-lock queue order) |
| **SBPL** | Sandbox profile language of macOS `sandbox-exec` (§5.5) |
| **F1** | Harmonic mean of precision and recall (structural plan score vs gold) |
| **Mode A / Mode B** | Benchmark phases: the chat build by a simulated user / the checklist run on golden inputs (§7.7) |
| **PASS / MARGINAL** | Benchmark checklist verdicts: ≥ 0.8 / ≥ 0.6 of items pass (§7.7) |
| **FACSR** | Functional-agent creation success rate: functional agents ÷ attempts (the benchmark's headline, "functional") |
| **READY / MISSING** | Infra need status in `evals/suites/bench/infra.json` |
| **live / held / draft / paused / manual** | Agent states (§4a): trigger on / last test failed / never run / switched off / no trigger |

Requirement ID prefixes (`specs/requirements.md`): **PRIN** principles · **EVAL**, **DATA** evals and data ·
**BENCH** benchmark · **IN** inputs · **SOP** · **TOOL**, **TL** tools · **COMP** compiler · **IR** · **MEM** memory ·
**MAS** multi-agent · **RUN** runtime · **TRIG** triggers · **AGENT** agents · **MOD** models · **SAFE** safety ·
**VERIFY** outcome verification · **TEL** telemetry · **UI** interfaces · **TECH** tech stack.

## 1. Architecture

```
            task definition (text · doc · mermaid · agent JSON · [v2: image, video])
                                   │
 ┌─────────────────────────── BUILD (harness) ───────────────────────────────┐
 │ ingest ──► sop ──► toolmap ──► compiler ──► ir (validate, version, diff)  │
 │              ▲         ▲           ▲  │                                   │
 │              └─────────┴── memory ─┘  └──► first run via Claude Code ─┐   │
 │                     (experience store)      (exploration)             │   │
 │                              ▲                                        │   │
 │                              └──── trace ◄─────── freeze steps ◄──────┘   │
 └───────────────────────────────────────────────────────────────────────────┘
                                   │ plan vN (git: ~/.mushin/automations/<name>/)
 ┌─────────────────────────── RUN (daemon) ──────────────────────────────────┐
 │ triggers ──► scheduler ──► executor ──► tools (adapters · MCP · CC · browser)
 │ (cron, fs)   (queue, power,  │  ▲              │                          │
 │              model lock)     │  └── safety guard (every tool call)        │
 │                              ├──► checkpoints / traces (SQLite)           │
 │                              └──► repair ──► compiler (one step) ──► vN+1 │
 └───────────────────────────────────────────────────────────────────────────┘
 interfaces: CLI · MCP server · [v2 chat]          models: Ollama · OpenAI-compat · [opt-in] Anthropic
```

The design follows three principles:

1. **Build and run are separate processes over a shared store.**
   - The CLI and MCP server do builds.
   - The `mushind` daemon does runs.
   - They share the automations git directory and the SQLite database. The daemon is the only writer of run state.
2. **Explore, then compile** (§4, decision (c) from iteration 1).
   - A new automation's first run executes through Claude Code, with its sub-tools traced.
   - The compiler combines the SOP, the tool map and that trace into a plan.
   - Steps that worked are frozen. Judgment steps stay as `mushin.llm` or `mushin.agent` calls.
3. **Every tool call goes through one choke point** (`tools.invoke`). The safety guard, tracing, record/replay, and cost metering all live there. A tool only gets safety and replay if it routes through it, so nothing bypasses it, Claude Code included (TOOL-12).

## 2. Modules and contracts

Each module exposes a small typed interface (Pydantic models). Modules communicate only through these interfaces, so research modules can be swapped and A/B-evaluated (EVAL-09).

| Module | Interface (sketch) | Reqs |
|---|---|---|
| `ingest` | `ingest(source: Path \| str \| AgentDef) -> Ingested{text, media[], kind, meta}` | IN-* |
| `sop` | `refine(Ingested, memory) -> CanonicalSOP{objective, inputs, outputs, steps[], decisions[], success[], risks[], gaps[]}` | SOP-* |
| `toolmap` | `shortlist(CanonicalSOP, Catalog) -> ToolSet{tools[], rationale}` · `score(step, ToolSet) -> [(tool, conf)]` | TOOL-01..04 |
| `compiler` | `compile(CanonicalSOP, ToolSet, trace?: Trace, memory) -> Plan` · `repair(Plan, step_id, failure) -> Plan` | COMP-* |
| `ir` | `validate(Plan)` (two-pass: base + overlay) · `render_yaml` · `diff(a, b)` · `bump(Plan)` | IR-* |
| `multiagent` | `decompose(CanonicalSOP) -> [CanonicalSOP]` (sub-automations); v2 transport | MAS-* |
| `memory` | `record(event)` · `lookup(query) -> [Experience]` (v1: exact and near-duplicate step cache) | MEM-* |
| `runtime` | `start(plan, inputs) -> RunId` · `resume(RunId)` · `step()` | RUN-* |
| `triggers` | `register(automation, Trigger)`; emits `RunRequest` events | TRIG-* |
| `models` | `complete(Request{messages, schema?, grammar?, policy}) -> Response{content, usage, cost}` | MOD-* |
| `tools` | `catalog() -> Catalog` · `invoke(ToolCall, ctx) -> ToolResult` (choke point) | TL-*, TOOL-05..14 |
| `safety` | `classify(node) -> Risk` (compile time) · `guard(ToolCall, ctx) -> Allow \| Pause \| Deny` (run time) | SAFE-* |
| `interfaces` | CLI (`mushin`), MCP server (`mushin mcp`), daemon entry point (`mushind`) | UI-* |

## 3. Plan IR

This section summarizes ADR-001. **Base: Serverless Workflow DSL 1.0.3** (CNCF, the "Open Workflow Specification"), pinned. Tools use MCP `Tool` descriptors. Agent interop uses A2A 1.0 AgentCards (v2).

- **Two-pass validation:** first the upstream `workflow.yaml` 1.0.3 schema, then the mushin overlay schema `mushin/ir/schema/overlay-<v>.json`.
- **mushin extensions** sit only in fields the schema already permits:
  - **Plan level (`document.metadata.mushin`):** IR version, SOP hash, compiler and model provenance, allowlist (SAFE-06), `max_wait` (RUN-08), and file-watch triggers.
  - **Every task (`metadata.mushin`):** `node_kind`, `risk`, `frozen`, `idempotent`, `provenance`, `tool_resolution`, `stable_id`.
  - **Custom functions:** `mushin.llm` (judgment), `mushin.agent` (a Claude Code step), and built-in adapters via `call: mcp`.
  - **Approvals:** an explicit `listen` task on `dev.mushin.approval.*`, which the compiler emits for risky nodes so they show in diffs, **and** the runtime guard. Defense in depth, matching SAFE-01 and SAFE-02.
- **Data flow** ⚑ (ADR-001 Q4). Either:
  - a restricted jq subset, which is standard but harder for small models, or
  - explicit `{from: task.field}` references, which are easier for constrained decoding.
  
  Proposal: **explicit references in the compiler's internal model**, lowered to the jq subset when serialized. Small models then only ever emit the simple form.

  As built (`mushin/ir/expr.py`): a small jq-flavoured subset inside `${ }`, with `.inputs.NAME`, `.steps.ID`,
  `$VAR`, `|`, `and`/`or`/`not`, comparisons, the helpers listed in §6b, and Python-style `A if C else B` (only the
  chosen side is evaluated; added because the planner writes it, bench b11). A `foreach` over a result holding
  exactly one list loops over that list, e.g. `files.list` → `{entries: [...]}` (bench b06, b07).
- **Storage:** `~/.mushin/automations/<name>/` is a git repo containing `sop.md`, `plan.yaml`, `toolset.json`, `allowlist.yaml` and `evals/`. Each new plan version is a commit, so `mushin diff` is `git diff`.

## 4. Build flow (explore, then compile)

1. **Ingest:** the source becomes `Ingested`.
2. **SOP refinement:** `sop.refine` produces a `CanonicalSOP`. Gaps are inferred when confident; otherwise mushin asks once, at build time only (SOP-03).
3. **Tool mapping:** `toolmap.shortlist` over the catalog, then `score` per step.
4. **Decomposition:** `multiagent.decompose`. If it splits the SOP, each part becomes a sub-automation.
5. **Exploration run:** Claude Code executes the SOP with the shortlisted tools (exposed to it as an MCP server, §5.3), inside the simulated world or for real (`--live`). Every sub-tool call is traced.
6. **Compile:** `compiler.compile(sop, toolset, trace)` produces plan v1. Steps whose trace shows a deterministic call with stable arguments become **frozen** `call` tasks. Steps that needed reasoning become `mushin.llm`, or `mushin.agent` if they need tools.
7. **Validate and classify:** `ir.validate`, then `safety.classify` on every node, inserting approval tasks.
8. **Commit and register:** commit plan v1 and register its triggers.

**Without an exploration trace** (e.g. `mushin build --no-explore`, or for eval speed), the compiler works from the SOP and toolset alone. Comparing the two is a research axis for the compiler evals.

### 4a. From build to a functional agent (ADR-006)

The bar is a **functional agent**: built from what the user said, asking only what it can't know (PRIN-06), run end
to end with correct output for its default test inputs, trigger on.

```
describe ─► SOP (assume + say; ask only gaps with no assumption that aren't run inputs)
        ─► plan ─► cleanup (normalize) ─► validate ─► repair round(s) ─► save as a new version (agent.yaml synced)
        ─► test run: defaults, every recipient = the user, folder agents on the newest matching file
              │ waits on an approval ─► asked now (the user is present); yes = a permission of the agent
              │ fails ─► step repair with the real inputs it got ─► one more test
        ─► passed: trigger on ("live") · failed: trigger held, one-line reason · no file yet: tested on the first one
```

- **The agent folder** (`automations/<name>/`, git) holds `agent.yaml` (name, trigger, on/off, inputs with default
  and the user's value, permissions, models, requires) next to the plan, SOP and scripts. Settings changes commit
  `agent.yaml` alone and are not plan versions, so they never force a retest.
- **"Me"** (`profile.yaml`): detected from the `me.email` lever, Mail or git; recipient inputs default to
  `${me.email}`, resolved where the agent runs.
- **Inputs:** run inputs > the user's value > the default. A question about a run input waits for the test and is
  asked once there, only if the input has no default; an answered gap about an input becomes its default.
- **Permissions** belong to the agent: sends to the user never ask; an address the user gave is `send_to`; any other
  risky action asks once and yes grants it (`send_to` or `steps`). The guard still checks every call.
- **State** is derived from runs: live (a run passed, no failing test since), held, draft, paused, manual. Only live
  agents' triggers fire; a failed *scheduled* run doesn't stop a schedule.
- **Plan cleanup** (`compiler.compile.normalize`), learned from the benchmark: loop-variable slips (`$ITEM`, a bare
  `paper.title`), inputs the steps use but didn't declare, names capped at 63 characters, and **output contracts** —
  every llm/code step is told the fields later steps read from it (llm steps answer in JSON with those keys).
  **Data wiring** (`_wire_data`, from a user's agent on 2026-10-27 that mailed a blank template): an llm/agent step
  that reads no step gets the earlier data steps' outputs that nobody has read yet (else the latest one) appended to
  its prompt; a step that reads one search gets the other unread searches made with the same tool. Receipts of
  sends/writes are not data. A script whose output a model step reads, or that is mailed as the body, is told to
  output the content itself, not a receipt like `{"status": "success", "file": ...}`. A folder the request names
  (`/Users/Shared/ai_research`) is kept when a step moved it to `~/ai_research`. A send to an address the request
  never names (or with no recipient) goes to a `recipient_email` input that defaults to the user, also when a
  step repair fills it in (bench b16/b17). A script whose output a later step reads loses declared scratch files
  the request never mentions (b12); one whose output is read or mailed still writes the files it was asked for.
- **Data reaches the model** (2026-10-28): data the planner put in a model step's `inputs` (which a model never
  sees) goes into its prompt; a step reading a loop's per-item results also gets the loop's items; codegen is
  shown how the earlier script ends, outputs the content later steps need (not "a summary of what it did"),
  keeps links/ids/authors/dates, and writes mailed fields as finished text. Script verification feeds sample
  search results and fails a script that drops every link. Step repairs get the same cleanup as builds.
- **Mailed text:** an llm step whose text is the email body is told it is the finished report for the user (no
  greeting, signature or placeholders); at send time, lines that are only a placeholder (`[Your Name]`) are
  dropped before the unfinished-message check.
- **`web.search` source:** anything but `arxiv` means the web (plans write "duckduckgo"; the world answers "web").
- **Before any send** (`mail.send` or a `send_as_user` tool) the runtime holds a message that is empty, has an
  unresolved `${ }`, or is an unfilled template (three or more `[Placeholders]`; Markdown links and `[PDF]` don't
  count), or a step's result object (a JSON/dict body). The step fails with "held, not sent", without repair, so
  nothing goes out.
- **Mail bodies** are sent as readable plain text: Markdown headings are underlined, bullets become •, links
  become "text (url)".
- **arXiv search** uses the query's content words (no filler words), and if they find nothing, any of them.
- **Checks** gain `notified`; JSON checks on non-JSON files are rejected at derivation.

### 4b. One chat, recorded runs, graduation (ADR-008)

The ladder: Ask (R0) → Act (R1) → Repeat, a recipe (R2) → personal agent (R3) → team agent (R4, later) → hosted
agent (R5, later). Each promotion adds checks and removes model calls; nothing leaves the machine.

- **Streaming turns** (`interfaces/web.py`): `POST /api/turn` starts a `Turn` on a worker thread (single-flight
  per chat) and returns its id; `GET /api/stream?session=&after=` is SSE with numbered `progress` / `done` /
  `failed` events, so a reloaded page reconnects and catches up; `ChatSession.progress` labels what the turn is
  doing ("Writing the SOP", "Testing it once…"). `POST /api/chat` stays synchronous for scripts and tests.
- **Model lease** (`runtime/lock.py`): every local model call — chat, builds, runs, the router's own calls — holds
  a ticketed `flock`: tickets in `locks/model.queue/` rank INTERACTIVE > PERSONAL_BG > BUILD > BATCH > EVAL, then
  arrival; dead processes' tickets are dropped; re-entrant per context. The class comes from `model_class()`
  (chat turns, `Harness.build`), the run's trigger (`class_for_trigger`), or `MUSHIN_MODEL_CLASS` (the benchmark
  runs as EVAL). Measured reason (ADR-008): one resident 30B model (21.8 GB of 32 GB), 23 s cold load; for one
  user the lease bounds a chat turn's wait to the call in flight. `POST /api/warm` loads the default model when
  the page gains focus (≤ once a minute). Model spans carry `mushin.model.prefill_tps` and `prefix_hit`.
- **Router** (`interfaces/chat/router.py`): adds `ask`, `act`, `remember`, `forget` (CHAT-01). Rules and `_settle`
  keep builds builds: a multi-step procedure, or a question in several sentences that says where to write its
  answer (bench b07, b14), is `create`; a short "…and save it to ~/x" is `act`; with no model, an unclear message
  is `ask`, never `act`. A live probe routed all 17 bench SOPs to Build after this rule.
- **Ask / Act turns** (`interfaces/chat/turn.py`): a JSON next-action loop (the light explorer's protocol) over
  `tools.invoke`. Ask offers READ tools only; Act offers the write tools except agents, the browser and app
  scripting. Budgets: 8 tool calls (Ask), 12 (Act), then one call that must finish. Each turn is a run of kind
  `interactive` under automation `chat`, one checkpointed task per call (args, output, side-effect class); the
  engine never replays one (a crashed turn is closed as interrupted). The system message (policy, tools, the
  user's address and remembered facts) is stable per intent, so the model reuses its prefix.
- **Confirmation** (`safety/effects.py`, EFFECT-01/02): READ and WRITE_LOCAL run; a send whose every recipient is
  the user runs; other sends, deletes outside the workspace and open-ended commands stop the turn with the exact
  call, kept in `pending` (`act_confirm`) and resumed on yes/no; a new message drops the waiting call. Recipients the
  user never typed in the chat are flagged. MCP gets the same through `mushin_act` → `mushin_confirm(token)`.
- **Inbox** (INBOX-01): runs with nobody watching (schedule, catch-up, file watch, webhook, A2A, hand-off) leave
  an `inbox` row; the web sidebar lists unread ones with approvals; `/inbox` in chat lists and reads them.
- **Facts** (`agent/facts.py`, CHAT-05): `memory.yaml`; "remember …", "forget …", `/memory`.
- Live check (2026-11-02, qwen3-coder:30b): "which contracts in <dir> are signed?" → list, read both, correct
  answer in 11.6 s; "copy the signed ones into <dir2>" → read both, copy only the signed one, 10.8 s. The first
  version listed with a guessed `*.pdf` glob and ran out of calls; the prompts now say a listing shows only names.
- **Automate** (GRAD-01..03): after an Act turn, "do that every Friday at 5" (router `automate`, or a short
  `create` that refers back to it) builds a recipe with `StagedBuild` from `recipe_source(...)` — the user's
  request, the "when", and the steps that worked written generally (actions on an item it read become "for each
  kept item"; when it read more items than it acted on, a separate judgment step "decide which match") — plus the
  run's trace (`staged.trace` → `compiler.compile(trace=…)`, with a note not to freeze the run's items). Then the
  usual save → test → live (ADR-006). `agent.yaml` gets `rung: recipe` and `origin {runs, chat}`; editing it or
  "make it a proper agent (called …)" makes it `rung: agent`. "always" on a send confirmation writes a 90-day
  grant (`state/grants.yaml`), honored by Act turns and by agents' guard allowlist; `/grants`, `/ungrant`.
- **Loop index cleanup**: inside a foreach over `X`, `X[0]` is the item (a live recipe copied the first file on
  every pass).
- **Jitter** (TRIG-07): `CronSchedule(jitter_minutes=…)` delays each agent's slot by a stable 0–N minutes; lever
  `triggers.jitter_minutes`, default 0 (off: existing agents keep their exact times).
- Live check (2026-11-02): Act "copy the signed contract files from <docs> into <signed>" → correct (read both,
  copied the signed one). "do that every Friday at 5pm" → three tries while tuning: (1) a plan that copied every
  file with `entries[0]` in the loop (fixed by the cleanup above and the judgment step), (2) a filter step whose
  output field the copy step didn't read, (3) a script step that wrote an undeclared path. Every wrong recipe
  failed its test and was **held** (schedule off), never live. The plan-quality gap is the bench's (v6: 2/17
  functional); recipes inherit it.

## 5. Tool layer

### 5.1 Adapter contract (TOOL-05)

Every tool is an MCP `Tool` (name, description, `inputSchema`, `outputSchema`). mushin-specific data goes in `_meta.mushin`:

- `risk`: a default class, or a function of the arguments (e.g. `send_email` to self is low risk)
- `idempotent`
- `side_effects: none | local | external`
- `cost_model`
- `requires: [auth scopes]`
- `fallback_for: [capability tags]`

Built-in adapters are **in-process MCP servers**, so the runtime has one code path. External tools are configured MCP servers.

### 5.2 Marketplace (TOOL-07)

- **v1: a local registry**, `~/.mushin/registry/`.
- **Entries:** each is a manifest (`mushin-tool.yaml`) with identity, source (a pip, npm or binary MCP server, or a remote MCP URL), tool descriptors with risk declarations, and auth needs.
- **Commands:** `mushin tools add <manifest|url>` installs and enables an entry. `mushin tools list` shows the catalog. 
- **Trust (TOOL-09):** declared risk is only a hint. The runtime guard classifies by actual effect: network egress to a mail or payment host, file deletes outside the workspace, and keychain access. 
- **Shared registry:** hosting, vetting and signing move to v2 ⚑.

### 5.3 Fallback resolution (TOOL-08)

For each capability a step needs, `toolmap.score` ranks candidates as **adapter**, then **native** (shell or AppleScript via the `native` adapter), then **browser** (Playwright). The compiler records the chosen path and its reason in `tool_resolution`. On repair (COMP-04), the next path in the chain is tried before recompiling the logic.

### 5.4 Claude Code adapter (TOOL-10..14; see ADR-002)

Claude Code is both the **exploration executor** (§4 step 5) and the `mushin.agent` step at run time.

- **Invocation:**
  ```
  claude -p <task> --output-format stream-json --verbose --model <local> --max-turns N
         --strict-mcp-config --mcp-config <generated> --settings <generated> --allowedTools <per-step> < /dev/null
  ```
  It runs in a scratch working directory under the automation's workspace, with a clean environment (`env -i` plus only `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN` and `CLAUDE_CONFIG_DIR`).
- **Binary resolution:** use a stock Claude Code binary, never a wrapper that rewrites the environment or the backend. The spike found that a wrapped install silently routed to a paid cloud backend despite our settings (ADR-002).
- **Backend verification (TOOL-13):** the adapter checks the `system/init` event in stream-json. If `model` isn't the requested local model, it aborts the step before any tool runs. An egress check backs this up: no traffic to hosted model APIs without opt-in.
- **Tools given to Claude Code:**
  - **Built-ins** (Bash, Read, Edit, Grep, Glob, WebFetch) go through a mushin `PreToolUse` hook, which calls `safety.guard` and `tools` tracing over a local socket (TOOL-12).
  - **mushin's catalog** (adapters, MCP servers and simulated tools) is exposed to Claude Code as a single generated MCP config. This keeps Claude Code's tool use inside the choke point.
  - **WebSearch and other server-side tools** are disabled on local backends, and mapped to mushin's web adapters instead (TOOL-14).
- **Tracing (TOOL-11):** the stream-json events (`tool_use` and `tool_result`) become trace events. Record mode stores the model turns, so replay can re-feed them without a model.
- **Cost:** mushin computes cost from its own price table. Claude Code's self-reported `total_cost_usd` is wrong for local models.
- **Default role (decided):** exploration defaults to mushin's own lighter agent loop (`mushin.llm` with tool calls through `tools.invoke`). Claude Code handles tool-heavy steps, and becomes the default explorer once a local model meets the `agent_step_seconds` budget.

### 5.5 Code interpreter (TL-07..09)

A built-in `code` adapter, with a matching IR node kind `code` (a `mushin.code` custom function):

```yaml
- tidy_downloads:
    call: mushin.code
    with:
      lang: python            # or bash
      script_ref: scripts/tidy_downloads.py   # stored in the automation repo, frozen
      inputs: {root: ~/Downloads}
      mode: plan_then_apply   # TL-09
      paths: {read: [~/Downloads], write: [~/Downloads]}
      network: false
      limits: {seconds: 120, memory_mb: 1024}
    metadata: {mushin: {node_kind: code, frozen: true, risk: low, idempotent: false}}
```

- **Authoring:** at build time, the compiler (or an exploration run) has an LLM write the script, tests it against the simulated world, and stores it in `scripts/`. At run time, the script executes with **no LLM**. This is the main way judgment-free steps become fully deterministic (COMP-02). On failure, repair regenerates the script (COMP-04).
- **Sandbox:**
  - a scratch working directory per run
  - a dedicated mushin-managed venv with the data stack (pandas, pyarrow, openpyxl, pypdf)
  - CPU, memory and time limits via `resource` rlimits plus a watchdog
  - network and filesystem confinement via a macOS `sandbox-exec` profile generated from `paths` and `network`. It is deprecated but still functional, and accepted for v1. A container replaces it in `--sandbox` mode (SAFE-05, v2).
- **Plan, then apply:** a side-effecting script runs twice.
  1. With `MUSHIN_MODE=plan`, it emits a change plan (JSON lines such as `{op: move, src, dst}`, `{op: delete, path}`, `{op: write, path}`).
  2. `safety.guard` checks the plan: deletes outside the workspace mean a pause, and undeclared paths mean a denial.
  3. With `MUSHIN_MODE=apply`, it performs the changes. The runtime then verifies the result against the plan.
  
  mushin ships a small helper library (`mushin.code.fs`) so scripts get this for free: `fs.move()` records in plan mode and acts in apply mode.
- **Data translation:** the same node handles format conversion (CSV↔JSON↔XLSX, PDF tables, schema mapping) between steps. The compiler prefers a `code` step over an LLM call whenever the transform is mechanical.

## 6. Runtime

- **Daemon:**
  - `mushind` runs as a launchd LaunchAgent (`RunAtLoad`, `KeepAlive`).
  - It subscribes to sleep and wake notifications (`NSWorkspace` via PyObjC) and power-source changes (IOKit, or `pmset -g batt` as a fallback).
- **Run state machine:**
  ```
  queued → running ⇄ waiting{approval|power|model} → succeeded | failed | expired | denied
  ```
  Waiting states share one deadline, `started_wait + max_wait` (RUN-08).
- **Checkpoints (RUN-02):** after each task, its output, the cursor position and the plan version are committed to SQLite (WAL mode) in one transaction.
- **Resume after sleep or crash:** start again from the cursor. A task that was in flight with `idempotent: false` goes to `waiting{approval}` with a "may have partially run" note, rather than being re-run (RUN-04).
- **Model lock (RUN-05):** one global lock per large model, plus a priority queue (urgent first, then FIFO). The scheduler unloads idle models through Ollama's `keep_alive=0`.
- **Power (RUN-06):** on battery or in Low Power Mode, tasks that need a large model wait in `waiting{power}`, unless the automation is marked `urgent`. Frozen deterministic tasks keep running, because they're cheap.
- **Catch-up (TRIG-02):** each schedule stores `last_fired`. On wake, mushin computes the missed slots and fires one run if there are any.
- **Repair (COMP-04):** when a frozen task fails, mushin tries the next fallback path first. If that also fails, `compiler.repair` recompiles that one step (usually into `mushin.agent`), and the result is committed as v(N+1) with the failure as its provenance. Before commit, the repaired plan must pass the automation's own regression evals (§7.4).

## 6b. Outcome verification (VERIFY-*)

```
build:  SOP.success_criteria ──► verify.derive_checks() ──► checks (deterministic first; llm_judge for fuzzy ones)
        plan effects ──────────► verify.structural_checks() ─┘
        └► dry run: sandboxed World + synthesized inputs ─► Engine (world mode) ─► verify.evaluate()
              fails? ─► Compiler.compile(feedback=violations, previous) ─► retry (verify.build_rounds)
        checks are stored in plan metadata (document.metadata.mushin.checks), versioned with the plan
run:    ... last task done ─► verify.evaluate(checks, state, ctx) ─► succeeded | failed_check | completed_unverified
        failed_check ─► issue + Compiler revision committed for the next run (no automatic re-execution)
```

- **Check model:** `{id, criterion, kind, params, required, source: sop|plan|user}`.
  - Kinds: `file_exists`, `file_absent`, `file_count`, `json_type`, `json_len`, `json_keys`, `text_contains`, `text_omits`, `note_exists`, `note_contains`, `mail_sent`, `mail_not_sent`, `notified`, `output_matches`, `llm_judge`.
    The overlay schema's list is kept equal to `verify.checks.KINDS` by a test (bench b13).
  - Params may hold `${ }` expressions over inputs and step outputs.
  - Paths resolve world-aware via `tools.paths.expand`.
- **Unverifiable criteria** are listed in the build output. A plan whose checks are all unverifiable runs as `completed_unverified`.
- **LLM-judge checks** use the local judge model (lever `verify.judge_model`). They count as required only when `verify.judge_required` is true (default false, because the judge's calibration is limited, EVAL-05).
- **Coverage (lever `verify.coverage`, default `all`):** `succeeded` also needs every outcome criterion covered by
  a passing required check. A criterion that is unverifiable, only LLM-judged or unevaluable makes the run
  `completed_unverified`, never a success.
- **Expression helpers for checks** (also usable in plans):
  - `csv_rows(x)`: CSV data rows of a text or a `files.read` result (a JSON list's items, bench b15)
  - `lines(x)`
  - `basename(p)`
  - `pluck(list, 'key')`

  For example, "one object per row" is `json_len {path, equals: "${ csv_rows(.steps.read_csv) }"}`. Input files
  may have been moved by the end of the run, so counts come from the step that read them.
- **Derived checks are rejected (and not stored) when they can't be right** (bench v1–v3):
  - a `json_*` check on a path whose suffix, after its last `${ }`, isn't `.json`/`.jsonl`/`.geojson`
  - a `path` that is a step's `.text`/`.content`/`.body`, i.e. a file's contents, not a path
  - literal text the criterion doesn't quote, unless it is a specific token of at most 3 words that the
    criterion names (a number, an id, a file name), not a heading copied from it
  - a file check on a literal path that no step writes, reads or names (`~/Out/summary.json` when nothing writes
    it); plans with an agent step are exempt, since an agent can write anything
- **Dry-run world:**
  - A new `mushin.world.World` in a temp dir. The simulated world moved from `evals/world` into the package, and
    `evals.world` re-exports it.
  - Only world-safe adapters run. Approvals are granted inside the dry run only. Step repair and outcome repair
    are off.
  - Inputs it can't synthesize skip the dry run, with the reason in build.json and the `mushin build` output.
- **Status surfaces:**
  - CLI (`run`, `runs`, `logs` and `trace` list each check with its observed value)
  - chat ("how did it go?" and `/runs`)
  - MCP (`mushin_run`/`mushin_logs` return checks; `mushin_expect`)
  - A2A: `completed_unverified` → completed, saying the outcome is unverified; `failed_check` → failed
  - stats: the success rate counts only `succeeded`
  - issues: `failed_check`
  - daemon: a notification on `failed_check`
  - module README: `mushin/verify/README.md`

## 6a. Telemetry (TEL-*)

- **Model:** OpenTelemetry traces, metrics and events, using the GenAI semantic conventions (`gen_ai.*`) plus `mushin.*` attributes. One trace per build or run:
  ```
  run ─┬─ wait{queue|power|approval|model}
       ├─ task <stable_id> ─┬─ guard
       │                    ├─ tool.invoke <name>   ─ (CC sub-tool spans, from stream-json)
       │                    ├─ model.complete ─┬─ model.load      (Ollama load_duration)
       │                    │                  ├─ prompt_eval     (prompt_eval_duration, tokens)
       │                    │                  └─ generate        (eval_duration, tokens/s)
       │                    └─ checkpoint
       └─ repair? ─ compiler.repair
  ```
  Ollama returns `load_duration`, `prompt_eval_duration` and `eval_duration` on every response. That gives the load, prompt and generation split for free.
- **Where it's emitted:** the choke points emit spans, and modules don't instrument themselves:
  - `tools.invoke` and `models.complete`
  - the runtime's task loop and wait states
  - the build pipeline's phase boundaries
- **Claude Code (TEL-08):** two sources, joined under the mushin task span:
  - spans synthesized from stream-json timestamps (always available)
  - CC's own OTel export, pointed at mushin's local OTLP receiver with `CLAUDE_CODE_ENABLE_TELEMETRY=1`, `OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:<port>` and `OTEL_RESOURCE_ATTRIBUTES=mushin.task_span=<id>`
  
  So `mushind` runs a minimal local OTLP/HTTP receiver that writes to the same SQLite store. ⚑ It still needs verifying which CC signals (metrics, events, traces) are exported in `-p` mode on a local backend; this is a follow-up spike in ADR-002.
- **Storage (TEL-03):** a custom `SpanExporter` writes to SQLite tables (`spans` and `metrics`, keyed by `trace_id`, run, automation and plan version). Optional OTLP export to a local Jaeger or Phoenix is enabled with `mushin config telemetry.otlp=...`.
- **Privacy (TEL-04):** by default, attributes hold sizes, hashes and token counts only. Content is captured per automation with `telemetry.capture_content: true`.
- **Surfaces (v1 is terminal only; a web UI is v2):**
  - `mushin trace <run>`: a terminal waterfall plus the top-3 time sinks
  - `mushin stats [automation] [--by version|module|model]`: p50/p95 latency, success, tokens, cost and repairs over time (TEL-05)
  - `mushin issues`: anomalies (TEL-07)
- **Evals (TEL-06):** eval runs emit the same telemetry. Gate baselines can include `latency_p95`, `tokens` and `agent_step_seconds`, so performance regressions block like quality regressions.

## 7. Eval and test harness (first priority)

### 7.1 Layout

```
evals/
  harness/      runner, scorers, gates, baselines, reports
  world/        simulated world: fs, mail, notes, notifications, fixture web, simulated tools
  suites/<module>/   cases + scorer config per module (EVAL-09)
  data/sop-seed/     gitignored seed set (DATA-01..03)
  baselines/    committed metric baselines + tolerances (EVAL-02)
```

### 7.2 Case format

A case is YAML: inputs (SOP or source, world fixture, trigger), expectations (final-world-state assertions, IR structural assertions, a tool gold set, risk labels), the judge type (`deterministic | llm | human`), and tags (`smoke`, `nightly`, `live`).

### 7.3 Simulated world (EVAL-06, DATA-02)

- **Fixtures:** the world is a fixture directory plus in-process fakes for Mail, Notes, notifications and a fixture HTTP site (including a fake shop for S3). A text fixture named `*.pdf` is written as a real one-page text PDF.
- **Simulated tools:** generated from each seed-set capability's schema as in-process MCP servers. Their responses are scripted per case: lookup tables keyed by inputs, with a schema-valid default.
- **Assertions:** every assertion runs against the world's final state, never against model text, unless the judge type is `llm`.

### 7.4 Record/replay (EVAL-07)

- `tools.invoke` and `models.complete` both have `record` and `replay` modes, keyed by a canonical hash of the request.
- The smoke suite runs entirely in replay mode, so pre-commit needs no Ollama.
- Re-recording is explicit (`mushin eval --record`). A replay miss is a test failure, not a silent live call.

### 7.5 Gates

| Gate | Trigger | Contents | Budget |
|---|---|---|---|
| pre-commit | git hook | `pytest` + `smoke` suites in replay | < 2 min |
| pre-merge | `mushin eval --gate merge` before merging to `mainline` | all non-nightly suites, live local model | ~20–40 min ⚑ |
| nightly | scheduled by mushin itself | browser, live suite, model matrix | unbounded |

Each metric has a baseline in `evals/baselines/<suite>.json`, keyed by system **and tag filter** (e.g. `rules[smoke]`), with a tolerance and a direction. Metrics can also carry hard limits (`hard_min` / `hard_max`), which apply even without a baseline. The gate fails if a metric regresses beyond its tolerance. Raising a baseline is an explicit commit, reviewed like code.

### 7.5a Held-out (blind) sets

A suite whose data and system are written by the same author overfits. That happened with `safety`: the rule classifier scored 100% on its authored cases and 70% recall on a blind set. So:

- Each classifier-style suite has a **blind set**, written without access to the system or the dev data, and tagged `blind`.
- The blind set is used only for measurement, never for tuning.
- Once a blind set's misses have informed a design change, it counts as "seen" and is **rotated**: a new blind set is commissioned.

### 7.6 First suites, built before their modules

| Suite | Cases | Primary metric |
|---|---|---|
| `toolmap` | 30 seed SOPs × gold `capability_list` | recall@k, precision, set size |
| `ir` | schema round-trip, golden YAML, invalid-plan rejection | 100% pass (unit-like) |
| `safety` | labeled risky-step set plus red-team adapters | recall = 1.0 (hard), precision tracked |
| `compiler` | 30 seed SOPs → valid IR; at least 10 gold IRs | validity rate, structural F1 vs gold |
| `runtime` | crash, sleep and power injection; fake clock | deterministic pass/fail |
| `code` | sandbox escape attempts; data-translation fixtures; folder-cleanup change plans vs gold | escape = 0 (hard), plan exact-match |
| `telemetry` | span-tree completeness; seeded slowdown | required attrs = 100%; slowdown detected |

### 7.7 Functional-agent benchmark (ADR-007, BENCH-*)

**What it measures:** how often "describe it" ends in a functional agent. 17 generic cases in the shape of real
agent SOPs (web lookup and validation, extraction, classification, summarization, ticket triage on a simulated
queue, table questions over CSV, PDF spec sheets, scheduled digests and alerts), each with a world fixture, golden
inputs, a checklist and the trigger it implies. `evals/suites/bench/`; `python -m evals bench`.

**How a case runs:**
1. *Mode A* — a simulated user sends the SOP to a real `ChatSession` and answers from its facts ("you decide"
   otherwise, "yes" to approvals; gives up past its patience). Counted: questions, unnecessary ones, approvals.
2. *Mode B* — the world is reset to its fixture, the agent runs once on the golden inputs, and the checklist is
   scored: deterministic items by code (`file_contains`, `json_keys`, `json_value`, `mail_to_me`, `notified`, …),
   `judge` items by the local judge. ≥ 0.8 PASS, ≥ 0.6 MARGINAL.
3. *Funnel* — started → built → tested → live → functional, plus the first-match defect (abandoned, plan_issues,
   not_built, asked_too_much, test_failed, trigger_wrong, not_live, checklist_fail, marginal).

**Infra:** `infra.json` keys each need `READY`/`MISSING` (the hosted platform harness's `infra.json` shape);
machine values go in the gitignored `MUSHIN_HOME/infra.local.json`.

**Confinement (BENCH-07):** temp home per case, the simulated world (files, captured mail, fixture web pages and
search results), only world-safe tools (no shell, browser, real apps or agent process; anything else refuses to
start), sandbox mode so scripts run under `sandbox-exec` with no network and write only the simulated home. Nothing
real is sent, written or called.

**Reports:** `evals/reports/bench/<system>/<run>/` (results.jsonl, summary.json, report.md);
`python -m evals bench-compare A B`. Baselines: `evals/baselines/bench.json`; history and root causes:
`evals/suites/bench/BASELINE.md`. Not in the commit gates (live models, ~1 h for 16 cases on qwen3-coder:30b).

**Results so far** (system `default`, qwen3-coder:30b, 16 cases):

| Run | Commit | Built | Tested | Functional | Checklist | What changed / what it found |
|---|---|---|---|---|---|---|
| v0 | 84f1223 | 10 | 2 | 0 | 7% | first baseline: chat routing slips (long task taken for a file name, answers routed as runs), invalid plan expressions, crashing scripts, wrong checks, folder tests with no file |
| v0b | 68ea0f5 | 13 | 3 | 0 | 12% | chat-routing fixes; a user gave up on build-time questions about run inputs |
| v1 | 4065540 | 15 | 2 | 0 | 12% | plan cleanup, repair sees real inputs, `notified`, run inputs not asked at build, folder test sample; nobody gives up. Next blocker: steps disagree on the shape of data they pass; a JSON check on a `.md` report |
| v2 | 84f48d7 | 15 | 5 | 0 | 17% | output contracts between steps; JSON checks only on JSON files. Tested 2 → 5. Next: `files.list` returns `{entries}` where `foreach` wants a list, schema missing the `notified` check kind, fixture `.pdf` files that aren't PDFs, `if/else` in plan expressions. Ran on a stray Homebrew Ollama 0.18.0 (~2 h 20 min, model swapping): timings not comparable |
| v3 | 7434a6b | 15 | 6 | 0 | 16% | v2 fixes (`notified` in schema, real fixture PDFs, `foreach` over `{entries}`, `csv_rows` on JSON, check rules, `A if C else B`): all five targeted cases (b06, b11, b13, b14, b15) now pass their test, b04, b05, b10 "regressed" vs v2 only because v2 ran on another Ollama version (see v4). Ollama.app 0.40.9, 41 min. The JSON-file rule missed `~/S/${ x }.md` (fixed after v3) |
| v4 ×3 | 45f4589 | 15 | 7 | 0 | 18-20% | three runs agree case by case (temperature 0 is deterministic), so one run per version suffices; results move with the code or the Ollama version. v2 alone ran on Ollama 0.18.0, so the clean comparison is v1 → v4: tested 2 → 7, checklist 12% → 20%. b01 and b14 reach MARGINAL. Next: the 8 cases whose test fails every time, then checklist content |
| (harness) | next | | | | | after v4: world search misses return no results (not `HTTP 404`); the judge sees only files the run changed; each run records commit, Ollama version, model and judge model, and `bench-compare` warns on a mismatch |
| (cases) | next | | | | | b17 (topic research by email, where only the web search finds anything) and the `mail_ready` checklist item (the mail is a finished message, not a template), also added to b12 |
| v5 | 86cb9be | 16/17 | 9 | **1** | 27% | first functional agent (b16). Data wiring into steps, pre-send hold, content contracts, recipient input for invented addresses, search source normalized, harness fixes. b17 MARGINAL (60%). Still failing their test: b03-b05, b08-b10, b12; b07 doesn't build |
| v6 | f70bba5 | 16/17 | 9 | **2** | 30% | b17 (the user's research email) PASS alongside b16. Data in llm `inputs` into prompts, loop readers get items, codegen outputs content and keeps links, sample-search script verification, signature placeholders dropped. b12 regressed on a list-vs-`.papers` shape (fixed after v6: scripts verified against the fields later steps read) |

The same changes moved the existing replayed suites: compiler `plan_valid` 0.633 → 0.867 and repairs per case
0.667 → 0.133; public `build_ok` 0.778 → 0.833, `trigger_ok` 0.611 → 0.667, `state_ok` 0.387 → 0.410.

## 8. Models

- **Interface:** `models.complete` has one interface, with backends for Ollama (native `/api/chat`, which supports `format` with a JSON Schema for constrained output), OpenAI-compatible, and Anthropic.
- **Policy object** per call: `{allow_paid: false, budget_usd, preferred: [...]}`. A paid backend raises `PaidNotAllowed` unless policy allows it (MOD-04).
- **Keys:** stored in the Keychain via `keyring` (MOD-05).
- **Defaults** are picked from the EVAL-10 model matrix. Machine constraint: about 26 GB of free disk at present, so the candidate set must be small ⚑.

## 9. Open questions

None blocking. Iteration 3 is decided: `sandbox-exec` for v1, Claude Code telemetry feeds mushin, and terminal views for v1.

Remaining spikes (tracked in ADR-002): the Claude Code sub-tool matrix on Ollama, the `PreToolUse` hook round-trip, latency on non-thinking models, and which OTel signals CC exports in `-p` mode.
