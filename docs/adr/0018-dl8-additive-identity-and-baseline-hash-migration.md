# ADR-0018: Introduce DL-8 additively — legacy cycle ids/ledgers preserved, one-time baseline-hash migration

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
Adding `resource_ceilings` to `BaselinePolicy` and a resource stream to the cycle inputs would normally change identities. The project promises content-derived, idempotent ids (ADR-0003).

## Decision
- `cycle_id(..., resource_hash="")` — the empty-string default hashes to exactly the legacy id, so telemetry-free cycles keep historical ids (`identity.py:35-40`; `tests/test_dl8.py:92-93`).
- The ledger gains `resource_hash` and a `resource` summary block only when a stream was observed, so legacy ledgers stay byte-identical (`cycle.py:38-52`).
- `resource_ceilings` is part of the policy digest, so every `baseline_hash` changes once ("a one-time certification-identity migration; within-version determinism is unaffected", commit `ab214b5`). Release `v2.1.0` is described as "Additive, backward-compatible: telemetry-free cycles keep their legacy ids and byte-identical ledgers; baseline hashes migrate once" (`c5b8e2d`; `pyproject.toml:3`, `__init__.py:11`).
- Seed baseline versions were bumped to 1.1.0 and catalog to 1.1.0 (`seed/baselines/*.json`).

## Consequences
### Positive
- Existing history is not rewritten for agents without telemetry; certification lineage remains explainable.
### Negative
- Cycle ids for existing baselines still change because `baseline_hash` is part of `cycle_id`; "legacy ids" are only preserved relative to the same baseline hash (from reading code, not run: `cycle.py:85`, `identity.py:40`). The commit message asserts the legacy-id property holds; I read it as holding only at fixed baseline hash (A-015).
- An empty-list stream vs `None` stream hash differently (`cycle.py:81-84`).

## Alternatives considered
- Not recorded; (inferred) a policy-schema version field instead of folding into the digest (A-015).

## Evidence
- Commits `ab214b5`, `d01507a`, `c5b8e2d`; `src/driftlab/identity.py`; `src/driftlab/cycle.py`; `tests/test_dl8.py:92-135`.
