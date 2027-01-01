# 2027 report — Arrolio

Date: 2026-12-31. Status: Ruby 0.1.39 wave implemented; sibling packages align
on the same model/corpus.

## Positioning

Arrolio is the only paged-media stack that combines (1) open, typed
Content/LayoutSpec/PSM/PPS contracts, (2) pure-model front ends for CSS Paged
Media and XSL-FO 1.1 plus an IDML codec and CHAM JSON adapter, (3) PDF/UA-2 +
WTPDF 1.0 + PDF/A-4/4f/4e accessibility/conformance, (4) deterministic
cross-runtime byte-identical outputs, and (5) opt-in C2PA-style provenance with
OpenSSL verification. The moat is the open model and deterministic evidence,
not a closed renderer.

## USP

- **Open oracle**: every layout is inspectable PSM/PPS JSON with schema and
  diagnostic codes; no black-box browser/Java/desktop renderer.
- **Vertical + Han typography as first-class model**: annotation lanes,
  CHAM/JSON, ruby/emphasis/side-lines, UAX #50/IVS/vertical metrics and
  classical furniture, not CSS hacks.
- **2027 compliance bundle**: PDF/UA-2 + WTPDF + PDF/A-4 + contrast report +
  verification gate, and signed provenance manifests that travel with the PDF.
- **Cross-runtime determinism**: Ruby/Rust/Python/TS share golden inputs and
  SHA-256 artifacts; byte-identical layout, PPS and PDF.
- **Authoring neutrality**: CSS Paged Media, XSL-FO 1.1, IDML and structured
  Loom authoring all compile into the same contract.

## Evidence

- Conformance: `scripts/verify_conformance.rb` / `rake conformance:verify`.
- Parity: raw 91.91%, 100% reference-valid (27 pages; page 28 stale-reference
  documented) via `scripts/parity_check.rb` and `flavors/oiml/parity_policy.yml`.
- Accessibility: `Arrolio::Conformance::ContrastAudit` machine/manual report.
- Provenance: `exe/arrolio-provenance verify`; SHA-256 manifest.
- Performance: `scripts/benchmark_100.rb`; golden corpus
  `scripts/cross_runtime_goldens.rb`.

## Tracked issues

- Ruby: #257 CSS, #258 FO, #259 IDML, #260 typography, #261 CHAM/corpus,
  #262 accessibility, #263 provenance, #264 parity, #265 perf/goldens
  (https://github.com/arrolio/arrolio-ruby/issues).
- Rust: #179; Python: #17; TypeScript: #15; Loom: #2; Design: #49;
  Docs: #1; Website: #20.

## Wave 2 architecture (2027-01-01)

- [15-wave2-stack-architecture.md](15-wave2-stack-architecture.md) — stack
  ownership/RACI, dependency direction, MSRV 1.95, omnizip/moxml-only rules,
  Java FOP/Saxon migration (design#52).
- [16-wave2-stream-frame-extensions.md](16-wave2-stream-frame-extensions.md)
  — FlowEvent/PageEvent/PdfSink protocol, frame/story model, IDML mapping,
  vertical/CJK matrix and fox/pdf/axf extension contract (design#53).
- [17-competitive-audit-designcraft.md](17-competitive-audit-designcraft.md) —
  DesignCraft audit (v0.23.0 snapshot): measured strengths, where the stack
  leads, wave-2 gap plan and claim qualification.
- Wave-2 issues: arrolio-rs#185–#198, arrolio-ruby#278–#279, arrolio-py#21,
  arrolio-ts#19, loom#5, design#52–#53, docs#4, arrolio.github.io#24,
  eikogram-pdf#52, eikogram-pdf-ruby#215, fontist#706, fontisan-rs#81,
  fontisan#576, leptris#2691–#2693, moxml-rs#111, moxml-ruby#1006, moxml-py#31,
  moxml-ts#81, omnizip-rs#1070, mn2pdf#503.
