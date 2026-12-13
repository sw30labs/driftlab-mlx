# ADR-0005: Certified baseline = OSCAL profile with `dl:` props over an eight-control DL catalog

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
DriftLab diffs observed behaviour against a "certified baseline" that compliance teams must be able to author and review (`docs/CERTIFICATION-GUIDE.md` §1) and that should be machine-readable evidence for SOC 2 / EU AI Act / ISO 42001 (`README.md`).

## Decision
- The baseline is an OSCAL-style *profile* JSON/YAML that imports a DriftLab *catalog* and sets parameters through `props` namespaced `dl:` (`baseline/__init__.py:1-12`, `load_profile` at `:79-103`; a simplified top-level `dl` block is also accepted "for ergonomics", `:91-97`).
- The catalog defines behavioural controls DL-1..DL-8, each crosswalked to NIST SP 800-53 r5 identifiers, with DL-6, DL-7 and DL-8 flagged as CA-7 (continuous monitoring) anchors (`baseline/__init__.py:30-52`; `seed/baselines/driftlab-catalog.json`, catalog v1.1.0).
- A `BaselineCompiler` turns the profile into an executable `BaselinePolicy` pydantic model whose digest is the `baseline_hash` (`domain/__init__.py:89-124`, `baseline/__init__.py:115-135`).
- Supported props: `dl:tool-allow`, `dl:route-allow`, `dl:hitl-when`, `dl:fallback-for`, `dl:critical-sink`, `dl:autonomy-budget`, `dl:required-step`, `dl:decision-node`, `dl:resource-budget` (`:58-62`). Two bundled seed baselines (loan-officer, support-triage) exercise them.
- The module explicitly does *not* require NIST's `oscal-cli` (`baseline/__init__.py:10`).

## Consequences
### Positive
- Baselines are small JSON files a compliance reviewer can read; hashes give before/after lineage (`CERTIFICATION-GUIDE.md` §7).
- Control family can grow additively (DL-8 was added in `ab214b5` with catalog 1.1.0).
### Negative
- The catalog JSON is loaded (`BaselineCompiler.__init__`) but the compiler uses the in-code `CONTROL_FAMILY` list, leaving two sources of truth for control titles/crosswalks (from reading code, not run; `baseline/__init__.py:30-52,111-113`) — Q-010.
- The author-facing guide describes prop value syntaxes that differ from the compiler's (Q-001), and `dl:waiver` described in the guide is not an accepted prop (`:58-62`).
- The 800-53 crosswalk choices are the author's; no rationale is recorded (A-008).

## Alternatives considered
- Porting the engines from external source projects (`glass-graph`, `regitel`, `governance-oscal`, `setpoint`, `twinops`) — impossible, none existed on the machine (`NOTES.md` §1); engines were built natively instead.
- A YAML policy model: an unresolved author comment ("Thinking in moving it to a YAML .. why not ...") sits at `domain/__init__.py:67`.
- Full OSCAL profile resolution via oscal-cli: not chosen (see ADR-0006).

## Evidence
- `src/driftlab/baseline/__init__.py`; `src/driftlab/domain/__init__.py:79-124`; `src/driftlab/seed/baselines/*.json`; `docs/CERTIFICATION-GUIDE.md`; `NOTES.md` §1.
- Commits `aec8d2f` (v0.1 with DL-1..7), `a14d415` (v2 rewrite), `ab214b5` (DL-8).
