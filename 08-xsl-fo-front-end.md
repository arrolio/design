# 08 — XSL-FO front end (FOP / Antenna House vocabulary)

XSL-FO 1.1 is the input syntax that Apache FOP and Antenna House Formatter
accept and metanorma/isodoc emits today. It compiles into LayoutSpec — it is not
our model.

## Mapping

```
fo:root
  fo:layout-master-set
    fo:simple-page-master        → LayoutSpec.page_masters[name]
      fo:region-body/before/after/start/end → PageMaster.regions
    fo:page-sequence-master      → page-master sequence (odd/even/blank)
  fo:page-sequence               → StreamSpec (flow + master reference)
    fo:static-content            → running stream (region binding)
    fo:flow                      → main stream
      fo:block / fo:inline       → block/inline rules; content selectors
      fo:table / row / cell      → table constructs
      fo:list-block              → list constructs
      fo:footnote                → footnote stream
      fo:leader, fo:page-number,
      fo:page-number-citation    → generated content expressions
      fo:basic-link              → anchors/links
      fo:external-graphic,
      fo:instream-foreign-object → image / embedded SVG
  properties (master-reference, space-before/after, keep-*, break-*,
              font-*, text-align, writing-mode, …) → Style vocabulary
```

## Extensions

- `fox:*` (FOP) and `axf:*` (AH) are vendor extensions: each maps to a
  LayoutSpec construct if one exists, else a typed diagnostic. Known useful ones:
  FOP `fox:shrink-to-fit`, `fox:destination`, page-number formatters; metanorma's
  vertical layout flags.
- `fo:writing-mode="tb-rl"` → vertical writing (10).

## Role

1. **Migration path**: isodoc's FO output is the first real corpus — the FO
   front end proves the LayoutSpec can express the metanorma document set
   (compare page-for-page with mn2pdf/FOP reference).
2. **Compatibility story**: anyone with an XSL-FO toolchain has a path in.
3. **Parity gate**: FO-front-end output must equal the current arrolio path on
   the same document.

## Acceptance

- Coverage matrix over the isodoc FO output: every element/property encountered
  is mapped or diagnosed.
- The OIML r060/1 document via FO input == current path (28 pages, ≥68.92% now
  → 100% after parity work).


## SOTA 2027 — XSL-FO 1.1 acceptance

Page-sequence masters (first/odd/even alternatives, repeatable references),
`force-page-count`, `fox:start-on`; markers/`retrieve-marker`; running static
content; `page-number-citation-last`; leaders with use-content; floats and
multi-column blocks; tables with repeated headers/footers, spans, borders and
cell alignment; ordered/bullet/definition lists; footnotes/endnotes; external
graphics and inline SVG; basic-link internal/external; full style property
set including relative font sizes, padding, indentation, widows/orphans,
hyphenate, borders/background, writing-mode/orientation. Vendor `fox:`/`axf:`
and unsupported properties remain typed `ARO-FO-*` diagnostics.
Tracked: arrolio/arrolio-ruby#258.
