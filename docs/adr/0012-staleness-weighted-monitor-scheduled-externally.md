# ADR-0012: Staleness-weighted monitor, driven by external cron/launchd

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
An estate may contain many agents; checking all every time is wasteful, and the project wants "no external schedulers" in the core (`monitor/policy.py:1-12`).

## Decision
Each registry agent has a priority 1–7; priority maps to a maximum age between checks (7→6h, 6→12h, 5→24h, 4→48h, 3→96h, 2→168h, 1→336h; unknown→48h) (`monitor/policy.py:20-34`). `driftlab monitor run` runs only agents whose `last_cycle` has aged past that interval unless `--force` (`monitor/runner.py:90-93`). The process itself is stateless between invocations; `ops/` ships an hourly launchd plist and a cron line that call `driftlab monitor run --scheduled` (`ops/com.driftlab.monitor.plist`, `ops/crontab.txt`). One agent's failure is recorded and does not stop the estate (`runner.py:100-102`). The agent registry is YAML (`monitor/registry.py`) with optional per-agent `resource:` stream (added in `d01507a`).

## Consequences
### Positive
- Deterministic scheduling policy; scheduler-agnostic.
### Negative
- The `--scheduled` flag is accepted but not used by `run_estate` (`cli.py:104`, `runner.py:60-107`; from reading code, not run).
- The ops templates hard-code `/Users/spider/Desktop/driftlabv2` and `$HOME` in launchd's `StandardOutPath`, which launchd does not expand (unverified general knowledge; A-012).
- The interval table's rationale is not recorded; it is attributed to "regitel-style staleness weighting", a project that does not exist on the machine (`NOTES.md` §1; A-006).

## Alternatives considered
- Built-in scheduler daemon: not chosen ("free of external schedulers" wording, `policy.py:10`, means no scheduler dependency; inferred A-006).

## Evidence
- `src/driftlab/monitor/{policy,runner,registry}.py`; `ops/`; `docs/RUNBOOK.md` §6; `NOTES.md` §1.
- `tests/test_emit_monitor_dashboard.py:44-53`. Commits `aec8d2f`, `a14d415`, `cf2dbf8` (ops edits).
