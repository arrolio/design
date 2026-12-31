# 04 — Rendering model: Page Presentation Stream (PPS)

**The rendering model is not the PDF model.** It is the per-page presentation:
the ordered operations that draw one PSM page.

## eikogram is the drawing kernel — not the PDF model

`eikogram` (the Vector Image Model, VIM) is a format-neutral **drawing** model:
canvas state, geometry (paths/rects/ellipses), painting (fill/stroke/clip/
pattern), **text runs** (`TextDraw`: x, y, `font_height`, `face`, colour,
rotation, weight, italic/underline/strikeout, anchor, baseline, content
string), and **raster references** (PNG/JPEG payload). It is the right drawing
kernel.

What it still does not carry — and a PDF page needs — is:

- **glyph-level text**: `TextDraw` is a drawing run (content string + font
  family + height): no per-glyph placement/advances, no direction
  (ltr/rtl/ttb) or orientation (upright/rotated), no shaping/OpenType
  features, no encoding/ToUnicode. PDF text is glyph runs; extraction,
  search, ToUnicode and PDF/UA depend on it.
- **semantics**: no marked content / structure tree / ActualText/Alt /
  reading order; no annotations or links; no OCG layers; no document
  metadata.
- **font resources**: only a family identity — no embedded program, CID,
  widths or subset.

So eikogram is the drawing kernel of the PPS (extended to glyph-level text),
not a PDF document model. The PDF model stays `claricle-pdf` (COS +
Arlington-typed object model + structure tree + annotations + resources +
writer). "Flowing text" is not a PDF concept either: PDF has positioned
glyphs; flow lives in the PSM and is resolved before drawing.

## The rendering model: PPS

```
PagePresentation {
  page     : PageRef
  ops      : Op[]
  resources: { fonts, images, colours, … }
}

Op = Draw(eikogram DrawBody)                  # Shape | Path | Image (raster)
   | GlyphText(GlyphRun)                      # font resource, glyph ids, advances,
                                              #   direction/orientation, baseline
   | BeginMarkedContent(tag, mcid, struct_id) # from PSM.structure / anchors
   | EndMarkedContent
   | BeginAnnotation(link|field|…)            # from PSM.annotations
   | EndAnnotation
```

- The PPS is produced by a **pure lowering** from the PSM page: no measurement,
  no line breaking, no layout decisions.
- eikogram's `TextDraw` is the drawing-level run (content string + family +
  height); the PPS adds the **glyph-level** facts: font resource ref, glyph
  ids/text, per-glyph advances and offsets, orientation (upright/rotated) and
  direction (ltr/rtl/ttb). Fonts stay symbolic until output.
- Marked-content ops and structure references are **first-class** — the semantic
  overlay rides the same stream as the drawing, not a side-channel that is lost.

## Lowering to PDF (claricle-pdf)

| PPS | PDF 2.0 |
|---|---|
| Draw(path/rect/…) | content operators `m l c re f S` + ExtGState |
| Text(TextRun) | `BT /F1 12 Tf … Tj/TJ ET` + fonts/ToUnicode/widths |
| BeginMarkedContent | `/Tag <</MCID n>> BDC` … `EMC` |
| structure + anchors | `StructTreeRoot`, `StructElem /K /NS`, `/ParentTree` |
| BeginAnnotation | `/Annots` link/field; `/StructParent` |
| layers | OCG (`/OCProperties`) |

Also: PPS → SVG page (preview), PPS → PostScript (future). Same model, other
writers.

## Invariants

1. PPS is a pure function of the PSM page (deterministic).
2. No PPS op has an unresolved length or an implicit break.
3. Every marked-content op refers to a `StructNode` id from the PSM.
4. The PDF writer never invents semantics; it lowers what the PPS gives.


## SOTA 2027 — accessibility, conformance and contrast audit

Structure tree containers: `Table`/`TR`/`TBody`/`THead`/`TFoot` with
`TH`/`TD`, `Scope` and `Headers`; `L`/`LI`/`Lbl`; `Caption`, `Figure` with
`Alt`, `FNote` (FENote), `Formula` with `ActualText`, `Form` widgets with
`TU`/OBJR. PDF/UA-2, WTPDF 1.0 Reuse/Accessibility and PDF/A-4 (4/4f/4e)
profiles validate structure roles/namespaces, headings, tables, formula
ActualText, form labels and link structure parents; catalog `/Lang`,
`/MarkInfo`, `/ViewerPreferences`, `/Tabs /S`, `/PageLabels` are emitted.
`Arrolio::Conformance::ContrastAudit` implements WCAG 2.2 1.4.3 over
Output::Page text/annotations and rendered PDF fill colours with large-text
thresholds and a typed report separating machine checks from manual /
screen-reader checks. `Conformance::VerificationGate` and
`scripts/verify_conformance.rb` form the CI verification gate.
Tracked: arrolio/arrolio-ruby#262.
