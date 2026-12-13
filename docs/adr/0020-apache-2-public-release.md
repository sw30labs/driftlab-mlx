# ADR-0020: Publish under Apache-2.0

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
Commit `cf2dbf8` (2026-07-09, merged as PR #1 `512a13c` "agent/public-release-readiness") is titled "Prepare Apache-2.0 public release". The repo is public on GitHub today (`gh api repos/sw30labs/driftlab-mlx` → `private:false`).

## Decision
Ship under Apache-2.0: `LICENSE` file, `license = "Apache-2.0"` and `license-files = ["LICENSE"]` in `pyproject.toml:7-8`, and a README license note. The same commit scrubbed docs and config for public release (README/ROADMAP/PITCH/RUNBOOK edits, `config.py`, `llm.py`) — exact contents not read beyond the stat. The self-host licence / audit-as-a-service business model in `docs/PITCH.md` is the product framing; how it relates to Apache-2.0 is not documented (A-002).

## Consequences
### Positive
- Permissive, patent-granting licence suited to compliance tooling adoption (inferred, A-002).
### Negative
- `docs/PITCH.md` "Business model" speaks of an "annual per-estate license" for self-host; the repo licence permits free use, so the commercial model must rest on services/hosting (inferred, see A-002; not verified).

## Alternatives considered
- Not recorded.

## Evidence
- Commits `cf2dbf8`, `512a13c`, `a14d415` ("LICENSE (Apache-2.0)…carried forward"); `LICENSE`; `pyproject.toml:7-8`; `README.md` License section.
