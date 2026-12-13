# ADR-0010: Orchestrate the experiment loop with a LangGraph StateGraph; no DeepAgents dependency

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
The brief said the micro-experiment loop "should be implemented as a DeepAgents autonomous agent" (`NOTES.md` §5). The LLM may not affect verdicts (ADR-0002).

## Decision
The loop is a four-node LangGraph `StateGraph` — design → execute → evaluate → reflect — compiled once at import (`experiment/loop.py:153-167`). `deepagents` is not a dependency (`pyproject.toml:10-22`). `reflect` is a deterministic no-op that is the intended slot for a longer-horizon decomposition, exposed as the optional advisory `llm.analyst_decomposition` hook (`NOTES.md` §5; `llm.py:56-73`). NOTES gives three reasons: `deepagents` not installable/needed, principle 1 makes an LLM agent advisory anyway, one orchestration primitive is simpler to test.

## Consequences
### Positive
- Single orchestration primitive; deterministic, bounded loop (fixed four nodes, one probe).
### Negative
- LangGraph is a hard runtime dependency of the core package (`pyproject.toml:21`; `cycle.py:19` imports `experiment.loop`), even though README-WIRING says the *handler* keeps langchain lazy.
- The loop is a straight line; "design" only increments a counter (`loop.py:45-50`), so the graph machinery adds little behaviour today (from reading code, not run).
- Tradeoff: ADR-001 names deepagents-in-ralph-loops as the workloads *watched*, not the proof engine.

## Alternatives considered
- DeepAgents agent for the loop: rejected (NOTES §5).

## Evidence
- `src/driftlab/experiment/loop.py:1-17,153-167`; `NOTES.md` §5; `pyproject.toml`; `README.md` architecture diagram.
- Commits `aec8d2f`, `a14d415`.
