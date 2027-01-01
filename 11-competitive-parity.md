# 11 — Competitive parity matrix

What "fully beat" means, row by row. Claims about FOP/AH/Vivliostyle verified
from their docs (2026-12); InDesign from the IDML spec + the `idml` gem.

## 2027 evidence refresh (dated 2026-12-31)

- **Typst 0.13+**: incremental Rust layout, PDF by default; still no
  PDF/UA-2/PDF-A-4/WTPDF conformance, no CHAM/Han annotation lanes, no
  deterministic cross-runtime golden contract, no IDML codec. Source:
  https://typst.app/docs/ and https://github.com/typst/typst
- **Prince 16 / PrinceXML**: commercial CSS Paged Media leader; strong
  CSS print and PDF/UA support, closed engine, no open PSM/layout schema,
  no vertical Han annotation lanes or CHAM corpus, no cross-runtime
  byte-identical golden corpus. Source: https://www.princexml.com/doc/
- **WeasyPrint 65+**: open CSS Paged Media in Python; PDF/A and PDF/UA
  support via profiles; no PDF 2.0 SSN structure tree parity, no FO 1.1
  front end, no IDML codec, no CHAM/vertical CJK lane model. Source:
  https://doc.courtbouillon.org/weasyprint/stable/
- **Paged.js / Vivliostyle**: browser-based CSS Paged Media and CSS GCPM;
  Vivliostyle has strong vertical writing but output is browser-rendered
  and has no open PSM/PPS model, no FO/IDML codecs, no C2PA provenance.
  Sources: https://pagedjs.org/ and https://vivliostyle.org/
- **Antenna House Formatter V7.5**: continued XSL-FO/CSS quality bar
  (vertical writing, ruby, UAX #50), closed and no open model or
  reproducible cross-runtime golden corpus. Source:
  https://www.antenna.co.jp/AHF/english/
- **Apache FOP 2.10+ / metanorma fork**: PDF 2.0 header and XSL-FO 1.1
  parity reference; no CSS Paged Media evaluator, no PDF/UA-2 SSN/Formula/
  FENote tagging, no provenance. Source: https://xmlgraphics.apache.org/fop/
- **iText 9 / pdfHTML**: commercial PDF/UA-2, PDF/A-4, C2PA and CSS
  rendering; closed, Java-first, no declarative LayoutSpec/PSM split and
  no Han annotation lanes. Source: https://itextpdf.com/products
- **Chromium print (Chrome 130+)**: tagged PDF and CSS print; layout is
  browser-internal and not a deterministic open PSM contract, no FO/IDML
  or Han lanes. Source: https://developer.chrome.com/docs/devtools/
- **LaTeX (TeX Live 2026) / LuaTeX**: typographic quality and
  reproducibility bar; no XSL-FO/CSS Paged Media evaluator, no PDF/UA-2
  structure tree or WTPDF/PDF-A-4 claims, no cross-runtime golden corpus.
  Source: https://www.latex-project.org/
- **DesignCraft (storytold/designcraft)**: open-source (MIT OR Apache-2.0)
  InDesign-style editor/engine, workspace v0.23.0 (snapshot 2027-01-01
  commit f141dd4; 667,914 Rust LOC, ~8,136 tests, 5,710 stars, 3,788 forks,
  30 contributors). Strong desktop UI/undo/prepress/PDF-X-4/PDF-X-1a/PDF/A-2b,
  deep `crates/compose` (48k LOC) and `crates/idml` (24k LOC); starts at
  PDF 1.6/1.7 with no PDF 2.0, PDF/A-4, PDF/UA-2 or WTPDF, no CSS/FO/XSLT,
  no open PSM/PPS schema or cross-runtime contract, no provenance, no
  visual-diff harness; its own docs describe pre-alpha status and unmeasured
  InDesign/IDML parity. Source: https://github.com/storytold/designcraft
  and the audit in [17-competitive-audit-designcraft.md](17-competitive-audit-designcraft.md).

## 2027 scorecard (Ruby 0.1.39 wave)

| Capability | Ours (2026-12-31) | Evidence |
|---|---|---|
| Open PSM/PPS/Content/LayoutSpec schemas | yes | schemas/*.schema.json, model language |
| Deterministic bytes / cross-runtime golden corpus | yes | scripts/cross_runtime_goldens.rb; 5-case corpus; SHA-256 manifest |
| 100-page layout+PDF performance gate | yes | Harness::Benchmark100, scripts/benchmark_100.rb |
| PDF/UA-2 + WTPDF 1.0 + PDF/A-4 (4/4f/4e) | yes | Conformance::VerificationGate + Validator profiles |
| WCAG 2.2 1.4.3 contrast audit | yes | Conformance::ContrastAudit (machine/manual report) |
| C2PA-style provenance | yes | Provenance::Manifest + verify CLI; PDF `/AF` manifest |
| CSS Paged Media / XSL-FO 1.1 front ends | yes | Frontend::Css and Frontend::Fo compilers |
| IDML codec round-trip | subset front-end/export (full IDML tracked arrolio-rs#194) | Frontend::Idml import/export + specs; DesignCraft has a 24k-LOC codec, real-file parity unproven |
| CHAM JSON + Hanology corpus | yes | Frontend::Cham::Json; 靜夜思/老子/鹽鐵論 fixture gate |
| OpenType/CJK vertical typography | yes | Typography modules + VRT2/VERT/VORG/vmtx + vertical flowable |
| OIML parity gate | 91.98% raw / 100% reference-valid (policy floor 91.91%; page 28 stale slice rule) | flavors/oiml/parity_policy.yml + Harness::Parity::Gate + docs/parity-gate.md |

| Area | Apache FOP (+ metanorma fork) | Antenna House V7.5 | Vivliostyle | InDesign (IDML) | DesignCraft | Ours (target) |
|---|---|---|---|---|---|---|
| model | Java area tree, internal | closed | DOM snapshot | IDML object model (XML) | Rust object model + JSON | **PSM, typed, serializable** |
| layout language | XSL-FO 1.1 | XSL-FO + CSS Paged Media | CSS Paged Media | object model (no declarative language) | native object model (no CSS/FO/XSLT) | LayoutSpec + FO/CSS/native compilers |
| streams | FO flow | FO flow | CSS flow | story threading in frames | threaded stories/frames | **first-class Stream/Fragment** |
| PDF version | 1.7 (+ V2_0 header since FOP 2.9) | 2.0 (since V7.2) | Chromium print (1.7-class) | desktop export | 1.6/1.7 (krilla) | **PDF 2.0** |
| PDF/A | 1a–3u | 1–3 | none | PDF/A export | A-2b | **A-4 (4/4f/4e)**, A-3 fallback |
| PDF/UA | UA-1 (fork fixes) | UA-1 | none | tagged PDF | tagged PDF (no UA claim) | **UA-2**, UA-1 fallback |
| tagged structure | UA-1 tag set | UA-1 tag set | none | tagged PDF | tagged PDF | PDF 2.0 SSN + MathML + FENote |
| XSL-FO input | yes | yes | no | no | no | compiler (08) |
| CSS Paged Media input | no | yes | yes | no | no | evaluator (07) |
| vertical writing | fork patch | excellent (UAX #50) | CSS subset | yes (tate-chu-yoko, rotated Latin) | yes (CJK engine) | native (10) |
| ruby | metanorma FO hack | yes | CSS ruby | yes | yes (group/char) | **lane** (09) |
| 雙行小注 / 眉批 / 評點 | no | no | no | manual page items | warichu only | **lanes** |
| OpenType vertical (vert/vrt2, vmtx) | partial | yes | browser | yes | via harfrust | yes |
| layers / OCG | partial | yes | CSS layers | Layers | layers + OCG | lanes/layers → OCG |
| footnotes | yes | yes | `float: footnote` | yes | per column | footnote stream |
| tables | yes | yes | browser | full (merged cells, repeat) | split/span/repeat | PSM Table |
| text wrap | no | yes | CSS float | bbox/contour/inverse | bbox/contour/inverse | yes |
| determinism | — | — | — | — | no cross-runtime contract | byte-identical outputs |

## The moats

1. **Open model** — PSM is data (JSON schema), inspectable, diffable; FOP's area
   tree and Vivi's DOM are not contracts.
2. **Open construct vocabulary** — registry + handler; new annotation kinds
   without engine edits (the expression-problem answer).
3. **PDF 2.0 + A-4 + UA-2** — none of FOP/AH/Vivliostyle offers it (AH stops at
   A-3/UA-1).
4. **Vertical + han lanes** — CSS cannot express them; FO cannot; only AH comes
   close but is closed.
5. **One stack**: PSM → PPS → claricle-pdf → PDF, no browser, no Java, no black box.

## Gates

- Feature matrix above fully green (each row a test).
- `rake parity:check` = 100% vs mn2pdf reference corpus.
- CSS Paged Media coverage ≥ Vivliostyle feature list; XSL-FO ≥ isodoc FO output.
- veraPDF 4/4f/4e + ua2 + wt1r/wt1a pass on emitted PDF 2.0.
- Same Content + LayoutSpec → identical layout.json and PDF bytes.
