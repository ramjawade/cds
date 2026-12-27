---
name: canvas
description: Turn an approved HTML prototype into its own design canvas, with the final design on page 1 and all its states on page 2. Use after a prototype version is approved, or when the user asks to put a prototype on a canvas.
---

# Prototype to canvas

## Input

The approved HTML prototype (one version, not the whole picker), from the prototype folder in
`cds.config.json` (or the older prototype folder), after CDS step 4 (product approval) and
step 6 (design review). If it is unclear which version was approved, ask. Do not redesign it: keep its layout, copy, colours and type.

## Context

This skill also works alone, without the earlier steps: if the review or approval is missing, say so
in one line and go on if the user agrees.

Read `cds.config.json` first (if it is missing, run `cds:setup`), then the product notes it names;
they hold the users, languages and constraints.

## Steps

1. Create a new canvas from the Design type, one per feature, titled with the app name and the feature
   name, such as "Acme sign-in".
   Follow the instructions that the create call returns. Never add to another feature's canvas.
   For a change to an approved feature, update that feature's existing canvas instead of creating
   one, and redraw only the artboards the change touches.
2. Take the state list confirmed at CDS step 5 (in the feature's `progress.md`) and check that the prototype has every state. If
   one is missing, stop: it goes back to step 5, and the canvas never draws a state the prototype
   doesn't have. With no confirmed list (an older prototype), list the states first (default,
   empty, loading, error, success, disabled, long text, offline, plus the feature's own steps),
   confirm them with the user, and send any missing ones back to step 5.
3. In `project/canvas.json` add two pages: `final` ("Final") and `states` ("All states").
4. Layout: all sizes stay on the same page, never a page per device. Sizes are the breakpoints'
   `check` widths, in columns from smallest to largest. Rows are evenly spaced and the columns line
   up from row to row.
5. Page `final`: one row, the approved design at every size.
6. Page `states`: one row per confirmed state, in the order the user meets them, each artboard
   titled with its number, state and size, such as "8 Offline, phone". Draw each state at the
   smallest size where it occurs. Add a wider size only where the part that state changes is placed
   or behaves differently there (a bottom sheet that becomes a dialog). The frame around it, such as
   a sidebar replacing bottom tabs, doesn't count: the Final page already shows it. Leave a skipped
   size's column empty, and name the skipped sizes in the row.
7. Build every artboard from the prototype's own CSS: copy its tokens, sizes and spacing, and
   start each artboard with `*{box-sizing:border-box}` as the prototype does. Keep its device
   details, such as the phone status bar, and its stand-in content and wording.
8. Make it playable: give every artboard `"is_interactive": true`, and link each button, tab and
   menu row that has a target artboard with `<a href="/path.dc.html">`. Say which controls have no
   target.
9. Use the config's `language` only, and the tokens on the design system pages.
10. Check it against the prototype in a browser (CDS step 7): render each artboard and the same
   state of the prototype, compare text, sizes, colours and positions side by side at every drawn width, and fix every
   difference on the canvas. List what was fixed.
   An artboard copied from the prototype's file will match it, so "no differences" proves nothing
   there. For copied artboards, check instead that each one renders, shows the state in its title
   and is not blank or cut off, and follow every link to see that it lands on the right artboard.
   Say in the report which artboards were copied and which were compared.
11. Save a copy of the canvas files in `<canvas>/<feature>/`.
12. Give the user the link, and stop for the design approval (CDS step 8). A design change goes back
   to CDS step 5; a copying mistake is fixed here.

## Done when

Both pages exist, the Final page has every size, every confirmed state has an artboard, Play mode works, the canvas matches the
prototype, and the user has the link.
