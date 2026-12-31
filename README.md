# arrolio.github.io

Website for **Arrolio** — the model-centric paged-media system.

- Live: https://www.arrolio.org (GitHub Pages, `public/CNAME`)
- `arrolio.org`, `arrolio.net` and `arrolio.com` redirect to `www.arrolio.org`
  (DNS-level redirects configured outside this repository)
- Built with Astro + Tailwind CSS; deployed by
  `.github/workflows/deploy.yml` on pushes to `main`

The site is a spoke of the Ribose news network: `npm run build` also emits and
validates the NewsML-G2 feed at `dist/news-data/`, and the deploy notifies
`riboseinc/www.ribose.com` so the hub imports new articles.

## Local development

```bash
npm ci
npm run dev                # http://localhost:4321
npm run build              # dist/ + dist/news-data/ (validated)
npm run check:conformance  # network baseline against dist/
npm run check:baseline     # network baseline against the live site
```

`check:conformance` treats absolute links as external, because the `/docs/`
tree under this origin is a separately generated specification site that a
dist-only check cannot see; `check:baseline` checks the deployed site in full
and runs after every deploy.

## Pages

| Path | Content |
|---|---|
| `/` | Overview: positioning for 2027, audiences, use cases, the stack, the four models, brand and palette, ecosystem |
| `/solutions/` | Audiences and use cases: standards bodies, government/legal accessibility, scholarly, technical docs, CJK/humanities, embedded platforms |
| `/models/` | Model reference: Content, LayoutSpec, PSM, PPS, front ends, Han annotations and vertical writing, outputs |
| `/developers/` | Developer hub: Rust, Ruby, Python and TypeScript/WASM runtimes, front ends, playground, performance, conformance |
| `/compare/` | Category comparison and the 2027 standard: PDF/UA-2, PDF 2.0, WTPDF, PDF/A-4, accessibility, determinism, vertical CJK |
| `/language/` | The PSM and PPS model languages, syntax samples, Rust crate and Ruby gem |
| `/blog/` | News index and posts (launch announcement: *Introducing Arrolio*) |
| `/about/` | The name (arroyo + folio), logo and colours, the initiative, standards, get involved |
| `/privacy/`, `/terms/` | Privacy policy and terms of use |
| `/rss.xml` | RSS feed of the news posts |
| `/news-data/newsml.xml` | NewsML-G2 feed (build-emitted, validated) |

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
