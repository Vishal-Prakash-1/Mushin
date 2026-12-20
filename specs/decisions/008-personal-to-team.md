# ADR 008: From personal assistance to team agents, on the user's own machine

- **Status:** Accepted (2026-11-02). Phases 0–2 implemented; phases 3–4 specified, not built.
- **Requirements:** CHAT-01..05, SCHED-01..03, EFFECT-01..02, INBOX-01, GRAD-01..03, TRIG-07, UI-04 (new,
  `specs/requirements.md` §6b); SHARE-01..03 and HOST-01..02 (later)
- **Related:** ADR-001 (plan IR), ADR-005 (A2A), ADR-006 (functional agents), ADR-007 (benchmark). Full design with
  sizing: `handoff/design/mushin_personal_to_scaled_design.html` in the notes repo (not part of this package).

## Context

Work grows from questions into automations: "what changed in ~/Contracts?" → "move the signed ones and email me the
list" → "do that every Friday" → "my team should use this". Mushin only served the middle of that path. Its chat
routed every message to one of 19 automation intents, so it could not answer a question about the user's files or
do something once, and nothing a user did once was recorded in a form the compiler could reuse. The web chat
waited for the whole turn (a build holds the request for 2–12 minutes), and one file lock without priority
arbitrated the only local model across every process.

The hosted platform this project is modeled on reached a north star for the same problem: every interaction is a
recorded run; a router picks one of five intents per message; repeated runs are compiled into recipes; recipes
graduate into personal, team and scaled agents without a rebuild. This ADR adopts that ladder for a machine the
user controls.

Measurements on the reference Mac (M1 Pro, 32 GB, Ollama.app 0.40.9, 2026-11-02) shape the local design:

| | qwen3-coder:30b (MoE) | qwen3:14b | qwen2.5:7b | smollm:1.7b |
|---|---|---|---|---|
| Resident memory | 21.8 GB (10% RAM free) | 9.3 GB | 4.7 GB | 1.0 GB |
| Cold load | 23.1 s | 5.4 s | 3.9 s | 1.3 s |
| Prefill cold / warm prefix (tok/s) | ~450 / ~7,000 | 129 / 3,000 | 214 / 7,700 | 879 / 4,550 |
| Decode (tok/s) | ~45 | 13 | 26 | 118 |

The 30B mixture-of-experts model is the fastest capable local model; smaller dense models are slower. Prefix reuse
matters more than model size. A heavy user needs ~7 model-minutes a weekday, so one machine never runs out of
model time; latency and contention are what the user feels.

## Decision

### 1. The ladder (rungs R0–R5) and five intents

| Rung | Intent | Artifact | Runs on | As |
|---|---|---|---|---|
| R0 Ask | Ask | run (read-only) | the chat turn | the user, live |
| R1 Do | Act | run (side effects, confirmed when needed) | the chat turn; long work in the background | the user, live |
| R2 Repeat | Automate | recipe: an agent folder with `rung: recipe`, compiled from runs | `mushind` | the user, unattended |
| R3 Personal agent | Build | agent (ADR-006) | `mushind` | the user |
| R4 Team agent | Manage (publish/install) | reviewed bundle in a team catalog (later) | each teammate's Mac | each teammate |
| R5 Hosted | Manage | agent on an always-on team host (later) | the host | the host account |

The router keeps today's rules and model routing and adds `ask` and `act`; today's intents fold into Build and
Manage. Ambiguity defaults to Ask, which has no side effects. Act needs a positive signal (an imperative with an
object, no schedule words); "every …" or "whenever …" after an action in the same chat is Automate.

### 2. The run is the universal unit

An Act turn is a run of kind `interactive` with no plan: each tool call is a checkpointed step with its arguments
and output, in the same store as agent runs. That trace is what the graduation compiler reads.

### 3. Turns stream and never hold long work (phase 0)

`POST /api/turn` starts a turn and returns at once; `GET /api/stream` is an SSE stream of the turn's progress and its
end. A reloaded page reconnects and catches up. `POST /api/chat` stays for scripts and tests.

### 4. One model, priority classes (phase 0)

Every local model call takes a lease with a class: INTERACTIVE (a person is waiting) > PERSONAL_BG (scheduled and
handed-off runs) > BUILD > BATCH > EVAL. **Implementation (deviation from the design doc's daemon socket):** a
ticketed lock on the existing lock file. A waiter writes a ticket (class, arrival time, pid) in
`MUSHIN_HOME/locks/model.queue/`; it takes the `flock` only when no live ticket ranks ahead of it. Non-preemptive:
a turn waits at most for the call in flight. Dead pids' tickets are dropped. No service to run; the old lock is the
same file, so a process that predates this still interleaves correctly (as FIFO). Chat model calls now take the
lease too (they bypassed it). The page warms the default model on focus.

### 5. Side-effect classes, taint and confirmation (phase 1)

Every call is classed READ, WRITE_LOCAL, WRITE_IRREVERSIBLE or EXTERNAL_COMMS from the tool's `_meta.mushin`
(side effects, risk) and the guard's verdict. In an Act turn: READ and WRITE_LOCAL run; sends to the user's own
address run; any other EXTERNAL_COMMS and anything irreversible stops the turn with a confirmation that shows the
exact call. A recipient the user never typed in this chat (it came from a tool result) is flagged in the
confirmation. Unattended runs keep the existing guard and approvals (SAFE-02/03).

### 6. Graduation is compilation from the user's own trace (phase 2)

"Do that every Friday at 5" compiles the chat's successful Act runs plus the user's words into a canonical SOP and a
plan, using the existing `Harness.build(source, trace=...)` path (explore-then-compile, design §4), then runs
ADR-006's commit → test → live flow. The agent folder records `rung: recipe` and the source runs; "make it an
agent" (or any Build edit) promotes it to `rung: agent`. Standing grants given in chat ("always OK to email
sam@…") live in `state/grants.yaml` with an expiry and are honored by the guard for chat and for agents.

### 7. Sharing and hosting (phases 3–4, later)

Specified, not built: a git team catalog with a promotion report and review, install-as-me with re-granted
permissions and a test (extends AGENT-07); an always-on team host whose A2A server stays on loopback, reached by
teammates through SSH port forwards. Both need a security review before any code that serves other machines.

## Consequences

- The chat page gets a progress indicator and survives reloads; builds no longer block it.
- A background run can no longer delay a chat turn by more than one model call; evals yield to everyone.
- New run kind, new tables (inbox), new files (`memory.yaml`, `state/grants.yaml`); all additive, migrated in place.
- Prompt changes in routing re-record replayed suites (EVAL-07).
- Not solved here: plan quality (bench v6: 2/17 functional) still gates how useful R2+ is. The trace-based compile
  is a hypothesis to measure (recipe-replay suite, later).
