---
title: Spec Builder v1 - Open Questions
responsibility: Track all unresolved items with blocker classification
ssot_scope: Questions that remain unanswered, their blocking status, and resolution conditions
depends_on:
  - ./overview.md
  - ./workflow.md
  - ./skill-interface.md
  - ./agent-roles.md
---

## SSOT Scope

This document is the single source of truth for all unresolved questions about Spec Builder v1. Every open question MUST be listed here with its blocker status. Questions resolved during the [workflow](./workflow.md) are moved to the Resolved section with their answer.

## Open Questions

### OQ-001: CLAUDE.md Content Design

- Question: What specific rules and structure should the CLAUDE.md file contain for a project using Spec Builder?
- Blocker: No (spec documents can be finalized without this; CLAUDE.md is an implementation artifact)
- Context: CLAUDE.md must reference spec/ as SSOT, enforce pre-implementation spec checks, and use @import syntax. Per Claude Code best practices, CLAUDE.md SHOULD @import only spec/overview.md (not all spec documents) to avoid context bloat. Other spec documents are read on demand by the Orchestrator. The exact CLAUDE.md content is implementation work.
- Related: [overview.md](./overview.md) (product form), [skill-interface.md](./skill-interface.md) (skill definitions)
- Unblock condition: Spec documents are frozen and implementation planning begins

### OQ-002: Skill Prompt Content

- Question: What is the exact prompt text for each SKILL.md file (/spec, /spec-status, /spec-change)?
- Blocker: No (skill contracts are defined in [skill-interface.md](./skill-interface.md); prompt text is implementation)
- Context: Skill-interface.md defines WHAT each skill does. The actual SKILL.md files that implement the behavior are implementation artifacts.
- Unblock condition: Spec documents are frozen and implementation begins

### OQ-003: Agent Prompt Content

- Question: What is the exact prompt text for Researcher and Validator agent definitions?
- Blocker: No (agent contracts are defined in [agent-roles.md](./agent-roles.md); prompt text is implementation)
- Context: Agent-roles.md defines responsibilities, inputs, outputs, and forbidden actions. The actual `.claude/agents/*.md` files are implementation artifacts.
- Unblock condition: Spec documents are frozen and implementation begins

### OQ-004: Target Project Spec Document Set

- Question: What exact documents does Spec Builder produce for the TARGET project (not Spec Builder itself)?
- Blocker: No (the workflow produces documents appropriate to the target project; the exact set is determined during the Synthesize stage of each target project's spec-building run)
- Context: The current spec/ documents are for Spec Builder itself. When Spec Builder is used on a different project, the Synthesize stage determines what documents that project needs. The doc-format.md rules apply universally.
- Unblock condition: First real usage of Spec Builder on a target project

### OQ-005: Spec-to-Implementation Bridge

- Question: How does the implementation-stage Claude Code session know to read and follow the spec documents?
- Blocker: No (this is solved by CLAUDE.md configuration during implementation setup)
- Context: The basic answer is "CLAUDE.md references spec/ and enforces spec-first behavior." The exact mechanism (which @imports, which rules) is part of OQ-001.
- Related: [overview.md](./overview.md) (consumption model)
- Unblock condition: Resolved together with OQ-001

### OQ-006: Multi-Session Continuity

- Question: When a spec-building conversation spans multiple Claude Code sessions, how reliably does the Orchestrator resume from state.yaml?
- Blocker: No (state.yaml is designed for this, but real-world testing is needed)
- Context: state.yaml provides gate status and decision index. The Orchestrator reads state.yaml at session start and continues. Whether this is sufficient or additional context preservation is needed can only be determined through usage.
- Unblock condition: First multi-session test of the workflow

## Resolved Questions

(None yet - questions move here when answered, with their resolution recorded)
