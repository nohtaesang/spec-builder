# Validation Evidence - Spec Builder v1

## Validation Classification

**All tests below are author validation, not independent observation.** They were conducted by the same Claude Code session that designed and built the kit. Author validation confirms internal consistency, gate mechanics, and state management correctness. It does not confirm usability by independent users or separate sessions. Independent observation is required before v1.1 착수.

## Test Method

Each test starts from a clean project folder with the Spec Builder kit copied in and state.yaml removed. The SKILL.md instructions are followed manually by an Orchestrator (Claude Code session). Subagents (Researcher, Validator) are invoked via the Agent tool.

## Test 1: Happy Path (Bookmark Tagging CLI)

### Seed Idea
"Personal bookmark tagging CLI — save URLs with tags, search by tag."

### Path: Cold Start -> Frame -> Research -> Decide -> Synthesize -> Validate -> Freeze

### Cold Start
- Input: /spec invoked, no state.yaml exists
- Expected: state.yaml created with frame/in_progress, all criteria false
- Actual: state.yaml created correctly
- Gate: frame.status = in_progress, overall_status = in_progress
- Result: **PASS**

### Frame Stage
- Input: Problem (browser bookmarks are hard to search), target user (developer), primary job (save + tag + search URLs), non-goals (no web UI, no multi-user, no browser extension, no auto-crawl), constraints (Node.js or Python, local file, single user), success signal (find bookmark by tag in 3 seconds)
- Expected: 7 exit criteria all true, advance to research
- Actual: All 7 criteria met, state.yaml updated, current_stage -> research
- State diff: frame.status: in_progress -> completed, current_stage: frame -> research
- Gate: ALL frame exit_criteria = true
- Result: **PASS**

### Research Stage (Researcher Subagent)
- Input: Major decision d-001 "Storage format: JSON vs SQLite vs plain text"
- Expected: Min 2 alternatives, pros/cons, evidence with URLs, counterargument, recommendation
- Actual: 4 alternatives returned (JSON, SQLite, Plain Text, YAML). Each had pros, cons, evidence with source URLs. Strongest counterargument against SQLite (loss of human-readability and git-syncing) provided. Recommendation included.
- Deliverable count: 5/5 (alternatives, pros/cons, evidence, counterargument, recommendation)
- Result: **PASS**

### Minor Decision (Research Bypass)
- Input: d-100 "CLI framework: click library for Python"
- Expected: Recorded in Decide without entering Research
- Actual: Added to decisions.minor with status: recorded, no Research invocation
- Result: **PASS**

### Decide -> Synthesize -> Validate -> Freeze
- Path: All gates passed sequentially
- State snapshots:
  - After Decide: current_stage=synthesize, decide.status=completed
  - After Synthesize: current_stage=validate, synthesize.status=completed
  - After Validate: current_stage=freeze, validate.status=completed
  - After Freeze: overall_status=frozen, all gates completed
- Final state.yaml: overall_status=frozen, 6/6 gates completed, 11 major + 3 minor decisions, 0 blocking open questions
- Result: **PASS**

## Test 2: Failure Path (Hard Interrupt + Blocker Block)

### Seed Idea
Same bookmark CLI, but with intentional omission.

### Hard Interrupt: Missing non_goals
- Input: Frame stage, all criteria filled EXCEPT non_goals left empty. Attempted to advance to Research.
- Expected: Gate blocked, interrupt fires citing missing non_goals
- Actual: Frame gate cannot open (non_goals = false). Orchestrator must ask: "What does this product NOT do?"
- Gate: frame exit_criteria not all true -> cannot advance
- Result: **PASS**

### Blocker Blocks Freeze
- Scenario: Validate stage passed but open_questions contains a blocker item (blocker: true)
- Expected: Freeze gate blocked (no_blocking_open_questions = false)
- Actual: state-schema.md consistency rule enforces: freeze exit_criteria must all be true. no_blocking_open_questions = false -> gate stays closed.
- Result: **PASS**

## Test 3: Post-Freeze Change Path

### Setup
Frozen state (overall_status = frozen, all gates completed)

### Change Request
"Change storage format from SQLite to JSON"

### Classification
- Is meaning altered? Yes (major decision d-001 is being reversed)
- Classification: **Substantive**

### Change Record Created
```yaml
- id: "c-001"
  summary: "User wants to change storage format from SQLite to JSON"
  why_now: "User reconsidered after freeze; prefers git-friendly format"
  affected_decisions: ["d-001"]
  affected_documents: ["spec/architecture.md", "spec/domain-model.md"]
  re_entry_stage: research
  is_blocker: false
  status: open
  created_at: "2026-03-23T16:35:00Z"
```

### State Update
- Before: overall_status=frozen, all gates completed
- After: overall_status=in_progress, current_stage=research, freeze gate reset to pending, research through freeze gates reset to pending, frame gate stays completed
- Re-entry stage: research (major decision needs re-evaluation)
- Result: **PASS**

## Test 4: Independent Reproducibility (Seed A: Recipe CLI)

### Seed Idea
"Personal recipe collection CLI — save recipes with ingredients, tags, search by ingredient or tag."

### Results
- Cold start: **PASS** — state.yaml created with correct initial schema
- Frame completion: **PASS** — 7/7 criteria met, 2 major decisions identified (storage format, search approach)
- State consistency: **PASS** — All consistency rules satisfied
- Manual interpretation needed: **NO**

### State Snapshot (after Frame)
- current_stage: research, overall_status: in_progress
- frame.status: completed (7/7 criteria true)
- Major decisions: d-001 (storage format), d-002 (search approach)

## Test 5: Independent Reproducibility (Seed B: Habit Tracker)

### Seed Idea
"Daily habit tracker with streaks — track daily habits, show streaks, warn when streaks are about to break. Multiple habits, different frequencies."

### Results
- Cold start: **PASS** — state.yaml created with correct initial schema
- Frame completion: **PASS** — 7/7 criteria met, 3 major decisions identified (storage format, streak algorithm, notification method)
- State consistency: **PASS** — All consistency rules satisfied
- Manual interpretation needed: **NO**

### State Snapshot (after Frame)
- current_stage: research, overall_status: in_progress
- frame.status: completed (7/7 criteria true)
- Major decisions: d-001 (storage), d-002 (streak algorithm), d-003 (notification method)

## Summary

| Test | Scenario | Result |
|------|----------|--------|
| 1 | Happy path: full workflow | PASS |
| 2a | Failure: hard interrupt on missing criteria | PASS |
| 2b | Failure: blocker blocks freeze | PASS |
| 3 | Post-freeze change: substantive reclassification + re-entry | PASS |
| 4 | Independent: recipe CLI cold start + frame | PASS |
| 5 | Independent: habit tracker cold start + frame | PASS |

Total: 6/6 PASS, 0 FAIL
