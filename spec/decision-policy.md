---
title: Spec Builder v1 - Decision Classification Policy
responsibility: Rules for classifying decisions as major or minor, research enforcement levels
ssot_scope: Decision classification criteria, research requirements per class, borderline rule
depends_on:
  - ./workflow.md
---

## SSOT Scope

This document is the single source of truth for how decisions are classified (major vs minor) and what research is required for each class. All classification and research enforcement in the workflow MUST follow this document. Other documents that reference research requirements (e.g., [workflow.md](./workflow.md), [validation-policy.md](./validation-policy.md)) defer to this document as the canonical source.

## Decision Classes

Spec Builder classifies every decision into exactly one of two classes: major or minor. There is no third class.

### Major Decision

A decision is major if it satisfies ANY ONE of the following criteria:

- **Product identity**: The decision affects what the product is, who the product serves, or what the product explicitly does not do
- **Core UX**: The decision changes a primary user flow or the user's mental model of the product
- **Data/contract**: The decision changes a data model, storage structure, API contract, event schema, or system invariant
- **Architecture**: The decision changes system boundaries, responsibility separation, extension points, or runtime structure
- **Lock-in/external dependency**: The decision locks in a vendor, framework, infrastructure choice, or external service dependency
- **Operational cost**: The decision significantly affects deployment, monitoring, security, performance, or incident response costs
- **High reversal cost**: Reversing the decision after implementation is expensive or causes cascading changes
- **High blast radius**: Changing the decision forces updates across multiple documents, modules, or flows

### Minor Decision

A decision is minor ONLY IF it satisfies ALL of the following:

- The decision is local in scope (affects one area only)
- The decision is easily reversible after implementation
- The decision does not create external contracts
- The decision does not alter any major decision's premises
- The decision does not change product identity or core UX

Examples of minor decisions:
- Naming conventions
- Folder arrangement details
- Internal utility selection for implementation convenience
- Library choices that are easily swappable later
- Document phrasing that does not change SSOT meaning

## Borderline Rule

If a decision is ambiguous between major and minor, classify it as major.

Spec Builder's failure mode is under-classification, not over-classification. The cost of researching a decision that turns out to be minor is low. The cost of skipping research on a decision that turns out to be major is high.

## Research Enforcement

### Major Decision Requirements

All major decisions MUST pass through the Research stage with full enforcement. No exceptions.

Required deliverables per major decision before the Decide stage:
1. **Alternatives**: Minimum 2 distinct alternatives identified
2. **Pros/cons**: Each alternative has documented advantages and disadvantages
3. **Evidence**: At least 1 external reference or internal constraint justification per alternative
4. **Counterargument**: The strongest counterargument against the leading option is stated
5. **User response**: The user has explicitly responded to the counterargument (accepted the risk, refuted with reasoning, or acknowledged and proceeded)

A major decision MUST NOT advance to the Decide stage without all 5 deliverables.

### Minor Decision Requirements

Minor decisions do NOT enter the Research stage.

Minor decisions are recorded in the Decide stage with:
1. **Choice**: What was decided
2. **Brief rationale**: Why (1-2 sentences sufficient)

No alternatives, evidence, or counterarguments are required for minor decisions.
