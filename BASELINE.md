# Spec Builder v1 — Baseline Manifest

## Baseline Definition

This manifest defines the minimum set of files that constitute a deployable Spec Builder v1 kit. Copying the required files into a new project folder enables immediate use of `/spec`.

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
