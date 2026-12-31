# 06 — The InDesign content and template models (benchmark)

Adobe InDesign is the publishing industry's reference content + template model;
**IDML** (InDesign Markup Language) is its XML interchange form. To beat it in
all areas we must first cover its two models exactly, then go beyond (open,
model-centric, PDF 2.0/UA-2).

Local assets: metanorma's `idml` gem (`~/src/mn/idml`, 246 files / ~21.5k lines,
complete model + pure-Ruby render pipeline to PDF), the IDML spec extraction
(`~/.external/idml-schema/docs/idml-specification/`), Adobe idmltools & RNG
schemas (`~/src/mn/idml/reference-docs/`), SimpleIDML.

## IDML package

```
mimetype                 UCF, first, stored
META-INF/container.xml → designmap.xml   ← manifest, document-level objects
Resources/{Styles,Fonts,Graphic,Preferences,StoryStyles,StyleMapping,Tags}.xml
Spreads/*.xml  MasterSpreads/*.xml        ← template model (geometry)
Stories/*.xml                            ← content model (text flow)
XML/BackingStory.xml                     ← logical XML structure
```

`designmap.xml` orders spreads, holds document-level attributes (layer list,
sections, colors, paragraph/object styles, …). References use `Self` ids
(forward references allowed; `Prefix_` scoping).

## InDesign content model — the Story (a stream)

```
Story
 └─ ParagraphStyleRange  (AppliedParagraphStyle)
     └─ CharacterStyleRange (AppliedCharacterStyle)
         └─ Content            text
     … inline: <Br/>, <Footnote>, <Table> (Row/Column/Cell),
       <AnchoredObject>, <HyperlinkTextSource>, text variables, <Ruby>
```

- Styles live in `Resources/Styles.xml`: ParagraphStyle (font, leading, align,
  indents, space, keep options, hyphenation, composer, nested/grep styles,
  numbering), CharacterStyle, ObjectStyle, TableStyle, CellStyle.
- Sections (page numbering), TOC (TOCStyle), bookmarks, hyperlinks,
  conditions (conditional text), CrossReferences.
- A story is **threaded** through text frames via `TextFrame`
  `ParentStory` + `PreviousTextFrame` / `NextTextFrame` — this is the
  *stream*.

## InDesign template model — spreads, master spreads, page items

```
Document → Spreads (two-page spreads) → Page (GeometricBounds, AppliedMaster)
        → MasterSpreads (master page items, running heads, auto page numbers)
        → page items: TextFrame | Rectangle | Oval | Polygon | GraphicLine
                     | Group | Image | Button | …
          PathGeometry (PathPointArray), ItemTransform (2×3 matrix),
          GeometricBounds, AppliedObjectStyle, TextWrapPreference,
          TextFramePreference (insets, vertical justification, first baseline)
```

- Direct placement (no flow language): geometry is explicit; a page item exists
  on a spread; masters overlay; layers control visibility; `Sections` number
  pages; `Conditions` switch text; `Layers`.
- There is **no declarative layout language** — the scripting object model /
  IDML is the "language". That is our opening.

## Mapping to our model

| InDesign (IDML) | Ours |
|---|---|
| `Story` + style ranges | Content (01) + PSM `Stream`/`Fragment` |
| `ParagraphStyleRange` / `CharacterStyleRange` | LayoutSpec rules / content marks |
| `TextFrame` + `ParentStory` threading | Stream binding; frames = region chain |
| `MasterSpread` / `Spread` / `Page` | LayoutSpec `PageMaster` + PSM `Page` |
| page items + `ItemTransform`/`PathGeometry` | PSM boxes (absolute boxes) — import path |
| `Styles.xml` | LayoutSpec `styles` |
| `Layer`, `Condition` | layers / conditions → OCG |
| `Section`, `TOC`, bookmarks, hyperlinks | generated content, structure, anchors |
| `Table` in story | Table box |
| `Footnote`, `AnchoredObject` | annotations/lanes, anchored boxes |

## What we must match, then beat

`idml` gem's renderer already covers: threaded multi-frame stories; justification
(word/letter/glyph limits); footnotes; anchored objects; tables (row/col
banding, per-side strokes, merged cells, header repeat); Bézier shapes;
gradients; text wrap (bounding box, contour, inverse); paragraph shading/border/
rules; drop caps; bullets/numbering; CJK kinsoku, ruby, vertical writing with
tate-chu-yoko and rotated Latin, script spacing, line-end compression; tagged
PDF; hyperlinks; bookmarks; PDF/A; font subsetting.

Known gaps (TODO 61): hyphenation dictionary; mojikumi min/max aki bounds;
kashida Arabic justification; multi-story endnote linkage; footnote overflow
balancing; anchored-object text reflow; row-spanning cell break; inline
anchored objects/footnotes in cells.

**Beat**: open model + typed PSM + declarative LayoutSpec (IDML has neither),
XSL-FO/CSS front ends, PDF 2.0 + PDF/A-4 + PDF/UA-2, and an IDML codec
(import/export through Content + LayoutSpec + PSM) via loom.


## SOTA 2027 — IDML codec breadth

Import covers master spreads, sections, conditions, layers/conditions, Graphic
resources (swatches/gradients), ObjectStyle/TableStyle/CellStyle catalogs,
full paragraph/character typography (tracking, capitalization, strike-through,
stroke colour, weight/style), page items (Rectangle/Oval/Polygon/GraphicLine/
Group/Image/TextFrame/TextPath) with path geometry, transforms, fills/strokes,
linked images and text-wrap preferences, tables with spans/header rows/cell
styles, footnotes, anchored images, hyperlinks, bookmarks, cross-references,
XML backing story and annotations. Export is deterministic, fixed timestamps
and entry order, and round-trips Content::Document (sections, paragraphs,
character spans, tables, images, footnotes, annotations, layers) and
LayoutSpec. Unsupported/malformed input emits typed `ARO-IDML-*` diagnostics.
Tracked: arrolio/arrolio-ruby#259.
