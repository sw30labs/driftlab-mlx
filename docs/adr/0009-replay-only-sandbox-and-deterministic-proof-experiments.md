# ADR-0009: Prove drift with replay-only, deterministic micro-experiments

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
The product differentiator is that a suspected drift is *proven or refuted* by a controlled experiment rather than merely flagged (`README.md` intro, `docs/PITCH.md`, `docs/DECK.md` slide 6). The proof engine must not itself become a risk to the live agent (`README.md` principle 5).

## Decision
- Every MEDIUM+ (not waived, not info/low) anomaly becomes a falsifiable `Hypothesis` (`cycle.py:88-93`; `experiment/hypothesis.py:95-151`).
- Experiments run against `ReplaySandbox`, an in-memory read-only view over recorded events with no network or live-agent handle (`experiment/sandbox.py`); DL-8 claims replay the recorded resource stream the same way (`experiment/loop.py:36-38,56-72`).
- Three claim kinds with deterministic verdict rules (`experiment/loop.py:110-144`): EXISTENCE (≥1 reproduced violation → CONFIRMED; zero violations with ≥ `min_samples` events → REFUTED), RATE for DL-6 (events grouped into windows of 5; 0 over-budget windows → REFUTED, exactly 1 → INCONCLUSIVE "burst?", ≥2 → CONFIRMED), RESOURCE for DL-8 (any record over ceiling → CONFIRMED; none → REFUTED; no telemetry → INCONCLUSIVE).
- Isolation is tested by booby-trapping `socket.socket` and `urllib.request.urlopen` (`tests/test_sandbox_safety.py`).

## Consequences
### Positive
- Verdicts are reproducible and cite probe evidence; the seeded loan-officer drifts are all CONFIRMED and refute on the clean trace (`tests/test_experiment.py`).
### Negative
- The "experiment" re-applies the same predicate to the same recorded events the diff already read, so it is a replay confirmation, not independent evidence (inferred from reading `experiment/loop.py:73-80`; A-010).
- DL-7 (and any DL-5 only escalations) fall through to a generic hypothesis with an empty allowlist predicate (`hypothesis.py:148-151`), which would count zero violations and so yield REFUTED for a real "required step missing" finding (from reading code, not run) — Q-003. DL-3's hypothesis hardcodes node `"decide"` (`hypothesis.py:117`).
- Thresholds (window size 5, `min_samples`, 1-window = burst) have no recorded rationale (A-011).
- The sandbox class cannot write, but `run_experiment` itself writes telemetry to the data dir (ADR-0019).

## Alternatives considered
- Flag-only alerting (what observability tools do per `PITCH.md`): rejected as the product's differentiation.
- A DeepAgents autonomous agent for the loop: see ADR-0010.

## Evidence
- `src/driftlab/experiment/{hypothesis,sandbox,loop}.py`; `src/driftlab/cycle.py:87-105`; `docs/ROADMAP.md` Phase 4 DoD.
- `tests/test_experiment.py`, `tests/test_sandbox_safety.py`, `tests/test_dl8.py:137-157`.
- Commits `aec8d2f`, `a14d415`, `d01507a` (RESOURCE claim kind).
