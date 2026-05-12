# Validation Guide

## Structural Checks

Run these checks before considering a harness complete:

- every skill folder has `SKILL.md`;
- each `SKILL.md` has valid YAML frontmatter with `name` and `description`;
- skill folder names match skill names;
- `agents/openai.yaml` exists for shared skills and uses quoted string values;
- all references mentioned in `SKILL.md` exist;
- role prompts do not point to missing skills;
- AGENTS.md points to the orchestrator skill, not to stale internal details.

## Behavioral Checks

For each generated skill:

1. Write should-trigger prompts.
2. Write should-not-trigger near misses.
3. Dry-run one realistic request.
4. Confirm the skill adds non-obvious value over a generic answer.
5. Tighten descriptions or workflow instructions if the trigger boundary is vague.

## Orchestrator Checks

Verify:

- phase order is clear;
- every phase has inputs, outputs, and exit gates;
- partial rerun rules are explicit;
- validation failures route back to the owning phase;
- subagent usage follows Codex constraints and is not assumed unless authorized.

## Drift Audit

During maintenance, compare:

- AGENTS.md trigger pointer;
- orchestrator skill;
- role prompts;
- specialist skills;
- `_workspace/` artifacts;
- current source tree.

Report drift by severity:

| Severity | Meaning |
|---|---|
| Blocker | Harness cannot run or points to missing required files |
| Major | Workflow can run but produces stale or incomplete behavior |
| Minor | Documentation mismatch or naming inconsistency |

Fix blockers first, then major issues. Leave minor cleanup separate unless it affects the user's request.
