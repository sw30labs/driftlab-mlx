# ADR-0019: The proof engine meters itself with the sensor, observe-only

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
ADR-001 phase 2 lists "Dogfood: meter DriftLab's own `experiment/loop.py`". The sensor audits other agents' resource use; the proof engine is itself a loop.

## Decision
Every `run_experiment()` runs inside a `Sensor("driftlab-experiment").iteration(control=..., anomaly=...)` (`experiment/loop.py:187-194`), emitting one record per probe to `<data_dir>/resource/driftlab-experiment.jsonl`. It is deliberately **observe-only**: no ceilings, "because a CPU/wall breaker would make compliance verdicts machine-speed-dependent" (commit `24ee68d`; comment `loop.py:187-191`). The telemetry plane stays out of deterministic artifacts; `Sensor.iteration` was extended to merge attribution keys into the record with `event` reserved (`sensor/__init__.py:305-328`).

## Consequences
### Positive
- Demonstrates the two-line integration on real code; verdicts remain machine-independent (determinism suite green per the commit message).
### Negative
- A new `Sensor` per call restarts `seq` at 0 in an append-only file, and every experiment opens the default data-dir stream, so the isolation text "no filesystem writes" (`sandbox.py:11-14`) holds for the sandbox class but not for `run_experiment` as a whole (from reading code, not run) — Q-009.
- `ReplaySandbox(hypothesis and events[0].agent if events else "?", events)` (`loop.py:184`) uses a truthiness idiom that appears accidental (from reading code, not run).

## Alternatives considered
- Metering with ceilings: rejected in the commit message (machine-speed-dependent verdicts).

## Evidence
- Commit `24ee68d`; `src/driftlab/experiment/loop.py:178-201`; `src/driftlab/sensor/__init__.py:305-328`; `tests/test_experiment.py:43-57`, `tests/test_sensor.py:178-184`.
