# Codex Orchestrator Template

Use this as the starting point for a generated orchestrator skill.

## SKILL.md Skeleton

```markdown
---
name: {domain}-orchestrator
description: Orchestrates {domain} work across requirements, design, implementation, review, and validation. Use when the user asks to {trigger examples}, update prior outputs, rerun part of the workflow, or audit the {domain} harness.
---

# {Domain} Orchestrator

## Phase 0: Context Check

Read `AGENTS.md`, `_workspace/`, relevant source files, and existing skill/role artifacts. Determine whether this is initial execution, partial rerun, maintenance, or audit.

## Phase 1: Requirements

Inputs:
- user request;
- project constraints;
- prior artifacts if present.

Outputs:
- `_workspace/00_requirements.md`
- open questions or assumptions.

Exit gate:
- requirements are concrete enough to test.

## Phase 2: Design

Outputs:
- `_workspace/01_design.md`
- role/skill mapping.

Exit gate:
- every requirement maps to an implementation or explicit non-goal.

## Phase 3: Implementation

Execution mode:
- local by default;
- use subagents only if explicitly authorized and work scopes are independent.

Outputs:
- changed project files;
- `_workspace/02_implementation_notes.md` if the work is substantial.

## Phase 4: Review

Run focused review against requirements, quality gates, and changed files.

Outputs:
- `_workspace/03_review.md`
- fixes applied or findings left for user decision.

## Phase 5: Validation

Run the project's appropriate tests/checks. If a check cannot run, record why.

Outputs:
- `_workspace/04_validation.md`
- final status.

## Re-entry Rules

- If the user asks for a partial change, reuse prior artifacts and rerun only impacted phases.
- If prior artifacts conflict with current code, trust current code and record drift.
- If validation fails, return to the earliest phase that owns the failure.
```

## AGENTS.md Pointer

Keep the project pointer short:

```markdown
## Harness: {Domain}

Goal: {one-line goal}.

Trigger: For {domain/task family} work, use `{domain}-orchestrator` and inspect `codex-skills/{domain}-orchestrator/`.

Change History:
| Date | Change | Target | Reason |
|---|---|---|---|
| YYYY-MM-DD | Initial harness | all | - |
```

Avoid duplicating the full role list in `AGENTS.md`; it drifts. Keep detailed routing in the orchestrator skill.
