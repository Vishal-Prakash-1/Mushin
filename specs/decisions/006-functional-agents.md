# ADR 006: Functional agents — the agent is the unit, and a build ends in a working, triggered agent

- **Status:** Accepted (2026-10-25)
- **Requirements:** AGENT-01..08 (new, `specs/requirements.md` §6a), PRIN-05/06, SAFE-03/06, TRIG-01/03/06, VERIFY-01
- **Related:** ADR-001 (plan IR: Serverless Workflow 1.0.3 + the mushin overlay)

## Context

Today a build ends at "Saved. Say 'run it now' to try it." What the user said once is scattered: the plan and
SOP live in `automations/<name>/` (a git repo), the inputs they gave in `state/inputs/`, the send permission and
the paused flag in `state/standing/`, schedule bookkeeping in `state/triggers.db`. A scheduled automation can be
saved with an input nobody filled in (e.g. `user_email`, marked optional), so its first scheduled run fails at the
email step. Nothing proves the agent works before its schedule starts.

The hosted platform this is modeled on reached the same conclusions from real build sessions (its builder,
quick-test and trigger skills): build first and state assumptions instead of asking; default a recipient to the
user's own address; prove the agent with one proof-of-life run right after every build and update, with every
send redirected to the user; wire the trigger the request asked for with no second accept; never switch a trigger
on while something blocks the agent; give every input a default because a scheduled run supplies none.

## Decision

### 1. The agent is the unit

An **agent** is one folder, `MUSHIN_HOME/automations/<name>/` (git-versioned, as today), holding everything the
user decided about it. A new file, `agent.yaml`, is its definition:

```yaml
apiVersion: mushin.dev/agent/v1
kind: Agent
name: weekly-agentic-ai-evals-digest
title: Weekly Agentic AI Evals Digest
description: Researches new agentic-AI evaluation papers and emails a digest.
trigger:                       # what starts it on its own; absent = only when asked
  schedule: {cron: "0 9 * * 1", timezone: America/New_York}
  # or watch: {path: ~/Drop, glob: "*.csv"}
enabled: true                  # the user's on/off switch (pause/resume)
inputs:
  recipient:
    description: Where the digest is emailed
    default: ${me.email}       # resolved on this machine from the profile
    value: null                # the user's own choice, if they gave one
permissions:                   # what the agent may do without asking (granted once, to the agent)
  send_to: []                  # addresses beyond the user's own (the user's own never need granting)
  steps: []                    # plan steps the user approved, e.g. a delete outside the workspace
models: {default: ollama/qwen3-coder:30b}
requires: {tools: [web.search, mail.send], apps: [Mail], models: [ollama/qwen3-coder:30b]}
```

The plan (`plan.yaml`, ADR-001), SOP (`sop.md`, `sop.json`), and frozen scripts (`scripts/`) sit next to it. The
JSON Schema is `mushin/agent/schema/agent-v1.json`; `mushin agent validate` checks it.

What stays outside the folder is this machine's record, never part of the definition: runs (`mushin.db`), traces
(`telemetry.db`), and schedule bookkeeping (`state/triggers.db`). The live state the UI shows — *live*, *paused*,
*held* (a blocker or a failing test keeps the trigger off), *draft* — is derived from `enabled`, the trigger, and
the last test of the current version.

`state/inputs/` and `state/standing/` are migrated into `agent.yaml` on first load and then retired.

### 2. Who "me" is

`MUSHIN_HOME/profile.yaml` holds the user: `email` (one or more addresses) and `name`. It is detected, not asked:
the `me.email` lever, else the Mail app's accounts, else `git config user.email`. Only if all of these are empty,
and an agent needs it, does mushin ask — once, for every agent, not per agent.

`${me.email}` and `${me.name}` may appear as input defaults. They resolve at run time on the machine that runs the
agent, so an exported agent emails whoever imports it.

### 3. Inputs never block a recurring run

- Every input gets a default at build time. A recipient-like input (an input a send step uses as `to`/`cc`/`bcc`,
  or named like one) defaults to `${me.email}`; an address the user named in the request becomes the default
  instead. Relative values the request implies ("the past 7 days") are written as defaults, not asked.
- An input that still has no possible default is the one thing mushin asks — at build time, once, with a suggested
  value when the chat holds one. That is the "cannot continue" case of PRIN-06.
- The user can set any input later ("send it to team@example.com", the agent page, `mushin agent set`). Their
  value wins over the default; explicit run inputs win over both.
- Resolution order at run time: run inputs > `inputs.<x>.value` > `inputs.<x>.default`.

### 4. Permissions belong to the agent

- **Sending to the user's own address never needs approval**, for any agent (the platform treats "redirected to the
  user" as side-effect safe). The guard allows a `mail.send` whose every recipient is one of `me.email`.
- **An address the user gave the agent** — as an input value, or named in the request — is consent: it is added
  to `permissions.send_to`. The guard allows a send whose every recipient is the user's or in `send_to`.
- **Anything else risky** (a send to an address nobody gave, a delete outside the workspace, spending money,
  credentials) pauses the run for approval as today (SAFE-03). Approving it grants the permission **to the agent**:
  the recipient goes into `send_to`, or the step into `steps`. The approval prompt says so. There is no separate
  per-address command; permissions are listed and revoked on the agent (agent page, `mushin agent revoke`).
- The guard still checks every call (SAFE-02): a permission covers the recipients or the step it names, nothing
  more, and an unreadable recipient never matches.

This replaces `/sends`, the "always" reply and `mushin sends` (added in a6ad44c; never released beyond it).

### 5. A build ends in a test run, and a passing test turns the trigger on

After every build and every update (each new version):

1. **Save** (PRIN-06: no "Save it?").
2. **Test run**, automatically and right away, with the resolved defaults — a real run, not the simulated dry run
   (VERIFY-04 keeps running at build time as today). Every recipient input is pointed at the user for the test
   (`trigger: test`), even when its default is someone else, so a test never reaches other people. Approvals the
   test hits are asked then, while the user is present; approving grants the permission to the agent (§4).
3. **Outcome** (VERIFY-01): `succeeded`, or `completed_unverified` (ran clean, outcome not confirmable, said so).
   A `failed`/`failed_check` run gets the existing repair (verify-repair / replan) and one more test run.
4. **Trigger:** a passing test turns the trigger on (no second accept — the request already asked for it). A
   failing test, or a blocker the user must clear, holds it off; the reply says in one line what holds it and that
   it turns on by itself after the next passing run.
5. **Report**, in one message: what the test produced (e.g. "12 papers, emailed to you"), and the live state
   ("Runs every Monday 9:00; next run Mon Oct 26. Emails you@example.com."). Options offered as plain alternatives:
   change the recipient, change the time, pause.

One test per version: a later update gets its own test. The agent's state is derived from its runs — **live** once
any run has passed and no test has failed since, **held** while its latest test failed, **draft** before anything
has run, **paused** when the user switched it off, **manual** without a trigger. Only a live agent's trigger fires. A
failed *scheduled* run doesn't stop the schedule (it raises an issue and a notification, as today); only a failing
test does, and the next passing run — test, manual, or chat — turns it back on. `mushin build` tests too
(`--no-test` skips it, leaving the agent a draft).

### 6. The agent page

The web app lists **Agents** (title, live/paused/held/draft, next run) above Chats. An agent's page shows its
schedule with a pause/resume switch, its inputs (value or default), its permissions with revoke, its versions,
and its runs (time, what started it, status, link to the trace), plus the chats that built or changed it.

### 7. Portable agents

`mushin export <agent> [-o file]` writes a `.mushin` bundle (tar.gz): `agent.yaml`, `plan.yaml`/`plan.json`,
`sop.*`, `scripts/`, `toolset.json`, `source.md`. It never carries runs, traces, secrets, or the user's own input
values (`value` fields are dropped unless `--with-values`); defaults like `${me.email}` travel as written.

`mushin import <file>` validates `agent.yaml` and `plan.yaml` against their schemas, checks `requires` on this
machine (tools in the registry, models pulled, apps present, absolute paths outside the user's home), reports
what's missing in one line each, then runs the §5 test here. The trigger turns on only after that test passes on
this machine — an agent is functional where it has been shown to work.

## Consequences

- The default flow asks nothing in the common case: describe → (one unknown value, only if any) → a tested agent
  whose schedule is on. That is the platform's "functional agent" bar.
- A test run spends real time (web search, a local model) right after a build. The chat shows progress while it
  runs; the reply carries the outcome.
- Approvals become rarer and more meaningful: they appear for something new, once, and then belong to the agent.
- `state/inputs` and `state/standing` go away after migration; CLI `mushin sends` is removed in favour of
  `mushin agent`.

## Rollout

1. Profile + input defaults + agent permissions (replaces SAFE-06 "always"/`/sends`).
2. `agent.yaml` + schema + migration; daemon and engine read it.
3. Test-after-build and trigger enablement; held/live state.
4. Agents and agent page in the web app.
5. Export/import with the requirements check.

Each step ships with tests and passes the pre-commit and merge gates before it is pushed.
