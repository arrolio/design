# 15 — Wave 2 stack architecture and ownership contracts

Status: proposed 2027-01-01. Tracks issues: arrolio/design#52,
arrolio/design#53, arrolio/arrolio-rs#185–#198.

Wave 2 turns Arrolio from a Ruby-first paged-media library into the shared
Rust layout core of the Metanorma stack, with one owner per concern, no
duplicated engines, and no runtime Java in the production PDF path.

## The one rule: one concern, one owner

Each concern has exactly one owning repository. A downstream repository
consumes the owner's public API; it does not reimplement, vendor a second
engine, or fork a third-party project. A capability that appears to belong to
two repositories is assigned below and the other side keeps a thin adapter.

## Ownership (RACI)

| Concern | Owner (responsible + accountable) | Consulted | Informed / consumers |
|---|---|---|---|
| Content / LayoutSpec / PSM / PPS models, diagnostics, registries | arrolio (Ruby core + arrolio-rs Rust core) | design, loom | all front ends and renderers |
| Flow layout (pages, columns, regions, line/page breaking, tables, lists, floats, running headers/footers, footnotes) | arrolio | design | eikogram-pdf, loom |
| Frame/story layout (DesignCraft `doc` model, threads, anchored wrap, overset, per-column notes, split tables) | arrolio | design | loom, IDML consumers |
| Streaming layout core (`FlowEvent` → `PageEvent` → `PdfSink`) | arrolio-rs | design, moxml, eikogram-pdf | Ruby/Python/TS bindings, mn2pdf |
| PSM/PPS conformance evidence, accessibility (PDF/UA-2, WTPDF), contrast, provenance/C2PA manifest | arrolio | design | eikogram-pdf |
| PDF bytes/writer/model, PDF/X-4, PDF/X-1a:2003, PDF/A-2b prepress, boxes/trim/bleed/marks, Separation/DeviceN, overprint, transparency, ICC/output intents, image compression, links/forms/OCG | eikogram-pdf (Claricle) | arrolio | arrolio-rs, eikogram-pdf-ruby |
| PDF byte parity in Ruby | eikogram-pdf-ruby | eikogram-pdf | arrolio |
| Font discovery, catalog, policy, fontconfig table, scoped/fallback/substitution/alias/nearest-style/optical-size selection | fontist | fontisan | arrolio, loom, mn2pdf |
| Per-face font facts (names, kind, PANOSE, metrics, vertical `vmtx`/`vhea`/`VORG`, `BASE`/`icf_box`, features, instances) and text shaping (own GSUB/GPOS engine) | fontisan / fontisan-rs | fontist | arrolio-rs, arrolio, loom |
| XML/XPath/XSLT engine (XSLT 1.0 + 3.0, EXSLT, streaming, schema-aware, transform-scoped extensions) | leptris | moxml | moxml bindings, arrolio-rs |
| Single XML/XSLT API across Rust, Ruby, Python, TypeScript/WASM | moxml | leptris | arrolio, arrolio-rs, flavor tooling |
| ZIP / compression / archive packages across all runtimes | omnizip | arrolio-rs, moxml | arrolio, arrolio-rs, loom |
| Flavors (XSL, generated YAML, rules) | external flavor repositories (`metanorma-*`, samples) | arrolio | consumers only — never inside arrolio core |
| Metanorma PDF production pipeline | metanorma/mn2pdf | arrolio, leptris, moxml, fontist, omnizip | Metanorma users |
| Authoring DSL, multi-target compilation | loom | arrolio | authors |
| Public specifications and compatibility matrices | design, docs | all owners | public |
| Public website evidence and use cases | arrolio.github.io | docs, design | public |

### Explicit non-goals (do not cross these boundaries)

- **arrolio core** never contains flavor code or flavor data (no OIML/ISO/IEC/
  BSI Ruby, Rust, YAML, or XSL under `lib/`, `crates/`, or `data/`). Flavors
  are pure configuration/data living outside the gem/crate.
- **arrolio / arrolio-rs** never implement a PDF writer; all PDF bytes go
  through eikogram-pdf.
- **fontisan / fontisan-rs** keep their own GSUB/GPOS shaping engine; harfrust
  is not a production dependency. DesignCraft `crates/fonts` outline/harfrust
  specific paths are not ported.
- **eikogram-pdf** owns PDF prepress; it does not gain layout/frame/flow
  logic from DesignCraft `crates/doc` or `crates/compose`.
- **arrolio-rs / moxml** never use `craft-zip` or `craft-xml`. ZIP goes
  through omnizip; XML goes through moxml over leptris.
- **No third-party forks.** Clean-room ports with license attribution only;
  fixes for upstream projects stay in our repositories.
- **No Java in production.** Saxon/FOP remain reference sources for parity
  only; CSA is out of scope for the Java-free pipeline (redirect multi-output
  and many Java helpers; tracked separately).
- **No hand-rolled ZIP, XML, or font shaping** in arrolio-rs.

## Dependency direction

```
flavors (XSL + YAML data, outside core)
        │
        ▼
   moxml ──▶ leptris            (XSLT/XPath, extensions)
        │
        ▼
     arrolio-rs ──▶ omnizip     (ZIP/IDML/EPUB packages)
        │        ──▶ fontisan-rs (via binding/shaper seam)
        │        ──▶ eikogram-pdf (PDF bytes/prepress)
        │
        ├──────────▶ arrolio-ffi (C ABI)
        │              ├─▶ arrolio-ruby native extension
        │              ├─▶ arrolio-ts (wasm)
        │              └─▶ arrolio-py (binding)
        ▼
     mn2pdf (Java-free pipeline; supersedes Java FOP/Saxon)
```

Rules:

1. Dependencies point downward only. arrolio-rs depends on eikogram-pdf,
   leptris (through moxml), omnizip, and fontisan-rs; none of those depend on
   arrolio-rs at compile time.
2. Ruby, Python, and TypeScript runtimes bind the same Rust core through
   `arrolio-ffi`, the wasm surface, or the runtime-specific binding; no runtime
   reimplements the engine.
3. Flavor data flows inward as Content/LayoutSpec inputs; core never imports
   outward.
4. Every dependency addition or version requirement change is owner-approved
   (issue + explicit version). MSRV 1.95 is the approved Rust floor for wave
   2 (arrolio-rs#185); no other requirement floor changes without the owner.
5. No library package writes into its installed directory; outputs go to
   caller-selected paths deterministically.

## Data and event contracts (summary)

The detailed specification lives in
[16-wave2-stream-frame-extensions.md](16-wave2-stream-frame-extensions.md):

- **Event protocol** — versioned `FlowEvent` envelopes → incremental
  `StreamLayout` → `PageEvent`/`PageArtifact` → `PdfSink`/`PageStore` →
  finalize. Chunk-boundary invariant, bounded lookahead/continuations,
  deterministic canonical JSON, typed errors. Same protocol crosses the C ABI,
  wasm, Python, TypeScript, and Ruby bindings.
- **Frame/story model** — DesignCraft `doc` headless port: documents, spreads,
  pages/parent spreads, page items, stories, frames and threading, paragraph/
  character/object styles, swatches/gradients, conditions, layers, sections,
  notes/anchors/tables, variables/xrefs/page labels. IDML import/export maps
  one-to-one over the model using omnizip for packaging and moxml for XML.
- **Vertical/CJK composition** — DesignCraft `compose` semantics + the
  Metanorma FOP fork contributions (vertical writing, Japanese and rotated
  Japanese page numbers, glyph substitution) + existing Arrolio vertical/RTL,
  ruby/kenten/warichu/mojikumi/shatai/grid.
- **Extension namespaces** — FOP `fox:*`, `pdf:*` and Antenna House `axf:*`
  (`http://www.antennahouse.com/names/XSL/Extensions`) mapped into the FO/
  config model; unknown extensions are typed diagnostics, never silent drops.

## Java FOP/Saxon migration plan

1. **Preserve references.** Keep upstream XSL, FOP fork branches/commits, and
   Java helper sources in their repositories untouched as the reference oracle.
2. **Inventory.** Enumerate the XSL constructs and extension calls used by
   in-scope flavors (OIML, EVS, ELF, WMO, IALA). CSA is excluded from the
   Java-free path. Extension inventory is tracked in design#53 and
   arrolio-rs#193.
3. **Engine parity.** leptris supplies XSLT 1.0/3.0 XPath/XSLT (including
   streaming, schema-aware, transform-scoped extensions); moxml exposes the
   API in every runtime; arrolio-rs consumes FO input through its FO front end
   and composes pages; eikogram-pdf emits PDF bytes.
4. **Shadow parity.** Produce Arrolio PDFs alongside the Java FOP/Saxon
   reference for in-scope fixtures and gate on parity/normalized text and
   visual diff (arrolio-rs#198, harness issues #279/#215).
5. **Cut over.** mn2pdf#503 switches production to the Arrolio Rust path only
   after the parity gate is green. The Java path is retired from production
   while reference sources remain archived for regression tests.
6. **No silent drops.** Unsupported extensions or constructs emit typed
   diagnostics with source location and extension name.

## Cross-repo issue map

| Repo | Issues |
|---|---|
| arrolio/arrolio-rs | #185 MSRV 1.95, #186 doc model, #187 text composition, #188 CJK/vertical, #189 frame/story, #190 FOP vertical/CJK, #191 AXF, #192 streaming, #193 Java-free XSLT path, #194 IDML, #195 omnizip ZIP, #196 render preview, #197 event protocol/goldens, #198 parity gate |
| arrolio/arrolio-ruby | #278 Rust wave-2 exposure, #279 reference harness/FOP goldens |
| arrolio/arrolio-py / arrolio-ts | #21 / #19 wave-2 bindings |
| arrolio/loom | #5 frame/IDML model and FOP/AXF extension targets |
| arrolio/design | #52 this contract, #53 event/frame/extension specs |
| arrolio/docs / arrolio.github.io | #4 public specs/matrices, #24 evidence |
| eikogram/eikogram-pdf / -ruby | #52 DesignCraft `crates/pdf` + PDF geom port, #215 Ruby parity |
| fontist/fontist, fontist-rs / fontisan / fontisan-rs | #706, #81, #576 DesignCraft font layer split |
| leptris/leptris | #2691 XSLT 3.0 streaming, #2692 schema-aware, #2693 extensions |
| moxml/moxml-{rs,ruby,py,ts} | #111, #1006, #31, #81 extension/streaming/wasm APIs |
| omnizip/omnizip-rs | #1070 deterministic IDML/EPUB package support and limits |
| metanorma/mn2pdf | #503 replace Java FOP/Saxon production path |

## Acceptance and review

- This contract is the reference for each owner's issue; deviations must be
  raised in design#52 before implementation.
- Review is tracked in design#52; owners are notified through their linked
  issues. Implementation alignment is verified by the wave-2 parity gates
  (arrolio-rs#198) and cross-runtime goldens (arrolio-rs#197).
