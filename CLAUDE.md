@spec/overview.md

# Spec Builder - Project Rules

## Spec-First Principle

This project uses Spec Builder, a structured spec-definition workflow. The `spec/` folder is the SSOT for all product decisions, architecture, contracts, and scope boundaries. No implementation may contradict the spec documents.

## Reading Priority

When answering questions or making decisions about this project:
1. Read `spec/_meta/state.yaml` first to understand workflow status
2. Read the relevant spec document for the topic at hand
3. If the spec is frozen (overall_status = frozen), treat spec documents as immutable baseline

## Spec Document Reference

Do NOT memorize or duplicate spec content here. Read spec documents on demand:
- Product definition: `spec/overview.md`
- Workflow and gates: `spec/workflow.md`
- Decision classification and research rules: `spec/decision-policy.md`
- Post-freeze change rules: `spec/change-policy.md`
- Skill contracts: `spec/skill-interface.md`
- Agent contracts: `spec/agent-roles.md`
- State file schema: `spec/state-schema.md`
- Validation and interrupt rules: `spec/validation-policy.md`
- Document format rules: `spec/doc-format.md`
- Unresolved items: `spec/open-questions.md`

## Available Skills

- `/spec` — Start or continue the spec-building workflow
- `/spec-status` — View current workflow state
- `/spec-change` — Modify a frozen spec (substantive changes require change records)

## Change Control

When overall_status is frozen:
- Editorial changes (no meaning change) may be applied directly to spec documents
- Substantive changes (meaning changes) MUST go through `/spec-change`
- Direct spec edits that alter meaning without `/spec-change` are prohibited
