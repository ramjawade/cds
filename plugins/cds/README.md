# CDS plugin

The Canvas Design System (CDS) helps a project set up its design system and take each feature from
requirement to an approved design, as one Claude Code plugin.

| Skill | Command | CDS step |
|---|---|---|
| setup | `/cds:setup` | 0: design system, config file, product notes, browser and token check |
| design | `/cds:design` | Runs the whole flow, 0 to 8, and takes changes to approved features |
| prototype | `/cds:prototype` | 2: three HTML versions behind a picker, looped until one is approved |
| canvas | `/cds:canvas` | 6 and 6b: feature canvas, checked against the prototype |

## You need

- The [Impeccable](https://impeccable.style) skill and
  [Emil Kowalski's design skills](https://github.com/emilkowalski/skills). Install them first, in
  your project:

  ```
  npx impeccable install --providers=claude --scope=project
  /plugin marketplace add emilkowalski/skills
  /plugin install emil@emilkowalski
  ```

  The first line runs in a terminal, the other two in Claude Code.
- A browser Claude can run, for review and the canvas check.
- Claude artifacts, for the canvas (the Design type).

## Install

In your project:

```
/plugin marketplace add ramjawade/cds
/plugin install cds@cds
```

To install for one project only, run these in a terminal in that project:

```
claude plugin marketplace add ramjawade/cds --scope project
claude plugin install cds@cds --scope project
```

Then run `/cds:setup`. It writes `cds.config.json` at your repo root; every skill reads it.

## Maintaining

The CDS document on claude.ai is the spec. A change to the flow goes into the document first, then
into these skill files. Check the plugin with `claude plugin validate plugins/cds`.
