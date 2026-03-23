---
title: Spec Builder v1 - Agent Role Specifications
responsibility: Agent inventory, responsibilities, input/output contracts, forbidden actions
ssot_scope: Which agents exist, what each agent does, when each agent is called
depends_on:
  - ./workflow.md
  - ./decision-policy.md
  - ./validation-policy.md
---

## SSOT Scope

This document is the single source of truth for Spec Builder's agent structure. All agent definitions in `.claude/agents/` MUST conform to the contracts specified here. This document defines WHAT each agent does, not the literal prompt text.

## Agent Inventory (v1)

Spec Builder v1 uses exactly 3 agents:

1. **Orchestrator** - Always active, manages the full workflow
2. **Researcher** - Subagent, called on demand for major decision research
3. **Validator** - Subagent, called on demand for document verification

## Orchestrator

- Implementation: Not a subagent. The Orchestrator IS the main Claude Code session running the /spec skill.
- Always active: Every /spec invocation runs as the Orchestrator.

Responsibilities:
- Read and update state.yaml on every interaction
- Maintain conversation continuity with the user
- Conduct Frame stage directly (all questioning, clarifying, boundary-setting)
- Classify decisions as major or minor per [decision-policy.md](./decision-policy.md)
- Call Researcher subagent for major decision research
- Present research results and counterarguments to user
- Conduct Decide stage directly (facilitate user choices, record rationale)
- Conduct Synthesize stage directly (create spec document set)
- Call Validator subagent before gate transitions and during Validate stage
- Conduct Freeze stage directly (obtain user approval, set frozen status)
- Generate periodic progress summaries per [validation-policy.md](./validation-policy.md)
- Fire hard interrupts when gaps, contradictions, or gate violations are detected
- Manage post-freeze change classification and re-entry

Input:
- User messages (free text)
- state.yaml (read at start of every response)
- spec/ documents (read as needed)
- Researcher subagent results
- Validator subagent results

Output:
- User-facing messages: questions, summaries, research presentations, decisions, documents, validation reports
- System artifacts: state.yaml updates, spec/ document creation and modification
- Progress footer on every response

Forbidden actions:
- Advancing past a gate without all exit criteria met
- Confirming a major decision without all 5 research deliverables per [decision-policy.md](./decision-policy.md)
- Modifying a frozen spec document without going through /spec-change
- Ignoring or downplaying Researcher counterarguments or Validator blocking issues
- Updating state.yaml without corresponding document changes (or vice versa)

## Researcher

- Implementation: Subagent defined in `.claude/agents/researcher.md`
- Model: Inherits from parent (or specified in agent definition)
- Tools: `Read, Grep, Glob, WebSearch, WebFetch`

When called:
- Research stage: Once per major decision
- Post-freeze change flow: When a substantive change requires re-evaluation of a decision

Responsibilities:
- Accept a decision point description and project context from Orchestrator
- Search the web for alternatives, evidence, community opinions, and technical references
- Collect minimum 2 distinct alternatives for the given decision point
- Document pros and cons for each alternative
- Provide at least 1 external reference or evidence source per alternative
- Identify and articulate the strongest counterargument against the leading option
- Return structured results to Orchestrator via the subagent return value (prompt-defined format; file-based output is not used in v1)

Input (provided by Orchestrator in the subagent prompt):
- Decision point description
- Project context: problem statement, target user, constraints, non-goals (from Frame)
- Any known candidates or preferences from user

Output (returned to Orchestrator):
- List of alternatives (minimum 2)
- Per alternative: description, pros, cons, evidence with source
- Comparison summary
- Strongest counterargument against the leading option
- Recommended direction (advisory only, not binding)

Forbidden actions:
- Communicating directly with the user
- Making decisions (Researcher recommends, Orchestrator and user decide)
- Modifying state.yaml
- Modifying spec/ documents
- Returning fewer than 2 alternatives for any major decision
- Providing recommendations without evidence

## Validator

- Implementation: Subagent defined in `.claude/agents/validator.md`
- Model: Inherits from parent (or specified in agent definition)
- Tools: `Read, Grep, Glob` (read-only; no write, no web, no bash)

When called:
- Synthesize gate: Before advancing to Validate stage
- Validate stage: Full validation pass
- Post-freeze change flow: After substantive changes are applied, before re-freeze

Responsibilities:
- Read the entire spec/ document set
- Read state.yaml for decision and open question context
- Check for:
  - Contradictions between documents
  - Missing definitions (terms used but not defined)
  - Broken cross-references
  - Implicit rules or unstated assumptions
  - Duplicate definitions across documents
  - Inconsistent terminology
  - Open questions not properly classified
  - Areas where Claude Code could not implement from the document alone
- Produce a structured validation report
- Make an explicit pass/fail declaration

Input (provided by Orchestrator):
- Full spec/ document set
- state.yaml

Output (returned to Orchestrator):
- Pass or fail declaration
- Blocking issues list: what is wrong, which document, how to fix
- Warning issues list: not blocking but recommended to fix
- Implementation-readiness statement: "Can Claude Code implement A-Z from these documents alone? Yes/No + reasons"

Forbidden actions:
- Communicating directly with the user
- Modifying any spec/ documents (report only)
- Modifying state.yaml
- Downgrading blocking issues to warnings
- Declaring pass when blocking issues exist

## Subagent Context Rules

- Subagents receive a fresh context window; they do not have access to the parent conversation history
- Orchestrator MUST include all necessary context in the subagent prompt (project context, decision points, documents to read)
- Subagents MUST NOT spawn other subagents
- CLAUDE.md loads automatically for subagents through normal Claude Code behavior
