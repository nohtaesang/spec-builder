---
title: Spec Builder v1 - State Schema
responsibility: Canonical schema for spec/_meta/state.yaml
ssot_scope: What fields exist in state.yaml, their types, allowed values, update rules
depends_on:
  - ./workflow.md
  - ./decision-policy.md
---

## SSOT Scope

This document is the single source of truth for the structure and semantics of `spec/_meta/state.yaml`. The state file is the workflow's runtime SSOT. All skills and the Orchestrator MUST read and update the state file according to this schema. Exit criteria field names mirror those defined in [workflow.md](./workflow.md); decision classification follows [decision-policy.md](./decision-policy.md).

## Purpose

state.yaml tracks workflow gate progress, decision status, and open questions. state.yaml does NOT track:
- Coverage details (determined by reading documents and conversation)
- Contradiction lists (determined by Validator at runtime)
- Topic shifts or conversation metadata
- Document content summaries

state.yaml is a gate-judgment file, not a conversation log.

## Schema

```yaml
version: "1.0"

workflow:
  current_stage: frame | research | decide | synthesize | validate | freeze
  overall_status: not_started | in_progress | blocked | frozen
  started_at: ISO 8601 timestamp or null
  last_updated_at: ISO 8601 timestamp

gates:
  frame:
    status: pending | in_progress | completed
    completed_at: ISO 8601 timestamp or null
    exit_criteria:
      problem_statement: boolean
      target_user: boolean
      primary_job: boolean
      non_goals: boolean
      constraints: boolean
      success_signal: boolean
      major_decision_candidates: boolean
  research:
    status: pending | in_progress | completed
    completed_at: ISO 8601 timestamp or null
    exit_criteria:
      major_decisions_identified: boolean
      all_major_decisions_researched: boolean
  decide:
    status: pending | in_progress | completed
    completed_at: ISO 8601 timestamp or null
    exit_criteria:
      all_decisions_resolved: boolean
      deferred_have_unblock_conditions: boolean
      open_questions_classified: boolean
  synthesize:
    status: pending | in_progress | completed
    completed_at: ISO 8601 timestamp or null
    exit_criteria:
      artifact_set_created: boolean
      no_duplicate_definitions: boolean
      cross_references_consistent: boolean
      terminology_consistent: boolean
  validate:
    status: pending | in_progress | completed
    completed_at: ISO 8601 timestamp or null
    exit_criteria:
      no_blocking_contradictions: boolean
      key_terms_defined: boolean
      implementation_checklist_passed: boolean
      open_questions_separated: boolean
      validator_approved: boolean
  freeze:
    status: pending | in_progress | completed
    completed_at: ISO 8601 timestamp or null
    exit_criteria:
      no_blocking_open_questions: boolean
      change_control_rule_stated: boolean
      user_approved: boolean

decisions:
  major:
    - id: string (format: "d-NNN")
      summary: string
      status: open | researched | accepted | rejected | deferred
  minor:
    - id: string (format: "d-NNN")
      summary: string
      status: recorded

open_questions:
  - id: string (format: "q-NNN")
    question: string
    blocker: boolean
    raised_at_stage: stage name
    resolved: boolean

changes:
  # Post-freeze only. Substantive changes are appended here.
  # See change-policy.md for required fields per change record.
  - id: string (format: "c-NNN")
    summary: string
    why_now: string
    affected_decisions: list of decision IDs
    affected_documents: list of document paths
    re_entry_stage: stage name
    is_blocker: boolean
    status: open | applied | rejected
    created_at: ISO 8601 timestamp
```

## Update Rules

- state.yaml MUST be read at the start of every /spec, /spec-status, and /spec-change invocation
- state.yaml MUST be updated whenever:
  - A gate exit criterion changes from false to true
  - A stage status changes (pending -> in_progress -> completed)
  - A decision is added, classified, or resolved
  - An open question is added, classified, or resolved
  - overall_status changes
  - A post-freeze change record is added
- state.yaml MUST NOT be updated without a corresponding real change in workflow state
- Timestamps use ISO 8601 format with timezone
- Decision IDs use the format "d-NNN" (sequential, zero-padded to 3 digits)
- Open question IDs use the format "q-NNN" (sequential, zero-padded to 3 digits)
- Change IDs use the format "c-NNN" (sequential, zero-padded to 3 digits)

## Consistency Rules

- If current_stage is X, then all stages before X MUST have status = completed
- If overall_status is frozen, then all gates MUST have status = completed
- When a post-freeze substantive change triggers re-entry, overall_status reverts to in_progress and the freeze gate resets to pending. See [change-policy.md](./change-policy.md) for the full re-entry procedure.
- If a gate has status = completed, ALL of its exit_criteria MUST be true
- The decisions list in state.yaml is an index only; full decision details live in spec documents
