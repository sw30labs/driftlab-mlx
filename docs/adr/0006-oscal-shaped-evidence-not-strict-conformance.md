# ADR-0006: Emit "OSCAL-shaped" evidence now; defer strict OSCAL 1.1.2 conformance

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
The build brief asked for "audit-grade" OSCAL assessment-plan/assessment-results (`NOTES.md` §2). Strict schema conformance is its own validation milestone.

## Decision
Each cycle writes `assessment-plan.json`, `assessment-results.json`, `report.md` and `ledger.json` (`monitor/runner.py:145-151`; `emit/__init__.py`). The OSCAL files follow OSCAL 1.1.2 structure and field names but are pragmatic approximations: `import-ssp` points at the baseline by `baseline://` URI, and results use `prop` bags for control-id/severity/evidence/experiment-verdict instead of the strict object graph (`emit/__init__.py:41-44,106-117`; `NOTES.md` §2). Strict validation is tracked as the v0.2 milestone in `docs/ROADMAP.md`.

## Consequences
### Positive
- A working evidence differentiator without waiting on schema validation; DL-8 rows are emitted generically from `policy.controls` (commit `bd50666`).
### Negative
- Artifacts are not schema-validated; consumers needing strict OSCAL cannot use them as-is.
- `published` timestamps make the OSCAL files non-reproducible (`emit/__init__.py:28`); and "satisfied" is computed as "no anomalies for the control", including waived ones (`emit/__init__.py:97-98`; from reading code, not run).

## Alternatives considered
- Strict OSCAL now: deferred (NOTES §2, ROADMAP v0.2).
- Using the NIST `oscal-cli`: not used (`baseline/__init__.py:10`).

## Evidence
- `src/driftlab/emit/__init__.py`; `NOTES.md` §2; `docs/ROADMAP.md` "v0.2"; `docs/DECK.md` slide 8 note.
- `tests/test_emit_monitor_dashboard.py:28-41`. Commits `aec8d2f`, `a14d415`, `bd50666`.
