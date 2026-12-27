---
name: review
description: CDS step 6, the design review. Check a feature's detailed design in a real browser, score it, and check it against the design system, in one pass, with one report. Use when cds:design reaches step 6, or when the user asks to review a design against the design system.
---

# Design review (step 6)

One skill that checks the finished design on two things: quality, and fit with the design system
(DS). It gives one report. It approves nothing; a design approver does that at step 8.

## Input

Read `cds.config.json` first (if it is missing, run `cds:setup`). Then take the feature's detailed
design and every confirmed state from `<prototypes>/<feature>/`, its `<canvas>/<feature>/progress.md` (if it is missing
because the skill runs alone, ask which feature and what it should cover, in one question), and the design
system pages named in the config (`designSystem.pages`). With `source` `code`, also read the code
the pages come from.

## Quality

- **State check first:** open every confirmed state at every width. If any state is missing or
  broken, the review fails: go back to step 5 and build it. The canvas never finds a state that
  the prototype lacks.
- Open the design in a real browser (see `cds:setup`) at every breakpoint's `check` width, in every
  theme. Check too that nothing is cut off or squeezed at 320px wide and with the browser's text
  size at 200%. A screenshot alone is not a review: without a browser check that passes, there is
  no sign-off.
- Run the full `/impeccable critique` and `/impeccable audit` with their scores (critique's
  heuristics out of 40, audit's dimensions 0 to 4). Critique includes Impeccable's own `detect`
  and `measure` (align, optical) checks on the rendered page; say if they did not run. Fix what
  is found in the same step, then run `/impeccable harden`, `/impeccable adapt` and
  `/impeccable polish`.

How to check 200% text and 320px:

1. Set the browser to the width with desktop metrics, not phone emulation: emulation can widen the
   page to fit and hide the overflow.
2. Set the root text size to 200% (`document.documentElement.style.fontSize = '200%'`), at 320px and
   at every breakpoint's `check` width, for every state.
3. Compare `document.documentElement.scrollWidth` with the width you set. Larger means overflow.
4. Look at each screen too, for clipped or overlapping text, cut-off controls and values cut off
   inside fields, which the width check misses.
5. Text that did not grow is set in fixed units: that is a finding.

Give a score only for a command that ran. If one can't run, check what you can by hand, mark it
"not run" with the reason, and give no score for it.

## Design system

Compare everything with the design system pages. List every difference; never fix one silently.

1. **Tokens:** colours, type, spacing, radii and motion timings. A hard-coded value that a token
   covers is a difference.
2. **Parts and patterns:** each part used exists and is used as documented; layout, navigation and
   form behaviour follow the system. A new or changed part is listed, with why it is needed.
3. **Breakpoints and themes:** they match the config, and the sidebar starts at `sidebarFrom`.
4. **States:** every state uses the system's own empty, loading, error and disabled treatments.
5. **Fit with the build:** what the code will need that the system does not have yet (new parts,
   tokens, data, routes).
6. **Idea:** the design still matches the idea approved at step 4. If it has drifted, say so.

## Report

One short list, saved to the feature's `progress.md` (run alone, give it in the chat instead, unless
the user asks to save it):

- Each command that ran and what it found, each that was skipped and why, and the scores before
  and after the fixes. Say plainly if one could not run.
- Each design system difference: where it is, what the system says, what the design does, and a
  suggested fix. New or changed parts and tokens in one list.
- Anything that could not be checked, and why.

Problems found go back to `cds:design` step 5 (Detail), then the review runs again. When the
report is clean, or each difference is accepted with a note by the user, go to the canvas.
