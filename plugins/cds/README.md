# CDS plugin

The Canvas Design System (CDS) helps a project set up its design system and take each feature from
an idea to an approved design, as one Claude Code plugin.

`/cds:design` runs the ideal flow, step 0 to 10. Every skill below can also be used alone, at any
time; it then skips the approvals and asks for anything an earlier step would have made.

| Skill | Command | CDS step |
|---|---|---|
| setup | `/cds:setup` | 0: design system, config file, product notes, browser and token check |
| design | `/cds:design` | Runs the whole flow, 0 to 10, and takes changes to approved features |
| review | `/cds:review` | 6: one design review: quality and the design system, with one report |
| prototype | `/cds:prototype` | 2: three HTML versions behind a picker, looped until one is the final draft |
| canvas | `/cds:canvas` | 7: feature canvas, checked against the prototype |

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

## More

Pictures, an example and the changelog are in the
[CDS repository](https://github.com/ramjawade/cds). To change CDS, read
[how to contribute](https://github.com/ramjawade/cds/blob/main/CONTRIBUTING.md).
