# ADR-002: Claude Code CLI on local models (spike)

Status: **Accepted** (2026-10-03). Covers requirements TOOL-10 to TOOL-14.

## Context

mushin uses headless Claude Code as a default agentic tool and as its exploration executor (`specs/design.md` §4, §5.4). The question: does it work against a local Ollama model, and what constraints does that impose?

## Spike setup

- Ollama 0.18.0 (Anthropic-compatible API on `localhost:11434`)
- Claude Code 2.1.288
- Model `qwen3-vl:8b` (the only tool-capable text model on the machine at the time)
- Task: "use Bash to count lines in data.csv, use Read to read it, and reply with the sum of column 2"
- Clean environment: `env -i`, with only `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN` and `CLAUDE_CONFIG_DIR` set

## Findings

1. **It works.** Claude Code called Bash (`wc -l`) and Read, and answered correctly (6). The init event reported `model: qwen3-vl:8b`. Tool calling over Ollama's Anthropic API is functional.
2. **It is slow.** The run took 482 seconds. The model thinks at length, and it repeated both tool calls. Claude Code's large system prompt and around 20 tool definitions are expensive for an 8B model on an M1 Pro.
3. **A wrapped install ignored the backend settings.** A vendor-wrapped `claude` launcher re-injected its own environment and ran the task on a hosted cloud model despite `env -i`. That made a real paid call (about $0.07). → **The adapter must resolve a stock binary, and verify the backend from the `system/init` event before any tool runs.**
4. **User-level MCP servers leaked in.** A user-scope MCP server was still loaded despite the fresh `CLAUDE_CONFIG_DIR`. → **Always pass `--strict-mcp-config` with a generated `--mcp-config`.**
5. **Self-reported cost is meaningless for local models.** Claude Code reports `total_cost_usd` using its own price table. → **mushin meters cost itself.**
6. **Stdin:** headless mode waits about 3 seconds for stdin. → **Always pass `< /dev/null`.**

## Not yet verified

Resolved by the 2026-10-04 spikes (see "Spike results" below): sub-tool matrix, `PreToolUse` hooks in `-p` mode, latency on non-thinking models, and OTel signals.

Still open:

- Success rate at scale. The spikes ran each configuration 1–3 times. The EVAL-10 matrix must measure p95 `agent_step_seconds` and success over a real suite.
- How often `qwen3-coder:30b` emits a tool call as plain text (`<function=...>`), and whether a retry or an Ollama upgrade fixes it.
- Whether a derived Ollama model, or a newer Ollama, can turn off qwen3 thinking behind the Anthropic-compatible API.
- `num_ctx` above 32768. Not needed so far: trimmed prompts are about 3k tokens per turn.
- What the 404 `/v1/messages` request that Claude Code sometimes sends is (it looks like a secondary-model call). It was harmless here.

## Decision

- Adopt Claude Code as the agentic tool and exploration executor, with these guardrails:
  - stock binary
  - init-event backend check
  - `--strict-mcp-config`
  - clean environment
  - generated settings with mushin hooks
  - `< /dev/null`
  - mushin-side cost metering
- Make latency an explicit eval metric (`agent_step_seconds`). Choose the default local model for Claude Code from the model matrix (EVAL-10).
- **Fallback:** if no local model gets acceptable Claude Code latency, exploration defaults to mushin's own lighter agent loop (`mushin.llm` with tool calls through `tools.invoke`). Claude Code is then reserved for tool-heavy steps.

## Follow-up spikes

All four were run on 2026-10-04; results are below.

1. Sub-tool capability matrix on Ollama (TOOL-14).
2. `PreToolUse` hook round-trip to a local guard.
3. Latency on 2–3 non-thinking models.
4. Which OTel signals CC exports in `-p` mode on a local backend, and whether a resource attribute can carry the mushin parent span ID (TEL-08).

## Spike results (2026-10-04)

Setup:

- Apple M1 Pro (32 GB), Ollama 0.18.0 (default context 32768), Claude Code 2.1.288 (stock inner binary).
- Every run used `env -i`, `ANTHROPIC_BASE_URL=http://localhost:11434`, `--strict-mcp-config`, `< /dev/null` and `--max-turns` ≤ 8.
- The `system/init` model matched the requested Ollama model in **every** run (about 70 runs). No cloud calls were made.
- Scripts and raw stream-json are in `/tmp/mushin-spike/` (not kept).
- Models pulled: `qwen2.5:7b` (4.7 GB, tools, no thinking), `qwen3:14b` (9.3 GB, tools and thinking), `qwen3-coder:30b` (18 GB, MoE with about 3B active, tools, no thinking).

### New findings that change the adapter

1. **The default permission mode in `-p` is `auto`.** It runs a model-based safety classifier on tool calls, using the local model. That classifier is a hidden extra model call: it timed out at 60 s and turned a 32 s run into a 240 s run. `--allowedTools` does **not** restrict tools. With all tools loaded, `qwen2.5:7b` called `Write` and overwrote `data.csv`. → **Always pass `--permission-mode dontAsk` and `--tools <per-step list>`.** `--tools` sets which tools are defined, `--allowedTools` pre-approves them, and the mushin `PreToolUse` hook is the guard.
2. **`--tools` trimming is the main latency lever.** With the default toolset, the prompt is about 13–17k tokens per turn. With `--tools "Bash,Read"` it is about 3k. Adding `--disable-slash-commands` also drops the skills listing.
3. **A shared `CLAUDE_CONFIG_DIR` gets polluted.** The config directory left by the first spike's wrapper run had picked up vendor `settings.json` (`permissions.defaultMode`, model overrides, a credential-export helper that calls the wrapper), `rules/*.md` files that were injected into the system prompt, and user MCP entries. In that config the model even went looking for `data.csv` under `CLAUDE_CONFIG_DIR/rules/`. → **The adapter creates a fresh, empty `CLAUDE_CONFIG_DIR` per automation, and treats any unexpected file in it as an error.** Results from the polluted config were discarded. Only clean-config runs appear below.
4. **qwen3 thinking cannot be turned off through Claude Code.** `CLAUDE_CODE_DISABLE_THINKING=1` and `MAX_THINKING_TOKENS=0` still produced thinking blocks of 3–4k characters. `/no_think` in the prompt cut thinking roughly in half. In the native loop, `think: false` works (89 s → 5.7 s).
5. **Killing the runner orphans Claude Code.** The child `claude` process survives its parent. Also, a client-side timeout does not cancel a queued Ollama request: a dead request sat in Ollama's queue for 68 minutes and blocked a model load. → **Run CC in its own process group and kill the group. Cancel Ollama work on timeout.**
6. **Shared-Ollama contention is real.** A concurrent eval process on the same Ollama server inflated runs 3–10×. It also starved a 30B model load for more than 15 minutes, because 21.9 GB (30B at 32k context) can't sit alongside a 14 GB model in 32 GB. → **mushin's model scheduler must own Ollama (one resident default model, queue in `wait{model}`), or latency evals are meaningless.** Clean numbers below were taken with no other requests in flight.

### A — latency/quality matrix (task: `wc -l` + Read + sum column 2; correct = 6)

All Claude Code (CC) runs used `--permission-mode dontAsk` and a clean config. "trim" means `--tools "Bash,Read" --disable-slash-commands`. "full" means the default toolset (20 tools). Wall time is end to end. Input tokens are summed over turns.

| Runner | Model | Config | Wall s | First tool s | Turns | Tool calls | In/out tokens | Correct |
|---|---|---|---|---|---|---|---|---|
| CC | qwen3-coder:30b | trim | **19.9 / 30.8** / 10.3¹ / 28.5¹ | 9.7 / 11.4 | 4 / 6 | 3 / 5 | 12.0k/308, 18.8k/473 | 4/4 ✓ |
| CC | qwen3-coder:30b | full | 74.8 | 60.9 | 4 | 3 | 52.2k/307 | ✓ |
| CC | qwen2.5:7b | trim | **32.0 / 36.2** | 11.3 / 12.9 | 4 | 3 | 8.6k/231, 8.8k/323 | ✓ ✓ |
| CC | qwen2.5:7b | full | 318.3 | 68.0 | 6 | 5 | 69.0k/565 | ✓ |
| CC | qwen2.5:7b | trim, **auto** permission mode | 240.0 | 13.4 | 4 | 3 | 8.6k/302 | ✗ (classifier timeout) |
| CC | qwen3:14b | trim (thinking on) | 381.1 | 310.9 | 3 | 2 | 8.8k/3494 | ✓ |
| CC | qwen3:14b | trim + `/no_think` | 249.6 | 111.7 | 6 | 4 | 14.7k/1897 | ✓ |
| Native loop | qwen3-coder:30b | 2 tools | **4.6** warm / 14.8 cold | — | 3 | 2 | 1.3k/148 | ✓ |
| Native loop | qwen2.5:7b | 2 tools | **4.3 / 5.2** warm / 29.6 cold² | — | 2 | 2 (parallel) | 0.5k/99 | ✓ |
| Native loop | qwen3:14b | `think: false` | **5.7** | — | 2 | 2 | 0.5k/55 | ✓ |
| Native loop | qwen3:14b | thinking on | 89.1 | — | 2 | 2 | 1.2k/916 | ✓ |

¹ Runs from Spike D, same configuration plus OTel.
² The cold load ran during a parallel model pull.

The native loop is a minimal `/api/chat` tool loop with `bash` and `read_file` tools at temperature 0 (the `mushin.llm` baseline).

Ollama timings per `/api/chat` call (warm; load in s; prompt/eval as tokens@seconds):

| Model | load | turn 1 prompt / eval | turn 2 prompt / eval | turn 3 prompt / eval | Gen tok/s |
|---|---|---|---|---|---|
| qwen3-coder:30b | 0.06 (cold 9.2) | 369@0.06 / 61@1.48 | 448@0.36 / 32@0.77 | 504@0.27 / 55@1.34 | ~41 |
| qwen2.5:7b | 0.07 (cold 24.3) | 218@0.87 / 45@1.66 | 308@0.38 / 54@2.01 | — | ~27 |
| qwen3:14b think=false | 0.07 (cold 4.7) | 226@0.30 / 44@3.47 | 302@0.87 / 11@0.81 | — | ~13 |
| qwen3:14b thinking | 0.08 | 220@2.25 / 740@60.3 | 991@7.15 / 176@14.3 | — | ~12 |

Takeaways:

- CC on qwen3-coder:30b with trimmed tools is 10–31 s. That is 4–7× the native loop. Most of the gap is CC's prompt (about 3k tokens per turn versus about 0.4k), an extra summarize turn, and about 2.3 s of overhead in CC's own Bash tool, even for a bare `wc -l`.
- The full toolset costs about 4× on prefill.
- Thinking models are unusable under CC on this machine.

### B — CC sub-tool matrix on Ollama (qwen3-coder:30b; one tool per run, with `--tools <T> --permission-mode dontAsk`)

| Tool | Result | Notes |
|---|---|---|
| Bash | **works** | `echo` round trip. Run 1: the model answered without calling the tool. Run 2 called it. |
| Read | **works** | Run 1: the model guessed a path under `CLAUDE_CONFIG_DIR/projects/…`. Run 2: the tool call came back as text. qwen2.5:7b: works. |
| Write | **works** | File created (run 2). Run 1: tool call came back as text. |
| Edit | **works** | `alpha`→`ALPHA` applied (run 2). Run 1: the model put Read's line-number prefixes into `old_string`, and the Edit failed with "String not found". |
| Grep | **works** | Not in the default toolset; enable it with `--tools Grep`. Run 1: tool call came back as text. |
| Glob | **works** | Not in the default toolset; enable it with `--tools Glob`. Run 1: tool call came back as text. |
| WebFetch | **works** | Fetched https://example.com and returned the title "Example Domain". The summarization step works on the local backend, with or without `ANTHROPIC_DEFAULT_HAIKU_MODEL` set. |
| WebSearch | **fails** | The tool exists, but its result is `Web search error: unavailable` (it is server-side). Map it to mushin's web adapter (TOOL-14). |
| TodoWrite | **n/a** | Not a tool in CC 2.1.288. `--tools TodoWrite` yields an empty toolset. The default set is: Task, Bash, Cron*, Edit, Enter/ExitWorktree, ListAgents, NotebookEdit, Read, ReportFindings, ScheduleWakeup, SendMessage, Skill, TaskStop, WebFetch, WebSearch, Workflow, Write. |
| MCP (stdio `echo`, Python `mcp` 2.x) | **works** | `mcp__echo__echo` returned `ECHO:B-mcp-ok`. The init event shows `mcp_servers: [{name: echo, status: connected}]`. Needs `--allowedTools mcp__echo__echo`. |

Tool calls as plain text: 4 of the 24 qwen3-coder:30b CC runs emitted the tool call as text (`<function=Write><parameter=…>`) after a sentence of prose, so Ollama didn't parse it into a `tool_use`. qwen2.5:7b had 0 of 6 on the same prompts. → **The adapter flags a final result containing `<function=` as a tool-format failure, and retries once.**

### C — PreToolUse hook round-trip (`--settings <file>` in `-p`, matcher `Bash`, qwen3-coder:30b)

| Case | Hook fired | Received input | Outcome |
|---|---|---|---|
| `echo hello-mushin` | yes | full JSON on stdin: `session_id`, `transcript_path`, `cwd`, `permission_mode`, `hook_event_name`, `tool_name`, `tool_input.command`, `tool_use_id` | allowed, output `hello-mushin` |
| `rm -rf /tmp/mushin-spike/victim`, JSON `permissionDecision: "deny"` | yes | yes | **blocked**. The tool_result is `PreToolUse:Bash hook error: mushin guard: rm -rf is blocked`, and the victim dir still exists |
| same, exit code 2 + stderr | yes | yes | **blocked**. Stderr was passed to the model, and the victim dir still exists |

- The hook takes about 0.1–0.14 s (Python startup), measured from `hook_started` to `hook_response`.
- The hook still fires and denies under `--permission-mode dontAsk` with Bash pre-allowed, so a deny overrides `--allowedTools`.
- `--include-hook-events` puts `hook_started` and `hook_response` events (with `outcome`, `exit_code`, `stdout` and `stderr`) into the stream-json, so they come for free in tracing.
- Note: `--bare` skips hooks, so mushin must not use it.

### D — CC telemetry in `-p` mode (OTLP http/json to a local receiver)

| Signal | Arrives? | Needs | Content |
|---|---|---|---|
| Metrics (`/v1/metrics`) | yes | `CLAUDE_CODE_ENABLE_TELEMETRY=1`, `OTEL_METRICS_EXPORTER=otlp` | `claude_code.token.usage` (type input/output, model), `claude_code.cost.usage` (meaningless locally), `claude_code.active_time.total`, `claude_code.session.count` |
| Logs/events (`/v1/logs`) | yes | `OTEL_LOGS_EXPORTER=otlp` | Events: `user_prompt`, `api_request` (model, input/output tokens, `duration_ms`, `ttft_ms`, `cost_usd`), `assistant_response`, `tool_decision` (accept, source config), `tool_result` (`tool_name`, `tool_use_id`, success, `duration_ms`, sizes), `plugin_loaded`, `managed_settings_resolved`. With `OTEL_LOG_TOOL_DETAILS=1`, `tool_result` also carries `tool_input` and `tool_parameters`. Prompts and responses are `<REDACTED>` by default. |
| Traces (`/v1/traces`) | **only with `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1`** | plus `OTEL_TRACES_EXPORTER=otlp` | Spans: `claude_code.interaction` → `claude_code.llm_request` (`gen_ai.request.model`, tokens, `ttft_ms`), plus `claude_code.tool` (tool_name) → `claude_code.tool.blocked_on_user`, `claude_code.tool.execution` |

- **`mushin.task_span` appears** as a resource attribute on every signal, and is copied onto every metric data point, log record and span.
- **Better than a resource attribute:** CC reads `TRACEPARENT` from the environment. With `TRACEPARENT=00-<trace>-<span>-01`, the `claude_code.interaction` span's parent was the mushin span (`parent.source: env`), and all spans and log records carried the mushin `trace_id`. That gives TEL-08 a real parent/child join, not just an attribute.
- Export intervals of 1000 ms delivered everything before exit.

### Decision updates

- Invocation: add `--tools <per-step>`, `--permission-mode dontAsk`, `--disable-slash-commands` and `--include-hook-events`. Use a fresh `CLAUDE_CONFIG_DIR` per automation. Kill the process group on timeout.
- Telemetry: set `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1`, `TRACEPARENT=<mushin task span>` and `OTEL_RESOURCE_ATTRIBUTES=mushin.task_span=<id>`. Ignore `cost.usage`.
- Model defaults and the explorer question: see ADR-003.
