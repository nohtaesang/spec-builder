# v1.1 Candidate Changes

These are the highest-priority post-v1 changes. No implementation yet. Analysis only.

## Candidate 1: P-01 — Embed state.yaml schema in SKILL.md

### Problem
The /spec SKILL.md says "initialize it per spec/state-schema.md" but consumer projects do not have state-schema.md in their baseline. The Orchestrator cannot initialize state.yaml without the schema.

### Why excluded from v1
state-schema.md was created as a spec document for Spec Builder itself. The SKILL.md was written to reference it. When the baseline was defined (7 required files), state-schema.md was classified as "optional" (Spec Builder's own spec). The portability implication was missed.

### Impact
- Cold start in consumer projects fails if the Orchestrator follows SKILL.md literally
- In practice, the SKILL.md contains enough inline context (stage names, exit criteria names) that a capable Claude Code session can infer the schema. But this relies on inference, not specification.
- The other spec document references in SKILL.md (workflow.md, decision-policy.md, etc.) are supplementary — the key content is summarized inline. state-schema.md is the exception: no inline schema template exists.

### Proposed fix
Add a YAML code block to SKILL.md section "State Management" containing the full state.yaml initialization template. This makes SKILL.md self-contained for cold start without adding files to the baseline.

### Spec change required
No. This is an implementation change to SKILL.md (prompt content), not a policy change. agent-roles.md and skill-interface.md define WHAT, not the literal prompt text. OQ-002 (skill prompt content) already anticipated this kind of refinement.

### Backward compatibility risk
None. Adding content to SKILL.md does not break anything. Existing state.yaml files are unaffected.

## Candidate 2: P-02 — Persist Frame data before Synthesize

### Problem
Frame stage outputs (problem statement, target user, primary job, non-goals, constraints, success signal, decision candidates) exist only in conversation context until Synthesize creates spec documents. If the session is interrupted between Frame and Synthesize, this data is lost.

### Why excluded from v1
The spec (workflow.md) defines Frame's exit criteria but does not specify that Frame produces file artifacts. The workflow was designed as a conversation-first process where file artifacts are created during Synthesize. Session persistence was assumed to be handled by state.yaml (gate status) + conversation context.

### Impact
- Low risk for short sessions (Frame through Freeze in one session)
- Medium risk for complex projects where Frame takes multiple sessions
- state.yaml preserves gate status and decision list, but not the Frame answers themselves

### Proposed fix
During Frame, after all exit criteria are met but before advancing to Research, write a lightweight file `spec/_meta/frame-notes.md` containing the 7 Frame outputs in structured format. This file is consumed by Synthesize and can be used to resume if the session is interrupted.

### Spec change required
Technically no — the spec does not prohibit Frame from creating files. But workflow.md would benefit from a note: "Frame MAY produce a frame-notes artifact for session persistence." This is an editorial-level spec note, not a structural change.

### Backward compatibility risk
None. The new file is additive. Existing workflows without frame-notes.md continue to work.

## Candidate 3: P-04 — Document vacuous truth in state schema

### Problem
Decide gate criteria `deferred_have_unblock_conditions` and `open_questions_classified` are vacuously true when no deferred decisions or open questions exist. This is logically correct but not documented, potentially confusing validation tools or operators.

### Why excluded from v1
Oversight during state-schema.md design.

### Impact
Minimal. Logical correctness is maintained. Only confusion risk for human operators or strict validation tools.

### Proposed fix
Add to SKILL.md State Management section: "Boolean exit criteria that refer to empty sets (e.g., deferred_have_unblock_conditions when no decisions are deferred) are vacuously true. Set them to true."

### Spec change required
No. This is a documentation clarification in implementation (SKILL.md), not a policy change.

### Backward compatibility risk
None.
