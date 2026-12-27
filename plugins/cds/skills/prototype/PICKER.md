# The Picker

The picker's appearance is **not a design decision**: it is [harness.html](harness.html). Copy that
file to `<prototypes>/<feature>/index.html` and change only its `CONFIG`: the versions, the widths,
the config's themes and, from CDS step 5, the states. It stays identical across every project so it always reads as
harness chrome, never as part of the design being judged.

## What it shows

- **The version**, at the chosen width, in an `iframe`. The version's media queries and scripts work
  as they would on a screen of that width.
- **Versions**: a dark pill at the bottom, with a replay button.
- **Width, theme and state**: a second pill at the top. The theme buttons appear when
  `CONFIG.themes` has two or more. The state list appears once `CONFIG.states` is
  filled.

The pills sit outside the frame, so they never cover the work.

## Version files

Each version is one self-contained HTML file next to `index.html`, such as `quiet.html`. It reads
its theme from `?theme=<name>` and its state from `?state=<id>`, and shows the defaults without
them. Opened alone, such as from a shared link, it follows the reader's own light or dark setting. Apply the theme the way the project does (an attribute or a class on `<html>`):

```js
const query = new URLSearchParams(location.search);
if (query.get('theme')) document.documentElement.dataset.theme = query.get('theme');
const state = query.get('state') || 'default';
```

A key pressed inside the frame doesn't reach the harness, so put this in every version:

```html
<script>
addEventListener('keydown', e => {
  if (parent === window || e.metaKey || e.ctrlKey || e.altKey) return;
  if (e.target.closest('input, textarea, select, [contenteditable]')) return;
  parent.postMessage({ protoKey: e.key }, '*');
});
</script>
```

## Behavior

- Number keys `1–N` and `←`/`→` switch versions; `R` replays.
- The version, width, theme and state are kept in the harness's URL
  (`?v=2&w=390&theme=dark&state=offline`), so a
  reload or a shared link shows the same view.
- Switching versions reloads the frame, so entrance animations run again. The swap itself has no
  transition.
