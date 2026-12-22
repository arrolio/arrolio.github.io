# Arrolio branding

Arrolio is the stream that becomes pages: *arroyo* (stream) + *folio* (leaf,
page). The mark shows a flowing stream ribbon over three descending folios;
the last folio is vermilion, the seal colour of traditional woodblock
printing.

## Assets

| Asset | File | Use |
|---|---|---|
| Full logo, light | `public/arrolio-logo-full-light.svg` | Light backgrounds (paper, white) |
| Full logo, dark | `public/arrolio-logo-full-dark.svg` | Dark backgrounds (ink) |
| Icon, light | `public/arrolio-logo-icon-light.svg` | Light backgrounds where the wordmark does not fit |
| Icon, dark | `public/arrolio-logo-icon-dark.svg` | Dark backgrounds where the wordmark does not fit |
| Favicon | `public/favicon.svg` | Browser tab icon and app identity |
| Web manifest | `public/site.webmanifest` | Installable-site metadata |

Use the full logo as the primary mark. Use the icon for favicons, avatars and
compact spaces. Match the light/dark variant to the ground: light assets on
light backgrounds, dark assets on dark backgrounds. Keep clear space around
the mark and lettering; do not stretch, rotate or recolour the assets.

## Palette

| Name | Hex | Use |
|---|---|---|
| Ink | `#10304A` | Text and the primary folios |
| Paper | `#F7F3EA` | The page ground |
| Vermilion | `#D6452B` | The delivered page and seal accent |
| Stream | `#2A7F8E` | The flowing content |
| Gold | `#C9A227` | Secondary accent |

The palette is applied across the website (including the `Palette` component
on the About page), documentation, diagrams and UI. Ink and paper carry the
base contrast; stream teal marks the flowing content; vermilion and gold are
accents for the delivered page and print-trade emphasis.

## Social and metadata

The site pages set the canonical URL, title, description and Open Graph
metadata in `src/layouts/Base.astro`; the favicon and web manifest are linked
from the same layout. When adding a new page, extend the layout props rather
than duplicating metadata.

## Usage examples

- Website header: full logo, variant selected by theme class.
- About page (`/about/`): light/dark logo showcase, palette swatches and the
  mark's meaning.
- Prose: refer to the project as **Arrolio** (capital A); the repositories
  are `arrolio/arrolio-rs`, `arrolio/arrolio` and `arrolio/design`.
