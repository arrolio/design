# Paged-Media Architecture — the five-layer design

Status: design draft, 2026-12-19. Lives beside arrolio (layer 2).

Goal: a **model-centric** paged-media stack that beats Apache FOP, Antenna House
Formatter and Vivliostyle in every area, covers the InDesign content and
template models, and lands PDF 2.0 (PDF/A-4, PDF/UA-2).

## The stack

```
Content ──▶ LayoutSpec ──▶ Paged Stream Model ──▶ Page Presentation Stream ──▶ artifacts
  (01)         (02)               (03)                    (04)                  (05)
                          ▲
          XSL-FO (08) · CSS Paged Media (07) · native DSL · IDML (06)
```

| # | File | Layer | One line |
|---|------|-------|----------|
| 00 | [00-program.md](00-program.md) | Program | deliverables, content × front-end pairing, primitive catalogue, renderers, gaps |
| 01 | [01-content-model.md](01-content-model.md) | Input content | semantic document + anchored annotations (open kind registry) |
| 02 | [02-layout-language.md](02-layout-language.md) | Layout language | LayoutSpec: typed, declarative, data |
| 03 | [03-paged-stream-model.md](03-paged-stream-model.md) | Layout model | PSM: pages × streams, boxes → lines → runs, anchors, structure |
| 04 | [04-rendering-model.md](04-rendering-model.md) | Rendering model | Page Presentation Stream: eikogram geometry + text runs + marked content |
| 05 | [05-output-artifacts.md](05-output-artifacts.md) | Output artifacts | PDF 2.0 / PDF-A-4 / PDF-UA-2 via claricle-pdf; SVG; layout.json |
| 06 | [06-indesign-model.md](06-indesign-model.md) | Benchmark | InDesign content + template model (IDML) and our mapping |
| 07 | [07-css-paged-media-evaluator.md](07-css-paged-media-evaluator.md) | Front end | CSS Paged Media → LayoutSpec (model-centric) |
| 08 | [08-xsl-fo-front-end.md](08-xsl-fo-front-end.md) | Front end | XSL-FO 1.1 → LayoutSpec |
| 09 | [09-annotation-lanes-han.md](09-annotation-lanes-han.md) | Han | ruby, 雙行小注, 眉批, 評點, collation, layers |
| 10 | [10-vertical-writing.md](10-vertical-writing.md) | Vertical | writing modes, UAX #50, OpenType vertical |
| 11 | [11-competitive-parity.md](11-competitive-parity.md) | Proof | feature matrix vs FOP / AH / Vivliostyle / InDesign |
| 12 | [12-roadmap.md](12-roadmap.md) | Delivery | milestones and acceptance gates |
| 13 | [13-audit-hanology-tc.md](13-audit-hanology-tc.md) | Audit | 5-pass audit vs Traditional Chinese / hanology (CHAM); eikogram gap issues |
| 14 | [14-magazine-academic-article-layouts.md](14-magazine-academic-article-layouts.md) | Publication | magazine/academic article layouts (OIML Bulletin) + configurable hierarchy |
| 15 | [15-wave2-stack-architecture.md](15-wave2-stack-architecture.md) | Wave 2 | stack ownership (RACI), dependency direction, MSRV 1.95, omnizip/moxml-only rules, Java FOP/Saxon migration |
| 16 | [16-wave2-stream-frame-extensions.md](16-wave2-stream-frame-extensions.md) | Wave 2 | FlowEvent/PageEvent/PdfSink protocol, frame/story model, IDML mapping, vertical/CJK matrix, fox/pdf/axf extensions |
| 17 | [17-competitive-audit-designcraft.md](17-competitive-audit-designcraft.md) | Audit | DesignCraft competitive audit, SOTA verdict, wave-2 gap plan and claim qualification |

## The one rule

**Model-centric: the model is the contract; every syntax is a projection into
it.** CSS Paged Media, XSL-FO and IDML are compilers (front ends) into
Content/LayoutSpec. The engine never interprets a foreign syntax; a construct a
front end cannot express is a typed diagnostic, never a silent drop.

## The expression problem, answered

CSS-in-the-browser fixes the construct vocabulary in the engine: adding
雙行小注 or 評點 needs a browser change, and the layout result is an opaque DOM
snapshot. Here the **kernel is small and closed** — stream · page · region ·
box · line · run · anchor · structure — and **constructs are data**: annotation
kinds, lanes, box roles are registry entries with a layout handler. New variants
and new operations are both additive (OCP).

## Terms

- **Stream** — unbounded ordered content flow (body, footnote, float, running).
- **Fragment** — a slice of a stream placed in a page region.
- **Lane** — a placement track beside/around a base span (ruby, margin, marks).
- **PSM** — Paged Stream Model (03), the layout model / IR.
- **PPS** — Page Presentation Stream (04), the rendering model.
- **LayoutSpec** — the layout language (02), typed and serializable.
