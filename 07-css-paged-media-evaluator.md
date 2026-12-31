# 07 — CSS Paged Media evaluator (a front end, not the model)

**Yes — we need a CSS Paged Media evaluator — as a compiler into LayoutSpec.**
Model-centric means CSS is one *syntax* that projects into our model; the engine
never interprets CSS, and CSS never defines the model.

## Why "evaluator", not "parser"

CSS is declarative and relational: declarations are candidate values that need
the **cascade** and **computed-value** evaluation before anything means
anything. The evaluator is the whole pipeline CSS → our data:

```
CSS text
  │ ① parse (CSS Syntax Level 3): rules, selectors, declarations, at-rules
  │ ② match selectors against the Content tree (Selectors 4, specificity)
  │ ③ cascade + computed values: origin, !important, inheritance, initial/
  │    unset/revert, custom properties (--x/var()), calc(), units, colors
  │ ④ paged-media semantics:
  │      @page (+ :first/:left/:right/:nth) → PageMaster + page selectors
  │      margin boxes (@top-left, @bottom-center, …) → Regions
  │      named pages, page groups → page master sequences
  │      string-set / content: string() → running-content expressions
  │      counter(page)/counter(pages), target-counter(), leader() → generated
  │      float: footnote, @page @footnote → footnote stream + region
  │      page floats, root multicolumn → float / column specs
  │      writing-mode / text-orientation / text-combine-upright → vertical lane
  │ ⑤ compute the LayoutSpec (selectors become content-role → style rules)
  ▼
LayoutSpec (02) ──▶ engine ──▶ PSM (03)
```

⑤ ends in **our types**. Nothing downstream sees a CSS string.

## Scope (target: ≥ Vivliostyle's documented CSS support)

- @page: size, margin, bleed, marks; page selectors (`:first`, `:left`,
  `:right`, `:nth()`), named pages/page groups.
- Margin boxes and running elements; `string-set`, `content: string()`.
- Counters; `target-counter()`; `leader()`; bookmarks.
- `float: footnote` (+ `@page @footnote`); page floats; root multicolumn.
- Logical properties (`inline-start`, `inside`/`outside`), `writing-mode`,
  `text-orientation`, `text-combine-upright`, `ruby`, `text-emphasis`.
- `@font-face` → font references; `@supports`; `@media` (print).
- Which CSS constructs map to which LayoutSpec construct is a **table** in the
  front end (compiler rules); any unmapped construct = a typed diagnostic.

## Model-centric guarantees

1. The evaluator emits **LayoutSpec only** — the engine is CSS-agnostic.
2. A CSS construct with no LayoutSpec equivalent is never silently ignored: it
   emits a diagnostic code.
3. New LayoutSpec constructs do not require CSS support (native DSL / XSL-FO /
   IDML can use them first).
4. The CSS evaluator is **ours**: no browser, no Chromium print, no DOM
   snapshot — so we own the line breaker (Knuth–Plass), the vertical model and
   the tagging.

## Deliverable shape

`Arrolio::Input::CssPaged` (Ruby reference) → later a Rust crate with the same
fixtures. Acceptance: a CSS sample lays out to the same page geometry as the
equivalent LayoutSpec; coverage matrix vs Vivliostyle's feature list; no silent
fallback.


## SOTA 2027 — full evaluator acceptance

Cascade/computed values (specificity/order/`!important`, inheritance,
global keywords, custom properties `--*`/`var()`, `calc()`, hex/rgb/hsl/named
colours); `@page` `:first/:left/:right/:blank/:nth()` and named+pseudo
combinations with page columns; all six top/bottom margin boxes with
`string()`, `element()`, `counter(page)`, `counter(pages)`, `string-set`;
generated content counters/bookmarks/`target-counter`/`target-text`/`leader`;
floats/footnotes; logical properties; `writing-mode`/orientation/ruby/
emphasis; full `@font-face` manifest; `@supports` and `@media print`;
typed `ARO-CSS-*` diagnostics for unsupported constructs.
Tracked: arrolio/arrolio-ruby#257.
