# 02 — Layout language: LayoutSpec

`LayoutSpec` is the **layout language**: a typed, declarative, serializable
description of how Content becomes pages. It is data, not code.

**Model-centric rule:** LayoutSpec is the only input the layout engine consumes.
XSL-FO (08), CSS Paged Media (07), IDML (06) are *front ends* that compile into
LayoutSpec. The engine never reads a foreign syntax.

## What it declares

```
LayoutSpec {
  version
  page_masters : { name → PageMaster }
  styles       : { name → Style }
  rules        : [ Rule { selector, style } ]
  streams      : [ StreamSpec ]
  annotation_lanes : { kind → LaneSpec }
  generated    : counters · string-set · targets · bookmarks · index
  layers       : [ Layer ]
  hierarchy    : HierarchySchema?       # configurable per document/series (14)
  publication  : PublicationSpec?       # issue/article templates (14)
}

HierarchySchema { levels: [ { name, label?, numbering?, prefix?, suffix?,
                              toc?, page_template?, style? } ] }

PageMaster {
  size, margins, bleed
  regions: { body | before | after | start | end | footnote | annotation | … → Region {
              side/extent, margin, alignment } }
  columns  : { count, gap, width? }
  character_grid : { char_pitch, line_pitch, chars_per_line, lines_per_page }?   # 字格
}
StreamSpec { flow: body | footnote | float | annotation | running:* , target: region chain }

Rule { selector: content role / node type (+ :first/:left/:right/nth page) ,
       style:  { font, size, leading, indent, space, align, breaks, keep,
                 decoration: underline | overline | side-line | emphasis-dot | wavy, … } }

LaneSpec { lane: over | under | inline_after | margin | marks | interlinear
               | marker | side-line | annotation,
           size-ratio, gap, orientation, collision, allow-break }
```

## Front ends (both compile to the same LayoutSpec)

1. **XSL-FO 1.1** — the FOP / Antenna House vocabulary (08).
2. **CSS Paged Media** — the Vivliostyle vocabulary: `@page`, margin boxes,
   `string-set`, counters, `target-counter()`, `leader()`, `float: footnote`,
   page floats, named pages, `writing-mode` (07).
3. **native** — LayoutSpec YAML + small DSL (the `loom` compiler; can also emit
   CSS / XSL-FO / IDML the other way).
4. **IDML** — template model import/export (06).

## Extensibility (the expression-problem answer)

- The vocabulary is **open**: a new construct is a schema entry + a compiler
  rule per front end + one layout handler (`kind → handler`, OCP registry).
- Nothing is inferred from CSS/FO semantics inside the engine: the model defines
  the meaning.
- Unsupported input constructs = a **typed diagnostic** (never silent).

## What it deliberately does not contain

- No algorithms (line breaking, pagination, composition live in the engine).
- No coordinates of placed glyphs (that is the PSM, 03).
- No PDF/rendering details (that is 04/05).
