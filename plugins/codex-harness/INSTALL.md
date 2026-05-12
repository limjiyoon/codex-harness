# Codex Harness Plugin Install

This plugin packages the `harness` Codex skill for use from another machine.

## Install From A Checkout

Register this repository as a Codex plugin marketplace:

```bash
codex plugin marketplace add limjiyoon/codex-harness
```

Then install the plugin from inside Codex:

```text
/plugin install codex-harness@codex-harness
/reload-plugins
```

For a local checkout, register the checkout path instead:

```bash
codex plugin marketplace add /absolute/path/to/codex-harness
```

From the checkout, this also works:

```bash
codex plugin marketplace add .
```

The marketplace file lives at:

```text
.agents/plugins/marketplace.json
```

The marketplace entry resolves the plugin at:

```text
./plugins/codex-harness
```

After installing, reload plugins or start a new Codex session so the `harness`
skill is discovered.

There is also a top-level `marketplace.json` with the same entry for tools or
scripts that prefer an explicit file path.

## Install As A Plain Skill

If you do not want plugin packaging, copy the skill folder directly:

```bash
cp -R plugins/codex-harness/skills/harness ~/.codex/skills/
```

After installing, start a new Codex session and invoke:

```text
Use $harness to build a Codex harness for this project.
```
