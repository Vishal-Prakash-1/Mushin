# ADR 004: Conditionals in plans

- **Status:** Accepted (2026-10-06)
- **Requirements:** IR-01 (branch node), IR-02, COMP-03

## Context

IR-01 needs a branch node. The planner is a 7–30B local model working under a JSON schema (COMP-03), so the form it
emits must be flat, local to one step, and hard to get structurally wrong. Serverless Workflow 1.0.3 has two ways to
branch: a `switch` task (cases with `when` plus a `then` flow directive that jumps to a named task), and an `if`
runtime expression on every task (`taskBase.if`).

## Decision

1. **PlanSpec:** each step may have an optional `when: "${ <condition> }"`. If it is false, the step is skipped and
   its output is `null`. There is no `kind: "branch"` and no else-block. For "otherwise", the planner adds a step
   with the opposite condition.
2. **Lowering:** `when` becomes the task's SW `if`, which is schema-valid on every task type. A guarded risky step's
   approval task gets the same `if`. Inside a `foreach`, the guard goes on the inner task, so it is evaluated per
   item and can test `$item`. `switch` is not emitted. Its `then` goto makes non-linear graphs, which are harder to
   diff and harder for small models to emit.
3. **Expression language** (`mushin/ir/expr.py`, shared by the compiler checks and the runtime). It is a
   jq-flavoured subset with a hand-written tokenizer, parser and tree evaluator, and never uses `eval()`:
   - references `.inputs.X`, `.steps.ID…` and `$var…`
   - literals
   - `== != < <= > >=`, `and`, `or`, `not`, and parentheses
   - the functions `length`, `empty`, `contains`, `startswith`, `endswith`, `lower` and `upper`
   - jq-style pipes, e.g. `.steps.mail | length > 0`

   Ordering comparisons need two numbers or two strings; anything else is an error. **Truthiness is Python-like**:
   null, false, 0, "" and empty lists or objects are false. This differs from jq, where only null and false are
   false, but it matches what "if there are emails" means.
4. **Checks** (`check_refs`):
   - the condition must parse, and its references must be earlier steps, declared inputs, or a variable in scope
   - `when` must be exactly one `${ }` (not `"${ .a } == 1"`). A bare condition is wrapped automatically.
   - `foreach` must be a reference to a list, never a condition ("never use foreach as an if").

   Problems go back to the planner in its repair round.

## Consequences

- Plans stay linear lists, diffs stay one line per guard, and the PlanSpec schema gains a single optional string.
- Multi-way branches become several guarded steps. That is slightly more verbose, but each is independently checkable.
- Plans keep running unchanged on other SW runtimes only up to expression dialect: our functions are jq-compatible
  in pipe form (`length`, `contains`, `startswith`), but the truthiness rule and `empty()` are mushin-specific.
