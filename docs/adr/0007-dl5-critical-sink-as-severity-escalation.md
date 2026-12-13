# ADR-0007: DL-5 Critical Sink is a severity escalation, not an independent check

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
The brief listed DL-5 as one of the controls and implied a check. An independent "critical sink" check would flag every routine use of an irreversible action (e.g. `respond` in support-triage) (`NOTES.md` §3).

## Decision
DL-5 never emits its own finding. When any finding's evidence events touch a certified critical-sink node, the anomaly engine raises that finding to CRITICAL and sets `extra["dl5_escalated"]` (`anomaly/__init__.py:125-138`; comment in `diff/__init__.py:172-177`). Findings whose evidence ids are not decision events (e.g. DL-8 resource-record ids) are skipped by the escalation (`diff/__init__.py:211-213`, `anomaly/__init__.py:133-135`).

## Consequences
### Positive
- Clean agents using irreversible actions stay at 100 (support-triage); severity amplifies only genuine violations.
### Negative
- The author flags it as unfinished: "This needs to be perfected I think" (`diff/__init__.py:177`).
- `RawFinding`s without evidence ids (DL-7) can never be escalated.
- Control DL-5 still appears as "satisfied/not-satisfied" in the OSCAL results list by virtue of iterating all controls (`emit/__init__.py:96-103`); because DL-5 anomalies never exist it is always "satisfied" (from reading code, not run).

## Alternatives considered
- Independent DL-5 check: rejected as producing false positives (`NOTES.md` §3).

## Evidence
- `src/driftlab/anomaly/__init__.py:28-40,125-138`; `src/driftlab/diff/__init__.py:172-177`; `NOTES.md` §3; `docs/ROADMAP.md` Phase 3.
- `tests/test_smoke_core.py:74-89` (CRITICAL present for loan-officer). Commits `aec8d2f`, `a14d415`.
