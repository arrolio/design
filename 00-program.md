# 00 — The program

One sentence: **a model-centric paged-media system** — schemas for Content,
LayoutSpec, Paged Stream Model (PSM) and Page Presentation Stream (PPS); an
engine (Rust production, Ruby reference oracle) that turns Content + LayoutSpec
into PSM; front ends that compile input languages into Content/LayoutSpec;
renderers that lower PSM into output models and artifacts.

| Layer | Model | Who produces it |
|---|---|---|
| input content | Content (01) | content adapters (metanorma XML, CHAM, HTML, IDML stories, native JSON) |
| layout language | LayoutSpec (02) | front ends (XSL-FO, CSS Paged Media, IDML template, native DSL) |
| layout | PSM (03) | **engine** |
| rendering | PPS (04) | PSM → PPS lowering |
| output | output models (05) | renderers (PDF 2.0 = claricle-pdf, SVG = eikogram, HTML/EPUB, PS, IDML) |

## Deliverables

1. **Models**: `content`, `layoutspec`, `psm`, `pps` — typed data + JSON schema
   + stable diagnostic codes. The schemas are the contract; the engine is an
   implementation.
2. **Ruby reference implementation** — today's arrolio, promoted to emit the
   full PSM; the **oracle** for `layout.json`.
3. **Rust production engine** — same models, differential-tested against the
   oracle (the pdfrb → claricle-pdf pattern).
4. **Front ends** — XSL-FO 1.1, CSS Paged Media evaluator, IDML, native DSL.
5. **Renderers** — PDF 2.0 (claricle-pdf / PPS), SVG (eikogram), HTML/EPUB,
   PostScript, IDML export; `layout.json`, diagnostics.
6. **Conformance corpus + harness** — golden PSM, parity with FOP/mn2pdf, IDML
   gem fixtures, veraPDF gates, CSS coverage vs Vivliostyle.

## Content inputs × front ends — the pairing

Content and LayoutSpec are **independent** models. The only join vocabulary is
**content-role selectors**. Front ends differ in how they pair content with
layout:

| Front end | Content it carries | Pairing |
|---|---|---|
| **XSL-FO 1.1** | the FO document itself | **bundled** — content + formatting in one XML → Content + LayoutSpec |
| **IDML** | stories + spreads | **bundled** — Content (stories) + LayoutSpec/template (spreads, master spreads, styles) |
| **CSS Paged Media** | HTML/XHTML (or role-tagged Content) | **paired** — CSS → LayoutSpec, HTML → Content, CSS selectors address content |
| **native DSL (loom)** | any Content | **orthogonal** — LayoutSpec rules select content roles |
| metanorma | presentation XML + isodoc stylesheets | content adapter → Content; styles → FO or CSS front end |

Content adapters: **metanorma presentation XML** (primary), **CHAM** (hanology
annotated texts), **HTML/XHTML**, **IDML stories**, **native Content JSON**.
Later: DOCX, Markdown.

## Layout primitives catalogue

**Kernel (closed, small):** page · page master/region · stream · fragment ·
box · line · run · anchor · structure · annotation placement · diagnostic.

**Constructs (open registry — data + handler):**
- block: paragraph, heading, list (bullets/numbering), quote, note/admonition,
  example, definition list, code block, figure (SVG/raster), math block;
- tables: rows/cols, colspan/rowspan, header repeat, split across pages;
- page: page masters, named pages, page sequences, running headers/footers,
  page numbers, counters, `string-set`, `target-counter`, TOC, index, outline;
- fragmentation: break/keep, widows/orphans, columns, floats, page floats,
  anchored objects, text wrap (bbox/contour/inverse);
- footnotes/endnotes (secondary streams); links, xrefs, bookmarks;
- inline: text styles, sub/super, links, inline images, inline math;
- **annotation lanes** (09): ruby, 雙行小注, 眉批, 評點, collation, layers;
- **vertical writing** (10): UAX #50, vert/vrt2, vmtx/VORG, tate-chu-yoko,
  ruby, emphasis, kinsoku, punctuation;
- layers / conditions → OCG.

**Inside the engine (not primitives, but required):** text shaping (OpenType),
bidi (UAX #9), line breaking (UAX #14 + Knuth–Plass), hyphenation,
justification, CJK kinsoku/mojikumi, font resolution/metrics/fallback,
font subsetting; multi-pass resolution (counters, cross-refs, TOC page numbers,
keep chains) to a fixed point.

## Renderers — each has its own output model

| Target | Output model | From |
|---|---|---|
| PDF 2.0 (+A-4, UA-2) | claricle-pdf (COS + Arlington + structure tree) | PPS |
| SVG page | eikogram Drawing → SVG (vectory/svg) | PPS |
| PostScript | PS program | PPS |
| fixed-layout HTML/EPUB | absolutely positioned pages | PSM (per page) |
| **reflowable HTML/EPUB** | HTML + CSS from Content | **Content + CSS** — not a PSM rendering |
| IDML | IDML package | Content + LayoutSpec (design-time) |
| `layout.json` / text / outline | PSM / Content | PSM |

## What "implement arrolio in Rust" alone misses

1. **Text engine + font subsystem** — shaping, bidi, line breaking, hyphenation,
   justification, CJK rules, font metrics/fallback/subsetting. Bigger than the
   box model.
2. **The resolution loop** — cross-refs, counters, string-set, TOC page
   numbers and keep chains need repeated passes until stable.
3. **The anchor/structure contract** — content range ↔ box/line/glyph range;
   structure tree for PDF/UA-2; ActualText/Alt; reading order.
4. **Diagnostics / loss ledger** at every stage; no silent drops.
5. **Registries** — kinds, lanes, box roles, handlers (the expression-problem
   answer must be designed, not assumed).
6. **Determinism** — stable ids, canonical JSON, byte-identical output.
7. **Conformance harness** — golden `layout.json`, oracle differential, CSS
   coverage list, FO coverage matrix, veraPDF gates.
8. **Layers/conditions/OCG**; **math (MathML)**; **figures (eikogram)**;
   **tables**; **index/TOC/outline/page labels/metadata**; **links/annotations**.
9. **Performance/streaming** (long documents, bounded memory), **fuzzing** of
   all parsers (foreign input), **schema versioning**.
10. **Reflowable HTML/EPUB is not a PSM renderer** — it must project from
    Content + CSS, not from pages.
11. **API surface** — CLI, library facade, JSON; **repo/crate layout**.

## Proposed Rust workspace (draft)

```
arrolio/                         # repo (workspace)
  crates/arrolio-model/          # Content, LayoutSpec, PSM, PPS (schemas + types)
  crates/arrolio-engine/         # layout: breaking, pagination, lanes, passes
  crates/arrolio-text/           # shaping, bidi, line breaking, hyphenation, CJK
  crates/arrolio-frontend-fo/    # XSL-FO 1.1 → LayoutSpec + Content
  crates/arrolio-frontend-css/   # CSS Paged Media evaluator → LayoutSpec
  crates/arrolio-frontend-idml/  # IDML package → Content + LayoutSpec
  crates/arrolio-render-pdf/     # PPS → claricle-pdf → PDF 2.0
  crates/arrolio-render-svg/     # PPS → eikogram → SVG
  crates/arrolio-render-html/    # Content → HTML (reflowable) / PSM → fixed layout
  crates/arrolio-cli/
```

Naming: the Ruby gem `arrolio` stays the reference; Rust crates under the
`arrolio` org / crate family. The schemas live in `arrolio-model` and are the
authority both implementations obey.
