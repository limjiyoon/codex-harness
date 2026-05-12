# Agent Design Patterns

Use these patterns to decide whether a harness needs one skill, several role prompts, or an orchestrated team.

## Pattern Matrix

| Pattern | Use When | Shape | Risk |
|---|---|---|---|
| Pipeline | Work has hard sequential dependencies | analyst -> planner -> builder -> reviewer | late failure if early artifacts are weak |
| Fan-out/Fan-in | Independent checks can run in parallel | security + performance + UX -> integrator | duplicated findings or inconsistent severity |
| Expert Pool | Task type determines specialist | router selects one or more experts | router must know selection criteria |
| Producer-Reviewer | One agent creates, another critiques | writer -> critic -> writer | review can become stylistic unless criteria are explicit |
| Supervisor | Work is dynamic or partially unknown | lead assigns and integrates | supervisor can become bottleneck |
| Hierarchical Delegation | Broad programs with nested subtasks | lead -> sub-leads -> workers | too much structure for small tasks |

## Role Split Criteria

Split a role only when at least two criteria are true:

- expertise differs materially;
- work can happen independently;
- context should be isolated to reduce interference;
- the role will be reused across tasks;
- output needs independent review;
- failure modes differ enough to need distinct validation.

Merge roles when they always read the same inputs, write the same artifact, or mostly wait on each other.

## Codex Execution Modes

| Mode | Use When | Codex Mechanism |
|---|---|---|
| Local orchestration | User did not authorize subagents, or work is small | Main agent follows orchestrator skill |
| Subagent sidecar | A bounded non-blocking task can run in parallel | `spawn_agent`, then continue local work |
| Parallel specialists | User explicitly asks for agents/parallelism and tasks are independent | multiple `spawn_agent` calls with disjoint scopes |
| Review gate | Implementation is complete and needs independent critique | reviewer role prompt or code-review skill |

Do not encode Claude-only APIs such as TeamCreate or SendMessage in Codex artifacts. Describe communication as files, final reports, or explicit `send_input` handoffs only when subagents are actually used.

## Artifact Handoff

Prefer file-based handoffs for durable state:

```text
_workspace/
  00_requirements.md
  01_design.md
  02_plan.md
  03_review.md
```

Use a stable naming convention: `{phase}_{role}_{artifact}.md` when multiple agents write in the same phase.
