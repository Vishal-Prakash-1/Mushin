# Mushin

*無心, "no-mind": acting without deliberation.*

Mushin is a local-first agent-building harness. It takes a task described as a text or document SOP, compiles it into a
standard plan (CNCF Serverless Workflow plus a Mushin overlay), tests it against eval gates, and runs it unattended in the
background on local models. Work grows from a chat answer to a one-off action, a recipe, a personal agent and a
team-shared agent, all on machines the user controls. Paid models are an opt-in, capped escalation for builds only.

## Specs

| Doc | What it covers |
|---|---|
| [`specs/requirements.md`](specs/requirements.md) | Problem, v1 thesis, requirements with IDs and acceptance tests |
| [`specs/design.md`](specs/design.md) | Architecture, module contracts, plan IR, tool layer, eval harness |
| [`specs/callflows.md`](specs/callflows.md) | How a request moves through the code |
| [`specs/status.md`](specs/status.md) | Implementation status per requirement area |
| [`specs/system/`](specs/system/) | Personal-to-team system: requirements, design, task list |

## Decision records

| ADR | Decision |
|---|---|
| [001](specs/decisions/001-plan-ir-standard.md) | Plan IR standard |
| [002](specs/decisions/002-claude-code-on-local-models.md) | Claude Code CLI on local models |
| [003](specs/decisions/003-default-local-models.md) | Default local models |
| [004](specs/decisions/004-conditionals.md) | Conditionals in plans |
| [005](specs/decisions/005-agent-transport.md) | Inter-agent transport (A2A vs MCP) |
| [006](specs/decisions/006-functional-agents.md) | Functional agents: the agent is the unit |
| [007](specs/decisions/007-local-benchmark.md) | A local benchmark for functional agents |
| [008](specs/decisions/008-personal-to-team.md) | From personal assistance to team agents |
| [009](specs/decisions/009-four-rungs-turn-budgets.md) | Four rungs, rules-first routing, turn budgets |
