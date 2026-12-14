---
name: blazing-market
description: "Analyze, review, design, and develop crypto and financial-market software in any language: market-data feeds/parsers, hot/cold paths, network latency, trading/order execution, financial calculations, session recovery and evidence-based performance. Includes scoped delegation and independent review for complex tasks."
---

# Blazing Market v9

Apply the existing project's rules, the user's actual task and permissions, and
these portable engineering contracts. Do not assume a particular language,
exchange, build system, runtime, orchestration tool, trading model, or latency
target. The skill is an audit and implementation guide, not an authority grant.
Explicit project rules replace corresponding skill workflow rules; the skill
fills gaps. Do not report an overridden stage as incomplete.

## Start with the task

1. Read applicable project and local rules. Identify the requested outcome,
   current behavior and authority. Default to read-only for study and planning.
   Implementation includes writing tests. Run only selected checks.
2. For substantive tasks use the maximum of difficulty, volume and risk (1–10).
   Follow [assessment and review](references/delegation-and-review.md) for
   risk floors, delegation and independent review. Resolve open decisions
   using the [workflow](references/workflow-and-plans.md).
3. Trace the selected registration, wire, implementation, publication,
   consumer and terminal action. Distinguish offline, test and live paths.
   If a route cannot be proven, identify the missing evidence.
4. Classify steady-state work (H0), adjacent state (H1), control (C) and
   diagnostics (D). Bound critical work, memory and backpressure. Apply
   strict performance constraints only within the selected profile.
5. Preserve one authority per fact, declared units, sequence and recovery
   semantics. Default to event-driven price validity. Prove correlation and
   accounting through early fills and uncertain sends. Complete affected
   callers and registrations. Report evidence and remaining uncertainty.

## Route bounded context

Prefer focused symbol and caller searches, relevant ranges and shared
source anchors. Reuse unchanged context. Load only relevant references.

| Trigger | Read |
| --- | --- |
| Ownership, API/ABI, layout, dependencies, compiler, structure, reuse, duplication, repeated checks/work or unnecessary layers | [architecture-and-contracts.md](references/architecture-and-contracts.md) |
| Hot path, computation/memory latency, allocation, queues, cache or pipeline | [hot-cold-paths.md](references/hot-cold-paths.md) |
| Feeds, normalizers, parser registration, snapshots/deltas, timestamps | [market-data-and-parsers.md](references/market-data-and-parsers.md) |
| Network RX/TX latency, DNS, TCP/UDP, TLS/SSL, WS/REST/FIX/gRPC, socket/kernel/NIC, Linux system context, sessions or readiness | [transport-and-readiness.md](references/transport-and-readiness.md) |
| Strategy, order, accounting, risk, bounded runtime and terminal send | [runtime-and-execution.md](references/runtime-and-execution.md) |
| Backpressure, recovery, partial state, credentials, trust boundaries | [security-and-reliability.md](references/security-and-reliability.md) |
| Benchmarks, compiler evidence, latency claims and verification | [measurement-and-evidence.md](references/measurement-and-evidence.md) |
| Code changes, test necessity, check scope, permissions, plans and completion | [workflow-and-plans.md](references/workflow-and-plans.md) |
| Substantive code work, test authorship/orchestration, complex or high-risk work, agent delegation, simplicity, unnecessary test/fixture complexity or specialist review | [delegation-and-review.md](references/delegation-and-review.md) |
| Network placement, compression, recording, diagnostics or UI | [specialized-surfaces.md](references/specialized-surfaces.md) |
| Explicit LOW LATENCY market/trading system, selected strict profile or strict compute contract | [ultra-low-latency-profile.md](references/ultra-low-latency-profile.md) |
| Significant findings, code-review report or handoff | [report-contract.md](references/report-contract.md) |
