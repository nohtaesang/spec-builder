---
title: Spec Builder v1 - Product Overview
responsibility: Product definition, target user, success criteria, scope boundaries
ssot_scope: What Spec Builder is, who it serves, what it does not do
depends_on: []
---

## SSOT Scope

This document is the single source of truth for Spec Builder v1's product definition: what the product is, who uses it, what problem it solves, what is in scope, and what is not.

## One-Line Definition

Spec Builder is a Claude Code native workflow kit that produces implementation-ready SSOT specification documents through structured, question-driven dialogue before any code is written.

## Problem Statement

When building software, vague or incomplete specifications cause projects to collapse mid-implementation. Developers start coding before the problem, scope, architecture, and contracts are fully defined. Key decisions are made implicitly or forgotten. Claude Code, used as an implementation agent, receives incomplete context and produces inconsistent output.

Spec Builder solves this by forcing specification to complete before implementation begins. Spec Builder treats spec creation as a structured workflow with explicit stages, gates, and validation, not freeform conversation.

## Target User

- A developer or product owner who wants to build something and plans to use Claude Code for implementation
- The user may not know exactly what they want at the start; Spec Builder guides them through discovery
- The user is not expected to know which workflow stage they are in or what comes next

## Primary Job

Accept a user's rough idea or planning text, and through iterative questioning, research, and structured decision-making, produce a complete SSOT document set that Claude Code can read and implement from A to Z without ambiguity.

## Non-Goals (v1)

- Spec Builder is NOT a standalone CLI or web application
- Spec Builder does NOT analyze existing codebases
- Spec Builder does NOT generate implementation code
- Spec Builder does NOT produce human-optimized documentation (all output is Claude Code optimized)
- Spec Builder does NOT support multi-user collaboration workflows
- Spec Builder does NOT export portable spec packages (same-repo consumption only)

## Success Criteria

- A user starts with a free-text idea and finishes with a complete spec/ document set
- The spec documents contain zero blocking contradictions
- The spec documents contain zero undefined terms used in contracts or architecture
- Claude Code, given only the spec/ folder and CLAUDE.md, can begin implementation without asking clarifying questions about scope, architecture, or contracts
- Every major decision has documented alternatives, evidence, counterarguments, and rationale
- Open questions are explicitly tracked with blocker classification

## Product Form

Spec Builder v1 is a set of:
- CLAUDE.md rules that govern the spec-building workflow
- Skills (`.claude/skills/`) that provide workflow entry points
- Agent definitions (`.claude/agents/`) for subagents (Researcher, Validator)
- Document templates and folder conventions for spec output
- A state file (`spec/_meta/state.yaml`) that tracks workflow progress

The deliverable is a kit that can be placed into any new project folder to begin spec building immediately.
