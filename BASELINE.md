# Spec Builder v1 — Baseline Manifest

## Portability Status

**v1 is closed but not fully standalone-portable.** The required baseline (7 files below) enables the workflow to run, but the /spec SKILL.md references `spec/state-schema.md` for state.yaml initialization, and state-schema.md is not in the required set. The Orchestrator can infer the schema from SKILL.md inline content, but this is inference-based, not specification-based. See P-01 in BACKLOG.md.

## Baseline Definition

This manifest defines the minimum set of files that constitute a deployable Spec Builder v1 kit. Copying the required files into a new project folder enables use of `/spec`, with the portability caveat noted above.

## Required Files

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Project harness: spec-first rules, skill references, change control |
| `.claude/skills/spec/SKILL.md` | Canonical workflow entry point |
| `.claude/skills/spec-status/SKILL.md` | Read-only status reporter |
| `.claude/skills/spec-change/SKILL.md` | Post-freeze change handler |
| `.claude/agents/researcher.md` | Major decision research subagent |
| `.claude/agents/validator.md` | Document validation subagent |
| `spec/doc-format.md` | Document format rules (used by Orchestrator during Synthesize) |

Total: 7 files.

## Optional Files

| File | Purpose |
|------|---------|
| `spec/*.md` (excluding doc-format.md) | Spec Builder's own spec (format reference) |
| `spec/_meta/state.yaml` | Spec Builder's own frozen state |
| `README.md` | User documentation |
| `QUICKSTART.md` | Quick start guide |
| `KNOWN_LIMITATIONS.md` | v1 limitations |
| `VALIDATION_EVIDENCE.md` | Test evidence |
| `RELEASE_CHECKLIST.md` | Release gate checklist |
| `CLOSURE.md` | This closure record |
| `BASELINE.md` | This manifest |

## Copy Command

To deploy the kit to a new project:

```bash
# From spec-builder repo root:
cp CLAUDE.md /path/to/new-project/
cp -r .claude /path/to/new-project/
mkdir -p /path/to/new-project/spec
cp spec/doc-format.md /path/to/new-project/spec/
```

## Verification

After copying, verify the kit works:
1. Open Claude Code in the new project folder
2. Type `/spec`
3. Confirm that state.yaml is created and Frame stage begins
