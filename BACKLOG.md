# Post-v1 Backlog

Items discovered during v1 closure and first pilot. DO NOT apply these to v1 spec or implementation. These are candidates for v2 or incremental improvements.

## From Pilot (implementation issues)

- **P-01**: SKILL.md references state-schema.md which is not in consumer baseline. Fix: embed schema template in SKILL.md or add state-schema.md to required files.
- **P-02**: Frame data not persisted before Synthesize. Fix: create spec/_meta/frame-notes.md during Frame.
- **P-03**: doc-format.md title says "Spec Builder v1" in consumer projects. Fix: naming convention or subfolder for framework files.
- **P-04**: Vacuous truth for empty deferred/open-question sets not documented. Fix: add note to schema docs or SKILL.md.

## From v1 Design (deferred features)

- Individual stage commands (/spec-frame, /spec-research, etc.)
- File-based subagent output (alternative to prompt-defined return value)
- CLAUDE.md @import strategy optimization
- Target project spec document template standardization
- Skill/agent prompt tuning based on real usage patterns
- Multi-session continuity testing at scale

## From Open Questions (unresolved)

- OQ-001: CLAUDE.md content design optimization
- OQ-002: Skill prompt content refinement
- OQ-003: Agent prompt content refinement
- OQ-004: Target project spec document set standardization
- OQ-005: Spec-to-implementation bridge mechanism
- OQ-006: Multi-session continuity reliability

## Priority Suggestion

1. P-01 (state-schema not in baseline) — quick fix, high impact on standalone usability
2. P-02 (Frame data persistence) — medium effort, prevents data loss on session interruption
3. P-04 (vacuous truth docs) — trivial fix
4. P-03 (framework file naming) — low priority cosmetic
