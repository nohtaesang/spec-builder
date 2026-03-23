---
title: Spec Builder v1 - Skill Interface
responsibility: Definitions for user-facing skills (/spec, /spec-status, /spec-change)
ssot_scope: Skill inventory, input/output contracts, guard conditions
depends_on:
  - ./workflow.md
  - ./state-schema.md
  - ./change-policy.md
---

## SSOT Scope

This document is the single source of truth for Spec Builder's user-facing skills. All skill behavior MUST conform to the contracts defined here. This document defines WHAT each skill does, not HOW (actual SKILL.md prompt content is out of scope).

## Skill Inventory (v1)

Spec Builder v1 provides exactly 3 user-invocable skills:

1. `/spec` - Canonical workflow entry point
2. `/spec-status` - Workflow state inspector
3. `/spec-change` - Post-freeze change entry point

Skills are implemented as `.claude/skills/<name>/SKILL.md` files per Claude Code conventions.

## /spec

- Role: The single entry point for all normal workflow activity
- Guard: None (always available)
- Behavior on invocation:
  1. Read `spec/_meta/state.yaml`
  2. If state file does not exist: initialize workflow, begin Frame stage
  3. If workflow is in_progress: continue at current stage, resume from last known position
  4. If workflow is frozen: inform user that workflow is complete, suggest `/spec-change` for modifications or proceeding to implementation
  5. If workflow is blocked: show what is blocking and what action is needed
- Input: Optional free text from user. If provided, Orchestrator uses the text as context for the current stage.
- Output per response:
  - Stage-appropriate action (question, research presentation, decision request, document generation, validation report, or freeze confirmation)
  - Progress footer: current stage + key remaining gaps (1-3 lines, on every response). This is separate from the periodic summary defined in [validation-policy.md](./validation-policy.md), which is a structured 4-part snapshot at specific trigger points.
- State updates: Orchestrator MUST update state.yaml when stage transitions occur
- Key rules:
  - The user does not need to know which stage they are in
  - The Orchestrator transparently manages stage progression
  - Hard interrupts fire when checklist gaps, contradictions, or gate violations are detected (see [validation-policy.md](./validation-policy.md))

## /spec-status

- Role: Display current workflow state in a single view
- Guard: None (always available, even before workflow starts)
- Input: None
- Output (all items MUST be shown):
  - Current stage name and overall status
  - Gate completion status for each stage (completed / in_progress / pending)
  - Top missing coverage items for the current stage
  - Any detected contradictions
  - Blocking open questions
  - Next legal action the user can take
- State updates: None. This skill is read-only.

## /spec-change

- Role: Entry point for post-freeze spec modifications
- Guard: overall_status MUST be frozen. If not frozen, inform user that changes are made through the normal /spec flow.
- Input: User's description of the desired change
- Behavior on invocation:
  1. Read `spec/_meta/state.yaml` and confirm frozen status
  2. Ask user to describe the change
  3. Classify the change as editorial or substantive
  4. If editorial: apply directly, no change record needed
  5. If substantive: create change record in state.yaml changes array per [change-policy.md](./change-policy.md), determine re-entry stage, re-enter workflow at that stage
- Output: Change classification, impact assessment, and next action (direct edit or re-entry)
- State updates: For substantive changes, update state.yaml (overall_status back to in_progress, current_stage set to re-entry point, freeze gate reset to pending)

## Common Skill Rules

- Every skill MUST read state.yaml before taking any action
- Every skill MUST refuse to operate if state is inconsistent (e.g., stage says "research" but frame gate is not completed)
- Skills MUST NOT modify spec documents without going through the Orchestrator's workflow logic
- Skills MUST present clear error messages when guards block execution: what is wrong, what the current state is, and what action to take instead
