# ADR 009: Four rungs, rules-first routing, turn budgets with background hand-off, a degradation ladder

- **Status:** Accepted (2026-11-05). Phase A implemented; phases B (team catalog) and C (team host) specified only.
- **Requirements:** RUNG-01, ROUTE-01..03, TURN-01..03, IDS-01, DEGRADE-01 (`specs/requirements.md` §6c).
- **Supersedes:** the six-rung ladder of ADR-008 §1. Everything else in ADR-008 stands.
- **Related:** ADR-005 (A2A), ADR-006 (functional agents), ADR-008 (personal to team). Full system design with
  sizing: `handoff/design/mushin_system_design.html` in the notes repo (not part of this package).

## Context

The hosted design this project mirrors was revised into a system design with four rungs, a router that decides
most messages without a model call, per-intent turn budgets whose overflow becomes a background run that reports
back to the conversation, and an automatic degradation ladder per cell. On one Mac these matter more, not less:

- A router model call costs 1–8 s locally (median real call 8.2 s on the reference Mac); a rule costs < 1 ms.
- A chat that waits for a long Act turn is a chat the user can't use; there is no second worker to take the next
  message.
- One machine is one cell. When the model queue, memory, power or heat are under pressure, the person at the keyboard
  should still get answers, in a predictable order of what is given up.

## Decision

1. **Four rungs (RUNG-01).** R0 Ask, R1 Do, R2 My agent, R3 Shared agent. R2 has two modes: a *recipe* (compiled from
   chat runs, `rung: recipe`) or *built* from a description (`rung: agent`). R3 is an agent installed from a team
   catalog (`rung: shared`). Scale is a set of gates on a shared agent (declared volume moves it to a team host),
   not a rung. Users see two kinds of saved work: mine and my team's.
2. **Rules first (ROUTE-01).** Slash commands, then confident rules (plain questions, memory, inbox, help, smalltalk,
   "do that every …", "make it an agent"), then the model, then all rules if the model is down. A rule for a finer
   intent ("why…", "run it", status) defers to the model, which reads the chat's context. Open questions and yes/no
   prompts always take the model path. The route source is recorded on the turn's span.
3. **Sticky Build (ROUTE-02).** With a build in progress, a statement the model calls Ask or smalltalk is a change to
   the build; a question stays Ask.
4. **REROUTE (ROUTE-03).** An Ask turn may answer `{"action": "reroute"}` when the user wants something done. The
   chat reruns the message once as Act, with no error shown. The Ask run records the reroute.
5. **Turn budgets (TURN-01).** Tool calls per turn: Ask 8, Act 12. Deadlines: Ask 60 s, Act 120 s
   (`chat.deadline_s.{ask,act}`). Past it, Ask finishes with what it has; Act hands off.
6. **Background hand-off (TURN-02/03).** A hand-off is the Act turn's state (the same `Pending` a confirmation uses)
   written to `state/handoffs/<run_id>.json` and continued by a detached process in class PERSONAL_BG, with no
   deadline. "…and tell me when it's done" or "…in the background" hands off at once. The result returns to the
   same chat as an append-only post (`chat/<chat>.posts.jsonl`, merged between turns) and to the inbox, linked by
   chat, turn and run. A send that needs a yes waits; the post carries the confirmation and the chat's "yes"
   resumes it. A hand-off whose process ended is reported as failed at the next app start (sweep).
   *Deviation from the system design:* the hand-off runs in its own process, not in `mushind`, so it works when the
   runner is not installed. The daemon may adopt hand-offs later.
7. **IDs (IDS-01).** `turnId` = the message number in a chat, stored on user and reply entries; posts carry
   `chat`, `turn`, `run`.
8. **Degradation ladder (DEGRADE-01).** Levels 0–4 from the model queue, memory pressure, power and CPU speed limit:
   1 defer evals and batch · 2 no judge model · 3 short context and half the Ask tool calls · 4 Act goes straight to
   the background. `degrade.level` pins a level. *Phase A applies levels 3–4 to chat turns;* levels 1–2 are
   computed and reported but not yet enforced in the runner and verifier.

## Consequences

- Most plain questions skip the router model call, so Ask starts ~1–8 s sooner on the reference Mac.
- A long Act no longer holds the chat. The result arrives in the chat and the inbox.
- Tests script one model call fewer for rule-routed messages.
- New files only (`state/handoffs/`, `chat/*.posts.jsonl`); `rung` gains `shared`. No migration.
- Not solved: plan quality for recipes (ADR-008's open issue) still limits R2.
