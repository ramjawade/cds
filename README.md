# CDS (Canvas Design System)

CDS helps a project set up its design system quickly, then take each feature from requirement to
an approved design, one step at a time. It is a Claude Code plugin. CDS is in pilot.

## What you need

- [Claude Code](https://code.claude.com/docs).
- The [Impeccable](https://impeccable.style) skill and
  [Emil Kowalski's design skills](https://github.com/emilkowalski/skills). The
  [plugin README](plugins/cds/README.md) has the install commands.
- A browser Claude can run, for review and the canvas check.
- Claude artifacts, for the design canvas.

## Install

In your project, in Claude Code (add `--scope project` to both to install for this project only):

```
/plugin marketplace add ramjawade/cds
/plugin install cds@cds
```

## Start

1. Run `/cds:setup`. It finds or creates your design system and writes `cds.config.json` at your
   repo root.
2. Run `/cds:design` to take a feature from requirement to an approved design.

The [plugin README](plugins/cds/README.md) lists every command.

## Licence

[MIT](LICENSE). The `prototype` skill is adapted from Emil Kowalski's skill and keeps
[its own MIT licence](plugins/cds/skills/prototype/LICENSE).
