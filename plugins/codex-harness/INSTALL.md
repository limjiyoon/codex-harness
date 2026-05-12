# Codex Harness Plugin Install

This plugin packages the `harness` Codex skill for use from another machine.

## Install From A Checkout

Clone or copy this repository, then point your Codex plugin marketplace at:

```text
.agents/plugins/marketplace.json
```

The marketplace entry resolves the plugin at:

```text
./plugins/codex-harness
```

There is also a top-level `marketplace.json` with the same entry for tools or scripts that prefer an explicit file path.

## Install As A Plain Skill

If you do not want plugin packaging, copy the skill folder directly:

```bash
cp -R plugins/codex-harness/skills/harness ~/.codex/skills/
```

After installing, start a new Codex session and invoke:

```text
Use $harness to build a Codex harness for this project.
```
