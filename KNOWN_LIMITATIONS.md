# Known Limitations - Spec Builder v1

## Intentional Non-Goals

These are deliberate v1 scope boundaries, not bugs:

- No existing codebase analysis (input is free-text ideas only)
- No code generation (output is specification documents only)
- No standalone CLI or web UI (runs inside Claude Code only)
- No multi-user collaboration
- No portable spec export (same-repo consumption only)
- No browser extension or IDE plugin

## Open Questions (from spec/open-questions.md)

These are unresolved items that were classified as non-blockers during spec development. They do not prevent v1 usage but may affect future iterations.

### OQ-001: CLAUDE.md Content Design
- Impact: The current CLAUDE.md is functional but minimal. Optimization of @import strategy and rule density may improve Orchestrator behavior.
- Workaround: The current CLAUDE.md works. Refine based on usage feedback.

### OQ-002: Skill Prompt Content
- Impact: Skill prompts were written based on spec contracts. They may need tuning for edge cases discovered in real usage.
- Workaround: Iterate on SKILL.md content based on observed behavior.

### OQ-003: Agent Prompt Content
- Impact: Same as OQ-002. Agent prompts may need tuning.
- Workaround: Iterate on agent .md content based on observed behavior.

### OQ-004: Target Project Spec Document Set
- Impact: The exact documents Spec Builder produces for a target project are not predefined. The Synthesize stage determines them per project.
- Workaround: doc-format.md provides universal rules. The Orchestrator creates project-appropriate documents during Synthesize.

### OQ-005: Spec-to-Implementation Bridge
- Impact: How the implementation-phase Claude Code session discovers and follows spec documents depends on CLAUDE.md configuration.
- Workaround: The current CLAUDE.md @imports spec/overview.md and lists all spec document paths.

### OQ-006: Multi-Session Continuity
- Impact: When a spec-building conversation spans multiple Claude Code sessions, the Orchestrator resumes from state.yaml. Whether this preserves enough context for smooth continuation is unverified at scale.
- Workaround: state.yaml provides gate status and decision index. For complex projects, users may need to provide brief context when resuming.

## Known Technical Constraints

- **YAML editing risk**: Claude Code's Edit tool can introduce whitespace errors in YAML. The /spec SKILL.md instructs the Orchestrator to use Write (full rewrite) instead of Edit for state.yaml.
- **Read tool limit**: Claude Code's Read tool has a 25,000 token hard limit per invocation. Spec documents must stay under 500 lines (enforced by doc-format.md).
- **Subagent context**: Subagents receive a fresh context window with no parent conversation history. The Orchestrator must include all necessary context in the subagent prompt.
- **No structured output**: Claude Code subagents do not support structured output schemas. Output format is enforced via prompt instructions only.
