# ADR-0016: Replace the v0.1 codebase with the v2.0.0 package; archive the old estate

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
v0.1 (`aec8d2f`, 2026-07-09) shipped ~90 tests, a real estate (soc-ir-tabletop, soc-ir-exercise, article-buddy), PDFs/screenshots/deck HTML (see `git show --stat aec8d2f`). On 2026-07-10 the maintainer released v2.0.0 (`a14d415`).

## Decision
`a14d415` "DriftLab v2.0.0 (RELEASE 2) — supersedes v0.1": replace the codebase with the driftlabv2 evolution, a "reduced, refactored package" with a "cleaner LangGraph zero-touch wiring path", updated docs/tests/seed baselines. v0.1 is preserved as tag `RELEASE-1`; the old `estate/` is moved verbatim to `estate-RELEASE-1/`, "not wired into v2 (v2 estate lives externally per README-WIRING)". Binary docs (PDF guide, deck HTML/PDF, screenshots) and the bundled integration case study were dropped. A follow-up `cbf6b9e` adopts the local working tree "as-is" onto RELEASE-2 main after discovering the local copy had no `.git` directory, restoring `estate-RELEASE-1/` ("User-approved graft"). Release tags in the remote: `RELEASE-1`, `RELEASE-2`, `v2.1.0` (`gh api repos/sw30labs/driftlab-mlx/tags`).

## Consequences
### Positive
- Smaller package (~5.3k lines excluding lock/traces at main); history retained via tags and the archive.
### Negative
- `estate-RELEASE-1/` is not loadable by v2: its `agents.yaml` uses `traces:` (v2 requires `trace:`, `monitor/registry.py:31`), baselines use `dl:allow-tool`/`dl:allow-route`/`dl:waiver` props the compiler rejects (`baseline/__init__.py:58-62`), and traces use `event_type`/`target` not `kind` (from reading code, not run).
- Docs still contain stale numbers/paths (Q-011). v0.1's 90-test suite is gone; v2 has 51 (README).
- The "bundled demo estate" vs "real estate" split is gone from the package; the real estate moved out of tree (A-014).

## Alternatives considered
- Incremental refactor of v0.1: not chosen; reason beyond commit text not recorded (A-014).

## Evidence
- Commits `a14d415`, `cbf6b9e`, `aec8d2f`; `estate-RELEASE-1/agents.yaml`; `README-WIRING.md` intro; `git tag` output above.
