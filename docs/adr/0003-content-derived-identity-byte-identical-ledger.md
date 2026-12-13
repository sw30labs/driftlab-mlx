# ADR-0003: Content-derived identities and a byte-identical anomaly ledger

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
Cycles are re-run on schedule (hourly cron/launchd, `ops/`) and persisted to SQLite. Re-running on unchanged inputs must not create duplicates or change evidence (`README.md` principle 4, "Idempotent by construction").

## Decision
Every identifier is a pure function of content (`src/driftlab/identity.py`): `event_id` (sha256 of agent, seq, kind, node, payload JSON, truncated to 16 hex), `anomaly_id` (uuid5 of the finding fingerprint, `identity.py:30-32`), `cycle_id` (hash of agent, baseline hash, trace hash and, since v2.1, resource hash, `identity.py:35-40`), and `stable_json_digest` (sorted-key canonical JSON, `identity.py:43-48`). Anomaly fingerprints are digests of control, title, detail, sorted evidence and extras (`anomaly/__init__.py:140-144`). Anomalies are sorted deterministically (`anomaly/__init__.py:122`). The persisted ledger is dumped with `sort_keys=True` (`monitor/runner.py:150`) and the DB upsert is keyed on `cycle_id` (`store/__init__.py:189-198`).

## Consequences
### Positive
- Re-runs are idempotent upserts; the ledger is byte-identical, proven by `tests/test_determinism.py`.
- Evidence chains (anomaly → event ids) are stable across cycles.
### Negative
- Timestamps are deliberately kept out of the ledger, but the OSCAL plan/results embed `published` timestamps (`emit/__init__.py:28,39,86`), so README's wording "byte-identical artifacts" is only true of `ledger.json` (from reading code, not run) — see Q-005.
- Any change to the baseline schema changes every `baseline_hash` (see ADR-0018).
- Identical decisions with identical payload at the same seq collapse to one id by construction.

## Alternatives considered
- Random UUIDs / DB autoincrement ids: not chosen; the README rationale is idempotency and reproducibility. No other alternative is documented (inferred, A-007).

## Evidence
- `src/driftlab/identity.py`; `src/driftlab/domain/__init__.py:49-57`; `src/driftlab/anomaly/__init__.py:140-144`; `src/driftlab/cycle.py:80-85`.
- `tests/test_determinism.py`; `README.md` principle 4; `NOTES.md` "kept exactly as specified".
- Commits `aec8d2f` (introduced), `d01507a` (resource_hash joins cycle id).
