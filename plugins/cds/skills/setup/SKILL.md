---
name: setup
description: Set up the Canvas Design System (CDS) for a project. Finds or creates its design system, writes cds.config.json and runs Impeccable's init. Use when the user types /cds:setup, or when a CDS skill finds no cds.config.json.
---

# CDS setup

Do this yourself; the user runs nothing apart from installing a missing skill. Ask one question at a time.

**One time only.** Setup is done when `cds.config.json` exists at the repo root: then read it, run
steps 0 and 7 and nothing else. `PRODUCT.md` on its own does not mean setup is done. Redo setup only
when the user asks.

## 0. Skills CDS needs

Do this before any question. CDS needs the **Impeccable** skill and **Emil Kowalski's design
skills** (`emil-design-eng`, `animate`, `review-animations`). Look for them among the skills you can
use. If one is missing, say which, give its commands, and wait while the user installs it:

- Impeccable, for this project only: `npx impeccable install --providers=claude --scope=project`.
  Or as a plugin: `/plugin marketplace add pbakaus/impeccable`, then install it from `/plugin`.
- Emil's skills: `/plugin marketplace add emilkowalski/skills`, then
  `/plugin install emil@emilkowalski`. Or `npx skills@latest add emilkowalski/skills`.

Installing downloads code, so the user runs it or approves it. A new install may need a new
session. Skills from a plugin carry a prefix, such as `/emil:animate`. If the user chooses to go on
without one, list the CDS steps that will not run, and add that list to `notes` in the config.

## 1. Design system

First ask: **do you have a design system?** Look in the repo too (design system pages, CSS
variables, a theme file, Tailwind config) and say what you found. Then follow one path:

- **None:** copy the three files in [template/](template/) into the repo (suggest
  `design/design-system/`): [foundations.html](template/foundations.html),
  [components.html](template/components.html) and the shared [system.css](template/system.css).
  Ask for the app name, the main colour (`--brand`) and the font (`--font`), one at a time. Set the
  colour and font in `system.css` and the name in both pages' title and sidebar. The template sizes
  everything in `rem` on the 16px browser default; keep it that way. Then check contrast (below). Check both pages in a browser at every width, then show them and wait for
  approval. `source`: `template`.
  **Contrast, in light and dark.** Text on a main-colour button (`--on-primary` on `--primary`) and
  `--primary-ink` on `--bg`, `--surface` and `--primary-soft` need 4.5:1. The focus ring
  (`--primary` on `--surface`) needs 3:1.
  - Set `--on-primary` to `#ffffff` or `#10131a`, whichever contrasts more with the button.
  - If `--primary-ink` fails, mix more black (light) or white (dark) into it.
  - If the focus ring fails, say so and propose a darker shade of the user's colour. Don't change
    their colour without asking.
  - Say when the main colour looks like `--success`, `--warning` or `--danger`, so a button could
    read as a status.

- **HTML pages:** use them as they are and record their paths. `source`: `page`.
- **Only in code:** build the pages from the CSS or theme values, using the template's layout.
  Invent nothing; list what is missing and ask. Show it and wait for approval. The code stays the
  source. `source`: `code`.
- **Somewhere else** (Figma, a website): build the pages from what the user shares or exports, list
  the gaps, show it and wait for approval. `source`: `external`.

## 2. Settings

Agree the settings below, but don't write the file yet (step 6). Fill what you can find in the repo,
show it, and ask only about what is missing. Mark nothing as decided that the user did not say.

```json
{
  "appName": "Acme",
  "designSystem": {
    "pages": ["design/design-system/foundations.html", "design/design-system/components.html"],
    "source": "template"
  },
  "productNotes": "PRODUCT.md",
  "productSources": ["README.md"],
  "folders": {
    "prototypes": "dist/prototypes",
    "olderPrototypes": null,
    "canvas": "design",
    "appCanvas": "design/app"
  },
  "breakpoints": [
    { "name": "phone", "min": 0, "check": 390 },
    { "name": "tablet", "min": 768, "check": 768 },
    { "name": "laptop", "min": 1024, "check": 1024 },
    { "name": "desktop", "min": 1280, "check": 1440 }
  ],
  "sidebarFrom": 1024,
  "themes": ["light", "dark"],
  "language": "English",
  "sampleContent": "realistic content from the product's own subject",
  "approvers": {
    "product": [{ "name": "Priya", "role": "Project manager", "email": "priya@example.com" }],
    "design": [
      { "name": "Sam", "role": "Tech lead", "email": "sam@example.com" },
      { "name": "Lee", "role": "UI designer" }
    ]
  },
  "build": "the repo's own issue, plan, code and pull request process",
  "notes": []
}
```

- `breakpoints`: the values above are the CDS default. Use the project's own if it has them, and
  update the template pages to match. A breakpoint runs up to the next one's `min`.
- `approvers`: two levels, each a list of people with a `name`, a `role` and, for email approvals, an
  `email` (optional). The names above are only examples. The config is committed, so ask before
  adding an address.
  - `product`: project managers or project owners, who give the go / no-go on the idea (CDS step 4).
  - `design`: UI designers or tech leads, who approve the feature canvas (CDS step 8).

  Ask about each level separately, and suggest more than one person, so work doesn't wait when
  someone is away. Any one person on a level's list can approve for it. An empty list (`[]`) means
  the user approves that level. An older config with a single `approver` is read as one person in
  `design`, with `product` empty.
- `notes`: project rules that every CDS skill must follow.

## 3. Ignore prototypes

Add the prototype folder to `.gitignore` if git does not ignore it yet.

## 4. Product notes

Run Impeccable's `init` flow (`/impeccable init`) only when the product notes file is missing. Fill
it from `productSources`. Ask only about a gap that blocks the work, and mark anything unknown as
an open decision. Emil's skills have no setup step; hold every Impeccable and Emil skill to the
product notes and the design system pages.

## 5. Browser

Check that a browser runs here, because the design review (step 6) and the canvas check (step 7) need one.
If Playwright's Chromium or Chrome cannot be downloaded, Chrome for Testing's headless shell from
storage.googleapis.com works; as root, start it with `--no-sandbox` and point `CHROME_PATH` at it
for the Impeccable CLI. Say plainly if no browser works.

## 6. Config file

Write `cds.config.json` at the repo root, last: the file means setup is done, so a setup that stops
earlier starts again.

## 7. Token check, before any demo

Compare the breakpoints, colours, spacing, radii and type that the feature's prototype or existing
design uses with the design system pages. With `source` `code`, also compare the pages with the code.
List every difference (for example a sidebar that starts at 992px where the config says 1024px)
and ask which is right. Start no demo while a difference is open.

## 8. Report

Say in one or two lines what is ready and what is still open. Next step: `/cds:design`.

**Rules:** apart from installing skills (step 0), the user runs nothing; `init` is never rerun unless they ask.
