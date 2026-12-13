# ADR-0008: DL-6 autonomy rate computed per decision disposition

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
The brief's example ("agent routed 30% more decisions to full autonomy than the canvas allows") needs a metric. A naive "fraction of all events that are autonomous" is dominated by routing/tool noise (`NOTES.md` §4).

## Decision
Autonomy rate = autonomous dispositions / (autonomous dispositions + human-authority events), where an autonomous disposition is a `tool_call` at a certified `dl:decision-node` and human-authority events are `hitl`, `refusal`, `escalation` (`diff/__init__.py:179-207`). A finding fires if rate > the certified `dl:autonomy-budget` (0.0–1.0). The experiment loop re-tests this per window of 5 (ADR-0009). `DecisionEvent.is_autonomous` (`domain/__init__.py:59-63`) uses a different, event-level definition (see ADR-001: it would be inflated by resource samples, hence the separate plane).

## Consequences
### Positive
- The metric an auditor would accept; seed loan-officer is 100% autonomous vs 40% budget, an unambiguous demonstration (`NOTES.md` §8).
### Negative
- Agents without `decision_nodes` produce no DL-6 finding (`total == 0` returns `[]`, `diff/__init__.py:194-195`).
- Two definitions of "autonomous" coexist in code (`is_autonomous` vs the DL-6 formula); `is_autonomous` is referenced nowhere else in `src/` or `tests/` (grep) — see assumptions A-009.

## Alternatives considered
- Per-event autonomy fraction: rejected (`NOTES.md` §4).

## Evidence
- `src/driftlab/diff/__init__.py:179-207`; `src/driftlab/experiment/loop.py:81-107`; `NOTES.md` §4 and §8; `docs/CERTIFICATION-GUIDE.md` §2.
- `tests/test_smoke_core.py:83-85`. Commits `aec8d2f`, `a14d415`.
