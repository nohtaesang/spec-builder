# Quickstart: Spec Builder in 5 Minutes

## Prerequisites

- Claude Code installed and working
- A new, empty project folder

## Step 1: Copy the Kit

Copy these files from the Spec Builder repository into your project root:

```
your-project/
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
    doc-format.md          (document format rules - kept as reference)
    (other spec/ files are Spec Builder's own spec - optional to copy)
```

At minimum, you need: `CLAUDE.md`, `.claude/skills/`, `.claude/agents/`, and `spec/doc-format.md`.

## Step 2: Start Claude Code

Open Claude Code in your project folder.

## Step 3: Run /spec

Type:
```
/spec
```

The first time you run `/spec`, it will:
1. Create `spec/_meta/state.yaml` (workflow state file)
2. Begin the Frame stage
3. Ask you questions about what you want to build

## Step 4: Answer Questions

The Orchestrator will ask about:
- What problem are you solving?
- Who is the target user?
- What is the primary job of this product?
- What is NOT in scope?
- What are the constraints?
- How will you measure success?

Answer naturally. The Orchestrator tracks progress and tells you when each criterion is met.

## Step 5: Continue Through Stages

After Frame, the workflow continues:
- **Research**: The Researcher subagent investigates alternatives for major decisions
- **Decide**: You choose and the Orchestrator records rationale
- **Synthesize**: Spec documents are generated
- **Validate**: The Validator subagent checks for contradictions
- **Freeze**: You approve the spec as the implementation baseline

## Step 6: Check Progress Anytime

```
/spec-status
```

## Step 7: After Freeze

Once frozen, your `spec/` folder contains the complete specification. Claude Code can read these documents and begin implementation.

To change a frozen spec:
```
/spec-change
```

## What to Expect

- The Orchestrator asks 1-2 questions at a time
- Every response ends with a progress footer showing your current position
- If something is missing, you get a hard interrupt (the system stops and asks)
- Major decisions require research with alternatives and counterarguments
- Minor decisions are recorded with brief rationale, no research needed
