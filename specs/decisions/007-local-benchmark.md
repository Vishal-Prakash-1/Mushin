# ADR 007: A local benchmark for functional agents

- **Status:** Accepted (2026-10-26)
- **Requirements:** BENCH-01..07 (new, `specs/requirements.md` §3), EVAL-04/05/07, AGENT-05, PRIN-06
- **Related:** ADR-006 (functional agents)

## Context

The bar from ADR-006 is a *functional* agent: built from what the user said, asking only what it can't know, run
end to end, correct output for its default test inputs, trigger on. The existing suites score pieces (plan
validity, a one-shot build and replayed runs, end state in the simulated world). Nothing drives the real chat
build the way a user does, then checks the agent's output against what the SOP asked for, across a set of
realistic SOPs — the measure the hosted platform this is modeled on uses (a simulated-user build session, then a
checklist judged against the SOP; "functional" = built and its run succeeded; FACSR = checklist-passing agents /
attempts).

The target task mix is the platform's representative SOPs: web lookups and validation, extraction and
classification with an LLM, ticket triage, table questions, document parsing, scheduled digests and alerts.
About half need only the public web, an LLM, files or mail; the rest need systems a laptop doesn't have
(ticketing, data warehouses, internal sites). Those SOPs and their logs are not ours to commit (CONTRIBUTING 7).

## Decision

### Cases: representative-set style, rewritten generically

`evals/suites/bench/cases/*.yaml`, one per SOP, written in the shape of the platform's representative set but with
generic names and synthetic data. Each case has:

- `sop`: the text a user would paste, as they would write it.
- `category`, `complexity` (low | medium | high): for slicing the report.
- `needs`: infra keys (below); a case runs only when every need has a `READY` entry.
- `user`: what the simulated user knows (`facts`) and how many questions they tolerate (`patience`, default 2).
- `world`: the simulated Mac — files, mail, web pages, search results (`searches`), notes. Systems a laptop
  lacks are simulated here: a ticket queue is a folder of JSON tickets, a warehouse is a CSV or SQLite file.
- `inputs`: the golden test inputs for the output check.
- `checklist`: what a correct run produces. Deterministic items first (`file_exists`, `file_contains`,
  `json_keys`, `mail_to_me`, `mail_contains`, `note_contains`, `notified`); `judge` items for what only reading can
  decide, scored by the local judge.
- `expect.trigger`: the trigger the request implies (none / cron / file_watch).

### Infra defaults: one file, the platform harness's shape

`evals/suites/bench/infra.json` is keyed by need (`web`, `llm`, `mail`, `notes`, `files`, `pdf`, `tickets`,
`table`, `calendar`) with `_status: READY | MISSING` and known-good values (a scratch folder, sample-file
fixtures, a public echo endpoint), all public or synthetic. A gitignored `MUSHIN_HOME/infra.local.json` overrides
it per machine. The same file is the source for test-run stand-ins later (ADR-006 §5), so a build can test with
a sample instead of asking.

### Mode A: build the way a user does

Each case gets a fresh `MUSHIN_HOME` and its world. The simulated user sends the `sop` to a real `ChatSession`
(live local models), then answers Mushin until the agent is saved and tested:

- a question that names one of `facts` gets that fact; any other question gets "you decide" (and counts as
  a question Mushin didn't need to ask, PRIN-06);
- an approval gets "yes" (counted);
- more questions than `patience` → **abandoned**.

Recorded: built, questions asked, unnecessary questions, approvals, turns, build seconds, test status, state
(live / held / manual / draft), trigger correct.

### Mode B: is the output right?

The agent is run once more on the case's golden `inputs` in the world. The checklist is evaluated on the world's
end state and the run's outputs: deterministic items by code, judge items by the local judge (`evals.judge_model`,
default qwen3:14b) against the SOP, the inputs and the produced artifacts. Pass rate ≥ 0.8 = **PASS**,
≥ 0.6 = **MARGINAL**, else **FAIL** (the platform harness's thresholds). Judge-only cases count toward PASS only
once the judge is calibrated against labels (EVAL-05); until then the report shows them separately.

### Funnel, defects, report

Funnel per case: started → built → tested (test passed) → live (when a trigger is expected) → **functional**
(Mode B PASS). Headline: functional rate (local FACSR) and its funnel.

Defect attribution, first match: `abandoned`, `not_built`, `plan_issues`, `asked_too_much` (any unnecessary
question), `test_failed` (+ the failing step's tool), `trigger_wrong`, `not_live`, `checklist_fail`,
`marginal`, `none`.

`python -m evals run bench --system <name>` runs it (systems are lever sets: the default model, smaller models).
Every run writes `evals/reports/bench/<system>/<timestamp>/`: `results.jsonl` (one line per case: funnel,
metrics, checklist with evidence, defect, timings), `summary.json`, and `report.md` (funnel, by category and
complexity, defects, slowest steps). `python -m evals bench-compare A B` diffs two runs case by case; a blind
pairwise judge (the platform harness's A/B judging) is a follow-up.

### Nothing real is touched (BENCH-07)

A bench run cannot change anything outside its own temp folder:

- **Own home:** each case gets a fresh temp `MUSHIN_HOME`; the user's `~/.mushin`, agents, profile and the
  background runner are never read or written (the runner only watches the real home).
- **Simulated world:** files resolve into the world's home (an absolute path elsewhere is refused, `WorldEscape`);
  mail is captured in the world (nothing is sent; every address in the cases is `@example.com`, and "me" is the
  placeholder `me@example.com`); web pages and search results come from the case fixture (an unknown URL is a 404,
  the network is never used); notes and notifications are in-process.
- **Only world-safe tools:** files, web, mail, notes, notify, code, and a simulated agent. No shell, browser,
  real apps or Claude Code process; extra adapters from levers are dropped, and the harness refuses to start if
  any other adapter is loaded.
- **Scripts sandboxed:** sandbox mode is on, so generated code runs under `sandbox-exec` with no network and can
  write only the simulated home and the run's workspace (world mode alone only redirects HOME).
- **Ticket queues, warehouses, registries** are files and fixture pages in the world — no real ticket system,
  database or account is ever called. Approvals the simulated user grants act only on the world.
- Tests (`tests/evals/test_bench.py`) prove the fences: a script writing outside the world fails, a real path is
  refused, web and search are served by the world, and an extra shell adapter is dropped.

### Where it runs

Not in the pre-commit or merge gates: it drives live local models for minutes per case. It is a nightly entry and
an on-demand command. Its own code is tested in pytest with scripted models on one case. Baselines are stored per
system in `evals/baselines/bench.json` once one is accepted.

## Consequences

- A number that tracks the product goal: how often "describe it" ends in an agent that works.
- Each change to the build flow can be A/B'd on the same cases.
- Simulated systems make the hard half of the set runnable, at the cost of realism; the live web stays out
  of the baseline so it is reproducible (a `live` tier is a follow-up).
