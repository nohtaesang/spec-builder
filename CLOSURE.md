# Spec Builder v1 — CLOSED (not fully standalone-portable)

Closed: 2026-03-23

## Closure Statement

Spec Builder v1 is a Claude Code native workflow kit that produces implementation-ready SSOT specification documents. v1 has been designed, implemented, validated, and closed.

## Validation Classification

All validation performed to date (dogfooding, 3 seed idea tests, reading log pilot) was conducted by the same author/session that built the kit. This is **author validation**, not independent observation. Author validation confirms internal consistency and mechanical correctness, but does not confirm usability by independent users or sessions. Independent observation requires separate users or separate Claude Code sessions with no shared context.

v1.1 착수 조건: independent observation 3건 이상에서 동일 문제가 반복 관측될 것.

## Portability Caveat

v1 is closed but NOT fully standalone-portable. The /spec SKILL.md references `spec/state-schema.md` for state.yaml initialization, but state-schema.md is not included in the required baseline (7 files). In consumer projects, the Orchestrator must infer the state.yaml schema from inline context in SKILL.md rather than reading an explicit schema file. This is not a fatal runtime failure — the SKILL.md contains enough inline information for a capable Orchestrator to initialize state.yaml correctly. However, it relies on inference rather than specification, which contradicts the "copy and start" portability claim. This is tracked as P-01 (portability blocker) in BACKLOG.md and is the sole v1.1 priority candidate.

## What Was Delivered

- 10 spec documents defining the product, workflow, policies, and contracts
- 3 skills: /spec, /spec-status, /spec-change
- 2 subagents: Researcher, Validator
- 1 CLAUDE.md project harness
- 1 state.yaml schema and frozen instance
- 5 closure documents (README, QUICKSTART, KNOWN_LIMITATIONS, VALIDATION_EVIDENCE, RELEASE_CHECKLIST)

## Validation Summary

- 6 test scenarios executed: 6 PASS, 0 FAIL
- 3 independent seed ideas tested (bookmark CLI, recipe CLI, habit tracker)
- Happy path, failure path, and post-freeze change path all verified
- Researcher subagent returned 5/5 deliverables with real web search
- Drift audit: 0 deprecated concepts remaining
- Spec-implementation alignment: 0 conflicts

## What Is NOT Done (deferred to post-v1)

- Real multi-session continuity testing at scale
- Skill/agent prompt tuning based on real usage
- Individual stage commands (/spec-frame etc.)
- File-based subagent output
- CLAUDE.md @import optimization
- Target project spec template standardization

## Rules Going Forward

- v1 spec documents are frozen. Do not modify their meaning.
- Post-v1 improvements go to BACKLOG.md, not to spec/ or .claude/ files.
- Pilot findings go to PILOT_REPORT.md, not to v1 artifacts.
- v2 work begins only after pilot is complete and backlog is triaged.
