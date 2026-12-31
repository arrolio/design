# 03 — Layout model: the Paged Stream Model (PSM)

The PSM is the **layout model** — the IR between the layout engine and every
renderer. It is the only contract: the renderer never makes a layout decision.

"Paged **and** stream": the **stream** is the input to fragmentation (unbounded,
ordered); **pages** are its output (finite, 2-D). Fragments are the join.

## Shape

```
LayoutDocument {
  schema, document { title, lang, direction }
  pages        : Page[]
  streams      : Stream[]
  anchors      : Anchor[]
  structure    : StructNode                 # root
  annotations  : PlacedAnnotation[]
  diagnostics  : Diagnostic[]
}

Page   { number, page_master, media_box, crop_box, bleed_box, rotation,
         regions: Region[] }
Region { name: body|before|after|start|end|footnote|…, rect, items: Box[] }

Stream { id, flow: body|footnote|float|running:header|…, source: ContentRef,
         fragments: [ Fragment { page, region, item_range=(a..b),
                                 break: page|column|region|none } ] }

Box    = TextBlock | Line | Run | Image | Path | Table | Group
TextBlock { rect, lines: Line[], style }
Line      { baseline (x,y), size (w,h), items: Run[], align }
Run       = TextRun { font, size, glyphs|text, advances[], offsets[], 
                      direction: ltr|rtl|ttb, orientation: upright|rotated, style }
          | InlineBox | PathRun | ImageRun

Anchor   { source: (node, offset_range)   # offsets on marker-stripped text
         , page, box, glyph_range?, kind: link|ref|annotation|structure }
StructNode { role, namespace: SSN_2_0|SSN_1_7|MATHML,
             children: [StructNode|BoxRef], alt?, actual_text?, lang? }
PlacedAnnotation { annotation: AnnotationId, kind, layer, anchor, base_range,
                   lane, rect, orientation, continuation? }
RunDecoration { kind: underline|overline|side-line|emphasis-dot|wavy, side, style }
CharacterGrid { char_pitch, line_pitch, chars_per_line, lines_per_page }  # 字格/行格
Diagnostic { code, severity, message, source? }
```

## Canonical geometry

- Page space: **points (1/72 in)**, origin **top-left of the media box**, x →,
  y ↓. Writers convert to their own space (PDF bottom-left).
- Every coordinate is **resolved** on output — no length left to resolve.
- Ids are stable and deterministic; serialization is canonical corpus for
  golden/diff (`layout.json`).

## Fragmentation vocabulary

- Breaks: `break-before/after/inside` (auto | page | column | region | avoid).
- Keep: `keep-with-next`, `keep-together`, `keep-first/last` (widows/orphans).
- Streams are first-class: body, footnote (secondary stream landing in each
  page's footnote region), floats, running content.
- Continuation is explicit: `Fragment` records what flowed to which page/region,
  so headers (`string-set`), footnotes, and ruby/notes travel with their anchor.

## Semantics carried with the geometry

- **Anchors** — content range ↔ box/line/glyph range: links, cross-refs,
  annotation placement, tagging, actual text.
- **Structure** — the semantic tree over boxes (PDF 2.0 namespace roles,
  MathML, FENote) for tagged output (PDF/UA-2, WTPDF).
- **Annotations** — placed lanes (09): ruby, 雙行小注, 眉批, 評點, collation.
- **Diagnostics** — the loss ledger; never a silent drop.

## Han additions (audit 13)

- **Character grid** — `CharacterGrid` (字格/行格) on the page and on the text
  block: char pitch, line pitch, chars per line, lines per page.
- **Run decorations** — `RunDecoration` for 專名號 / 書名號 (side-line,
  straight/wavy), 著重號 (emphasis-dot), underline/overline.
- **Annotation anchor** — `base_range` on the placed annotation; `Anchor.source`
  is `(node, offset_range)` over marker-stripped text (CHAM offsets).
- **Annotation stream** — annotation bodies flow like footnotes (page bottom /
  margin region).

## Invariants

1. Fully positioned; no measurement at render time.
2. Deterministic and serializable.
3. Every Box belongs to exactly one Region; every Region to one Page.
4. Every Stream fragment maps to a Region; ranges are contiguous per stream.
5. Structure and anchors reference boxes by id only.


## SOTA 2027 — parity and cross-runtime golden protocol

`Harness::Parity` separates raw similarity from policy-reconciled
reference-valid similarity; artifact rules (`token_reorder`, `source_coverage`,
`stale_reference`) reconcile a page only with passing evidence, and page 28 of
the OIML r060/1 reference is explicitly documented as a stale truncated
bibliography slice (12 source entries vs 6 reference entries). `Gate` enforces
the raw baseline (91.91%) and 100% reference-valid target;
`Harness::Parity::VisualBudget` wraps `Harness::PixelDiff` for cover/overall
pixel budgets. `CrossRuntime` defines normal, vertical/RTL, cover-image, CHAM
and IDML fixtures with canonical PSM/PPS/PDF artifacts and SHA-256 golden
manifest for Ruby/Rust/Python/TS WASM differential tests;
`Benchmark100` provides a deterministic 100-page layout+PDF rig with timing,
peak RSS and regression budgets.
Tracked: arrolio/arrolio-ruby#264 and #265.
