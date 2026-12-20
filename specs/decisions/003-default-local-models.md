# ADR-003: Default local models, and Claude Code as default explorer

Status: **Accepted** (2026-10-05; proposed 2026-10-04). Relates to EVAL-10, MOD-*, TOOL-10..14 and design §5.4 and §8. Data comes from the ADR-002 spike results (2026-10-04).

## Context

- mushin needs a default local model for two uses:
  - `mushin.llm`, mushin's own tool loop and completions through `models.complete`
  - Claude Code (CC) steps (`mushin.agent` and exploration)
- Design §5.4 says CC becomes the default explorer once a local model meets an `agent_step_seconds` budget.
- The machine is an Apple M1 Pro with 32 GB of unified memory and about 125 GB of free disk.

Three tool-capable models were measured:

| Model | Disk | Resident at 32k ctx | Thinking | Gen tok/s (warm) |
|---|---|---|---|---|
| qwen2.5:7b | 4.7 GB | 8.2 GB | no | ~27 |
| qwen3:14b | 9.3 GB | 14 GB | yes; off only via native `think: false` | ~13 |
| qwen3-coder:30b (MoE, ~3B active) | 18 GB | 21.9 GB | no | ~41 |

Reference task: count lines with Bash, Read the file, and sum column 2. Wall-clock seconds, warm, with no other Ollama load:

| Runner | qwen3-coder:30b | qwen2.5:7b | qwen3:14b |
|---|---|---|---|
| Native `/api/chat` loop (`mushin.llm` baseline) | **4.6** (cold 14.8) | 4.3–5.2 (cold 29.6) | 5.7 with `think:false`; 89 with thinking |
| CC, trimmed (`--tools Bash,Read`, `dontAsk`) | **10–31** (4 runs, all correct) | 32–36 (2 runs, both correct) | 250–381 (thinking can't be disabled via CC) |
| CC, full default toolset | 75 | 318 | not finished (>15 min) |

Reliability notes from the spikes:

- **qwen3-coder:30b** sometimes emits a tool call as plain text: 4 of 24 CC runs, all on single-tool prompts with a sentence of prose first. It never did on the reference task.
- **qwen2.5:7b** is fast on small prompts, but its quality drifts. In earlier runs on the polluted config (with a larger prompt), it gave a wrong sum once and misread paths. Under the full toolset, it called tools it wasn't asked to use.
- **qwen3:14b** is accurate, but its thinking makes it slow wherever mushin can't pass `think:false`.

## Decision (proposed)

1. **Default model for `mushin.llm`: `qwen3-coder:30b`.**
   - It is the fastest per turn, because it generates at about 41 tok/s (MoE).
   - It is correct on every native-loop run, and needs no thinking control.
   - Fallback for machines with less than 24 GB free: `qwen2.5:7b`.
   - `qwen3:14b` with `think:false` remains an EVAL-10 candidate for JSON-schema and classifier calls. It is not the default, because it can't sit in memory beside the 30B model.
2. **Default model for Claude Code steps: `qwen3-coder:30b`, always with trimmed `--tools`.** CC must never run thinking models (qwen3:14b took 250–381 s). A full default toolset is not allowed on local backends, because it is 3–9× slower than the trimmed set.
3. **One resident model.** At 21.9 GB, the 30B model plus any second model exceeds 32 GB. The spikes saw a 30B load starve for more than 15 minutes behind a 14B model in use. So `mushin.llm` and CC share the same default model, and the model scheduler serializes access (`wait{model}`).
4. **`agent_step_seconds` budget.**
   - Propose **p95 ≤ 60 s, warm**, for the reference task class (≤ 3 tool calls on a small local workspace).
   - Measure it in an eval from the first `system/init` event to the `result` event.
   - Add a separate cold-start allowance of ≤ 15 s for model load. That is the 30B load measured at 9.2 s.
   - Gate it together with success: CC success must be within 5 points of the native loop on the same suite.
5. **CC as default explorer: yes, provisionally, with `qwen3-coder:30b`.**
   - It meets the proposed budget on this data: 10–31 s against 60 s, and 4/4 correct.
   - The switch is gated on the EVAL-10 run confirming p95 ≤ 60 s and the success criterion over at least 20 exploration tasks. That run includes the tool-call-as-text retry from ADR-002.
   - If the gate fails, the design §5.4 fallback stands: exploration uses the `mushin.llm` loop, and CC is reserved for tool-heavy steps.
   - Even when CC is the explorer, simple one- or two-tool steps should compile to the `mushin.llm` loop. It is 4–7× faster (about 5 s against 20–30 s) on the same model.

## Consequences

- Required CC flags (ADR-002): `--tools <per-step>`, `--permission-mode dontAsk`, `--disable-slash-commands`, `--include-hook-events`, a fresh `CLAUDE_CONFIG_DIR`, and a process-group kill.
- The default install pulls about 18 GB (`qwen3-coder:30b`). The low-memory profile pulls 4.7 GB (`qwen2.5:7b`).
- EVAL-10 must report `agent_step_seconds` p50/p95, success rate and the tool-call-as-text rate per model and runner. This ADR moves to Accepted or Rejected on that data.
- Revisit when Ollama can turn off qwen3 thinking behind the Anthropic-compatible API, or when a newer non-thinking coder model with tool support is available.

## Update (2026-10-24): one resident model for builds

- **Change:** `safety.model` now defaults to `models.default` (was `ollama/qwen3:14b`), so every build step uses
  `qwen3-coder:30b`.
- **Why:** on a 32 GB M1 Pro the two models can't stay loaded together (Ollama predicted 18.8 GiB + 13.6 GiB and
  evicted). A web-chat build swapped them 6 times in 11 minutes, about 7 s per reload plus a lost prompt cache.
- **Evidence (safety suite, 170 cases, rules + LLM):**

  | Model | risky recall | class accuracy | false alarms |
  |---|---:|---:|---:|
  | qwen3:14b (think off) | 1.000 | 0.953 | 0.105 |
  | qwen3-coder:30b | 1.000 | 0.953 | 0.123 |

  The hard requirement (recall 1.0) holds. The cost is about one extra false alarm in 60 steps, i.e. an occasional
  unnecessary approval. The merge gate now runs `rules+llm:qwen3-coder:30b`.
- **Also:** `models.keep_alive` (default `15m`, was Ollama's `5m`) keeps the model loaded across a chat pause, and
  `mushin doctor` warns (`resident`) when levers point at more than one text model.

