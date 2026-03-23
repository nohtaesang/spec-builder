# Observation Report Template

Use this template for every independent observation (not author validation). Copy this file and fill in the fields.

## Metadata

- Date:
- Observer: (who ran the session — must NOT be the kit author)
- Session type: (fresh Claude Code session / continuing session)
- Seed idea:
- Project folder:

## User Input

Paste the initial idea text the user provided to /spec:

```
(paste here)
```

## Where Did the User Get Stuck?

List each point where progress stalled or required re-reading instructions:

1. Stage:
   - What happened:
   - What the user expected:
   - What actually happened:
   - Time/turns spent resolving:

## Issue Classification

For each issue found, classify as exactly one of:

| # | Description | Classification | Reproducible? | Impact |
|---|-------------|---------------|--------------|--------|
| 1 | | spec conflict / impl bug / usability / portability | yes/no | blocking / degraded / cosmetic |

### Classification definitions:
- **spec conflict**: SKILL.md or agent behavior contradicts a frozen spec document
- **impl bug**: SKILL.md or agent behavior is wrong but spec is correct (implementation error)
- **usability**: Workflow is technically correct but confusing, slow, or produces poor output
- **portability**: Kit does not work correctly when copied to a new project (files missing, references broken)

## State Changes

Paste relevant state.yaml diffs or snapshots:

### Before:
```yaml
(paste)
```

### After:
```yaml
(paste)
```

### Gate that opened/blocked:
- Gate:
- Why it opened/blocked:

## Documentation Confusion

List any sentences, rules, or instructions the user did not understand on first read:

1. File:
   - Line/section:
   - What was confusing:
   - What the user thought it meant:

## Improvement Candidates

For each issue, suggest a candidate fix (do NOT implement):

| # | Issue | Candidate fix | Spec change needed? |
|---|-------|--------------|-------------------|
| 1 | | | yes/no |

## Summary

- Total issues found:
- Blocking:
- Spec conflicts:
- Portability issues:
- Recommendation: (continue using v1 as-is / defer to backlog / escalate to v1.1 candidate)
