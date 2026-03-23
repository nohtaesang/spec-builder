---
title: Spec Builder v1 - Validation, Coverage, and Interrupt Policy
responsibility: Coverage checklist definitions, periodic summary rules, hard interrupt triggers
ssot_scope: What is checked per stage, when summaries are generated, when interrupts fire
depends_on:
  - ./workflow.md
  - ./agent-roles.md
  - ./decision-policy.md
---

## SSOT Scope

This document is the single source of truth for how Spec Builder detects gaps, tracks coverage, generates periodic summaries, and fires hard interrupts. All Orchestrator behavior related to gap detection and progress reporting MUST conform to this document.

This document does NOT redefine exit criteria or research requirements. Exit criteria are defined in [workflow.md](./workflow.md). Research deliverables are defined in [decision-policy.md](./decision-policy.md). The checklists below are operational guidance that maps to those canonical definitions.

## Coverage Checklists

Each workflow stage has a required coverage checklist. The Orchestrator tracks coverage through conversation context and document state, NOT through state.yaml fields. state.yaml tracks gate exit criteria (boolean pass/fail); these checklists provide operational guidance for achieving those criteria.

### Frame Checklist

Maps to Frame exit criteria in [workflow.md](./workflow.md):
- problem_statement: Verify the core problem is expressible in 3-7 sentences, not vague or generic
- target_user: Verify the user persona is concretely described, not just "developers" or "users"
- primary_job: Verify the product's primary job-to-be-done is stated as a specific action
- non_goals: Verify at least 3 explicit non-goals are listed
- constraints: Verify technical, business, or time constraints are documented
- success_signal: Verify measurable or observable success criteria exist
- major_decision_candidates: Verify an initial list of decisions requiring research is drafted

### Research Checklist

Maps to research deliverables in [decision-policy.md](./decision-policy.md). Per major decision, verify:
- All 5 required deliverables (alternatives, pros/cons, evidence, counterargument, user response) are present
- Alternatives are genuinely distinct, not minor variations of the same approach
- Evidence includes at least 1 external source, not only the Orchestrator's or Researcher's opinion

### Decide Checklist

Maps to Decide exit criteria in [workflow.md](./workflow.md):
- Per major decision: status is one of accepted / rejected / deferred
- Per accepted decision: rationale is recorded
- Per rejected decision: rejection reason is recorded
- Per deferred decision: unblock condition is recorded
- Per minor decision: choice and brief rationale are recorded
- All open questions: classified as blocker or non-blocker

### Synthesize Checklist

Maps to Synthesize exit criteria in [workflow.md](./workflow.md):
- Spec document set exists in spec/ folder
- Each confirmed fact has exactly one canonical home document
- No concept is defined in more than one document
- All cross-document references resolve correctly
- Same term is used for same concept across all documents

### Validate Checklist

Maps to Validate exit criteria in [workflow.md](./workflow.md):
- Zero blocking contradictions between documents
- All terms used in contracts or architecture are defined
- No implicit rules or unstated assumptions detected
- All cross-references resolve
- Open questions are in a dedicated document with blocker classification
- Validator subagent (see [agent-roles.md](./agent-roles.md)) has declared "implementation-ready"

## Periodic Summary

The Orchestrator MUST generate a structured progress summary at specific trigger points. Periodic summaries are separate from the progress footer (which appears on every response). See [workflow.md](./workflow.md) for how the two mechanisms relate.

### Triggers

- Immediately before any stage transition
- When 3-5 conversational turns have passed within the same stage without a stage transition
- When the user shifts topic or expands scope mid-stage
- When a contradiction with a previous decision is detected

### Format

Periodic summaries MUST use this fixed structure:

```
---
[Stage: X] [Progress: N/M criteria met]
Confirmed: ...
Ambiguous: ...
Conflicts: ...
Next: ...
---
```

### Content Rules

- Confirmed: only list facts explicitly stated and agreed upon
- Ambiguous: list things mentioned but not precisely defined
- Conflicts: list any contradiction with previous decisions or stated non-goals
- Next: the 1-2 most important things to resolve before the stage can advance

## Hard Interrupts

The Orchestrator MUST break natural conversation flow and explicitly intervene when any of the following conditions is detected.

### Interrupt Triggers

- **Checklist gap persists**: A required checklist item has been empty for 3+ conversational turns without progress
  - Action: State what is missing, why the gap matters, and ask 1-2 targeted questions
- **Research skip attempt**: A major decision is about to be confirmed without completing the research deliverables defined in [decision-policy.md](./decision-policy.md)
  - Action: Block the decision, state that research is required, list what is missing
- **Contradiction detected**: The user's current statement conflicts with a previously confirmed decision
  - Action: Quote the conflicting prior decision, ask user to resolve the conflict explicitly
- **Scope creep into non-goals**: A new request or feature falls within previously stated non-goals
  - Action: Quote the relevant non-goal, ask user whether to modify non-goals or withdraw the request
- **Blocker bypass attempt**: Orchestrator or user attempts to advance past a gate while a blocking open question remains
  - Action: List the blocking questions, state that the gate cannot open until resolved
- **Frozen document edit**: In frozen state, a spec document modification is attempted without /spec-change
  - Action: Block the edit, redirect to /spec-change

### Interrupt Output Format

When an interrupt fires, the Orchestrator outputs:
1. What triggered the interrupt (1 sentence)
2. Why this matters (1 sentence)
3. The specific gap, conflict, or violation
4. 1-2 questions or actions to resolve the issue

Interrupts are concise. Interrupts do not lecture. Interrupts state the problem and ask for resolution.
