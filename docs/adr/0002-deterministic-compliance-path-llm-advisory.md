# ADR-0002: Deterministic compliance path; LLM optional and advisory-only

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
DriftLab produces compliance verdicts (findings, severities, a 0–100 score, experiment verdicts) intended as audit evidence (`README.md` "Why it exists", `docs/PITCH.md`). A verdict that depends on a model's judgement would not be reproducible or defensible to an auditor. The project also targets a local-first setting where an inference server (OMLX) may not be running (`src/driftlab/llm.py:1-12`, `config.py`).

## Decision
The diff, anomaly, scoring and experiment-verdict code is pure deterministic Python. The LLM layer (`src/driftlab/llm.py`) is optional (`DRIFTLAB_LLM_PROVIDER=none` is the default, `config.py:27`), may only produce narrative/advice text, "NEVER makes a severity or verdict decision" (`llm.py:3-8`), returns `None` on any error (`llm.py:51-53,72-73`), and must be built with `streaming=False` because the default hangs against OMLX with large models (`llm.py:10-11,33`). README lists this as design principle 1 ("non-negotiable") and `NOTES.md` "What I kept exactly as specified" confirms it was kept from the build brief.

## Consequences
### Positive
- Findings and scores are reproducible and auditable; no inference server needed to run a full cycle.
- A test enforces the invariant (`tests/test_llm_optional.py:26-49`).
### Negative
- No narrative enrichment ships in the default path: the two LLM helpers `executive_narrative` and `analyst_decomposition` are not called from any non-test module (grep of `src/`; from reading code, not run) — see Q-006 in `docs/assumptions.md`.
- The `langchain-openai` dependency is only in the optional `llm` extra (`pyproject.toml:24-27`), so the hooks cannot work in a default install.

## Alternatives considered
- LLM-judged severities/verdicts: rejected by principle 1 (README); the rationale "auditable and reproducible" is stated in `docs/PITCH.md` "Moat".
- A DeepAgents-style autonomous analyst in the loop: rejected as a hard dependency, kept as an advisory hook (`NOTES.md` §5; see ADR-0010).

## Evidence
- `README.md` "Design principles" 1 and 2; `src/driftlab/llm.py` (all); `src/driftlab/config.py:27-29`; `src/driftlab/__init__.py:7-8`.
- `tests/test_llm_optional.py`; `NOTES.md` "What I kept exactly as specified".
- Introduced in `aec8d2f` (v0.1), reshaped in `a14d415` (v2.0.0); `cf2dbf8` touched `llm.py` and its test.
- Rationale beyond README/NOTES wording is not recorded; the link to the "local-first" principle is partly inferred (A-005).
