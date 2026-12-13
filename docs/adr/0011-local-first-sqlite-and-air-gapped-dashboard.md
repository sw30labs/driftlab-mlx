# ADR-0011: Local-first persistence (SQLite) and an air-gapped dashboard; optional SMTP digest

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
"Local-first / private. Everything runs on your machine. No agent traces leave the host" is design principle 2 (`README.md`) and the stated moat for regulated estates (`docs/PITCH.md` "Moat").

## Decision
- Persistence is a local SQLite file under `DRIFTLAB_DATA_DIR` via SQLAlchemy, with `cycles` and `agents` tables and idempotent upserts (`store/__init__.py`, `config.py:24,44-45`).
- The dashboard is FastAPI + Jinja with inline CSS and no CDN, serving only an estate list and a per-agent page from the store (`dashboard/app.py:1-6`, templates). It binds to `127.0.0.1` by default (`cli.py:161`).
- Email is optional and off by default (`email__enabled=False`, `config.py:31`); the SMTP notifier swallows every error so notification can never abort a compliance cycle, described as "regitel-style resilience" (`monitor/notifier.py:1-6,47-49`).
- No external DB or network service is required (`store/__init__.py:1-5`).

## Consequences
### Positive
- Zero-infrastructure install; traces stay on the host; tests run against a temp data dir (`tests/conftest.py`).
### Negative
- Default `data_dir` is the relative path `./.driftlab` (`config.py:24`), not `~/.driftlab` as README's config table says; the ops templates log to `$HOME/.driftlab` (`ops/crontab.txt`) — a mismatch to resolve (Q-007).
- SQLite is created per call (`_engine()` each time, `store/__init__.py:180-181`) and `AgentRecord` rows are inserted but never updated when the registry changes (`monitor/runner.py:82-87`; from reading code, not run).
- The dashboard has no auth (only local binding by default); CSS class names for severity are upper-case while values are lower-case, so colouring likely never applies (`templates/agent.html:162-163` vs `ledger.anomalies[].severity.value`; from reading code, not run).

## Alternatives considered
- Hosted/multi-host store, CDN assets: not chosen; ADR-001 "Non-goals" also rules out fleet/edge aggregation "until the estate actually spans hosts".

## Evidence
- `src/driftlab/store/__init__.py`; `src/driftlab/dashboard/app.py`; `src/driftlab/monitor/notifier.py`; `src/driftlab/config.py`; `README.md` principle 2 and Configuration table.
- `tests/test_emit_monitor_dashboard.py:44-69`. Commits `aec8d2f`, `a14d415`.
