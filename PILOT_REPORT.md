# First Pilot Report - Reading Log CLI

**Classification: Author validation (not independent observation).** This pilot was conducted by the same session that built the kit. Findings confirm mechanical correctness but do not constitute independent usability evidence.

Date: 2026-03-23
Seed idea: "Personal reading log CLI — record books, rate, tag, search, show stats"
Kit used: v1 baseline (7 required files)
Result: Full workflow completed (cold start through freeze), no fatal blockers.

## Findings

### No Spec Conflicts Found

The frozen spec and implementation kit did not contradict each other at any point. The 6-stage workflow, decision classification, gate logic, and state management all worked as designed.

### Implementation Issues (not spec conflicts)

These are issues in the v1 kit implementation, not in the spec design.

**P-01: SKILL.md references state-schema.md which is not in consumer projects**
- Severity: Medium
- The /spec SKILL.md says "initialize it per spec/state-schema.md" but consumer projects only have spec/doc-format.md. The Orchestrator must read state-schema.md from the spec-builder repo or have the schema embedded in the SKILL.md itself.
- Classification: Implementation bug (SKILL.md assumes a file that's not in baseline)
- Fix options: (a) embed state schema in SKILL.md, (b) add state-schema.md to required files, (c) inline the schema template in SKILL.md as a code block

**P-02: Frame data is not persisted before Synthesize**
- Severity: Low
- Frame outputs (problem, user, job, non-goals, constraints, success signal) only exist in conversation context until Synthesize creates documents. Session interruption could lose them.
- Classification: Design gap (not a spec conflict — the spec doesn't say Frame produces artifacts)
- Fix option: Create spec/_meta/frame-notes.md during Frame

**P-03: doc-format.md title says "Spec Builder v1" in consumer projects**
- Severity: Low
- The framework file lives in spec/ alongside project files. Users might confuse it with a project-specific document.
- Classification: UX issue
- Fix options: (a) use a naming convention like _doc-format.md, (b) move to spec/_framework/, (c) document that it's a framework file

**P-04: Vacuous truth not documented in state schema**
- Severity: Low
- deferred_have_unblock_conditions and open_questions_classified are vacuously true when no deferred decisions or open questions exist. Logically correct but potentially confusing.
- Classification: Documentation gap
- Fix: Add a note to state-schema.md or SKILL.md

### What Worked Well (no changes needed)

- Linear stage model: unambiguous, easy to follow
- Decision classification: 8 major criteria eliminated all routing ambiguity
- state.yaml as gate-judgment SSOT: clean separation from document content
- doc-format.md rules: produced consistent, Claude Code-friendly output
- Research deliverable checklist (5 items): clear definition of "researched"
- Cross-references between documents: no duplication

### Documentation Cost

8 reference file reads needed before producing output. Manageable but notable. The most critical reference was state-schema.md (without it, state.yaml cannot be initialized correctly).

## Verdict

- Fatal spec conflicts: **0**
- Implementation bugs: **1** (P-01: state-schema.md not in consumer projects)
- Design gaps: **1** (P-02: Frame data persistence)
- UX issues: **1** (P-03: framework file naming)
- Documentation gaps: **1** (P-04: vacuous truth)

None of these prevented the workflow from completing. All are post-v1 backlog items.
