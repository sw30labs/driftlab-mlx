# ADR-0013: Observe LangGraph agents from outside via a lazy-import callback handler

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
DriftLab must consume decision traces from existing LangGraph/LangChain agents without modifying them (`README-WIRING.md` intro) while keeping the compliance path free of heavy runtime requirements.

## Decision
`DriftLabTraceHandler` records canonical `DecisionEvent`s (manual `record(...)` or automatically via `as_langchain_handler()`, which imports `langchain_core` lazily) and flushes to a JSONL sink with `commit()`; the monitor then consumes that JSONL with `load_jsonl` (`ingest/langgraph_hook.py`; `README-WIRING.md`). The callback maps `on_chain_start`→`route`, `on_tool_start`→`tool_call`, `on_llm_error`→`error`; semantic events (`hitl`, `refusal`, `escalation`) must be recorded manually (`README-WIRING.md` "one friction point"). The trace sink is a separate plane from resource telemetry (ADR-001).

## Consequences
### Positive
- Non-invasive: add `callbacks=[...]` at invoke time; works without langchain installed for manual use.
### Negative
- Coverage of DL-3/6/7 depends on manual instrumentation.
- `commit()` appends the handler's whole buffer each call, so calling it twice duplicates events (`langgraph_hook.py:62-69`; from reading code, not run); `on_tool_start` uses `parent_run_id` as the *node*, which is a UUID rather than a graph node name (`:88`) and `on_llm_error` passes `payload=` as a field so the payload nests (`:92`) — Q-008.
- Handler writes the `DecisionEvent` model dump (with `agent`/`seq`/`id`) while `normalize_record` expects a `kind` + `node` shape; round-trip is supported by shared keys but untested (from reading code, not run; no test covers the handler).

## Alternatives considered
- Embedding DriftLab nodes inside the graph: rejected ("DriftLab does **not** run *inside* your graph", `README-WIRING.md`).

## Evidence
- `src/driftlab/ingest/langgraph_hook.py`; `README-WIRING.md`; `README.md` module layout.
- No test references `DriftLabTraceHandler` (grep of `tests/`). Commit `a14d415` ("cleaner LangGraph zero-touch wiring path").
