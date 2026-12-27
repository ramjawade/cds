# CDS (Canvas Design System)

**Take a feature from an idea to an approved design, in Claude Code.**

Ask an AI for a screen and you get one answer: one look, one state, and nobody has agreed to it. CDS
is a Claude Code plugin that gives design work steps. Claude makes three different versions, you pick
one, your team approves it, and only then does it go to code.

![The prototype picker: three versions of a reading goal screen, then the chosen one in dark and on a phone](docs/images/picker.gif)

## Who it is for

- **Developers** who build screens with Claude Code and have no designer at hand.
- **Small teams** where a project manager and a designer need to agree before the build starts.
- **Designers** who want Claude to draft, and people to decide.

## What you get

- **A design system for your project.** CDS uses yours, or sets one up from a template.
- **Three real versions of every feature.** They are working HTML, not pictures. Compare them at every
  screen size, in light and dark.
- **Every state, not only the good one.** Empty, loading, offline, errors and long text.
- **Two approvals by people.** Claude prepares what they need to see, then waits. It never approves for
  them.
- **One design canvas** per feature, and one for the whole app.

![Sixteen states of one feature on a phone, from the default to loading, offline and error states](docs/images/states.png)

## See an example

[One feature, from idea to approved design](docs/examples/reading-goal.md): the three versions, the
"no" from the project manager, what changed, and the final design.

## Install

You need [Claude Code](https://code.claude.com/docs), a browser Claude can run, and Claude artifacts for
the design canvas.

**1. The skills CDS builds on.** [Impeccable](https://impeccable.style), in a terminal in your project:

```
npx impeccable install --providers=claude --scope=project
```

[Emil Kowalski's design skills](https://github.com/emilkowalski/skills), in Claude Code:

```
/plugin marketplace add emilkowalski/skills
/plugin install emil@emilkowalski
```

**2. CDS**, in Claude Code:

```
/plugin marketplace add ramjawade/cds
/plugin install cds@cds
```

To install CDS for one project only, see the [plugin README](plugins/cds/README.md#install).

## Start

1. Run `/cds:setup` once. It finds or creates your design system and writes `cds.config.json`.
2. Run `/cds:design` and say what you want to design. It takes you through the steps below.

You can also run any skill alone, at any time:

| Command | What it does |
|---|---|
| `/cds:setup` | Sets up the design system and the project's settings |
| `/cds:design` | Runs the whole flow for one feature |
| `/cds:prototype` | Makes three versions behind a picker |
| `/cds:review` | Checks a design's quality and its match with the design system |
| `/cds:canvas` | Puts the approved design on a canvas, with all its states |

## How it works

Claude runs the skills on the left. People decide the two checks on the right.

<img src="docs/cds-flow.svg" width="620" alt="The CDS flow: setup, idea, prototype, critique, product approval, detail, design review, canvas, design approval, app canvas, build. A no at product approval goes back to the prototype. A no at design approval goes back to detail.">

## Status

CDS is in pilot, so the steps can still change. See the [changelog](CHANGELOG.md). Found a problem or
have an idea? [Open an issue](https://github.com/ramjawade/cds/issues/new/choose), or read
[how to contribute](CONTRIBUTING.md).

## Licence

[MIT](LICENSE). The `prototype` skill is adapted from Emil Kowalski's skill and keeps
[its own MIT licence](plugins/cds/skills/prototype/LICENSE).
