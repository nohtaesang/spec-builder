---
title: Spec Builder v1 - Workflow Definition
responsibility: Canonical workflow stages, gate conditions, transition rules
ssot_scope: Stage definitions, entry/exit criteria, stage ordering, transition logic
depends_on:
  - ./overview.md
  - ./decision-policy.md
---

## SSOT Scope

This document is the single source of truth for Spec Builder's workflow stages, their ordering, gate conditions, and transition rules. All stage-related behavior in skills and agents MUST conform to this document.

Exit criteria defined here are the canonical source. [state-schema.md](./state-schema.md) mirrors these as boolean fields; [validation-policy.md](./validation-policy.md) provides operational checklists that map to these criteria. In case of conflict, this document wins.

## Canonical Workflow

Spec Builder follows a fixed 6-stage linear workflow. Stages MUST be completed in order. Skipping stages is not permitted.

```
Frame -> Research -> Decide -> Synthesize -> Validate -> Freeze
```

## Stage Definitions

### Frame

- Purpose: Transform the user's free-text idea into a bounded problem definition, as described in [overview.md](./overview.md) (problem statement, target user, primary job, non-goals, success criteria)
- Actor: Orchestrator (direct conversation with user)
- Entry condition: Workflow started (overall_status = in_progress, no prior stage completed)
- Activities:
  - Receive user's raw idea or planning text
  - Ask targeted questions to extract problem, target user, primary job, constraints
  - Identify what is NOT in scope (non-goals)
  - Define success signals
  - Produce initial list of major decision point candidates for the Research stage
- Exit criteria (ALL MUST be true):
  - problem_statement: Problem is expressible in 3-7 sentences
  - target_user: Target user is concretely defined
  - primary_job: Primary job of the product is stated
  - non_goals: Non-goals are explicitly listed
  - constraints: Technical, business, or time constraints are recorded
  - success_signal: How success is measured is defined
  - major_decision_candidates: Initial list of decision points exists
- Gate rule: ALL exit criteria MUST be true before advancing. If any criterion is missing, Orchestrator MUST ask the user to fill the gap before proceeding.

### Research

- Purpose: Investigate alternatives and gather evidence for every major decision
- Actors: Orchestrator + Researcher subagent
- Entry condition: Frame gate completed
- Activities:
  - Finalize the list of major decision points (from Frame candidates)
  - For each major decision, invoke the Researcher subagent to collect the 5 required deliverables defined in [decision-policy.md](./decision-policy.md)
  - Orchestrator presents research results and counterarguments to the user
  - User MUST respond to each counterargument explicitly (accept, refute, or acknowledge)
- Exit criteria (ALL MUST be true):
  - major_decisions_identified: All major decisions are listed
  - all_major_decisions_researched: Every major decision has all 5 required deliverables per [decision-policy.md](./decision-policy.md)
- Gate rule: No major decision may proceed to Decide without completing research. Minor decisions skip the Research stage entirely per [decision-policy.md](./decision-policy.md).

### Decide

- Purpose: Make explicit choices for all decision points and record rationale
- Actor: Orchestrator (direct conversation with user)
- Entry condition: Research gate completed
- Activities:
  - For each major decision: user selects accepted, rejected, or deferred
  - Record rationale for each accepted decision
  - Record rejection reason for each rejected alternative
  - Record unblock condition for each deferred decision
  - Record minor decisions with brief rationale (no research required)
  - Classify all open questions as blocker or non-blocker
- Exit criteria (ALL MUST be true):
  - all_decisions_resolved: Every major and minor decision has status (accepted/rejected/deferred)
  - deferred_have_unblock_conditions: Every deferred decision has an unblock condition
  - open_questions_classified: Every open question is classified as blocker or non-blocker
- Gate rule: No unresolved major decision may pass. Deferred decisions MUST have unblock conditions.

### Synthesize

- Purpose: Structure all confirmed facts into a SSOT document set
- Actor: Orchestrator
- Entry condition: Decide gate completed
- Activities:
  - Create the spec/ document set based on confirmed decisions and Frame results
  - Assign each fact to exactly one document (canonical home)
  - Eliminate duplicate definitions across documents
  - Establish cross-references between documents using relative links
  - Ensure terminology consistency across all documents
- Exit criteria (ALL MUST be true):
  - artifact_set_created: Spec document set exists in spec/ folder
  - no_duplicate_definitions: No concept is defined in more than one document
  - cross_references_consistent: All inter-document references resolve correctly
  - terminology_consistent: Same term is used for same concept everywhere
- Gate rule: Validator subagent is called to verify exit criteria before advancing.

### Validate

- Purpose: Verify the spec document set is complete, consistent, and implementation-ready
- Actors: Orchestrator + Validator subagent
- Entry condition: Synthesize gate completed
- Activities:
  - Validator subagent reads entire spec/ document set and checks:
    - No blocking contradictions between documents
    - All key terms, states, and contracts are defined
    - No implicit rules or unstated assumptions
    - All references resolve correctly
    - Open questions are separated and classified
  - Validator produces a validation report
  - If blocking issues exist, Orchestrator routes back to the appropriate stage for repair
- Exit criteria (ALL MUST be true):
  - no_blocking_contradictions: Zero blocking-level contradictions
  - key_terms_defined: All terms used in contracts/architecture are defined
  - implementation_checklist_passed: Validator confirms "implementation start possible"
  - open_questions_separated: Open questions are in a dedicated document with blocker classification
  - validator_approved: Validator subagent explicitly declares "implementation-ready"
- Gate rule: If Validator reports blocking issues, workflow returns to the stage responsible for the issue. Freeze is not reachable until Validator approves.

### Freeze

- Purpose: Declare the spec document set as the implementation baseline
- Actor: Orchestrator
- Entry condition: Validate gate completed
- Activities:
  - Present final summary to user
  - State the change control rule: post-freeze changes MUST go through /spec-change
  - Obtain explicit user approval
  - Set overall_status to frozen in state.yaml
- Exit criteria (ALL MUST be true):
  - no_blocking_open_questions: No open question classified as blocker remains
  - change_control_rule_stated: Change policy is recorded
  - user_approved: User has explicitly approved the baseline
- Gate rule: Freeze is irreversible within the current workflow pass. Changes after freeze MUST use the change workflow defined in [change-policy.md](./change-policy.md).

## Stage Transition Rules

- Transitions are forward-only during normal flow: Frame -> Research -> Decide -> Synthesize -> Validate -> Freeze
- Backward transitions are allowed only when:
  - Validate finds blocking issues (routes to responsible stage)
  - Post-freeze change workflow triggers re-entry (see [change-policy.md](./change-policy.md))
- The Orchestrator MUST update state.yaml on every stage transition
- The user does NOT need to know which stage they are in; the Orchestrator manages stage progression transparently

## Progress Reporting

The Orchestrator uses two distinct reporting mechanisms. These are separate and both are required.

### Progress Footer

- Frequency: On every Orchestrator response, without exception
- Content: Current stage name + 1-3 lines of key remaining gaps
- Purpose: Lightweight, constant orientation for the user
- Defined in: [skill-interface.md](./skill-interface.md) (/spec output contract)

### Periodic Summary

- Frequency: At specific trigger points (stage transitions, prolonged stages, topic shifts, contradictions)
- Content: Structured 4-part format (confirmed / ambiguous / conflicts / next)
- Purpose: Comprehensive progress snapshot at critical moments
- Defined in: [validation-policy.md](./validation-policy.md)
