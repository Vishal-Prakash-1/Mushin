# Mushin system: design (personal to team, on machines the user controls)

Requirements: `specs/system/requirements.md`. Tasks: `specs/system/tasks.md`. Full design with sizing, call-flow
diagrams and options: `read/mushin_system_design.html`. Decisions: ADR-008, ADR-009. Module-level design of the
build pipeline, runtime and tools stays in `specs/design.md`; this file covers the system around them.

## 1. Shape of the system

```
 Clients (this Mac)   web chat · CLI chat · AI clients (MCP stdio) · scripts / webhook / loopback A2A
        │
 Edge (loopback)      local session gateway: mushin web on 127.0.0.1 (SSE, single-flight, Host/Origin guard)
        │
 Interactive          router (rules → model) → conversation runtime (turn loop, budgets, context, hand-off)
        │                    │
 Shared services      model scheduler (priority leases) · tool gateway (tools.invoke: effects, taint, guard)
        │                    │
 Background           mushind: triggers, recipe/agent runs, hand-offs, BATCH fan-out · graduation compiler
        │
 State (home)         ~/.mushin: chats + turn logs, run store (SQLite), agent folders (git), grants, memory, inbox
        │
 Edge of the machine  team catalog (git checkout) · team host (A2A on loopback, reached by SSH forward)
```

One machine is one cell. Nothing is shared between users. A team host is the only shared cell.

## 2. Rungs, intents, objects

| Rung | Stored object | Runs on | As | Gate to enter |
|---|---|---|---|---|
| R0 Ask | `interactive` run, read-only | turn loop | user, live | none |
| R1 Do | `interactive` run with side effects | turn loop; hand-off if slow | user, live | confirmation (EFFECT-01) |
| R2 My agent | agent folder, `rung: recipe` (compiled) or `agent` (built) | `mushind` | user, unattended + grants | inputs, ≥ 1 passing test, a notification target |
| R3 Shared agent | catalog bundle, installed copy `rung: shared` | each teammate's `mushind`; the host past scale gates | each teammate; host account at scale | promotion report + review; scale gates by declared volume |

Intent → policy (ADR-009):

| Intent | Tools | Model use | Budget · deadline | Engine |
|---|---|---|---|---|
| Ask | READ only | resident, 1–3 calls | 3 calls · 60 s | turn loop |
| Act | READ + write via guard | resident, ≤ 8 calls | 8 calls · 120 s, then hand-off | turn loop |
| Automate | compiler, schedule, grants | BUILD class | background build | staged build |
| Build | SOP, shortlist, compiler, verify | BUILD class, thinking on | ≤ 50 calls | staged build |
| Manage | runs, inbox, approve, pause, publish, install | rules; model for free text | 3 calls | turn loop |

Object lineage: chat turn → run (trace) → my agent (compiled from runs, or built) → shared agent (catalog) →
hosted (scale gates). Each arrow is one user action and creates or upgrades one stored object.

## 3. Components

### 3.1 Local session gateway (`mushin/interfaces/web.py`)
- `POST /api/turn` → `{turnId}` at once; `GET /api/stream` SSE. Events named after AG-UI, each with
  `chatId, turnId, seq`, appended to the chat's turn log before sending (GW-01). Reconnect with `Last-Event-ID`.
- Single-flight per chat; a second message is queued with a `queued` event (GW-02). Cancel stops at the next step.
- Background posts (TURN-03) are pushed to open streams by a watcher on `chat/*.posts.jsonl` (GW-05), not only
  merged on the next view.

### 3.2 Router (`mushin/interfaces/chat/router.py`)
- Order: slash command → pending card/open question (model path) → confident rules (`confident_route`) → model with
  JSON schema → all rules if the model is down. Finer-intent rules defer to the model. Route source on the span.
- Sticky intent in `ChatState.mode`; REROUTE via the Ask loop's `reroute` action, once per turn.
- Labelled set in `evals/data/router/` with harm weights; suite reports accuracy, `rules_share`,
  `rules_write_errors` (ROUTE-04/05).

### 3.3 Conversation runtime (`mushin/interfaces/chat/turn.py`, `session.py`, `background.py`)
- Turn loop over `Registry.invoke`; one checkpointed step per tool call in an `interactive` run.
- Budgets: model calls per intent (TURN-04) and wall deadline (TURN-01). On overflow an Act becomes a hand-off:
  its `Pending` state goes to `state/handoffs/<runId>.json`; `mushind` takes it if running, else a detached
  PERSONAL_BG process (TURN-05). Result: post to the origin chat + inbox item keyed by run.
- Context (CTX-01): `[intent policy][tool schemas][memory digest]` = stable system prefix; then
  `[chat summary][last K turns][message]`. The summary (CTX-02) is written by a PERSONAL_BG call every N turns into
  the turn log.
- Turn log (CTX-02): `chat/<chatId>.log.jsonl`, append-only events `{turnId, seq, type, payload}`; the chat JSON
  keeps only state. Interrupted turns are detected by a `turn.start` without `turn.end` (CTX-03).

### 3.4 Model scheduler (`mushin/runtime/lock.py`)
- Ticketed lease on `locks/model.lock` with `locks/model.queue/` tickets (class, arrival, pid). Non-preemptive.
- Residency (SCHED-05): a swap request (judge, vision) records a swap intent; it is granted only when no INTERACTIVE
  ticket or chat activity happened in the last `sched.swap_quiet_s` (default 120 s), or by degradation step 2's veto.
- Budgets (SCHED-04): each lease records model-seconds into a ledger (run, agent/day, class/hour) in `mushin.db`;
  the engine checks before an llm step and pauses the run with a budget inbox item.
- EVAL only when idle (SCHED-06): EVAL tickets wait while the HID idle time is below `sched.eval_idle_s`.

### 3.5 Tool gateway (`mushin/tools/registry.py`, `mushin/safety/`)
- Classes from `_meta.mushin` plus the guard's verdict on actual effect (EFFECT-04).
- Taint (EFFECT-03): a result from web, mail bodies, downloads, A2A artifacts is wrapped with `tainted(source)`;
  values copied from it into later args keep the label (string containment, deterministic). Present → CONFIRM;
  unattended without a grant → DENY.
- Caps: outbound messages per agent per day (EFFECT-05); 20 s per call inside a turn (EFFECT-06).
- Undo (EFFECT-07): Act records inverse operations for move/rename/copy into the run; "undo that" replays them.

### 3.6 Identity and grants (`mushin/agent/grants.py`, guard)
- R0–R1 live as the macOS user; R2 unattended with agent permissions + grants (scope, expiry, run cap); R3 installed
  as each teammate, grants asked at install; hosted as the host account, callers allowlisted, never acting as the
  caller. High-risk scopes only while present (GRANT-02). Grants never widen at promotion (GRANT-03).

### 3.7 Graduation compiler (`mushin/compiler/`, `Harness.build(..., trace=)`)
- Stages: SOP from words → normalise trace → align (≥ 2 runs) → parameterise (literals → inputs; outputs →
  references) → mark model steps (judgment filters, text writing) → emit Serverless Workflow + overlay → verify
  (derived checks, dry run, replay diff vs source runs, test with sends to the user) → gate (send-hold).
- The current failures (live Automate 2026-11-02, bench b13): judgment filters frozen as calls; filter output not
  wired to the foreach; undeclared write path. GRAD-05/06 target these first.

### 3.8 Background runner and inbox (`mushin/triggers/daemon.py`, `runtime/store.py`)
- Triggers: cron, watch, webhook (loopback), manual, after-agent (TRIG-09); catch-up once on wake; jitter; auto-pause
  after N failures (TRIG-08). Classes: PERSONAL_BG; BATCH with per-agent concurrency.
- Hand-off queue (TURN-05): the daemon's tick claims `state/handoffs/*.json` by writing its pid, then runs
  `background.run_handoff`; the web process spawns its own runner only when the daemon is not running.
- Inbox items gain `chat_id`, `turn_id`, `kind` columns (INBOX-02/03), migrated in place.

### 3.9 Degradation (`mushin/runtime/degrade.py`)
- Today: one level 0–4 (DEGRADE-01). Target (DEGRADE-02): independent step flags
  `{model_busy, memory, power, thermal, model_down}`, each from its probe with hysteresis (enter/exit thresholds),
  each mapped to its actions: scheduler (defer EVAL/BATCH, veto swaps), daemon (defer heavy background on power),
  turn loop (short context, Ask without tools, Act queued), router (rules-only when the model is down).
- Machine card (DEGRADE-03) lists active steps with an override switch (`degrade.override.<step>`).

### 3.10 Team catalog (phase B, `mushin/interfaces/commands/share.py`, new)
- Layout: `agents/<name>/<version>.mushin`, `agents/<name>/PROMOTION.md`, `OWNERS`, `index.json` + detached
  signature (ssh-keygen `-Y sign` with the publisher's key; verify against `OWNERS` keys).
- Publish writes these into a working copy and prints the review command; install reuses `mushin import`
  (AGENT-07) plus signature check, grant prompts and test-before-trigger. Updates: the daemon checks the checkout
  daily (`git fetch` only when the user enabled it) and leaves Diff inbox items.

### 3.11 Team host (phase C, after HOST-00 review)
- Same software under a dedicated macOS account. A2A server unchanged on 127.0.0.1. Teammates' Mushin opens
  `ssh -N -L <local>:127.0.0.1:<a2a> host` with a key restricted by `permitopen` and `no-pty`; callers listed per
  agent. Remote steps wait in `waiting{remote}`. BATCH fan-outs below teammates' calls; queue card with ETA.

## 4. Data and IDs

| ID | Form | Where | Links |
|---|---|---|---|
| chatId | `YYYYMMDD-HHMMSS` or a name | `chat/<chatId>.json` | session |
| turnId | message number in the chat | history entries, posts, turn log | chat |
| seq | increasing per chat | turn log, stream events | turn |
| runId | `YYYYMMDD-HHMMSS-xxxxxx` | run store | chat + turn when from chat |
| step key | `NN-tool` / plan task | run tasks | run; idempotency `runId#step#attempt` |
| inboxId | from runId | inbox table | run, chat, turn |
| handoff | `state/handoffs/<runId>.json` | file | run, chat, turn, pid |
| grant | `state/grants.yaml` entry | file | scope, expiry, run cap |
| bundle digest | sha256 of the `.mushin` | catalog index | agent version |

## 5. Interfaces (new or changed)

| Interface | Change |
|---|---|
| `GET /api/stream` | events carry `id: <chatId>:<seq>`; honours `Last-Event-ID`; emits `queued`, `result`, `inbox` |
| `POST /api/turn/cancel` | new (GW-03) |
| `GET/PUT /api/memory` | new (MEM-05) |
| `GET /api/machine` | new: active degradation steps and overrides (DEGRADE-03) |
| CLI `mushin publish`, `mushin install --catalog`, `mushin catalog update` | new (phase B) |
| CLI `mushin host tunnel <host>` | new (phase C, after review) |
| Levers | `chat.budget_calls.{ask,act,manage}`, `chat.summary_every`, `sched.swap_quiet_s`, `sched.eval_idle_s`, `effects.max_sends_per_day`, `trigger.autopause_after`, `degrade.override.*` |

## 6. Testing approach

- Unit and chat tests stay hermetic (scripted models, simulated world; `MUSHIN_DEGRADE=off`).
- New eval suites (EVAL-12..20) in `evals/`: router labelled set and recipe replay join the merge gate once stable;
  latency, soak and host load run nightly or by hand on the reference Mac (never in the commit gate).
- Live checks stay short (CONTRIBUTING rule 9) and use a temp `MUSHIN_HOME`.

## 7. Risks carried into the tasks

| Risk | Where handled |
|---|---|
| Compiled plans stay brittle | GRAD-05..08 before any widening of R2; gate R2 on the replay pass rate |
| Rules misroute to a write intent | ROUTE-04/05 harm-weighted gate |
| Hand-off results lost | TURN-05, INBOX-02, SLO-05 |
| 16 GB machines too slow | hardware tiers, rules-first routing, EVAL-17 per tier |
| Injection through mail/web | EFFECT-03, EVAL-16 |
| Shared agents carry harmful scripts | SHARE-02/04: signature, diff, sandbox, test before trigger |
| Exposure from the team host | HOST-00 review before code; loopback-only invariant test |
