# Post-v1 Backlog

Items discovered during v1 closure and first pilot. DO NOT apply these to v1 spec or implementation. These are candidates for v1.1 or v2.

## Classification Key

- **A**: Closed v1 improvement (unrelated to portability or architecture)
- **B**: v1.1 usability fix (small, no spec change)
- **C**: Portability blocker (breaks standalone use)
- **D**: Architecture / v2 candidate (needs spec change or new design)

## Triage Table

| ID | Item | Class | Spec Change? | Notes |
|----|------|-------|-------------|-------|
| P-01 | SKILL.md references state-schema.md not in consumer baseline | **C** | No | Only real portability blocker. state.yaml init schema not inline in SKILL.md. Fix: embed schema template in SKILL.md. |
| P-02 | Frame data not persisted before Synthesize | **B** | No | Session interruption between Frame and Synthesize loses data. Fix: write spec/_meta/frame-notes.md during Frame. |
| P-03 | doc-format.md title says "Spec Builder v1" in consumer projects | **A** | No | Cosmetic. Framework file naming convention needed. Low priority. |
| P-04 | Vacuous truth not documented in state schema | **B** | No | Add clarifying note to SKILL.md. Trivial fix. |
| D-01 | Individual stage commands (/spec-frame etc.) | **D** | Yes | v2 feature. Requires new skill files and guard logic. |
| D-02 | File-based subagent output | **D** | Yes | Alternative to prompt-defined return. Needs agent-roles.md change. |
| D-03 | CLAUDE.md @import strategy optimization | **B** | No | Current @import of overview.md works but could be refined. |
| D-04 | Target project spec template standardization | **D** | Yes | Define what documents Synthesize creates per project type. |
| D-05 | Skill/agent prompt tuning | **A** | No | Iterative improvement based on usage. No structural change. |
| D-06 | Multi-session continuity testing | **A** | No | Testing only. No code or spec change. |
| OQ-001 | CLAUDE.md content design | **B** | No | Refinement of existing CLAUDE.md. |
| OQ-002 | Skill prompt refinement | **A** | No | Iterative prompt improvement. |
| OQ-003 | Agent prompt refinement | **A** | No | Iterative prompt improvement. |
| OQ-004 | Target project spec document set | **D** | Yes | Same as D-04. |
| OQ-005 | Spec-to-implementation bridge | **B** | No | CLAUDE.md already has basic bridge. Needs validation. |
| OQ-006 | Multi-session continuity | **A** | No | Same as D-06. |

## Summary by Class

- **A (closed v1 improvement)**: P-03, D-05, D-06, OQ-002, OQ-003, OQ-006 — 6 items, no urgency
- **B (v1.1 usability fix)**: P-02, P-04, D-03, OQ-001, OQ-005 — 5 items, small fixes
- **C (portability blocker)**: P-01 — 1 item, must fix before claiming "standalone portable"
- **D (v2 candidate)**: D-01, D-02, D-04, OQ-004 — 4 items, need spec changes
