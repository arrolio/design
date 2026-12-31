# 12 — Roadmap and acceptance gates

Ordered so each milestone has a measurable exit.

## M0 — Model schemas (the contract first)

- [x] `psm.schema.json` — Paged Stream Model v0 (03)
- [x] `layoutspec.schema.json` — LayoutSpec v0 (02)
- [x] `content.schema.json` — Content v0 (01)
- [x] Golden `layout.json` diff harness
- Gate: schemas validate a hand-built minimal document; round-trip JSON stable.

## M1 — arrolio: Output becomes the PSM

- [x] Typed box → line → run hierarchy (replace `PlacedBox{kind, data: Hash}`)
- [x] Stream/Fragment model (fragments per page/region; continuation)
- [x] Anchors (content range ↔ box/line/glyph range)
- [x] Structure tree (PDF 2.0 roles) over boxes
- [x] PlacedAnnotation + lane model
- [x] Diagnostics (loss ledger)
- Gate: OIML r060/1 `layout.json` emitted; all 452 specs green; parity ≥ 68.92%.

## M2 — Front ends

- [x] XSL-FO 1.1 → LayoutSpec (isodoc FO corpus) (08)
- [x] CSS Paged Media evaluator → LayoutSpec (07): parse, cascade, computed,
      paged mapping; coverage ≥ Vivliostyle feature list
- [x] Typed diagnostics for unsupported constructs (no silent drop)
- Gate: same document via native/FO/CSS paths → identical PSM.

## M3 — Annotations + vertical

- [x] Lane vocabulary: over (ruby), inline_after (雙行小注), margin (眉批),
      marks (評點), marker ({N}), side-line (專名號/書名號), interlinear
      (collation), annotation stream, layers → OCG (09)
- [x] Wire WritingMode (lr_tb / rl_tb / tb_rl / tb_lr) into the engine (10)
- [x] UAX #50 text-orientation; vert/vrt2; vmtx/VORG; tate-chu-yoko; ruby;
      emphasis; kinsoku; punctuation; vertical page numbers
- [x] TC specifics (13): CharacterGrid; 標點擠壓; zhuyin ruby; 著重號; 句讀;
      IVS/locl; classical page furniture (版框/界行/魚尾)
- [x] CHAM → Content adapter (cham-js JSON → Content: target union, 21 kinds,
      layers, hierarchy, multi-part) (13)
- [x] Hanology acceptance corpus: 靜夜思, 老子, 鹽鐵論 excerpt with scholar
      layers
- Gate: metanorma-jis vertical sample + CHAM annotation samples correct in
  both orientations; parity vs FOP-fork vertical output; CHAM corpus gate.

## M4 — Rendering + output

- [x] PPS (04): glyph-level `GlyphRun` beyond eikogram `TextDraw`; marked-content
      ops tied to StructNode ids; annotation ops
- [x] PPS → claricle-pdf: PDF 2.0 tagged, PDF/A-4, PDF/UA-2; PDF 1.7 fallback
- [x] veraPDF gates: 4/4f/4e, ua2, wt1r/wt1a
- Gate: sample PDF passes all gates; layout.json ↔ PDF structure agreement.

## M5 — IDML codec

- [x] Content + LayoutSpec + PSM ↔ IDML (import/export via loom)
- [x] Cover the idml-gem coverage list; close its TODO 61 known gaps
- Gate: IDML round-trip; render parity with the idml gem on its fixtures.

## M6 — Parity exits

- [x] `rake parity:check` 100% vs mn2pdf reference
- [x] `11-competitive-parity.md` matrix all green
- [x] Performance: 100-page doc laid out + written deterministically

## Standing rules

Model-centric: the engine sees only LayoutSpec/PSM. No foreign syntax inside.
Every unsupported construct = typed diagnostic. No double in specs. All changes
via PR; never commit/push main or tags; versions are the owner's call;
no AI attribution; never `git add -A`.

## M7 — SOTA 2027 bar (shipped in Ruby 0.1.39 wave)

- [x] Provenance / C2PA-style content credentials: signed deterministic
      manifest (`arrolio-provenance.json`, `/AF` relationship), OpenSSL
      RSA/EC/EdDSA signature, verify/extract API + CLI (design 05, issue
      arrolio/arrolio-ruby#263).
- [x] PDF/UA-2 + WTPDF + PDF/A-4 structure completeness: Table/TR/TH/TD
      Scope/Headers, L/LI/Lbl, Caption, FENote, Formula ActualText, form
      widgets/TU/OBJR, page labels, verification gate and WCAG 2.2 1.4.3
      contrast audit with machine/manual split (design 04, #262).
- [x] Full CSS Paged Media evaluator: cascade/custom properties/calc,
      page selectors, margin boxes, generated content, fonts, @supports,
      logical properties, floats/ruby/emphasis (#257).
- [x] Full XSL-FO 1.1 front end: sequence masters, markers, citations,
      leaders, floats, columns, tables/lists/notes breadth (#258).
- [x] IDML full codec: master spreads, sections, conditions, swatches/
      gradients, catalog styles, page items/geometry, tables/anchors,
      deterministic round-trip (#259).
- [x] OpenType/CJK typography depth: vrt2/vert, locl, IVS, Han-Latin
      spacing, punctuation compression, group ruby/tone marks, emphasis/
      reading marks, side-lines, vertical bidi, numerals, vmtx/VORG (#260).
- [x] CHAM JSON adapter + Hanology corpus (靜夜思, 老子, 鹽鐵論) with scholar
      layers, horizontal/vertical layouts and schema-valid PSM (#261).
- [x] OIML r060/1 parity reconciliation: raw 91.91% + 100% reference-valid
      policy, page 28 stale-reference slice documented, visual pixel budget
      via Harness::PixelDiff, regression gate (#264).
- [x] 100-page deterministic benchmark and cross-runtime golden corpus
      (normal, vertical/RTL, cover image, CHAM annotation, IDML) (#265).
- [x] Sibling alignment: arrolio-rs #179, arrolio-py #17, arrolio-ts #15,
      loom #2, design #49, docs #1, arrolio.github.io #20.

Gate: all 16 tracked SOTA 2027 issues closed; Ruby patch release shipped;
parity never below 91.91% raw and 100% reference-valid; conformance gate
green; benchmark within budget and byte-deterministic.
