# ADR-0004: Fail closed on unknown trace shapes and malformed baselines

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
A compliance observer that silently drops an unrecognised event, or monitors against a half-understood baseline, would under-report drift. `docs/ADR-001-RESOURCE-BUDGET.md` states the normalizer "fails closed — an unknown `kind` aborts replay, by design".

## Decision
- Trace normalisation raises `NormalizationError` for an unknown `kind`/`type` or a missing `node` (`src/driftlab/ingest/__init__.py:38-53`); the module docstring says "never silently drop evidence".
- The baseline compiler raises `CompileError` for any unrecognised `dl:` prop (`baseline/__init__.py:127-128`, `_DL_PROPS` at `:58-62`), an out-of-range autonomy budget (`:133`), and for DL-8: unknown currency, duplicate currency, non-numeric or non-positive ceiling (`:163-184`).
- Missing/declared resource streams fail closed too: a registry-declared stream that is missing raises (`monitor/runner.py:119-133`), and ceilings certified with no stream are a MEDIUM finding (ADR-0017).
- The monitor still isolates failures per agent so one bad estate member does not stop the rest (`monitor/runner.py:95-102`).

## Consequences
### Positive
- Malformed evidence or baselines are loud failures, not silent passes; covered by tests (`tests/test_ingest_baseline.py`).
### Negative
- Fail-closed coverage is partial: `dl:route-allow`, `dl:hitl-when` and `dl:fallback-for` values are parsed with `partition` and never validated, so a wrongly delimited value compiles silently (from reading code, not run; `baseline/__init__.py:143-154`) — and `docs/CERTIFICATION-GUIDE.md` describes a different syntax; see Q-001.
- A non-numeric `dl:autonomy-budget` raises a bare `ValueError` from `float()` rather than `CompileError` (`:158`).
- Replaying a trace with one unknown record aborts the whole load.

## Alternatives considered
- Skip-and-warn on unknown records: contradicts the stated principle; not documented as seriously weighed (inferred, A-007).

## Evidence
- `src/driftlab/ingest/__init__.py`; `src/driftlab/baseline/__init__.py`; `src/driftlab/monitor/runner.py`.
- `tests/test_ingest_baseline.py` (unknown kind, missing node, unknown prop, bad budget, DL-8 cases); `README-WIRING.md` "Why this is the easy/right path".
- Commits `aec8d2f`, `a14d415`, `ab214b5` (DL-8 fail-closed cases).
