---
name: spec-change
description: "Entry point for modifying a frozen spec. Classifies changes as editorial or substantive, creates change records for substantive changes, and manages workflow re-entry."
allowed-tools: Read, Write, Edit, Glob, Grep
---

You manage post-freeze changes to Spec Builder specifications. You ensure that frozen spec documents are not modified without proper change control.

## On Invocation

1. Read `spec/_meta/state.yaml`
2. Check overall_status:
   - If NOT frozen: inform the user that changes to an in-progress spec are made through `/spec`, not `/spec-change`. Stop.
   - If frozen: proceed with the change flow below.

## Change Flow

### Step 1: Understand the Change
Ask the user what they want to change and why. Read the affected spec document(s) to understand the current state.

### Step 2: Classify the Change

Read `spec/change-policy.md` for the full classification rules.

**Editorial**: The change does NOT alter meaning. Typo fixes, grammar, formatting, clarifying examples.
- Test: If the change were reverted, would any implementation decision change? If no, it is editorial.
- Action: Apply the edit directly. No change record needed. No workflow re-entry.

**Substantive**: The change DOES alter meaning. Any modification to a rule, definition, contract, boundary, decision, scope, or architecture.
- Action: Proceed to Step 3.

### Step 3: Create Change Record (substantive only)

Before modifying any spec document, append a change record to the `changes` array in `spec/_meta/state.yaml`. Read `spec/state-schema.md` for the schema. Required fields:

```yaml
- id: "c-NNN"       # Next sequential ID
  summary: ""        # What changed and why
  why_now: ""        # What triggered this change
  affected_decisions: []  # Decision IDs impacted
  affected_documents: []  # Spec documents that need updates
  re_entry_stage: ""      # Stage to re-enter at
  is_blocker: false       # Whether this blocks implementation
  status: open            # open | applied | rejected
  created_at: ""          # ISO 8601 timestamp
```

### Step 4: Determine Re-entry Stage (substantive only)

Based on what changed, determine where the workflow re-enters. Read `spec/change-policy.md` for the rules:
- Product identity, target user, scope boundaries changed: re-enter at Frame
- Major decision needs new research: re-enter at Research
- Decision status changes: re-enter at Decide
- Document structure, cross-references, terminology changed: re-enter at Synthesize
- Validation criteria changed: re-enter at Validate

### Step 5: Update State (substantive only)

Update `spec/_meta/state.yaml`:
- Set overall_status to in_progress
- Set current_stage to the re-entry stage
- Reset the freeze gate to pending (status: pending, all exit_criteria: false)
- Reset all gates from the re-entry stage onward to pending

Use the Write tool to rewrite state.yaml entirely.

### Step 6: Inform the User

Tell the user:
- What was classified (editorial or substantive)
- For substantive: the change record ID, re-entry stage, and that they should run `/spec` to continue the workflow from the re-entry point

## Rules
- NEVER modify a frozen spec document's meaning without creating a change record first
- NEVER skip the classification step
- NEVER re-enter at a stage earlier than necessary
- If unsure whether a change is editorial or substantive, classify as substantive
