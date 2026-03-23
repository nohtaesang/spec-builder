---
title: Spec Builder v1 - Post-Freeze Change Policy
responsibility: Rules for modifying spec documents after Freeze
ssot_scope: Change classification, change record requirements, re-entry rules
depends_on:
  - ./workflow.md
  - ./state-schema.md
---

## SSOT Scope

This document is the single source of truth for how spec documents may be changed after the Freeze stage. All post-freeze modifications MUST follow these rules.

## Principle

Freeze is not a suggestion. Once frozen, spec documents are the implementation baseline. Uncontrolled changes destroy the SSOT guarantee. Every meaningful change MUST be tracked and re-validated.

## Change Classes

Post-freeze changes are classified into exactly two classes.

### Editorial

- Definition: A change that does not alter meaning. Typo fixes, grammar corrections, formatting improvements, clarifying examples that do not change any rule or definition.
- Procedure: Direct edit is permitted. No change record required.
- Re-entry: None. No workflow stages are re-entered.
- Test: If the change were reverted, would any implementation decision change? If no, the change is editorial.

### Substantive

- Definition: A change that alters meaning. Any modification to a rule, definition, contract, boundary, decision, scope, or architecture.
- Procedure:
  1. Change record MUST be created in the `changes` array of state.yaml (see [state-schema.md](./state-schema.md)) before any document is modified
  2. Orchestrator assesses the impact scope
  3. Orchestrator determines the appropriate re-entry stage based on what changed
  4. overall_status in state.yaml is set back to in_progress; the freeze gate is reset to pending
  5. Workflow re-enters at the determined stage and proceeds forward through all subsequent stages including a new Freeze
- Re-entry stage determination:
  - If product identity, target user, or scope boundaries changed: re-enter at Frame
  - If a major decision needs new research or alternatives: re-enter at Research
  - If a decision's status changes (accepted -> rejected, deferred -> accepted): re-enter at Decide
  - If document structure, cross-references, or terminology changed: re-enter at Synthesize
  - If only validation criteria or checklists changed: re-enter at Validate
- After re-entry, ALL subsequent stages MUST be re-executed in order through Freeze

## Change Record Format

Every substantive change MUST have a change record appended to the `changes` array in state.yaml. The format is defined in [state-schema.md](./state-schema.md). Minimum required fields:

```yaml
- id: "c-001"
  summary: What changed and why
  why_now: What triggered this change
  affected_decisions: List of decision IDs impacted
  affected_documents: List of spec documents that need updates
  re_entry_stage: Which stage the workflow re-enters at
  is_blocker: Whether this blocks implementation
  status: open | applied | rejected
  created_at: ISO 8601 timestamp
```

## Prohibited Actions

- Directly editing a frozen spec document without a change record (for substantive changes)
- Changing a major decision without re-entering Research or Decide
- Skipping Validate after any substantive change
- Marking a change as editorial when meaning is altered
