# ADR-0015: Install as a built wheel; `[tool.uv] package = false`; tests via `pythonpath`

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
`uv pip install -e .` left the package unimportable in the author's uv/venv because the generated `.pth` was not processed (`NOTES.md` §6). NOTES calls this an environment quirk, not a design choice.

## Decision
Install the built wheel (`uv pip install .`), set `[tool.uv] package = false` so `uv run` does not reinstall the broken editable build, and let pytest import from source with `pythonpath = ["src"]` (`pyproject.toml:43-53`). The wheel packages `src/driftlab` via hatchling (`pyproject.toml:36-41`); seed data and templates live inside the package so they ship in the wheel.

## Consequences
### Positive
- Works in the author's environment; documented in README, RUNBOOK §1/§8 and NOTES.
### Negative
- Code edits need a reinstall to affect the console script; `uv run` skips building the project (from reading `pyproject.toml`; not run).
- The cause is environment-specific and may no longer apply (A-013, unverified).

## Alternatives considered
- Editable install: tried, failed (NOTES §6).

## Evidence
- `pyproject.toml`; `NOTES.md` §6; `README.md` Quickstart; `docs/RUNBOOK.md` §1, §8. Commit `a14d415`.
