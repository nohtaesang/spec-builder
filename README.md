# Spec Builder v1 (closed, not fully standalone-portable)

A Claude Code workflow kit that produces implementation-ready SSOT specification documents before any code is written.

## What It Is

Spec Builder is a set of Claude Code skills, agents, and rules that guide a user from a rough idea to a complete, frozen specification. The specification is structured as a document set optimized for Claude Code consumption, not human readability.

Spec Builder is NOT a standalone application. It runs inside Claude Code as a workflow kit.

## v1 Scope

v1 covers:
- 6-stage workflow: Frame, Research, Decide, Synthesize, Validate, Freeze
- 3 user-facing skills: `/spec`, `/spec-status`, `/spec-change`
- 2 subagents: Researcher (web search + evidence gathering), Validator (document consistency checking)
- State tracking via `spec/_meta/state.yaml`
- Post-freeze change control (editorial vs substantive)
- Gap detection via checklists, periodic summaries, and hard interrupts

v1 does NOT cover:
- Existing codebase analysis
- Code generation
- Multi-user collaboration
- Portable spec export
- Web UI or standalone CLI

## Installation

Copy files into your new project's root.

### Portability Note

v1 is closed but not fully standalone-portable. The /spec SKILL.md references `spec/state-schema.md` for state.yaml initialization, but this file is not in the required set. The Orchestrator can infer the schema from inline SKILL.md content. This is a known portability degradation (P-01), not a fatal failure. See KNOWN_LIMITATIONS.md for details.

### Required Files (v1 will not work without these)

```
CLAUDE.md
.claude/
  skills/
    spec/SKILL.md
    spec-status/SKILL.md
    spec-change/SKILL.md
  agents/
    researcher.md
    validator.md
spec/
  doc-format.md
```

### Optional Files (reference only, not required for operation)

```
spec/overview.md          - Spec Builder's own product definition
spec/workflow.md          - Spec Builder's own workflow spec
spec/decision-policy.md   - Spec Builder's own decision rules
spec/change-policy.md     - Spec Builder's own change rules
spec/skill-interface.md   - Spec Builder's own skill contracts
spec/agent-roles.md       - Spec Builder's own agent contracts
spec/state-schema.md      - Spec Builder's own state schema
spec/validation-policy.md - Spec Builder's own validation rules
spec/open-questions.md    - Spec Builder's own open questions
spec/_meta/state.yaml     - Spec Builder's own frozen state
README.md                 - This file
QUICKSTART.md             - Quick start guide
KNOWN_LIMITATIONS.md      - v1 limitations
VALIDATION_EVIDENCE.md    - Test evidence
RELEASE_CHECKLIST.md      - Release gate checklist
```

The required `spec/doc-format.md` defines document format rules used by the Orchestrator when creating your project's spec documents during the Synthesize stage. The optional spec files are Spec Builder's own specification and serve as format reference.

## Usage

### Starting a new spec

```
/spec
```

Provide your idea as free text. The Orchestrator guides you through:
1. **Frame** - Define the problem, user, scope, constraints
2. **Research** - Investigate alternatives for major decisions
3. **Decide** - Choose and record rationale for each decision
4. **Synthesize** - Generate the SSOT document set
5. **Validate** - Check for contradictions and completeness
6. **Freeze** - Lock the spec as the implementation baseline

### Checking progress

```
/spec-status
```

Shows current stage, gate status, decisions, open questions, and next legal action.

### Changing a frozen spec

```
/spec-change
```

Classifies the change as editorial (direct edit) or substantive (change record + workflow re-entry).

## State Tracking

`spec/_meta/state.yaml` tracks:
- Current workflow stage and overall status
- Gate exit criteria (boolean pass/fail per stage)
- Decision index (major and minor, with status)
- Open questions with blocker classification
- Post-freeze change records

The state file is the workflow's runtime SSOT. It is NOT a conversation log or coverage tracker.

## Post-Freeze Change Rules

- **Editorial**: No meaning change (typos, formatting). Direct edit allowed.
- **Substantive**: Meaning changes. Requires a change record in state.yaml and workflow re-entry at the appropriate stage.
