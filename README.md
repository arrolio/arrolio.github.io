# arrolio.github.io

Website for **Arrolio** — the model-centric paged-media system.

- Live: https://www.arrolio.org (GitHub Pages, `public/CNAME`)
- `arrolio.org`, `arrolio.net` and `arrolio.com` redirect to `www.arrolio.org`
  (DNS-level redirects configured outside this repository)
- Built with Astro + Tailwind CSS; deployed by
  `.github/workflows/deploy.yml` on pushes to `main`

## Local development

```bash
npm ci
npm run dev      # http://localhost:4321
npm run build    # dist/
```

## Pages

| Path | Content |
|---|---|
| `/` | Overview: the stack, the four models, brand and palette, ecosystem, get involved |
| `/models/` | Model reference: Content, LayoutSpec, PSM, PPS, front ends, Han annotations and vertical writing, outputs |
| `/language/` | The PSM and PPS model languages, syntax samples, Rust crate and Ruby gem |
| `/about/` | The name (arroyo + folio), logo and colours, the initiative, standards, get involved |

## Branding

Assets live in `public/` and the full usage guide is in
[`docs/branding.md`](docs/branding.md).

- Full logos (light/dark): `public/arrolio-logo-full-{light,dark}.svg`
- Icons (light/dark): `public/arrolio-logo-icon-{light,dark}.svg`
- Favicon: `public/favicon.svg`
- Palette: Ink `#10304A`, Paper `#F7F3EA`, Vermilion `#D6452B`,
  Stream `#2A7F8E`, Gold `#C9A227`

The mark: a flowing stream ribbon over three descending folios — the stream
that becomes pages. The last folio is vermilion (the seal colour of woodblock
printing).
