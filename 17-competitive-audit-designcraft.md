# 17 — Competitive audit: DesignCraft vs the Arrolio/Metanorma stack

Snapshot date: 2027-01-01. DesignCraft `storytold/designcraft` @ `f141dd4`
(workspace v0.23.0, `rust-version = 1.95`): 667,914 Rust LOC (655,301 in
`crates/`, 12,613 in `apps/`), ~8,136 `#[test]` functions in 714 files;
GitHub 5,710 stars / 3,788 forks / 30 contributors / 1,751 open issues;
licence Apache-2.0 (Cargo: MIT OR Apache-2.0). Arrolio stack reference:
arrolio-rs `ccb48de` (v0.1.30 + open PRs #207/#209/#210/#211/#212),
arrolio Ruby `f64d406` (v0.1.40), eikogram-pdf `37693c3`, leptris-rs
`baca2565`, fontisan-rs `166afbd`, moxml-rs `f388d11`.

DesignCraft's own dated docs are inconsistent with the measured tree
(`docs/architecture.md` reports 126,411 lines / 1,122 tests vs 667,914 /
8,136 measured; ROADMAP calls itself pre-alpha from Oct 2026 while nightly
v0.23.0 shipped Dec 2026; `docs/gaps.md` and `architecture.md` disagree on
INDD readability; `crates/pdf/src/lib.rs` still lists tagged PDF as absent
although tagged PDF/links/bookmarks/forms exist). Quote DesignCraft claims
with dates and prefer measured facts.

## DesignCraft strengths (measured)

| Crate | LOC | Notable capability |
|---|---:|---|
| `crates/ui-egui` | 249,493 | InDesign-style egui desktop UI, 165 UI commands |
| `crates/engine` | 197,839 | Session, undo/history, selection, compose cache, preflight, find/change/GREP, scripts, crash recovery, links, prepress pipelines, data merge, book, clipboard |
| `crates/compose` | 48,345 | Knuth–Plass + greedy line breaking, Liang hyphenation (12 + 11 Indic languages), bidi, tiered word→letter→glyph justification, optical kerning/margin alignment, keep/break, balanced columns, baseline/frame grid + gyoudori, threading, fixed-point wrap (4–64 passes), per-column footnotes, split tables with repeated headers/footers, anchored objects, CJK ruby/kenten/warichu/mojikumi/shatai/tate-chu-yoko/kinsoku, incremental paragraph reuse |
| `crates/doc` | 37,775 | Spreads/pages/parents+overrides, layers/conditions, stories/threading, five style kinds with BasedOn, swatches/gradients, tables/cells, notes, anchored objects, CJK/Arabic attrs, grids, sections/labels, variables/xrefs, structure, preflight |
| `crates/pdf` | 26,644 | krilla-based writer: PDF/X-4, PDF/X-1a:2003, PDF/A-2b, boxes/bleed/marks, CMYK/spot/DeviceN, overprint, transparency/blend, ICC/output intents, image compression, tagged PDF, links/bookmarks/forms, placed-PDF layers, booklets/merge; no PDF 2.0, PDF/A-4, PDF/UA-2, WTPDF |
| `crates/idml` | 24,052 | Full IDML import/export; own gap: no real-file corpus, round-trip unproven |
| `crates/render` | 16,159 | vello_cpu CPU rasterizer, damage repaint, image mips, effects, PDF raster; UI-grade preview, no visual-diff harness |
| `crates/fonts` / `images` / `geom` / `color` | 22,882 | Font DB (harfrust shaping), image codecs, paths/booleans/warp/QR, colour/ICC |
| other crates | ~37k | text import (DOCX/RTF/XLSX/ODS/Markdown), MCP server, EPUB, PPTX, native `.designcraft` format |

DesignCraft carries a full interactive editor and broad interchange; its
composition and IDML crates are feature oracles with permissive licences,
already used for clean-room ports (see `docs/designcraft-attribution.md` in
arrolio-rs).

## Where the Arrolio stack stands

**Ahead of DesignCraft (merged or gated evidence):**
- Standards/conformance: eikogram-pdf emits PDF 2.0 with PDF/A-4 (4/4e/4f),
  PDF/UA-2 and WTPDF 1.0 profiles, gated by veraPDF 1.30.4 in CI; DesignCraft
  stops at PDF 1.6/1.7, PDF/A-2b and PDF/X-4/X-1a with no UA claim.
- Open typed contracts: Content/LayoutSpec/PSM/PPS JSON Schemas, canonical
  JSON, cross-runtime golden format; DesignCraft has no published model
  schema contract or cross-runtime protocol.
- Front ends: CSS Paged Media and XSL-FO 1.1 compilers in Rust and Ruby, plus
  the AXF compatibility registry (186 extensions: 4 mapped, 106 preserved as
  typed extras, 76 unsupported with diagnostics); DesignCraft has none.
- Streaming layout protocol: `arrolio.layout_stream` v1
  FlowEvent→PageEvent→PdfSink, JSONL, limits, chunk invariance, C ABI/wasm/
  Ruby/Python/TS sessions and goldens; DesignCraft only has editor compose
  reuse and damage repaint.
- Provenance (C2PA-style signed manifest + PDF digest binding), WCAG 2.2
  1.4.3 contrast audit, CHAM JSON/Han annotation lanes, deterministic
  visual-diff harness and parity gate script.
- Java-free XSLT path via leptris/moxml (streaming/schema-aware core and
  transform-scoped extension API) targeting Metanorma flavors; DesignCraft
  has no XSLT/FO/CSS engine.
- One-owner stack split: arrolio / eikogram-pdf / fontist+fontisan / leptris+
  moxml / omnizip, no third-party forks.

**Where DesignCraft leads (wave-2 gaps):**
- Editor/UI, MCP server, scripts, crash recovery (out of Arrolio scope).
- Composition breadth and depth (48k LOC vs our merged line-composer 706
  LOC + in-flight doc/CJK/frame ports ~4.2k src LOC): tables/footnotes/wrap/
  frames, optical kerning, hyphenation languages, incremental reuse.
- IDML depth (24k LOC vs our subset Rust 2.5k / Ruby 2.7k; issue #194 open)
  and multi-format import/export (DOCX/RTF/XLSX/ODS/PPTX/INDD bridge).
- Native CPU raster preview with incremental repaint (preview harness
  currently uses image probes + PNG compare + external rasterization).
- OpenType shaping wiring: fontisan-rs has its own GSUB/GPOS shaper with
  HarfBuzz goldens, but arrolio-rs currently wires only vert/vrt2/locl +
  kern PairPos; shaper integration is still a gap (never replace with
  harfrust).
- Mindshare/distribution (5.7k stars, nightly 5-platform app).

**Honest verdict.** We can claim SOTA for standards-conformant, model-driven
paged-media *pipeline* work (open model, PDF 2.0/PDF/A-4/PDF/UA-2/WTPDF,
veraPDF gate, CSS/FO/AXF front ends, streaming, determinism, provenance, Han
lanes). We cannot claim to beat DesignCraft as a general DTP product or
editor yet; the right positioning is complementary: Arrolio/Metanorma is the
pipeline engine and compliance stack, DesignCraft is the interactive
InDesign-class editor. Wave 2 is not complete while the issues below remain
open.

## Gap-closing plan

P0 — land wave-2 evidence:
1. Merge and harden frame doc/CJK/frame-compose/FOP vertical/parity PRs
   (#207/#209/#210/#211/#212); add PSM/PPS/PDF goldens for frame mode,
   wrap non-convergence/overset/lookup limits and CJK fixtures.
2. #194 IDML: omnizip + moxml only; import→export→import canonical equality
   over styles/spreads/items/transforms/threading/tables/notes/anchors/
   override pairs/CJK attrs; stored-first mimetype; deterministic package
   SHA-256; limit corpus; IDML→PSM→PDF golden; diagnostics for every
   unsupported part/attr (no silent drop).
3. #198 parity gate: fail-closed, run `scripts/parity_gate.sh` in CI with
   veraPDF and golden-freshness checks; reconcile the documented OIML
   baseline (91.98% raw / 100% reference-valid with page-28 stale policy;
   policy floor 91.91%).
4. #193 Java-free XSLT→FO→PDF: unblock moxml-rs#112 / leptris extensions,
   register Metanorma helper shims (`replaceAll`, `matches`, case,
   `Variables`, EXSLT node-set, `fox:`/`pdf:` output mapping); no-JVM
   assertion; frozen FOP/Saxon oracle snapshots; layout parity budget.
5. Bindings (#278/#279/#21/#19): shared `arrolio.layout_stream` v1 goldens
   in Ruby/Python/TS/Rust, PSM/PPS/PDF SHA-256 comparison; wasm spool case.
6. #190 follow-up: full PDFVert visual-diff golden and rotated Japanese
   page-number fixture coverage; keep the vertical ledger current.

P1 — close the breadth gap:
7. Add a composition oracle under #198/#279: compare DesignCraft CLI and
   Arrolio per paragraph on our fonts (break count/offsets, last-line width,
   overset, frame fit) with a recorded threshold (suggest ≥90% Latin body
   paragraphs identical, 100% fit/overset parity) and fail on regression.
8. Deepen compose/font wiring: hyphenation language coverage, bidi, optical
   kerning, gyoudori, and wire fontisan-rs shaping through the layout
   pipeline (HarfBuzz-golden parity); do not import unrelated font fixtures
   without provenance/licence review.
9. Benchmarks: 100-page (exists), 300k-char story, 500-page book, image
   heavy, comparing Rust/Ruby vs DesignCraft CLI on identical content with
   committed methodology/baselines; do not compare interactive repaint.
10. Preview: deterministic PDF→PNG raster path (eikogram/hayro) and diff
    against DesignCraft-exported PNGs with a tolerance budget; keep vello
    out of core.

P2 — publish and maintain:
11. docs#4 / arrolio.github.io#24: publish the dated capability matrix,
    evidence links, veraPDF/parity/benchmark results and this audit; add
    DesignCraft to the public competitive matrix.
12. mn2pdf#503 shadow parity on OIML/EVS/ELF/WMO/IALA then production
    cutover behind the gate; document unsupported constructs.
13. Refresh this audit quarterly (version, stars, closed/open gaps,
    features to port).

## Claims to qualify before publishing

- Say "IDML subset front-end/export" until #194 lands; do not claim full
  IDML round-trip. DesignCraft's own real-file IDML parity is also unproven.
- "C2PA" means C2PA-style signed JSON provenance, not C2PA/ISO certification.
- PDF conformance evidence is external veraPDF in eikogram-pdf CI and the
  arrolio-rs verapdf gate; arrolio-rs currently pins eikogram-pdf 0.1.1, so
  prepress writer/conform-lens integration remains to be wired.
- Cross-runtime byte identity: claim shared protocol/goldens and harness;
  complete four-runtime CI gating is still in progress.
- AXF compatibility: state the 4 mapped / 106 preserved / 76 unsupported
  split, not blanket "compatible".
- Do not claim Arrolio uses its own full GSUB/GPOS shaper yet; that lives in
  fontisan-rs and is being integrated.
- Do not publish superiority claims for performance/fidelity without a
  same-corpus benchmark and oracle result.
