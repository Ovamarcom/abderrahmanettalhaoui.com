# Wordmark and share-card fix

The intro wordmark and the social share card on abderrahmanettalhaoui.com spelled the name
"Abderhman" instead of "Abderrahman". Both files here are the corrected versions. The live site
already serves them; this folder is what his local Astro project needs so the next rebuild does not
put the misspelling back.

## What replaces what

| File here | Replaces, in the local Astro project | Where it shows |
| --- | --- | --- |
| `wordmark-block.svg` | The `<svg class="nameout" viewBox="0 0 4171 1538"> ... </svg>` element in the component that renders the intro wordmark | The opening intro animation on `/` and `/ar/` |
| `og.jpg` | `public/og.jpg` | Every link preview: LinkedIn, WhatsApp, X, Slack |

## wordmark-block.svg

Paste this element over the existing one. What changed:

- The first line now has 11 glyphs (Abderrahman) instead of 9 (Abderhman). The two added letters
  reuse the exact existing `r` and `a` outlines from the same wordmark, so the typeface, weight and
  letterforms are unchanged. Only their positions are new.
- `viewBox` width went from 4171 to 4900 (same 1538 height), because the line got longer.
- The second line's group moved from `translate(283.0 1528.0)` to `translate(647.6 1528.0)`, so
  "Ettalhaoui" stays centred under the longer first line exactly as before.
- `class="gl"` and `pathLength="100"` are kept on every glyph, so the draw-in animation and the
  blueprint styling behave the same.

**Do not paste `data-astro-cid-*` attributes back in.** Astro adds those at build time; they are not
in this file and they change between builds.

## og.jpg

Drop it over `public/og.jpg`. Same 1200x630, same `#0c0d12` background, same 48px grid, same six
service dashes in the same colours and positions, same cream `#f4f1ea`. The first line is two glyphs
longer, so the type is set at 150px cap height instead of 176px to keep the original side margins;
the block is centred and the dashes sit 506px down instead of 554px.
