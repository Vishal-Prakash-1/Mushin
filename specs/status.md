# Implementation status (2026-12-19)

**Nothing is implemented yet.** This repository holds the specs only (`README.md`, `specs/`). There is no code, no
tests, no eval suites and no baselines.

The specs were written alongside an earlier implementation that is not part of this repository. Where they describe
something as built, give measurements (spike timings, benchmark runs, eval metrics), or name code paths
(`mushin/...`, `evals/...`), read that as design input and evidence from that earlier work, not as the state of this
repo. The "Status" columns in `specs/system/requirements.md` and the checkboxes in `specs/system/tasks.md` carry the
same caveat.

## Status by area

| Area | IDs | State |
|---|---|---|
| Principles | PRIN-01..06 | not started |
| Evals and seed data | EVAL-01..11, DATA-01..05 | not started |
| Functional-agent benchmark (ADR-007) | BENCH-01..07 | not started |
| Inputs | IN-01..08 | not started |
| SOP | SOP-01..05 | not started |
| Tool mapping | TOOL-01..14 | not started |
| Compiler | COMP-01..05 | not started |
| Plan format (ADR-001, ADR-004) | IR-01..04 | not started |
| Memory | MEM-01..05 | not started |
| Multi-agent (ADR-005) | MAS-01..04 | not started |
| Runtime | RUN-01..09 | not started |
| Agents (ADR-006) | AGENT-01..08 | not started |
| Triggers | TRIG-01..09 | not started |
| Models (ADR-003) | MOD-01..07 | not started |
| Tools | TL-01..09 | not started |
| Safety and effects | SAFE-01..06, EFFECT-01..07 | not started |
| Outcome verification | VERIFY-01..09 | not started |
| Telemetry | TEL-01..09 | not started |
| Interfaces | UI-01..04 | not started |
| Personal to team (ADR-008) | CHAT-01..05, SCHED-01..07, INBOX-01..04, GRAD-01..09, GRANT-01..03 | not started |
| Four rungs, routing, turn budgets (ADR-009) | RUNG-01..02, ROUTE-01..06, TURN-01..05, IDS-01, CTX-01..03, GW-01..05, DEGRADE-01..03 | not started |
| Team catalog and team host | SHARE-01..05, HOST-00..07 | not started |
| Tech | TECH-01..03 | not started |

## v1 exit criteria

1. All v1 gates pass: **no** (no gates exist).
2. Seed-set baselines are recorded: **no**.
3. S1 to S3 run live for 7 days: **no**.
4. Zero paid calls in the default configuration: **no** (not yet verifiable).

## Suggested first steps

1. Decide how much of the earlier implementation's design to carry over as is, and mark any spec changes.
2. Scaffold the `mushin` package (TECH-01) and the eval harness with the pre-commit gate (EVAL-01, EVAL-06, EVAL-07),
   since evals are built before the modules they gate.
3. Build the IR schema and validator (IR-01..04, ADR-001) and the tool choke point (`tools.invoke`, TOOL-05).
