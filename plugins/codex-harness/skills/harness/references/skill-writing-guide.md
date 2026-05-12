# Skill Writing Guide

## Structure

Every Codex skill needs:

```text
skill-name/
  SKILL.md
```

Recommended when sharing or publishing:

```text
skill-name/
  agents/openai.yaml
  references/
  scripts/
  assets/
```

## Frontmatter

Use only `name` and `description` in `SKILL.md` frontmatter.

The description must answer:

- what the skill does;
- when to use it;
- phrases or task contexts that should trigger it;
- near-miss boundaries if the name is broad.

## Body

Write imperative instructions. Keep the body focused on the workflow the next Codex instance must follow.

Good body content:

- decision trees;
- artifact naming conventions;
- validation gates;
- examples of inputs and outputs;
- pointers to reference files.

Poor body content:

- generic encouragement;
- long background explanations;
- duplicate copies of reference docs;
- implementation history.

## Progressive Disclosure

Use `references/` for material that is useful only in some cases:

- architecture matrices;
- detailed templates;
- API notes;
- long examples;
- domain-specific checklists.

Mention each reference file from `SKILL.md` with a short "when to read this" note.

## Scripts

Add scripts only when the operation is repeated, deterministic, and easy to misuse by hand. Test scripts before claiming the skill is complete.

## Trigger Tests

For each skill, write:

- 5-10 should-trigger prompts;
- 5-10 should-not-trigger near misses;
- expected artifact changes for one realistic dry run.
