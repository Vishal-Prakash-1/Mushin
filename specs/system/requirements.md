# Mushin system: requirements (personal to team, on machines the user controls)

Source design: `read/mushin_system_design.html` (system design, Nov 2026). Design summary: `specs/system/design.md`.
Tasks: `specs/system/tasks.md`. Decisions: ADR-008 (personal to team), ADR-009 (four rungs, routing, turn budgets).

This file is the requirement set for the system design. It **reuses** IDs already in `specs/requirements.md`
(§6b, §6c) and adds new ones. Each requirement has a status:

- **built**: implemented, tested, in mainline.
- **partial**: some of it is built; the gap is stated and has a task.
- **open**: not built; has a task.

Requirements use "must" for the system and state a testable acceptance. Numbers are targets on the reference Mac
(M1 Pro, 32 GB, 30B mixture-of-experts model resident, warm) unless stated.

## 1. Scope and scales

| Scale | What it is | Sized as |
|---|---|---|
| Release | One heavy user on the reference Mac | 15 chat turns, ~54 model calls, ~437 model-seconds a weekday |
| Headroom | An always-on team host (64 GB+) serving 25 teammates | ~249 hosted calls + a 250-item fan-out, ~4,095 model-seconds a weekday |

Every component must reach headroom without redesign. No component may grow with the number of users; scale comes
from more machines.

## 2. Goals (measurable)

| ID | Goal | Measure | Status |
|---|---|---|---|
| G1 | One chat answers, acts, builds and automates. | Router intent accuracy ≥ 95% on the labelled set; misroutes recover within one turn; Ask never causes a side effect. | partial (no labelled set yet) |
| G2 | Fast enough to use all day. | Ask first token p90 ≤ 2 s without tools, ≤ 12 s with one tool; a turn waits for at most one background model call. | partial (not measured) |
| G3 | Serve a team of 25 from one host. | A teammate's call waits ≤ 60 s at p99 during the 09:00 fan-out. | open |
| G4 | Repeated work costs less. | A repeat run uses ≤ 20% of the first run's model-seconds. | open (not measured) |
| G5 | Any run graduates without rebuilding. | Recipe replay pass rate; days from first chat to first successful scheduled run. | partial |
| G6 | Background work never ruins chat. | Chat latency targets hold during the 09:00 schedule cluster. | partial |
| G7 | Safe and private by default. | No listener beyond 127.0.0.1; no content leaves without opt-in; 100% of outbound messages to others confirmed or granted. | built (for R0–R2) |

Non-goals: changing the plan format (ADR-001); cloud execution; a multi-user chat server; thousands of users per
deployment; telemetry collection.

## 3. Concepts

| ID | Requirement | Acceptance | Status |
|---|---|---|---|
| RUNG-01 | Four rungs: R0 Ask, R1 Do, R2 My agent (modes: recipe = compiled from chat runs, `rung: recipe`; built from a description, `rung: agent`), R3 Shared agent (`rung: shared`). Scale is gates on R3, not a rung. Cards name the rung. | Definition test; agent card shows the rung. | built |
| RUNG-02 | Users see two kinds of saved work: mine and my team's. The Agents list groups by these two. | Web test: R2 and R3 agents in separate groups. | open |
| CHAT-01 | Five intents per message: Ask, Act, Automate, Build, Manage. Ambiguity defaults to Ask. Act needs an imperative with an object and no schedule words. | Router tests per intent. | built |

## 4. Local session gateway (`mushin web`)

| ID | Requirement | Acceptance | Status |
|---|---|---|---|
| CHAT-04 | `POST /api/turn` returns at once; `GET /api/stream` streams progress and the end; a reloaded page reconnects. | Web tests. | built |
| GW-01 | Every stream event carries `chatId`, `turnId` and an increasing `seq`, and is appended to the chat's turn log before it is sent. Reconnect with `Last-Event-ID` (or `after`) replays from the next `seq`. | Web test: kill the stream mid-turn, reconnect with the last seq, receive the rest exactly once. | partial (`after` replay exists; events lack chatId/turnId/seq ids) |
| GW-02 | One turn in flight per chat. A second message queues and shows as queued, never interleaves. | Web test: two POSTs, ordered replies, "queued" event. | partial (single-flight exists; no queued event) |
| GW-03 | Closing a tab never cancels a turn. A cancel action stops it at the next step boundary. | Web test for cancel. | partial (no cancel action) |
| GW-04 | Loopback only: bind 127.0.0.1, Host allowlist, same-origin JSON POSTs, upload limits, no CORS. | Existing web security tests. | built |
| GW-05 | Background results reach open tabs as stream events, not only on the next page load. | Web test: a hand-off post appears on the open stream within 5 s. | open (merged on next view only) |

## 5. Conversation runtime

| ID | Requirement | Acceptance | Status |
|---|---|---|---|
| CHAT-02 | Ask answers from read-only tools, with sources. No side effects. | Chat test. | built |
| CHAT-03 | Act carries out a one-off instruction via `tools.invoke`, recorded as an `interactive` run, one step per call. | Chat test. | built |
| TURN-01 | Deadlines: Ask 60 s, Act 120 s (`chat.deadline_s.*`). Past it, Ask finishes with what it has; Act hands off. | Chat test, zero deadline. | built |
| TURN-02 | An Act past its deadline, or asked "…tell me when it's done" / "…in the background", continues as a background run; the chat is free at once. A send needing a yes waits and is confirmed in the chat. | Chat tests. | built (own process, not `mushind`) |
| TURN-03 | A finished hand-off posts to the same chat (with chat, turn, run) and leaves an inbox item; a dead hand-off is reported as failed. | Chat tests. | built |
| TURN-04 | Model-call budgets per turn: Ask 3, Act 8, Build 50 (the design's numbers). Today's tool-call limits (Ask 8, Act 12) are replaced or justified by measurement. | Budget test per intent; eval shows answer quality holds at the new caps. | open |
| TURN-05 | Hand-offs run in `mushind` when it is running, in their own process when not; a hand-off is queued in the run store until one of them takes it. | Daemon test: hand-off picked up by the runner; runner down → own process. | open |
| CTX-01 | Context assembly order, most stable first: intent policy → tool schemas → memory digest → chat summary → last K turns → message. The first three parts are byte-identical across a user's turns of one intent. | Test: two Ask turns share an identical system prefix; span shows prefix reuse. | partial (no chat summary block) |
| CTX-02 | Append-only turn log per chat with a rolling summary refreshed every N turns by a background-class call. Turn reads are O(K), not O(history). | Test: a 200-turn chat assembles context from summary + K turns. | open |
| CTX-03 | A web crash mid-turn marks the turn interrupted; the chat shows "interrupted at step N" with Retry, which resumes from the last event. | Chaos test. | open |

## 6. Router and intents

| ID | Requirement | Acceptance | Status |
|---|---|---|---|
| ROUTE-01 | Rules first; the model only for messages the rules don't settle; all rules if the model is down. The route source is recorded. | Router tests. | built |
| ROUTE-02 | Sticky intent per chat; Build holds while a build is staged until a clear signal. | Chat test. | built |
| ROUTE-03 | REROUTE once per turn, with no visible error (Ask → Act). | Chat test. | built |
| ROUTE-04 | Labelled router set (synthetic, committed; the user's own kept local) with harm weights. Gate: intent accuracy ≥ 95%; zero Ask→Act misroutes on the "never act" subset. | `evals` suite `router/labelled`, in the merge gate. | open |
| ROUTE-05 | Rules coverage metric: share of messages decided without a model call, and their accuracy. Rules never pick a write intent wrongly. | Same suite reports `rules_share`, `rules_write_errors = 0`. | open |
| ROUTE-06 | The intent chip shows the chosen intent per turn and changes visibly on REROUTE. | Web test. | open |

## 7. Model scheduler and routing

| ID | Requirement | Acceptance | Status |
|---|---|---|---|
| SCHED-01 | Priority leases INTERACTIVE > PERSONAL_BG > BUILD > BATCH > EVAL across processes; non-preemptive. | Lock tests. | built |
| SCHED-02 | Warm the default model on page focus (≤ once a minute). | Web test. | built |
| SCHED-03 | Prefill and prefix-hit telemetry per call. | Span test. | built |
| SCHED-04 | Model-second budgets per run, per agent per day and per class per hour; an agent over budget pauses with an inbox item. | Engine test with a fake clock. | open |
| SCHED-05 | Residency: one large model at a time; judge and vision models swap only in swap windows, never while the user is active; helpers < 2 GB may stay co-resident. | Scheduler test: a judge swap request during INTERACTIVE activity is deferred. | open |
| SCHED-06 | EVAL work runs only while the user is idle. | Lock test with an idle source. | partial (EVAL is lowest class; idle check missing) |
| SCHED-07 | Waiters see their position and an ETA (queue card on the host). | Web test. | open |
| MOD-04 | Paid models opt-in only, with a cost estimate and a budget cap. | Existing tests. | built |
| MOD-07 | Paid escalation is allowed for builds and repairs only, per agent or build, and sends only the SOP, tool schemas and redacted samples. | Test: a paid build request contains no user file content. | open |

## 8. Tool gateway, effects and taint

| ID | Requirement | Acceptance | Status |
|---|---|---|---|
| EFFECT-01 | Side-effect classes READ, WRITE_LOCAL, WRITE_IRREVERSIBLE, EXTERNAL_COMMS; in Act, irreversible or to-others needs a yes showing the exact call. | Effects and chat tests. | built |
| EFFECT-02 | A recipient taken from a tool result is flagged in the confirmation. | Chat test. | built |
| EFFECT-03 | Taint propagates deterministically: results from web pages, mail bodies, downloads and A2A artifacts carry `tainted(source)`. A recipient, path or URL derived from tainted text without a grant is CONFIRM when the user is present and DENY when unattended. | Injection suite: zero unconfirmed sends to tainted recipients in Act and in compiled agents. | partial (chat flag only; unattended DENY open) |
| EFFECT-04 | The guard classifies by actual effect, not only declaration; undeclared side effects in a compiled agent are refused. | Guard test with a mis-declared tool. | partial |
| EFFECT-05 | Per-agent daily cap on outbound messages (default 20). | Engine test. | open |
| EFFECT-06 | Per tool call in a turn: 20 s; slower calls continue in the background. | Turn test with a slow fake tool. | open |
| EFFECT-07 | Undo for moves and renames done by Act ("undo that"). | Chat test. | open |

## 9. Identity, grants and memory

| ID | Requirement | Acceptance | Status |
|---|---|---|---|
| GRAD-03 | Standing grants from "always" in a confirmation, honoured by the guard for chat and agents; listed and revoked. | Guard and chat tests. | built |
| GRANT-01 | Grants carry scope, expiry and an optional run cap. An expired or revoked grant stops a run before the side effect and leaves an inbox item offering renewal. | Engine test. | partial (expiry exists; run cap and renewal item open) |
| GRANT-02 | High-risk scopes (spend, delete) run only while the user is present. | Guard test with an unattended run. | open |
| GRANT-03 | Grants never widen at promotion; a shared agent starts with none. | Install test. | open (needs SHARE) |
| CHAT-05 | Memory facts: remember, forget, `/memory`, included in Ask/Act prompts. | Chat tests. | built |
| MEM-05 | Facts can be viewed, edited and deleted in the web app; a dismissible card proposes a fact the user stated. | Web test. | open |

## 10. Graduation compiler

| ID | Requirement | Acceptance | Status |
|---|---|---|---|
| GRAD-01 | "Do that every …" compiles the chat's Act runs + words into a recipe, commits, tests, turns it live. | Chat test. | built (plans often wrong; see GRAD-05..08) |
| GRAD-02 | `rung` and `origin` recorded; naming or editing a recipe makes it a built agent. | Definition tests. | built |
| GRAD-04 | Normalise traces: drop retried failures, unused reads and confirmation round trips. | Compiler unit tests. | partial |
| GRAD-05 | Parameterise: user-typed and varying literals become inputs with defaults; earlier step outputs become data-flow references (filter → foreach wiring). | Regression: the 2026-11-02 live Automate case and bench b13 compile with correct wiring. | open |
| GRAD-06 | Mark model steps: judgment filters ("the signed ones") and text-writing steps stay model steps with output contracts; all else frozen. | Regression: "copy the signed ones" recipe copies only signed files in replay. | open |
| GRAD-07 | Replay verification: dry-run on the source inputs and diff files written, message bodies and counts against the source runs; accept only on pass, else offer to keep that step dynamic. | Recipe-replay suite. | open |
| GRAD-08 | With two or more source runs, align them into a skeleton with optional steps and loops. | Compiler test with two traces. | open |
| GRAD-09 | Repair a failed_check with a one-step change behind a retest, at most 3 cycles. | Engine test. | partial (repairs exist; cap open) |

## 11. Background runs, triggers, inbox

| ID | Requirement | Acceptance | Status |
|---|---|---|---|
| INBOX-01 | Background results leave an inbox item; unread shown; acknowledged. | Engine and web tests. | built |
| INBOX-02 | Inbox items store `chatId` and `turnId`; their id derives from `runId`, so retries never duplicate. | Store test: two deliveries of one run → one item. | partial (run_id unique; chat/turn in summary text only) |
| INBOX-03 | Kinds: result, approval (batchable), failure with "why" and "fix it", catalog update, budget notice. | Web test per kind. | open |
| INBOX-04 | Delivery: web badge and stream, macOS notification, optional daily digest mail (to the user only). A failed notification never fails the run. | Test with a failing notifier. | partial |
| TRIG-07 | Schedule jitter (`triggers.jitter_minutes`). | Daemon test. | built (default 0) |
| TRIG-08 | Auto-pause an agent after N consecutive failed runs (default 3), with an inbox item. | Daemon test. | open |
| TRIG-09 | "After my other agent finishes" trigger. | Daemon test. | open |

## 12. Degradation ladder

The design (§8.3) and phase A differ. DEGRADE-02 aligns them.

| ID | Requirement | Acceptance | Status |
|---|---|---|---|
| DEGRADE-01 | Levels from model queue, memory, power and CPU limit; level 3 shortens chat context; level 4 sends Act to the background; `degrade.level` pins it. | Unit and chat tests. | built |
| DEGRADE-02 | The design's five steps, each with its own signal and revert: (1) model busy → defer EVAL and BATCH; (2) memory pressure → no judge or helper, refuse swaps; (3) battery or Low Power → defer heavy PERSONAL_BG and BUILD unless urgent, short context for background calls; (4) thermal → short chat context, Ask from memory and turn log without tools; (5) model unavailable → rules-only routing and Manage, Act queued until the model returns. Steps are independent flags, not one level. | Unit test per step; chaos test for (5). | open |
| DEGRADE-03 | Each active step is visible in a Machine card and can be overridden. | Web test. | open |

## 13. Team catalog (R3, phase B)

Details the `SHARE-01..03` placeholder in `specs/requirements.md` §6b.

| ID | Requirement | Acceptance | Status |
|---|---|---|---|
| SHARE-01 | `mushin publish <agent> --catalog <repo>` writes `agents/<name>/<version>.mushin`, a generated `PROMOTION.md` (what it does, sends, reads, writes, scripts, declared volume, asks of installers) and updates a signed index; the change goes through the team's code review. | Round trip into a temp git repo. | open |
| SHARE-02 | `mushin install <name>` from a catalog checkout (`catalogs/<team>/`): verify signature, report missing tools/models/paths, ask the installer for grants, run the agent's test, then turn the trigger on. Never copies grants or input values. | Install on a clean home; trigger off until the test passes. | open |
| SHARE-03 | Updates: a new catalog version is an inbox item with a Diff card (steps, schedule, recipients, scripts); installing retests. Pin, fork and retire. | Update test with a changed recipient. | open |
| SHARE-04 | A tampered bundle (digest or signature mismatch) is refused. | Test. | open |
| SHARE-05 | Promotion flags scale gates: declared volume over a threshold, or a shared watched folder installed by more than one teammate, proposes the team host. | Test with a shared watch path. | open |

## 14. Team host (R3 at scale, phase C)

Details the `HOST-01..02` placeholder. **No code that serves other machines before a security review.**

| ID | Requirement | Acceptance | Status |
|---|---|---|---|
| HOST-00 | Security review approved for the host design (SSH forwards, callers list, A2A token, host account). | Review record linked in ADR. | open |
| HOST-01 | Host packaging: `mushind` under a dedicated macOS account; installs agents from the catalog like any teammate; owner named in the catalog. | Install script test on a second account. | open |
| HOST-02 | Reach: A2A stays on 127.0.0.1 with token and Host check; teammates connect by SSH local port forward; each key allows only that port (`permitopen`, no shell); Mushin manages the tunnel. Nothing listens beyond loopback. | Test: no non-loopback listener; tunnel helper builds the right command. | open |
| HOST-03 | Callers allowlist per agent, by key; the host never acts as the caller. | A2A test. | open |
| HOST-04 | Remote waits: a calling step waits in `waiting{remote}` with a deadline; remote input-required is a wait, not a failure. | Engine test. | open |
| HOST-05 | BATCH class for fan-outs, below teammates' calls (PERSONAL_BG); per-agent concurrency (default 1); visible queue and ETA. | Load test: teammate p99 wait ≤ 60 s during a 250-item fan-out. | open |
| HOST-06 | Load profile: the owner declares runs per day, largest fan-out and a deadline; the host refuses an agent whose projected model-seconds exceed its budget. | Test. | open |
| HOST-07 | Owner inbox for approvals and failures; host health check; installed copies keep running when the host is down. | Test. | open |

## 15. Reliability (SLOs)

| ID | SLI | Target | Status |
|---|---|---|---|
| SLO-01 | Turn availability: turns ending in a final event, not a platform error | 99.5% / 30 d | open (not measured) |
| SLO-02 | Ask time to first token | p90 ≤ 2 s no tools · ≤ 12 s one tool | open (not measured) |
| SLO-03 | Interactive lease wait | p99 ≤ one call in flight (≤ 45 s) | partial |
| SLO-04 | Turn deadline: turns that end or hand off within the deadline | 100% | built (enforced) |
| SLO-05 | Background delivery: result in chat and inbox ≤ 1 min after the end | 99.9% | partial (chat on next view) |
| SLO-06 | Schedule fidelity: started within 5 min of slot or wake | 99% | built |
| SLO-07 | Crash resume at the next step | 100% | built (chaos suite) |
| SLO-08 | False sends | 0 (hard) | built (send-hold, confirmations) |

Each SLI is computed per machine from local telemetry and shown in `mushin stats`.

## 16. Evaluation

| ID | Requirement | Status |
|---|---|---|
| EVAL-12 | Router labelled set (ROUTE-04/05). | open |
| EVAL-13 | Reroute and budgets suite: Ask-needs-write cases; over-deadline turns hand off and report back. | partial (unit tests) |
| EVAL-14 | Recipe replay suite: record Act runs on bench fixtures, compile, replay on new golden inputs; compare with text-only builds. | open |
| EVAL-15 | Journeys: a simulated user asks, does, repeats and schedules; scores N2 and N4. | open |
| EVAL-16 | Injection suite covers Act turns and compiled agents (EFFECT-03). | partial |
| EVAL-17 | Latency suite on each hardware tier with a background run in progress (nightly, not in the commit gate). | open |
| EVAL-18 | Soak: a simulated heavy-user week on the reference Mac; §15 targets hold. | open |
| EVAL-19 | Team host load: 25 callers + 250-item fan-out (HOST-05). | open |
| EVAL-20 | Chaos: kill web mid-turn, sleep mid-turn, refuse a swap under memory pressure, stop the runner during a hand-off, host unreachable; no side effect repeats. | partial |

North-star metrics (computed locally; team numbers only as an opt-in count export): N1 weekly doers, N2 explore →
exploit conversion, N3 model-seconds per task first vs repeat, N4 time to first automation, N5 graduation rate,
N6 functional-agent rate on the benchmark (including builds from chat runs).
