# Codex Harness

Codex Harness is a Codex-native port of
[revfactory/harness](https://github.com/revfactory/harness). It packages the
Harness meta-skill for Codex so a user can design project-specific agent roles,
skills, orchestration rules, `AGENTS.md` pointers, and validation gates.

The upstream project targets Claude Code agent teams. This repository maps the
same team-architecture factory idea onto Codex surfaces:

| Harness concept | Codex target |
|---|---|
| Claude plugin | Codex plugin under `plugins/codex-harness/` |
| Main meta-skill | `plugins/codex-harness/skills/harness/SKILL.md` |
| Project instructions | `AGENTS.md` plus an orchestrator skill |
| Claude agents | Role prompts under `agents/` or docs referenced by `AGENTS.md` |
| Claude skills | Codex skill folders with `SKILL.md`, `references/`, `scripts/`, `assets/`, and optional `agents/openai.yaml` |
| Agent team handoffs | Local orchestration, durable file handoffs, or Codex subagents when explicitly authorized |

## What It Builds

Use Harness when you want repeatable project automation, for example:

- a planning, build, and review workflow for a codebase;
- a fan-out/fan-in review team for security, performance, and UX checks;
- a producer-reviewer workflow for documentation or content;
- a domain-specific orchestrator skill backed by specialist role prompts;
- a drift audit for an existing Codex harness.

Harness chooses from six architecture patterns:

| Pattern | Best for |
|---|---|
| Pipeline | Sequential work with hard dependencies |
| Fan-out/Fan-in | Independent checks that can be integrated into one report |
| Expert Pool | Specialist selection based on task type |
| Producer-Reviewer | Creation followed by independent critique |
| Supervisor | Dynamic task assignment and integration |
| Hierarchical Delegation | Broad programs with nested subtasks |

## Repository Layout

```text
.
|-- .agents/
|   `-- plugins/
|       `-- marketplace.json
+-- marketplace.json
`-- plugins/
    `-- codex-harness/
        |-- .codex-plugin/
        |   `-- plugin.json
        |-- INSTALL.md
        `-- skills/
            `-- harness/
                |-- SKILL.md
                |-- agents/
                |   `-- openai.yaml
                `-- references/
                    |-- agent-design-patterns.md
                    |-- orchestrator-template.md
                    |-- skill-writing-guide.md
                    `-- validation-guide.md
```

## Installation

### Install as a Codex Plugin

Register this repository as a Codex plugin marketplace:

```bash
codex plugin marketplace add limjiyoon/codex-harness
```

Then install the plugin from inside Codex:

```text
/plugin install codex-harness@codex-harness
/reload-plugins
```

After reloading, invoke the skill:

```text
Use $harness to build a Codex harness for this project.
```

For a local checkout instead of GitHub, register the checkout path:

```bash
git clone https://github.com/limjiyoon/codex-harness.git
codex plugin marketplace add /absolute/path/to/codex-harness
```

You can also run the marketplace command from the checkout:

```bash
codex plugin marketplace add .
```

This repository's canonical marketplace file is:

```text
.agents/plugins/marketplace.json
```

It exposes one plugin, `codex-harness`, with this entry:

```json
{
  "name": "codex-harness",
  "source": {
    "source": "local",
    "path": "./plugins/codex-harness"
  },
  "policy": {
    "installation": "AVAILABLE",
    "authentication": "ON_INSTALL"
  },
  "category": "Productivity"
}
```

The plugin manifest is:

```text
plugins/codex-harness/.codex-plugin/plugin.json
```

There is also a top-level `marketplace.json` with the same entry for tools or
scripts that prefer an explicit file path.

### Install as a Plain Skill

If you do not want plugin packaging, copy the skill directory directly into your
Codex skills directory:

```bash
cp -R plugins/codex-harness/skills/harness ~/.codex/skills/
```

Start a new Codex session after installing so the skill registry can discover
the new skill.

## Usage

Invoke the skill explicitly:

```text
Use $harness to build a Codex harness for this project.
Use $harness to design agent roles and skills for my workflow.
Use $harness to audit and update this project's harness.
```

The skill follows seven phases:

1. Audit the current harness state.
2. Analyze the domain, users, tasks, inputs, outputs, and failure modes.
3. Choose an architecture pattern.
4. Create role prompts when distinct reusable roles are justified.
5. Create Codex skills for reusable workflow knowledge.
6. Add orchestration instructions through `AGENTS.md` and/or an orchestrator skill.
7. Validate structure, trigger behavior, references, and drift.

## Expected Outputs

For a project-local harness, the generated shape is usually:

```text
your-project/
|-- AGENTS.md
|-- agents/
|   |-- planner.md
|   |-- builder.md
|   `-- reviewer.md
`-- codex-skills/
    `-- domain-orchestrator/
        |-- SKILL.md
        `-- references/
```

Small workflows may need only one skill and one `AGENTS.md` pointer. Larger
workflows may add role prompts, reference files, scripts, validation checklists,
or durable `_workspace/` handoff artifacts.

## Validation

Before publishing or relying on a generated harness, check that:

- every skill folder has a `SKILL.md`;
- every `SKILL.md` has YAML frontmatter with `name` and `description`;
- skill folder names match skill names;
- shared skills include `agents/openai.yaml`;
- all references from skills, prompts, and `AGENTS.md` resolve;
- should-trigger and should-not-trigger examples are clear;
- a dry run on one realistic request adds value over a generic answer;
- subagent usage is only encoded when Codex subagents are explicitly authorized.

## Relationship to Upstream

The upstream Harness repository is a team-architecture factory for Claude Code.
It generates Claude-oriented agent definitions and skills. This repository keeps
the same core concept but adapts the runtime assumptions for Codex:

- use `AGENTS.md` for project instruction discovery;
- use Codex skill folders and `agents/openai.yaml`;
- avoid Claude-only APIs such as `TeamCreate`;
- describe handoffs through files, reports, or Codex subagent calls only when
  authorized.

See the upstream project for the original concept and ecosystem context:
<https://github.com/revfactory/harness>

## License

Apache-2.0, matching the upstream Harness project and the plugin manifest.
