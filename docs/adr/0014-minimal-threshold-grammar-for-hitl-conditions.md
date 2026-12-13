# ADR-0014: Minimal `field <op> number` grammar for human-in-the-loop conditions

## Status
Accepted (retrospective, inferred 2026-12-13)

## Context
The brief specified `dl:hitl-when` = `node|condition`. A general expression language would complicate a deterministic, testable engine (`NOTES.md` §7).

## Decision
A condition is a single comparison `field (>|>=|<|<=|==) number`, evaluated against an event attribute or its payload (`diff/__init__.py:37-52`; the experiment predicate re-implements the same regex, `hypothesis.py:70-76`). No boolean connectives or string comparison. The seeded baselines use the 4-part value `tag|condition|node|explanation` (`baseline/__init__.py:146-151`; e.g. `high-value|amount>50000|hitl_review|…`).

## Consequences
### Positive
- Simple, testable; covers threshold-based oversight (loan amount, sentiment).
### Negative
- Two copies of the grammar (diff and hypothesis) can drift apart (`diff/__init__.py:39` vs `hypothesis.py:72`, which lacks the `\s*` anchors and does not guard `m is None`; from reading code, not run).
- The estate-RELEASE-1 baselines use richer conditions (`difficulty==high`, `selection_status==GAP`, `verdict==UNKNOWN&file_count==0`); string and `&` conditions would not match this grammar, consistent with that estate being archive-only (ADR-0016).
- A condition is checked against *every* event, and "satisfied" means any later HITL event at a hitl node, not one tied to the decision (`diff/__init__.py:130-139`; from reading code, not run).

## Alternatives considered
- General expression parser: rejected by NOTES §7.

## Evidence
- `src/driftlab/diff/__init__.py:37-52,125-147`; `src/driftlab/experiment/hypothesis.py:67-76`; `NOTES.md` §7; `docs/CERTIFICATION-GUIDE.md` §2–3 (documents `node|condition`; see Q-001).
- `estate-RELEASE-1/baselines/soc-ir-tabletop-profile.json`, `article-buddy-profile.json`. Commits `aec8d2f`, `a14d415`.
