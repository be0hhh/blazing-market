# Workflow, permissions and plans

## Authority

Apply explicit project policy within user and host permissions. These
defaults fill gaps. A plan, task record, tool, agent or Goal grants nothing.

| Request | Default scope |
| --- | --- |
| Study, diagnose, review | Read only. Report findings and limits. |
| Plan | Investigate read-only and return the plan in chat. |
| Implement | Edit requested sources, callers, documentation and test code. No check runs. |
| Implement and verify | Implement, then present the exact check package for selection before running it. |
| Run an exact command | Run only the selected command within its authorized scope. |

Preserve unrelated work. Ask before expanding scope, changing observable
behavior beyond the request, or taking destructive actions. Require explicit
authority for external, live, account/order, deployment, publication and
version-control writes. Never infer these from check or implementation scope.

## Planning

Investigate the current implementation, consumers, project rules and
constraints first. [Assess the task](delegation-and-review.md#choose-the-route)
before designing the change. In explicit Plan Mode produce one coherent plan.

- **Grill-me** — ask one material open question at a time. Explain the
  tradeoff and recommend an option. Resolve discoverable facts from sources.
  Carry answers into the plan and assignments without reopening settled choices.
- **Boost** — for real disputes, state the competing claims and compare
  alternatives against the same criteria using primary sources, counterexamples
  and available evidence. Record the decision or the specific missing evidence.
  Ask the user only for material choices that remain theirs.

Include title, assessment, current state, decisions, architecture and ownership,
changes, implementation order, failure scenarios, acceptance and verification,
risks and a ready-to-use objective. Scale detail to the task. Obtain required
plan review before implementation. Preserve pending decisions across handoffs.

When authorized, use available Goal, task or memory facilities to carry the
agreed objective, decisions, current state and next step. No extra state
manager is required. On resumption inspect actual changes and outstanding
effects before retrying. Never replay an uncertain action or bypass a pause.

## Tests

Use the implementation's **risk score**, even when volume sets the route.
At risk 1–5 use adequate existing coverage and add tests for concrete gaps.
At risk 6–10 add or extend a focused automated regression for the behavior
at risk. Documentation alone needs no artificial tests.

For each material test name the fault it detects, expected result and
independent basis (contract, fixture, calculation or small reference model).
The primary can write routine tests. Use an independent test author for
critical financial, order-state and authorization scenarios, recovery
or ambiguous expected outcomes. Resolve
unclear semantics before encoding them. Use a test coordinator only for
substantial design or coordination work. Report unavailable independence.

## Selected checks

Offer the smallest useful package with exact commands, working directory,
purpose, targets, profiles, resource usage and material side effects. Wait
for selection unless already authorized. Approval lasts through the task
and covers justified repeats after fixes. A changed command, directory,
target, profile, resource envelope or side effect needs renewed selection.
Stop when authority is revoked or scope changes.

Inspect the integrated changes, dependencies, registrations and documentation.
Apply the [review route](delegation-and-review.md) and record evidence using
the [report contract](report-contract.md). Distinguish unrun checks, failures,
blocked checks and completed runs. Report remaining risks and missing proof.
