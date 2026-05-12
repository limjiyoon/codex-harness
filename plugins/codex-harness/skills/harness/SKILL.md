---
name: harness
description: "Design, generate, extend, audit, and maintain Codex-native agent-team harnesses: coordinated role prompts, project skills, orchestration instructions, validation gates, and AGENTS.md pointers. Use when the user asks to build a harness, make an agent team, design subagents, create project skills, port a Claude Code harness to Codex, audit/sync/update a harness, or create repeatable domain-specific automation for a project."
---

# Harness

Create a Codex-native harness: a small operating system for a domain, made from role prompts, skills, orchestration rules, and validation checks. Prefer project-local artifacts when the harness belongs to one repository; use global Codex skills only when the user explicitly wants reuse across projects.

## Codex Mapping

Claude-oriented harnesses usually map to these Codex surfaces:

| Harness concept | Codex target |
|---|---|
| Main meta-skill | `codex-skills/harness/SKILL.md` or `$CODEX_HOME/skills/harness/SKILL.md` |
| Project orchestrator | `AGENTS.md` plus one orchestrator skill |
| Claude agent files | role prompts under `agents/` or project docs referenced by `AGENTS.md` |
| Claude skills | Codex skill folders with `SKILL.md`, optional `references/`, `scripts/`, `assets/`, and `agents/openai.yaml` |
| TeamCreate/SendMessage | local orchestration plus `spawn_agent`, `send_input`, `wait_agent` only when the user explicitly authorizes subagents |
| CLAUDE.md pointer | concise `AGENTS.md` pointer and change history |

If the project already has a different agent instruction file, follow the local convention and add the smallest pointer needed to discover the harness.

## Phase 0: Audit

Start every harness task by reading the current state:

1. Check for `AGENTS.md`, `.agents/`, `.codex/`, `codex-skills/`, `skills/`, `agents/`, and existing project docs.
2. Identify whether this is a new harness, an extension, or maintenance.
3. Detect drift: role prompts reference missing skills, skills mention absent agents, or AGENTS.md points to stale files.
4. Report the phase and intended edits before changing files.

For maintenance requests such as "audit", "sync", "update", or "fix the harness", skip new design work unless drift requires it.

## Phase 1: Domain Analysis

Extract:

- domain and target users;
- recurring task types;
- required inputs and outputs;
- quality gates and failure modes;
- project constraints from the codebase;
- whether the user wants project-local or globally installed skills.

Keep the design proportional. A simple repeatable workflow may need one skill and one pointer; complex work may need multiple role prompts and an orchestrator.

## Phase 2: Architecture

Choose one pattern from `references/agent-design-patterns.md`:

- pipeline for sequential dependencies;
- fan-out/fan-in for independent parallel checks;
- expert pool for conditional specialists;
- producer-reviewer for generation plus quality review;
- supervisor for dynamic task assignment;
- hierarchical delegation for broad work with nested decomposition.

Use Codex subagents only when explicitly allowed by the user or when the user specifically asks for agents, delegation, or parallel agent work. Otherwise encode the team as reusable prompts, skills, and orchestration instructions for future sessions.

## Phase 3: Role Prompts

Create role prompts only when distinct expertise, context isolation, or reuse justifies them.

Recommended project layout:

```text
agents/
  planner.md
  builder.md
  reviewer.md
codex-skills/
  domain-orchestrator/
    SKILL.md
    references/
AGENTS.md
```

Each role prompt should include:

- role and scope;
- inputs it expects;
- outputs it must write;
- collaboration protocol;
- error handling;
- verification responsibilities.

Do not put long domain manuals into role prompts. Put detailed procedures in skills or references.

## Phase 4: Skills

Create skills for reusable "how" knowledge. Follow Codex skill structure:

```text
skill-name/
  SKILL.md
  agents/openai.yaml
  references/
  scripts/
  assets/
```

Use `references/skill-writing-guide.md` before writing non-trivial skills.

Rules:

- Description must include both capability and trigger conditions because it is the trigger surface.
- Keep `SKILL.md` lean; move detailed matrices, examples, and templates to `references/`.
- Include scripts only for deterministic repeated work.
- Add `agents/openai.yaml` for UI metadata when publishing or sharing.
- Prefer one orchestrator skill for the overall workflow and smaller specialist skills for repeated subtasks.

## Phase 5: Orchestration

Write one orchestrator surface that explains who does what, in what order, with which artifacts.

For Codex, prefer this hierarchy:

1. `AGENTS.md` contains a concise trigger pointer and change history.
2. The orchestrator skill contains the workflow phases, artifact names, role mapping, and re-entry rules.
3. Role prompts and specialist skills contain detailed execution behavior.

See `references/orchestrator-template.md` for a project-ready skeleton.

## Phase 6: Validation

Validate structure and behavior:

1. Run the Codex skill validator on each generated skill when available.
2. Check frontmatter names and descriptions.
3. Check all references from AGENTS.md, orchestrator skills, and role prompts resolve.
4. Dry-run the workflow on one realistic task.
5. Create should-trigger and should-not-trigger examples for each skill.
6. Record gaps and change history.

Use `references/validation-guide.md` for concrete checks.

## Phase 7: Evolution

Treat a harness as living project infrastructure. Update it when:

- the user repeats the same correction;
- a role prompt becomes too broad;
- a skill fails to trigger;
- agents duplicate work;
- validation finds stale references;
- the project architecture changes.

Record meaningful changes in `AGENTS.md` or the orchestrator skill, not in scattered notes.

## Reference Files

- `references/agent-design-patterns.md`: choose architecture and split roles.
- `references/orchestrator-template.md`: skeleton for Codex orchestrator skills and AGENTS.md pointers.
- `references/skill-writing-guide.md`: write high-signal Codex skills.
- `references/validation-guide.md`: structural and behavioral validation.
