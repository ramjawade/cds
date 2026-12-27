---
name: design
description: Take a feature from an idea to an approved design on the canvas, one step at a time; also takes changes to an already approved feature. Use when the user wants to design a new feature, redesign one, or improve a feature whose design is already approved.
---

# Canvas Design System (CDS)

A design flow on top of the Impeccable skill and Emil Kowalski's design skills.

Read `cds.config.json` at the repo root first; if it is missing, run `cds:setup`. The app name,
paths, breakpoints, themes, design language, approvers and project rules (`notes`) all come from it.

Run one step at a time. Ask one question at a time. Stop at every check and wait for the user.
Designs are HTML, never PNG. Use the design system pages named in the config.

There are two kinds of step. **Skills** are run by Claude. **Checks** are a person deciding: Claude
prepares what they need to see, then waits, and never approves for them. A check that is not
approved sends the work back, as the table says.

| # | Step | Kind | Tool | Output | Next, and if not approved |
|---|---|---|---|---|---|
| 0 | Setup (once) | Skill | `cds:setup` | Design system, config, product notes, a working browser, token check | Open token differences settled |
| 1 | Idea | Skill | `/impeccable shape` | Design description: a short brief with the scope locked | User confirms it |
| 2 | Prototype | Skill | `cds:prototype` (Claude or the user starts it) | Three HTML demos with a picker; ends in a final draft (one chosen version) | Loops until the team is satisfied with one |
| 3 | Critique | Skill | `/impeccable critique` | The final draft, with critique notes | Big problems go back to step 2 |
| 4 | Product approval (go / no-go) | Check 1 | Anyone in the config's `approvers.product` (project manager or owner); the user if empty | The final draft approved as the idea to build | Not approved: back to step 2. Yes, with conditions: step 5, fixed there |
| 5 | Detail | Skill | `/impeccable` `layout`, `typeset`, `colorize`, `clarify`, `animate`, `onboard` | Detailed design with every state built | User confirms the state list |
| 6 | Design review | Skill | `cds:review` | Checked design and one report: quality and the design system | Problems found: back to step 5 |
| 7 | Canvas | Skill | `cds:canvas`, then a browser check side by side with the prototype | Feature canvas. Page 1: final, every size in one row. Page 2: all states, one row per state. It matches the prototype | The canvas goes to step 8 |
| 8 | Design approval | Check 2 | Anyone in the config's `approvers.design` (UI designer or tech lead); the user if empty | The feature canvas approved | Design change: back to step 5. A copying mistake: back to step 7. Yes, with conditions: fixed before step 9 |
| 9 | App canvas | Skill | `/impeccable extract`, `/impeccable document` | Feature added to "<app name> (App)"; design system updated | - |
| 10 | Build | - | The config's `build` process | Issue, plan, code, PR | User approves plan, then merges |

This is the ideal order. Every skill can also be run alone, at any time, such as `cds:review` on an
existing design. A skill run alone stops at no check and writes nothing to `progress.md`, unless the
user asks. If it needs something an earlier step would have made, it asks the user for it in one
question instead of refusing.

**Who approves.** Each level in `approvers` lists people with a `name` and a `role`. Any one of them
can approve, so work doesn't wait when someone is away. One "no" sends the work back, even if someone
else said yes. If a level's list is empty, the user approves it. An older config with a single
`approver` is read as one person in `design`, with `product` empty.

## Features move on their own

Each feature has its own approvals, branch and canvas. As soon as one passes step 8, take it through
step 9 and merge it; never wait for another feature. If a feature needs something another unmerged
feature builds, say so in the approval request. The one merged later brings the app canvas up to date
with both. Merging here means the design files: the canvas copies, `progress.md` and the design system.

**Merge rules.**

1. A change between a feature's approval and its merge needs a fresh approval at the same check, even
   when the merge itself caused it. The exception is a change that only meets a condition of that
   approval (see Yes, with conditions). After the merge, changes follow Change size below.
2. A change to something shared (a design system token or part, or the navigation) needs a design
   approver's yes.
3. Merge one feature at a time, on top of the latest main branch. Ask the user before merging or
   pushing.
4. After each merge, recheck the features already merged in a browser, at every width and theme. A
   broken one is fixed before the next merge.

## Shell app and navigation

Whether the app has a shell depends on its style: the frame and navigation around the screens, such as
a sidebar, top bar or bottom tabs. When it has one, the shell is a feature of its own, with its own
steps, approvals and canvas. Design it first if you can.

- Other features are designed inside the approved shell and don't change it.
- A feature that needs a new navigation item or a change to the shell says so in its approval request.
  The change is made to the shell feature, and needs a design approver's yes.
- While there is no approved shell, say so in the request and name the navigation the feature assumes.

An app with no shared navigation skips this.

## Saved progress

Keep `<canvas>/<feature>/progress.md`, which is committed so the whole team sees it (the prototype
folder is ignored by git): the confirmed design description, the confirmed state list, the chosen
version's file, and each check's answer, approved or not, with its reason, date and the name and role
of who gave it. Write to it as soon as something is confirmed. An older feature may still have the
file in its prototype folder; move it.

The app canvas's `Index` page (below) shows every feature's progress and approvals in one place.
Add the feature's row at step 1 and update it after each step and each check. Commit the row and
`progress.md`, and ask the user to push them so others can see where the feature is. Sharing this
record early is not merging the feature.

## Where to start

- **A feature already in progress:** read its `progress.md` and carry on from the first step not yet
  passed.
- **New feature or redesign:** step 0, then step 1.
- **Change to an approved feature** (its screens are on the app canvas's `App` page): skip steps 1 to 4 and size
  the change (below).

## Change size

State the size and the reason in one line; the user can change it. If the work grows, stop and move
up a size. Start from the approved prototype in the prototype folder (or the older prototype folder).

| Size | What counts | Path | Who approves |
|---|---|---|---|
| Small | Wording, colour or spacing inside one feature; same layout and states | Edit the prototype, check the affected screens in a browser (all widths and themes), update those artboards and check them against the prototype (step 7), update the App page and Index date. No step 4 or 8. | The user, once, after the artboards |
| Medium | A new state, a layout change, or a change to a shared token or part | Confirm the scope in one line, detail, run the design review on what changed, step 4 again if the change alters what the feature does, update the feature's canvas and check it (step 7), step 8, update the App page and Index date | A design approver, once, on the canvas |
| Large | A new user flow, or changed navigation | The full flow from step 1 | Both checks |

Step 10 is the same for every size. A change to a shared token or part is never small: list the
features that use it. Their canvases are updated when each is next changed, unless the user asks
sooner. Always update the feature's existing canvas, never a new one.

## Setup (step 0)

Run `cds:setup` quietly. It runs once; after that it only runs the token check for the feature.

## Idea (step 1)

Run `/impeccable shape`, then write a design description: a short brief with two lists, **In scope**
and **Out of scope**. The user confirms it. From then on the scope is locked: anything extra that
comes up in later steps is flagged to the user in one line, never added. A scope change goes back
to this step.

## Prototype (step 2)

1. `cds:prototype` proposes three versions, each with navigation checked in a browser at every
   configured width.
2. The user checks them.
3. Combine, remove or add as asked, rebuild in the same picker, and go back to 2.
4. Leave the loop only when the team is satisfied with one version. That version is the final
   draft. Go to step 3.

## Critique (step 3)

Run `/impeccable critique` on the final draft, in a browser. Keep it short: it is a quick look for
big problems, before the person who approves sees the draft. Big problems go back to step 2. Give
the approver the draft and the notes together. The full audit waits until every state exists (step 6).

## Sharing with approvers

An approver may be on another machine, so they get links they can open, never a path on the
designer's computer.

- **What gets a link:** at step 4, the final draft, as an artifact (a private page on claude.ai); at
  step 8, the feature canvas. The critique notes and the review report go in the same request.
- **Ask first:** creating the page sends the design to claude.ai, so ask the user before the first
  one. It starts private: Claude can't share it, so ask the user to share it with the approvers.
- **The request:** save it as `<canvas>/<feature>/step4-request.md` or `step8-request.md` with the
  links, what to look at and who can answer. Put the links in `progress.md` and the feature's
  `Index` row.
- **Two ways to get the answer.** Ask the user which one, each time:
  - **Email:** write the email to the level's approvers (their `email` in the config): the feature,
    what they are approving, the links and how to answer (yes; yes, with conditions; or no, with a
    reason). If an address is missing, ask the user for it. Show the email to the user. With an email connector, send it only after the user says yes; without one, the user sends
    it. The approver's reply is the answer: read it with the connector, or ask the user what it says.
    A link must be shared with them first, or they can't open it.
    The reply is the evidence: record the sender, date, subject and the words that give the answer in
    `progress.md`, not the whole mail or any address.
  - **Manual:** the user asks the approver directly (in person, chat or a call), or the approver
    comments on the page, and the user tells you the answer. The developer is responsible for sending
    the request and getting the answer; record it as taken by hand, with who reported it.

  Either way, record the answer, how it came, the date, and the approver's name and role. Never
  take silence as approval.
- **No link possible** (no claude.ai artifacts): commit the request to the feature's branch, with a copy
  of the final draft (step 4) or the canvas files (step 8) in `<canvas>/<feature>/`. Ask the user to
  push it, and say the approver has to open them from there.

## Yes, with conditions

An approver may say yes if something gets fixed. It is a third answer, not a plain yes.

1. Record each condition in `progress.md` as open, numbered, in the approver's words. Read them
   back through the user if one is unclear. The `Index` row says "yes, with conditions".
2. From step 4: go on to Detail (step 5), fix them there, and have them confirmed before asking for
   step 8. From step 8: fix them in the prototype and then the canvas, run the design review on what
   changed, and have them confirmed before step 9.
3. Show the fixes to the person who set the conditions, with a link, the same way as the request
   (email or manual). If they are away, another approver on the same level can confirm. Then mark
   each condition met, with the name and the date. If they said they don't need to see it, record that and mark it met after the check.
4. A feature with an open condition is never merged or added to the `App` page. Claude never
   decides a condition is met for the approver.

A change that goes beyond the conditions is not covered by the approval: ask again.

## Product approval: go / no-go (step 4)

Check 1. Any one person in `approvers.product` (project manager or project owner) approves the idea:
is this the right thing to build? If the list is empty, the user decides.

1. Share with them (see Sharing with approvers) the design description (in and out of scope), a link
   to the final draft that works at every configured width, the critique notes, and what the other
   two versions were.
2. Wait for their approval. Claude never gives it for them, and the user's own choice at step 2
   does not stand in for a named approver.
3. Record the name, role, date and what was approved in `progress.md`.

Not approved: go back to step 2. A scope change goes back to step 1.

## Detail (step 5)

- First list the feature's states and confirm the list with the user in one question. Check each
  of: default, empty, loading, error, success, disabled, long text and offline, plus the
  feature's own steps. Drop only a state that cannot happen, and say why.
- Build every confirmed state into the chosen version's file,
  `<prototypes>/<feature>/<version>.html`, at every width and theme. It shows a state from
  `?state=<id>`. List the states in the harness's `CONFIG.states`, so each one can be opened
  directly.
- Then detail with the Impeccable commands the feature needs.

## Design review (step 6)

Run `cds:review`. It checks the detailed design in a real browser, runs the critique and audit with
scores, fixes what it finds, and checks everything against the design system, with one report.
Problems it cannot fix go back to step 5, and the review runs again.

## Canvas (step 7)

Run `cds:canvas`. It makes the feature canvas from the prototype and checks it against the prototype
in a browser.

## Design approval (step 8)

Check 2. Any one person in `approvers.design` (UI designer or tech lead) approves the feature canvas:
it follows the design system and the design they know. If the list is empty, the user approves.

1. Share with them a link to the feature canvas, the design review report, and a short list of what
   the design uses:
   tokens and parts, any new or changed part or token, and anything the code will need.
2. Wait for their approval. Claude never gives it for them. Record the name, role, date and any accepted
   difference in `progress.md`.

A design change goes back to step 5, so the prototype and the canvas stay the same. A copying
mistake on the canvas goes back to step 7. If the design no longer matches the idea approved at step
4, say so: a product approver decides again.

## App canvas (step 9)

- One canvas for the whole app, named with the app name and "(App)", such as "Acme (App)".
  If it does not exist, ask the user, then create it (at step 1 of the first feature) from the Design type and save a copy in
  the config's `appCanvas` folder.
- Naming: feature canvases are the app name plus the feature ("Acme sign-in"); pages here are
  `App` then `Index`; artboards are named by screen size.
- Page 1, `App`: only full, approved features, one artboard per screen size, playable. States stay on
  each feature's own canvas and are never copied here.
- Page 2, `Index`: the record of every feature, in progress or approved, one row each: what it
  covers, the step it is on, the product and design approvals (name, role and date, or waiting, or
  not approved), and a link to its feature canvas and its folder in the repo. A row is added at step 1.
  Change only your own feature's row, so two designers don't overwrite each other.
- A feature's screens are added to the `App` page only after its canvas is approved at step 8.
- Then `/impeccable extract`: add the feature's reusable parts and tokens to
  the design system pages, replacing any section the feature changes. With `source` `page`, ask
  before writing into the pages. With `source` `code`, list the new values; step 10 adds them to the
  code.

## Rules

- Steps 1 to 9 happen before the feature is built, with no code PR; only design files are merged. An issue can be logged early, but a
  feature with a design change is built only after its design is approved.
- Prototypes and canvases use the config's `language` only. Other languages are checked when the
  code is built.
- Every design works at every configured breakpoint; the sidebar starts at `sidebarFrom`.
  Prototype, design review and canvas cover every breakpoint.
- A check that is not approved always sends the work back as the table says; never skip ahead.
- Claude can run `cds:prototype` itself with the confirmed design description; the user can also
  start it.
- Impeccable commands run as `/impeccable <command>`; use only the ones the feature needs, and say
  which were skipped. `animate` is also one of Emil's skills: run `/impeccable animate`, and follow
  Emil's `animate` for timing and easing.
- If a command can't run, say so and check what you can by hand.
- Prototypes (the HTML demos) are never committed, except a final draft shared when no link is
  possible: they live in `<prototypes>/<feature>/`, which git
  ignores. In a cloud session keep them at the same path in the shared project folder. Older
  prototypes that are already committed stay where they are.
- Feature canvas copies go in `<canvas>/<feature>/`, the app canvas copy in `appCanvas`.
- No app code before step 10.
