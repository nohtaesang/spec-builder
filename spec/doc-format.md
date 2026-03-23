---
title: Spec Builder v1 - Document Format Policy
responsibility: Rules for how spec documents are written and structured for Claude Code consumption
ssot_scope: File structure, frontmatter, heading rules, terminology, cross-references, section length
depends_on: []
---

## SSOT Scope

This document is the single source of truth for how Spec Builder's output documents are formatted. All spec documents produced by Spec Builder MUST follow these rules. The goal is Claude Code readability, not human readability.

## Guiding Principle

Spec documents are consumed by Claude Code, which reads files using the Read tool (25,000 token hard limit per read), searches with Grep (ripgrep-based regex), and discovers files with Glob (pattern matching). Every formatting decision optimizes for these three operations.

## File-Level Rules

- **One responsibility per file**: Each file owns exactly one domain. If a file covers two distinct responsibilities, split it.
- **File size**: MUST stay under 500 lines. This ensures reliable single-read access within Claude Code's Read tool limit. If a file approaches 500 lines, the author SHOULD split the file by responsibility.
- **File naming**: Lowercase, hyphen-separated, descriptive. Example: `decision-policy.md`, `agent-roles.md`. No numbering prefixes unless ordering is semantically meaningful.
- **File discovery**: Names MUST be descriptive enough that Glob pattern `spec/*.md` plus the filename alone tells Claude Code what the file contains.

## Frontmatter

Every spec document MUST have YAML frontmatter with these fields:

```yaml
---
title: Document title
responsibility: What this document is responsible for (1 line)
ssot_scope: What this document is the SSOT for (1 line)
depends_on:
  - ./other-doc.md  # relative paths to documents this one references
---
```

Frontmatter MUST NOT contain:
- Mutable workflow state (status, last_updated, progress)
- These belong in state.yaml or git history, not in document metadata

## Document Opening

The first section after frontmatter MUST be `## SSOT Scope` — a 1-3 sentence statement of what this document is the single source of truth for. A reader (Claude Code or human) MUST be able to determine in the first 5 lines whether this is the right document.

## Heading Rules

- Use `##` for top-level sections within a document
- Use `###` for subsections when needed
- Do NOT skip heading levels (no `##` directly to `####`)
- Heading text MUST be specific enough for Grep to find. Avoid generic headings like "Details" or "Notes"
- Heading text SHOULD be unique within the document for reliable anchor references

## Content Format

- **Structured over prose**: Use bullet lists, numbered lists, and key-value pairs as the default format. Use prose only when relationships between ideas cannot be expressed structurally.
- **Tables**: Use only for comparisons (alternatives, feature matrices). Do NOT use tables for rules or sequential items — tables are difficult to edit and produce noisy diffs.
- **Code blocks**: Use fenced code blocks with language tags for schemas, examples, YAML structures, and command references. Code blocks are not a substitute for rules; they illustrate rules.
- **Section length**: Target 200-400 words per section. Sections over 400 words SHOULD be split into subsections or a separate document.

## Terminology Rules

- **One term per concept**: Choose one term for each concept and use it identically everywhere. Do NOT alternate synonyms (e.g., do not interchange "skill" and "command" or "stage" and "phase").
- **Canonical home**: Every term is defined in exactly one document. Other documents reference the definition; they do NOT redefine the term.
- **Explicit nouns over pronouns**: Replace "it", "this", "that" with the explicit noun where the referent could be ambiguous. LLMs resolve coreference less reliably than structured reference.

## Cross-Reference Rules

- Use relative path links: `[document name](./other-doc.md)`
- Link to document level or stable section anchors only. Do NOT link to headings that are likely to change.
- If a concept is defined in another document, link to the source rather than restating the definition.
- Every `depends_on` entry in frontmatter SHOULD have at least one corresponding link in the document body.

## Normative Language

Use explicit obligation levels:
- **MUST**: Required. Violation is a spec error.
- **SHOULD**: Recommended. Deviation requires justification.
- **MAY**: Optional. No justification needed.

Do NOT use ambiguous phrases like "ideally", "it would be nice if", "consider doing". State the rule and its obligation level.
