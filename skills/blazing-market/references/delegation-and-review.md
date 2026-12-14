# Task assessment and independent review

## Choose the route

Before planning substantive work, score three dimensions from 1 to 10.
Record the reasons that affect the route. Reassess if discovery changes scope.

- **Difficulty** measures uncertainty, design choices and reasoning required.
- **Volume** measures work across dependencies, integration and tests. A
  mechanical rename spanning three modules can still be small.
- **Risk** measures consequences, detectability and reversibility of errors.
  Set a floor of **7** for substantive H0/H1 or critical network changes,
  financial computation (including offline), order lifecycle, recovery,
  reconciliation, hedging or security. A one-line recovery change can qualify.

Use the **maximum**, never an average. Use risk alone for the
[regression threshold](workflow-and-plans.md#tests).

| Maximum | Route |
| --- | --- |
| 1–3 | Primary works locally. No independent review required. |
| 4–6 | Primary implements. One fresh independent reviewer examines the integrated diff. |
| 7–10 | Identify affected specialties before planning. Obtain fresh independent review of the complete plan before implementation and of the integrated changes against that plan. Cover the matrix below. |

For review-only tasks inspect the requested surface within read-only scope.
Do not manufacture implementation phases. Respect restrictions on delegation.
If a required reviewer is unavailable or forbidden, continue permitted work,
identify the missing coverage and keep that gate open. Self-review and
multiple passes by the author cannot supply independence.

## Delegate for a result

The primary owns user questions, shared files, integration and the final
verdict. Delegate only a useful independent result, such as proving an
invariant across a boundary, deriving a test oracle or implementing a
disjoint change. Keep research and design local when splitting adds no value.
Use a coordinator or nested delegation only for real dependencies within
the same authority. Reuse suitable workers unless independence is required.

Give each assignment a goal, scope and exclusive write ownership, source
anchors and shared context, constraints and agreed decisions, authorized
actions, acceptance criteria and expected output. Share interface changes
with affected owners immediately. Avoid overlapping edits and repeated
discovery. Preserve unrelated work. Wait on observable work or completion
signals. Investigate concrete blockers before replacing a worker.

## Critical review matrix

Select by actual changed behavior, including shared code and configuration.
Use distinct independent reviewers for the listed roles. The network row
replaces the non-network pair. Add affected domain expertise across rows.

| Surface | Independent expertise |
| --- | --- |
| Non-network H0/H1 | Computation and memory latency plus the relevant parser, runtime, execution or domain specialist |
| Network H0/H1 | Computation and memory latency, network latency, transport correctness (three distinct reviewers) |
| Pure C/D | Choose expertise by risk after tracing callers and ruling out hot behavior or parameter changes |
| Financial core, including offline | Financial semantics plus computation and memory. Strict offline performance constraints require explicit selection. |
| Architecture | Ownership, dependencies and affected interface contracts |
| Security, recovery or order state | Relevant trust, recovery or execution specialist |

Connection setup that changes hot RX/TX parameters needs the network trio.
Ordinary readiness dependence alone does not. Add financial or parser
coverage when their invariants change. Include simplicity and duplication
in each review. A separate simplicity reviewer cannot replace domain review.

## Review cycle

Use fresh reviewers who did not author the work under review. Provide the
complete plan or integrated diff, original constraints and acceptance cases.
Require independent source inspection, concrete failure scenarios and
[severity](report-contract.md#severity). Check callers, registrations,
contracts and tests across ownership boundaries. The primary reconciles
claims against sources and reports unresolved findings.

For each plan or final review, allow at most **three rounds including the
first**. Correct MEDIUM/LOW findings without automatic re-review. For
BLOCKER/HIGH, fix the cause and return only the fixes and affected paths to
the reviewers. Stop on disagreement or stalled progress and use
[Boost](workflow-and-plans.md#planning). After the limit report unresolved
serious findings as blocking. Never count exhaustion as clearance.
