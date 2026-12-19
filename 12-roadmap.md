# 12 — Roadmap and acceptance gates

Ordered so each milestone has a measurable exit.

## M0 — Model schemas (the contract first)

- [ ] `psm.schema.json` — Paged Stream Model v0 (03)
- [ ] `layoutspec.schema.json` — LayoutSpec v0 (02)
- [ ] `content.schema.json` — Content v0 (01)
- [ ] Golden `layout.json` diff harness
- Gate: schemas validate a hand-built minimal document; round-trip JSON stable.

## M1 — arrolio: Output becomes the PSM

- [ ] Typed box → line → run hierarchy (replace `PlacedBox{kind, data: Hash}`)
- [ ] Stream/Fragment model (fragments per page/region; continuation)
- [ ] Anchors (content range ↔ box/line/glyph range)
- [ ] Structure tree (PDF 2.0 roles) over boxes
- [ ] PlacedAnnotation + lane model
- [ ] Diagnostics (loss ledger)
- Gate: OIML r060/1 `layout.json` emitted; all 452 specs green; parity ≥ 68.92%.

## M2 — Front ends

- [ ] XSL-FO 1.1 → LayoutSpec (isodoc FO corpus) (08)
- [ ] CSS Paged Media evaluator → LayoutSpec (07): parse, cascade, computed,
      paged mapping; coverage ≥ Vivliostyle feature list
- [ ] Typed diagnostics for unsupported constructs (no silent drop)
- Gate: same document via native/FO/CSS paths → identical PSM.

## M3 — Annotations + vertical

- [ ] Lane vocabulary: over (ruby), inline_after (雙行小注), margin (眉批),
      marks (評點), marker ({N}), side-line (專名號/書名號), interlinear
      (collation), annotation stream, layers → OCG (09)
- [ ] Wire WritingMode (lr_tb / rl_tb / tb_rl / tb_lr) into the engine (10)
- [ ] UAX #50 text-orientation; vert/vrt2; vmtx/VORG; tate-chu-yoko; ruby;
      emphasis; kinsoku; punctuation; vertical page numbers
- [ ] TC specifics (13): CharacterGrid; 標點擠壓; zhuyin ruby; 著重號; 句讀;
      IVS/locl; classical page furniture (版框/界行/魚尾)
- [ ] CHAM → Content adapter (cham-js JSON → Content: target union, 21 kinds,
      layers, hierarchy, multi-part) (13)
- [ ] Hanology acceptance corpus: 靜夜思, 老子, 鹽鐵論 excerpt with scholar
      layers
- Gate: metanorma-jis vertical sample + CHAM annotation samples correct in
  both orientations; parity vs FOP-fork vertical output; CHAM corpus gate.

## M4 — Rendering + output

- [ ] PPS (04): glyph-level `GlyphRun` beyond eikogram `TextDraw`; marked-content
      ops tied to StructNode ids; annotation ops
- [ ] PPS → claricle-pdf: PDF 2.0 tagged, PDF/A-4, PDF/UA-2; PDF 1.7 fallback
- [ ] veraPDF gates: 4/4f/4e, ua2, wt1r/wt1a
- Gate: sample PDF passes all gates; layout.json ↔ PDF structure agreement.

## M5 — IDML codec

- [ ] Content + LayoutSpec + PSM ↔ IDML (import/export via loom)
- [ ] Cover the idml-gem coverage list; close its TODO 61 known gaps
- Gate: IDML round-trip; render parity with the idml gem on its fixtures.

## M6 — Parity exits

- [ ] `rake parity:check` 100% vs mn2pdf reference
- [ ] `11-competitive-parity.md` matrix all green
- [ ] Performance: 100-page doc laid out + written deterministically

## Standing rules

Model-centric: the engine sees only LayoutSpec/PSM. No foreign syntax inside.
Every unsupported construct = typed diagnostic. No double in specs. All changes
via PR; never commit/push main or tags; versions are the owner's call;
no AI attribution; never `git add -A`.
