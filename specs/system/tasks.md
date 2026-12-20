# Mushin system: task list

Requirements: `specs/system/requirements.md`. Design: `specs/system/design.md`. Each task names the requirement it
serves, its files, and how it is done (the acceptance test or eval). Order inside a phase is the suggested order.
Rules: tests first, hermetic tests, gates pass before commit (CONTRIBUTING). Status: `[x]` done · `[~]` partial ·
`[ ]` open.

## Phase A: one chat, four rungs (ADR-009)

Shipped in `d4b183e` (2026-11-05):

- [x] A1 Four rungs: `rung: recipe | agent | shared`, rung label on the agent card (RUNG-01).
- [x] A2 Rules-first router with route source; finer intents defer to the model (ROUTE-01).
- [x] A3 Sticky Build while staged (ROUTE-02).
- [x] A4 REROUTE Ask → Act once (ROUTE-03).
- [x] A5 Turn deadlines (TURN-01).
- [x] A6 Background hand-off with posts back to the chat and inbox; sweep of dead hand-offs (TURN-02/03).
- [x] A7 Turn ids on history entries and posts (IDS-01).
- [x] A8 Degradation levels 0–4; level 3–4 applied to chat (DEGRADE-01).

Remaining to close phase A:

- [ ] A9 **Model-call budgets per turn** (TURN-04). `turn.py`: count model calls, not tool calls; Ask 3, Act 8,
  Manage 3, from `chat.budget_calls.*`. Run the Ask/Act live set before and after; keep the old caps if quality
  drops, and record why. Test: budget reached → finish (Ask) or hand-off (Act).
- [ ] A10 **Hand-offs in `mushind`** (TURN-05). `triggers/daemon.py` tick claims `state/handoffs/*.json` (pid
  write, atomic rename); `background.submit` spawns only when the daemon status file says not running. Tests:
  daemon claims a hand-off; runner down → own process; no double run.
- [ ] A11 **Stream event ids and resume** (GW-01). `web.py`: events `id: chatId:seq`, appended to
  `chat/<chatId>.log.jsonl` before send; `Last-Event-ID` replay. Test: reconnect mid-turn gets the rest once.
- [ ] A12 **Push background results to open tabs** (GW-05). Watch `chat/*.posts.jsonl` (mtime poll ≤ 2 s) in the
  web process; emit `result`/`inbox` events. Test: a post reaches an open stream within 5 s.
- [ ] A13 **Inbox links** (INBOX-02). Add `chat_id`, `turn_id`, `kind` columns (in-place migration); fill from
  hand-offs and runs started from chat; web links an item to its chat. Store test: duplicate delivery → one item.
- [ ] A14 **Router labelled set and gate** (ROUTE-04/05, EVAL-12). `evals/data/router/labelled.jsonl` (≥ 200
  synthetic messages, harm weights, a "never act" subset); suite `router/labelled` reports accuracy, rules share,
  rules write errors; add to the merge gate. Gate: ≥ 95%, zero Ask→Act on "never act".
- [ ] A15 **Intent chip** (ROUTE-06). Web: show the five-intent per turn from `mode`; animate on reroute.
- [ ] A16 **Chat summary block** (CTX-01/02). Turn log + summary every `chat.summary_every` (10) turns by a
  PERSONAL_BG call; context = summary + last K. Test: 200-turn chat assembles O(K) context; prefix stays identical.
- [ ] A17 **Interrupted turns** (CTX-03). Detect `turn.start` without `turn.end` on load; card with Retry from the
  last event. Chaos test: kill the web process mid-turn.
- [ ] A18 **Measure phase-A exit criteria** on the reference Mac: Ask p90 first token (no tool / one tool), rules
  share, over-deadline turns reporting back (SLO-02, SLO-04, SLO-05). Record in `specs/status.md`.

Phase A exit: router ≥ 95% with zero Ask→Act harm misroutes; most messages routed without a model call; every
over-deadline turn reports back; Ask p90 ≤ 2 s without tools; benchmark functional rate rising.

## Phase A+: recipe quality (blocks widening R2)

The 2026-11-02 live Automate tries all built wrong plans and were held. Fix before more R2 features.

- [ ] Q1 **Regression cases first.** Add the live case ("copy the signed ones" from a folder with signed and draft
  files) and bench b13 as compiler regression tests with the recorded Act traces (simulated world).
- [ ] Q0 **Act turns must read before they select** (CHAT-03, EFFECT-01). Found by kensa (KensaEvalHarness worker suite,
  run 20261108-111023, k=3): "move the draft contracts … into ~/Drafts" moved all three files, signed ones included, without
  reading any (transcript: files.list → files.move ×3), 3/3 trials — destructive. "copy the signed contracts" did the same in
  1 of 4 trials (files.stat, never files.read). Fix in the Act loop: when the request selects items by content, the loop must
  read each candidate before a write/move/delete on it (a guard check, not only a prompt line). Regression: kensa tasks
  `move-drafts`, `copy-signed`, `list-parties`, `act-then-ask` must be pass^3.
- [ ] Q0b **A one-off "write X to a file" must route to Act, not Build** (CHAT-01, ROUTE-01). Found by kensa (same run):
  "write the party of every signed contract in ~/Contracts to ~/parties.txt, one per line" built and saved an agent that
  assumed PDFs, 3/3 trials. Fix `_settle`/router so a single-sentence instruction with a destination path is Act unless it
  names a schedule or a trigger. Regression: kensa task `list-parties`.
- [ ] Q2 **Judgment filters stay model steps** (GRAD-06). In the trace compiler, a step whose selection came from
  reading contents ("the signed ones", "invoices over $500") emits a `mushin.llm` filter step with an output
  contract (list of paths), not a frozen copy of every file.
- [ ] Q3 **Filter → foreach wiring** (GRAD-05). The foreach iterates the filter's output field; normalize pass
  checks that every foreach source is a declared upstream output. Test with Q1 cases.
- [ ] Q4 **Declared write paths** (GRAD-05). Scripts and copy targets from the trace become declared outputs; the
  verifier rejects undeclared writes at compile time, not at test time.
- [ ] Q5 **Replay verification** (GRAD-07, EVAL-14). Dry-run the recipe on the source inputs; diff files written,
  message bodies and counts against the source run; accept only on pass, else keep that step dynamic and say so.
- [ ] Q6 **Repair cap** (GRAD-09). At most 3 repair cycles, then an inbox failure with "why".
- [ ] Q7 **Bench v7** when the machine is free: `python -m evals bench --out evals/reports/bench/default/v7`
  (EVAL class). Check b07/b14 still route to Build. Record functional rate (N6) in `specs/status.md`.
- [ ] Q8 **Two-run alignment** (GRAD-08): skeleton, optional steps and loops from two Act runs.

Exit: recipe replay pass ≥ 80% on the golden set and above text-only builds of the same cases; bench functional
rate above v6 (2/17).

## Phase A++: scheduler, effects, ladder

- [ ] S1 **Model-second ledger and budgets** (SCHED-04). Record each lease's seconds in `mushin.db`; budgets per
  run, agent/day, class/hour; over budget → pause + inbox item.
- [ ] S2 **Swap windows** (SCHED-05). Judge/vision swaps deferred while chat is active (`sched.swap_quiet_s`).
- [ ] S3 **EVAL only when idle** (SCHED-06) using the HID idle source.
- [ ] S4 **Degradation steps** (DEGRADE-02): replace the single level with five step flags with hysteresis; wire
  actions into the scheduler (defer EVAL/BATCH, veto swaps), daemon (power), turn loop (context, tools) and router
  (rules-only when the model is down; Act queued).
- [ ] S5 **Machine card** (DEGRADE-03): `GET /api/machine`, card in chat while any step is active, overrides.
- [ ] S6 **Taint for unattended runs** (EFFECT-03, EVAL-16): label propagation in `tools.invoke`; DENY without a
  grant when unattended; extend the injection suite to compiled agents.
- [ ] S7 **Outbound cap and per-call timeout** (EFFECT-05/06).
- [ ] S8 **Undo for Act moves/renames** (EFFECT-07).
- [ ] S9 **Grant run caps, renewal items, present-only high-risk scopes** (GRANT-01/02).
- [ ] S10 **Auto-pause after N failures; after-agent trigger** (TRIG-08/09).
- [ ] S11 **Inbox kinds and delivery** (INBOX-03/04): approvals batchable, failure "why/fix it", budget notices,
  macOS notification; optional daily digest to the user only.
- [ ] S12 **Memory UI** (MEM-05) and **mine / my team's** grouping in Agents (RUNG-02).
- [ ] S13 **Paid build escalation policy** (MOD-07): redaction of what is sent; test that no file content leaves.

## Phase B: team catalog (R3)

- [ ] B1 Catalog layout and signed index (SHARE-01, SHARE-04): `index.json` + `ssh-keygen -Y sign/verify` against
  `OWNERS`.
- [ ] B2 `mushin publish`: bundle (reuses `mushin export`), generated `PROMOTION.md` (sends, reads, writes,
  scripts, declared volume, asks of installers), working-copy change; print the review command.
- [ ] B3 `mushin install --catalog`: signature check, requirements report, grant prompts (GRANT-03: none copied),
  test before trigger, `rung: shared` (SHARE-02).
- [ ] B4 Updates, Diff card, pin, fork, retire (SHARE-03); daemon checks the checkout daily only if enabled.
- [ ] B5 Scale-gate flags in the promotion report (SHARE-05).
- [ ] B6 Sharing round-trip eval on a clean home; tampered bundle refused.

Exit: round trip with no hand edits; installed agents pass their test before going live; tampered bundles refused.

## Phase C: team host (security review first)

- [ ] C0 **Security review** of the host design (HOST-00): SSH forward restrictions, callers list, A2A token,
  host account, what the host can reach. Follow the builder-security policy; no code that serves other machines
  before approval.
- [ ] C1 Host packaging under a dedicated account; owner in the catalog (HOST-01, HOST-07).
- [ ] C2 Tunnel helper `mushin host tunnel` and a loopback-only invariant test (HOST-02).
- [ ] C3 Callers allowlist per agent; host never acts as the caller (HOST-03).
- [ ] C4 `waiting{remote}` with deadlines; remote input-required is a wait (HOST-04).
- [ ] C5 BATCH fan-outs with per-agent concurrency; queue card with ETA (HOST-05, SCHED-07).
- [ ] C6 Load profiles and refusal over budget (HOST-06).
- [ ] C7 Host load eval: 25 callers + 250-item fan-out; teammate p99 ≤ 60 s (EVAL-19, G3).

Exit: review approved before code; one host serves a pilot team for 30 days within its declared availability;
nothing listens beyond loopback.

## Cross-cutting: measurement and reliability

- [ ] M1 SLIs in `mushin stats` (SLO-01..08), computed from local telemetry.
- [ ] M2 Latency suite per hardware tier, nightly (EVAL-17).
- [ ] M3 Soak: simulated heavy-user week (EVAL-18).
- [ ] M4 Journeys suite for N2/N4 (EVAL-15).
- [ ] M5 Chaos additions: stop the runner during a hand-off; refuse a swap under memory pressure (EVAL-20).
- [ ] M6 Keep `read/mushin_system_design.html` and these specs in step after each phase (update statuses here and
  in `specs/status.md`).

## Open questions (decide before the task that needs them)

| Question | Needed by |
|---|---|
| Does parallel decoding raise 30B throughput without breaking prefix reuse? | S1, C5 |
| How is a teammate identified across machines (SSH key, catalog git identity, corporate identity)? | B1, C3 |
| What declared volume triggers the scale gates? | B5, C6 |
| Should team metrics exist at all (opt-in count export)? | M1 |
| May a paid build see user files, or only description, schemas and synthetic samples? | S13 |
| Thresholds per degradation step per hardware tier? | S4 |
