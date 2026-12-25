---
title: "Introducing Arrolio: paged media, modeled"
description: "Arrolio is a model-centric paged-media system: a semantic Content model and a typed LayoutSpec become a fully positioned Paged Stream Model, then a Page Presentation Stream, then PDF 2.0, SVG, HTML/EPUB or IDML. This introduction covers the four models, the deterministic pipeline, the model languages, the front ends, and what exists today."
pubDate: 2026-12-25
author: Arrolio
tags:
  - announcement
  - arrolio
---

## The problem

Paged media is one of the oldest problems in computing, and most of its tools solve it by making a renderer the centre of the world. FOP has its area tree. A browser has its DOM snapshot. InDesign has its object model. Each is a complete answer, and each answer is internal to the tool that produced it: the layout exists only inside that implementation, in that vocabulary, for that output format.

That has three consequences. The layout cannot be inspected as data by anything other than the tool that made it. A second output format means a second renderer, because the first one's model is not a contract anyone else can implement. And a construct a front end cannot express is dropped or approximated silently, because there is no shared vocabulary in which to say what was lost.

Arrolio's answer is to make the models the contract. A semantic document and a typed layout specification become a fully positioned layout model, and that model — not a renderer's private tree — is lowered into every output.

## The model is the contract

Arrolio is a model-centric paged-media system. Four typed models carry the whole transformation:

- **Content** — the semantic document: blocks, inlines, anchored annotations, configurable hierarchies and publication structures. It is presentation-free: no fonts, no geometry, no pages.
- **LayoutSpec** — a typed, declarative layout language: page masters, regions, columns, rules, streams, annotation lanes and character grids. XSL-FO 1.1, CSS Paged Media, IDML and the native DSL are front ends that compile into it; CHAM feeds the Content model.
- **PSM, the Paged Stream Model** — the fully positioned layout: pages → regions → boxes → lines → runs, streams and fragments, anchors, the structure tree, placed annotations and CharacterGrid.
- **PPS, the Page Presentation Stream** — the rendering model: one page's ordered drawing, glyph-run, marked-content and annotation operations, with fonts, images and colours as resources.

### Why four models

The split between the four is not decoration; it is what keeps each layer answerable to its own question. Content answers *what does the text say* and never learns a font or a page size. LayoutSpec answers *how do these kinds of content become pages* — page masters, regions, columns, rules, streams, annotation lanes and grids. The PSM answers *where did every box, line and run actually land*, after fragmentation, threading and the line-breaking algorithm have done their work. The PPS answers *what drawing operations does one page carry to a renderer*, in order, with its resources.

A tool that collapses these into one pass can produce output; it cannot tell you why the output is what it is, because the intermediate decisions were never recorded as data. With four models, each stage is inspectable, diffable and testable on its own, and a change to the line-breaking rules is a change to one stage that the PSM records.

JSON is one projection of these models. The PSM and PPS also have human-readable textual model languages, which are lossless, canonical and deterministic: printing a model always produces the same text, and parsing it returns the same model.

Because the models are the contract, every artifact is lowered from them rather than from a foreign syntax. The pipeline has two halves:

- *Content + LayoutSpec → `Arrolio::Engine::Paged` → `Output::Page[]`* — the layout pass, which fragments the content stream into pages.
- *`Output::Page[]` → `Arrolio::Renderer::Pdf` → bytes* — the render pass, which lowers each page into PDF through the pure-Ruby PDF library.

### A page, from content to bytes

Follow one paragraph through the system. It enters as a block in the Content model, with its inlines and any anchored annotations. A front end — the native DSL, XSL-FO, CSS Paged Media, CHAM, IDML — has already compiled it into that shape. LayoutSpec says which page template catches it, which region and column it flows in, what style sets its type, and how the footnote it carries is placed in the footnote area.

The layout pass threads the stream through the regions and fragments it into pages. The PSM records the pages, each with its regions, boxes, lines and runs — the paragraph is now a run on a line in a box in a region on a page — along with the structure tree and the placed annotations. The render pass lowers each PSM page into a PPS page: ordered `draw_shape`, `glyph_text`, marked-content and annotation operations, plus the fonts, images and colours they reference. Finally the PPS is lowered to PDF through the PDF document model, and the same PPS can be lowered to an SVG preview or another target.

Every step is a value. Nothing happens that is not recorded in a model.

## Deterministic, and never silent

Two properties make the model contract worth having.

**Determinism.** Sorted-key canonical JSON, stable ids and byte-identical output: the same content and the same layout specification produce the same bytes, every time, on every run. The golden `layout.json` is the test contract — a layout is a file you can diff, not a screenshot you have to eyeball. Determinism is also what makes the Ruby implementation usable as a differential oracle against the Rust engine: the two are compared on the same model, not on their renderings.

**No silent drops.** An unsupported construct emits a typed diagnostic from a shared code registry; it is never a silent omission. A front end that cannot express a construct says so, in a vocabulary both the front end and the model understand. That is the difference between a system that degrades honestly and one that quietly loses a footnote.

## PDF 2.0, and the page as a real document

The PDF target is PDF 2.0, not a legacy subset. Arrolio emits tagged output with PDF 2.0 SSN structure and the MathML and FENote namespaces, and it targets the PDF/A-4, PDF/UA-2 and WTPDF conformance gates. A page is a document with a structure tree, not a picture of text.

The same holds for the languages the page is written in. Arrolio has native vertical writing and Han annotation lanes — ruby, 雙行小注, 眉批, 評點 and collation — as first-class anchored ranges with an open kind registry and scholar layers, carried through CHAM. A paged-media system that cannot place a gloss without turning it into a footnote is not a model of the document; it is a model of one tradition's page.

## The model languages

PSM and PPS each have a textual language, and the languages are part of the contract rather than a debugging aid:

- The **PSM language** writes pages, regions, boxes, lines and runs; streams and fragments; anchors, structure and placed annotations — in one balanced, form-based syntax with geometry constructors such as `rect()` and `point()`.
- The **PPS language** writes one page's ordered operations: `draw_shape`, `glyph_text`, marked content and annotations, plus the font, image and colour resources they reference.

Both are lossless and canonical: parse, print, parse again and the model is unchanged. The Rust crate exposes the round trip directly as `parse_psm`, `print_psm`, `parse_pps` and `print_pps`. The published specifications — RS 1000 to RS 1004, the Model Language, the LayoutSpec Language, the PSM and PPS languages and the CHAM Content Model — are the normative text.

## The front ends

Arrolio takes input from the formats real documents are already written in:

- **XSL-FO 1.1** — the FOP and Antenna House vocabulary;
- **CSS Paged Media**;
- **Metanorma presentation XML**;
- **CHAM** — Hanology annotated texts, with their annotation ranges carried as first-class anchored ranges;
- **IDML** — and a native LayoutSpec DSL.

Each compiles into the same models. The target is a paged-media system that covers and goes beyond Apache FOP, Antenna House Formatter, Vivliostyle and InDesign: an open typed model, an open construct registry, native vertical writing and Han annotation lanes, tagged PDF 2.0 with PDF/A-4 and PDF/UA-2, and byte-identical deterministic output.

## What the models make possible

Once the layout is data, several things that are hard in renderer-first systems become ordinary:

- **Inspection.** The PSM can be printed in its textual language and read: every page, box, line and run with its geometry and structure. A layout bug is a diff, not a mystery.
- **Differential testing.** Two implementations — the Rust engine and the Ruby reference — can be compared on the same models. The golden `layout.json` is the contract both are held to, and a difference is a finding, not a rendering artefact.
- **Several outputs from one layout.** SVG, HTML/EPUB and IDML are lowerings of the same models, not separate layout computations. A new output does not mean a new layout engine.
- **Third-party front ends.** A front end compiles into the models and inherits every downstream capability. It does not need to know about glyph runs or PDF objects to produce tagged PDF.
- **Diagnostics by registry.** An unsupported construct is a typed diagnostic with a stable code; clients can test for it, and a construct that lands later joins the registry.

## The name and the mark

The name Arrolio fuses *arroyo* — a stream — and *folio* — a leaf of a book, a page. The stream that becomes pages: that is the architecture in two words. The mark is a flowing stream ribbon over three descending folios — the incoming content and the pages it resolves into — with the final folio in vermilion, the seal colour of traditional woodblock printing, for the delivered page.

## The ecosystem

| Project | What it is |
| --- | --- |
| **arrolio-rs** | The Rust production engine — one core `arrolio` crate: models, engine, text, front ends, renderers. |
| **arrolio-ruby** | The Ruby reference implementation and differential oracle — the `arrolio` gem on RubyGems, with precompiled native gems and Ractor-parallel rendering through `Arrolio::Parallel`. |
| **design** | The paged-media architecture design set (docs 00–14) and milestones (M0–M6). |
| **claricle-pdf** | The PDF 2.0 document model and writer — the PPS lowering target. |
| **eikogram** | The format-neutral drawing model — the PPS → SVG preview. |
| **arrolio-python**, **arrolio-ts** | The Python and JavaScript/TypeScript runtimes, shipping the Rust engine precompiled (no toolchain at install time). |

Arrolio is the middle layer of a three-library stack: `eikogram-pdf` owns the pure-Ruby PDF bytes ↔ model work; Arrolio owns the paged layout; and `loom` — a separate gem, not yet built — will own the multi-target layout compiler (a higher-level DSL, plus CSS, XSL-FO and IDML). The program is maintained by Ribose Inc. and published under BSD-2-Clause.

## Getting started

The Ruby gem is the shortest path to a page:

```ruby
require "arrolio"

Arrolio.compose("out.pdf") do |doc|
  doc.page_size = :A4
  doc.margins   = 25
  doc.heading "Introduction"
  doc.text   "Hello, World!"
end
```

The same engine is reachable from the model layer explicitly:

```ruby
content = Arrolio::Content::Document.new
content.add_section("Introduction", level: 1) do |section|
  section.add_paragraph("Hello, World!")
end

layout = Arrolio::LayoutSpec.new
layout.add_page_template(:body, page_size: :A4, margins: 25)
layout.add_style(:body, font: "Times-Roman", size: 11)

engine   = Arrolio::Engine::Paged.new(layout)
pages    = engine.layout(content)
renderer = Arrolio::Renderer::Pdf.new

File.binwrite("out.pdf", renderer.render(pages))
```

Each runtime installs from its own registry: `gem install arrolio` (Ruby 3.4+), `cargo add arrolio`, `pip install arrolio`, `npm install arrolio`. The Rust crate is the engine proper; the Ruby gem is the reference implementation and differential oracle; the Python and TypeScript packages ship the engine precompiled, so installing them needs no toolchain.

## Status

Arrolio is young and says so. The published versions today are the Rust crate at 0.1.18, the Ruby gem at 0.1.15, the Python package at 0.1.2 and the npm package at 0.1.4. The specifications (RS 1000–1004) are published, the design set (docs 00–14, milestones M0–M6) is the roadmap, and the remaining conformance gates and front ends are tracked in the issues of the respective repositories. A 0.1.x version is a statement about maturity, not about the direction: the models are the contract, and the contract is public.

## Who Arrolio is for

Arrolio is for anyone who has to produce a page and then live with it: standards bodies whose documents must be tagged and accessible, publishers whose pagination must be reproducible, and developers who need a layout they can test rather than a screenshot they have to trust. If your pipeline renders a document to PDF and nobody can tell you what the line-breaking pass decided, the PSM is the missing record. If your output must satisfy PDF/A-4 or PDF/UA-2, the structure tree is part of the model rather than a post-processing patch. And if you need more than one output from one source, the models are the source.

## Boundaries

Arrolio is the paged layout and the models that carry it. It is not a PDF library — that is `eikogram-pdf`; not a drawing model — that is `eikogram`; not the multi-target compiler — that is `loom`. And it is not a renderer-first tool with a private tree: the PSM and PPS are open, typed and printable, and every artifact is lowered from them.
