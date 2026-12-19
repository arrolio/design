# 11 — Competitive parity matrix

What "fully beat" means, row by row. Claims about FOP/AH/Vivliostyle verified
from their docs (2026-12); InDesign from the IDML spec + the `idml` gem.

| Area | Apache FOP (+ metanorma fork) | Antenna House V7.5 | Vivliostyle | InDesign (IDML) | Ours (target) |
|---|---|---|---|---|---|
| model | Java area tree, internal | closed | DOM snapshot | IDML object model (XML) | **PSM, typed, serializable** |
| layout language | XSL-FO 1.1 | XSL-FO + CSS Paged Media | CSS Paged Media | object model (no declarative language) | LayoutSpec + FO/CSS/native compilers |
| streams | FO flow | FO flow | CSS flow | story threading in frames | **first-class Stream/Fragment** |
| PDF version | 1.7 (+ V2_0 header since FOP 2.9) | 2.0 (since V7.2) | Chromium print (1.7-class) | desktop export | **PDF 2.0** |
| PDF/A | 1a–3u | 1–3 | none | PDF/A export | **A-4 (4/4f/4e)**, A-3 fallback |
| PDF/UA | UA-1 (fork fixes) | UA-1 | none | tagged PDF | **UA-2**, UA-1 fallback |
| tagged structure | UA-1 tag set | UA-1 tag set | none | tagged PDF | PDF 2.0 SSN + MathML + FENote |
| XSL-FO input | yes | yes | no | no | compiler (08) |
| CSS Paged Media input | no | yes | yes | no | evaluator (07) |
| vertical writing | fork patch | excellent (UAX #50) | CSS subset | yes (tate-chu-yoko, rotated Latin) | native (10) |
| ruby | metanorma FO hack | yes | CSS ruby | yes | **lane** (09) |
| 雙行小注 / 眉批 / 評點 | no | no | no | manual page items | **lanes** |
| OpenType vertical (vert/vrt2, vmtx) | partial | yes | browser | yes | yes |
| layers / OCG | partial | yes | CSS layers | Layers | lanes/layers → OCG |
| footnotes | yes | yes | `float: footnote` | yes | footnote stream |
| tables | yes | yes | browser | full (merged cells, repeat) | PSM Table |
| text wrap | no | yes | CSS float | bbox/contour/inverse | yes |
| determinism | — | — | — | — | byte-identical outputs |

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
