# Architecture Decision Records — driftlab-mlx

These ADRs are **retrospective**. They were written on 2026-12-13 by reading `main` at commit `c5b8e2d` (v2.1.0), the full git history, and the existing docs. They record decisions that can be evidenced from code, tests, docs and commits; where a rationale is not written down anywhere it is marked "(inferred)" and logged in [`../assumptions.md`](../assumptions.md) with an `A-` id. Nothing here was run: behavioural claims are "from reading code, not run" unless a test is cited.

## Numbering

The repository already contains one ADR, [`docs/ADR-001-RESOURCE-BUDGET.md`](../ADR-001-RESOURCE-BUDGET.md) (2026-07-15, "ADR-001"). It was **not moved or rewritten**. To avoid colliding with it, the retrospective ADRs live in `docs/adr/` as `NNNN-<slug>.md` and start at **0002**. ("ADR-001" uses a three-digit, un-padded style; the new files use four digits. `ADR-001` is the only existing record; there is no ADR-0001 file.)

Status for every new ADR: *Accepted (retrospective, inferred 2026-12-13)* — i.e. the decision is in force in the code, but the acceptance is inferred, not a recorded human sign-off.

## Index

| Number | Title | Status | Link |
|---|---|---|---|
| ADR-001 | Resource budgets as a certified control (DL-8) | Accepted · 2026-07-15 (original, unchanged) | [ADR-001-RESOURCE-BUDGET.md](../ADR-001-RESOURCE-BUDGET.md) |
| ADR-0002 | Deterministic compliance path; LLM optional and advisory-only | Accepted (retrospective, inferred 2026-12-13) | [0002-deterministic-compliance-path-llm-advisory.md](0002-deterministic-compliance-path-llm-advisory.md) |
| ADR-0003 | Content-derived identities and a byte-identical anomaly ledger | Accepted (retrospective, inferred 2026-12-13) | [0003-content-derived-identity-byte-identical-ledger.md](0003-content-derived-identity-byte-identical-ledger.md) |
| ADR-0004 | Fail closed on unknown trace shapes and malformed baselines | Accepted (retrospective, inferred 2026-12-13) | [0004-fail-closed-ingestion-and-baseline-compilation.md](0004-fail-closed-ingestion-and-baseline-compilation.md) |
| ADR-0005 | Certified baseline = OSCAL profile with `dl:` props over an eight-control DL catalog | Accepted (retrospective, inferred 2026-12-13) | [0005-oscal-profile-baseline-with-dl-props-and-eight-control-catalog.md](0005-oscal-profile-baseline-with-dl-props-and-eight-control-catalog.md) |
| ADR-0006 | Emit "OSCAL-shaped" evidence now; defer strict OSCAL 1.1.2 conformance | Accepted (retrospective, inferred 2026-12-13) | [0006-oscal-shaped-evidence-not-strict-conformance.md](0006-oscal-shaped-evidence-not-strict-conformance.md) |
| ADR-0007 | DL-5 Critical Sink is a severity escalation, not an independent check | Accepted (retrospective, inferred 2026-12-13) | [0007-dl5-critical-sink-as-severity-escalation.md](0007-dl5-critical-sink-as-severity-escalation.md) |
| ADR-0008 | DL-6 autonomy rate computed per decision disposition | Accepted (retrospective, inferred 2026-12-13) | [0008-dl6-autonomy-rate-per-disposition.md](0008-dl6-autonomy-rate-per-disposition.md) |
| ADR-0009 | Prove drift with replay-only, deterministic micro-experiments | Accepted (retrospective, inferred 2026-12-13) | [0009-replay-only-sandbox-and-deterministic-proof-experiments.md](0009-replay-only-sandbox-and-deterministic-proof-experiments.md) |
| ADR-0010 | Orchestrate the experiment loop with a LangGraph StateGraph; no DeepAgents dependency | Accepted (retrospective, inferred 2026-12-13) | [0010-langgraph-stategraph-no-deepagents-dependency.md](0010-langgraph-stategraph-no-deepagents-dependency.md) |
| ADR-0011 | Local-first persistence (SQLite) and an air-gapped dashboard; optional SMTP digest | Accepted (retrospective, inferred 2026-12-13) | [0011-local-first-sqlite-and-air-gapped-dashboard.md](0011-local-first-sqlite-and-air-gapped-dashboard.md) |
| ADR-0012 | Staleness-weighted monitor, driven by external cron/launchd | Accepted (retrospective, inferred 2026-12-13) | [0012-staleness-weighted-monitor-scheduled-externally.md](0012-staleness-weighted-monitor-scheduled-externally.md) |
| ADR-0013 | Observe LangGraph agents from outside via a lazy-import callback handler | Accepted (retrospective, inferred 2026-12-13) | [0013-non-invasive-langchain-callback-trace-handler.md](0013-non-invasive-langchain-callback-trace-handler.md) |
| ADR-0014 | Minimal `field <op> number` grammar for human-in-the-loop conditions | Accepted (retrospective, inferred 2026-12-13) | [0014-minimal-threshold-grammar-for-hitl-conditions.md](0014-minimal-threshold-grammar-for-hitl-conditions.md) |
| ADR-0015 | Install as a built wheel; `[tool.uv] package = false`; tests via `pythonpath` | Accepted (retrospective, inferred 2026-12-13) | [0015-wheel-install-with-uv-package-false.md](0015-wheel-install-with-uv-package-false.md) |
| ADR-0016 | Replace the v0.1 codebase with the v2.0.0 package; archive the old estate | Accepted (retrospective, inferred 2026-12-13) | [0016-v2-replaces-v0-1-and-archives-estate.md](0016-v2-replaces-v0-1-and-archives-estate.md) |
| ADR-0017 | DL-8 audit semantics — max-cumulative spend, strict breach test, fail-closed missing telemetry | Accepted (retrospective, inferred 2026-12-13) | [0017-dl8-audit-semantics-and-fail-closed-missing-telemetry.md](0017-dl8-audit-semantics-and-fail-closed-missing-telemetry.md) |
| ADR-0018 | Introduce DL-8 additively — legacy cycle ids/ledgers preserved, one-time baseline-hash migration | Accepted (retrospective, inferred 2026-12-13) | [0018-dl8-additive-identity-and-baseline-hash-migration.md](0018-dl8-additive-identity-and-baseline-hash-migration.md) |
| ADR-0019 | The proof engine meters itself with the sensor, observe-only | Accepted (retrospective, inferred 2026-12-13) | [0019-dogfood-experiment-loop-metered-observe-only.md](0019-dogfood-experiment-loop-metered-observe-only.md) |
| ADR-0020 | Publish under Apache-2.0 | Accepted (retrospective, inferred 2026-12-13) | [0020-apache-2-public-release.md](0020-apache-2-public-release.md) |

## Related

- [`../assumptions.md`](../assumptions.md) — assumptions register (A-xxx), plus code-vs-docs observations and questions for the maintainer (Q-xxx).
- Existing decision-bearing docs: `NOTES.md` (deviations from the build brief) and `docs/ROADMAP.md`.
