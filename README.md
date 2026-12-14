# Blazing Market

**Engineering practices for market-data, trading and low-latency financial systems.**

An open-source [Agent Skill](https://agentskills.io/) for analyzing, reviewing,
designing and developing market-data pipelines, trading systems and financial
calculations. It brings hot/cold-path discipline, bounded resources, explicit
ownership and independent review to your coding agent, in any language.
Project rules take precedence; hot-path obligations are distinguished from
cold/control work, with strict constraints for explicitly low-latency systems.

[Quick start](#quick-start) · [Engineering practices](#engineering-practices) ·
[Workflow](#workflow-by-complexity-and-risk) ·
[Evidence](#evidence-and-permissions)

## Quick start

From your project directory:

```bash
npx skills add be0hhh/blazing-market
```

Choose the coding agents to install to. For installation across projects:

```bash
npx skills add be0hhh/blazing-market -g
```

Requires Node.js and npm; see the [skills CLI](https://github.com/vercel-labs/skills)
for current prerequisites and supported agents. One installation includes the
skill and all its references. Compatible clients include Codex, Antigravity,
and Claude Code; available agent and orchestration capabilities depend on the
client. For large codebases, pairing the skill with a shared local RAM/symbol
context server such as [ctx-mcp](https://github.com/be0hhh/ctx-mcp) is optional
and helps avoid repeated file slicing and redundant reads.

Then ask your agent to use it:

> Use blazing-market to review this market-data feed. Trace the selected parser
> and its consumers; check sequencing, snapshots/deltas, timestamps and bounded
> backpressure. Report findings without edits.

Other starting points:

- **Latency analysis:** "Use blazing-market to trace this event-to-order path.
  Separate hot work from control and diagnostics, identify supported bottleneck
  candidates, and propose measurements before claiming an improvement."
- **Session recovery:** "Use blazing-market to review order-session recovery.
  Check generation changes, pending correlation, partial writes, unknown
  outcomes and resend policy. Raise unresolved behavior before changes."

## Engineering practices

The skill follows the actual runtime, protocol, workload and project policy.
It applies to crypto and other markets without assuming one exchange, language,
build system or trading model.

| Practice | What the agent examines |
| --- | --- |
| **Trace the real path** | Active registration, selected wire, compiled or loaded implementation, publication, consumers and terminal send |
| **Separate hot and cold work** | Critical computation, adjacent state, lifecycle/control, integer-division elimination and deep diagnostics |
| **Trace network costs separately** | RX/TX protocol, socket, kernel and NIC costs alongside transport correctness and endpoint/location evidence |
| **Bound resources** | Memory, queues, parser work, ownership, lifetimes, backpressure and overflow/refusal behavior |
| **Preserve market semantics** | Identity, sequence, epochs, snapshots/deltas, clock domains, event-driven validity and numeric scales |
| **Respect execution state** | Admission, reservations, correlation guarantees, ACK/fill/cancel races and unknown outcomes |
| **Keep one authority** | Canonical state owners, cohesive responsibilities and complete producer/consumer changes |
| **Prove the result** | Separate source findings, tests, runtime observations, performance measurements and live evidence |

### Hot-path profiles

Classify work by what it actually does:

| Class | Purpose |
| --- | --- |
| **H0** | Critical steady-state event-to-consumer or event-to-action path |
| **H1** | Adjacent state and handoffs that H0 correctness depends on |
| **C** | Cold/control work: configuration, connection setup, authentication and recovery |
| **D** | Deep diagnostics: traces, reports, dashboards and viewers |

Bounded ownership and correct behavior apply throughout. The
[ultra-low-latency profile](skills/blazing-market/references/ultra-low-latency-profile.md)
adds strict no-allocation, no-floating-point and other restrictions to hot
operations when user/project explicitly identifies the market/trading system
as LOW LATENCY, or explicitly selects the profile. An HFT label is unnecessary;
H0, market data or “fast” alone is insufficient. Project policy controls scope;
offline computation needs an explicit additional strict requirement.

## Workflow by complexity and risk

**Blazing Market v9** uses the largest of difficulty, volume and risk (1–10).
The consequences of a change matter even for a one-line diff.

```text
Understand → Assess → Investigate → Resolve decisions
    → Implement when authorized → Independent review as required
    → Selected verification → Report
```

| Score | How the work is organized |
| --- | --- |
| 1–3 | The primary handles it directly. |
| 4–6 | One independent reviewer examines the integrated changes. |
| 7–10 | Review the plan before implementation and the result with the relevant specialists. |

Delegate only independent work with clear ownership. Reviewers follow the
[review matrix](skills/blazing-market/references/delegation-and-review.md#critical-review-matrix).
For example, a recovery behavior change has risk at least 7. A repetitive
edit with volume 6 and low risk can require review without a new test.
Behavior changes at risk 6 or higher require focused automated regression coverage.

## Evidence and permissions

By default, review and planning are read-only. Implementation includes
writing tests. To run checks, select the exact package described in the
[workflow](skills/blazing-market/references/workflow-and-plans.md).
Selection covers justified reruns within scope. Project policy takes
precedence within user and host permissions.

Reports distinguish source inspection from builds, targeted tests, runtime
observations, performance measurements and live evidence. See the
[report contract](skills/blazing-market/references/report-contract.md).

## Skill layout

```text
skills/blazing-market/
  SKILL.md          # Entry point and context routing
  references/       # Engineering and workflow contracts, loaded as needed
```

The [skill entry point](skills/blazing-market/SKILL.md) routes to the relevant
references for architecture, hot paths, parsers, transport, execution, recovery,
measurement, agent workflows and reporting. Agents read only what the task needs.

## License

[Apache-2.0](LICENSE).
