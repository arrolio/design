# 16 — Wave 2 contracts: streaming events, frame/story model, vertical/CJK, and extensions

Status: proposed 2027-01-01. Tracks issues: arrolio/design#53,
arrolio/arrolio-rs#186–#198.

This document is the contract companion to
[15-wave2-stack-architecture.md](15-wave2-stack-architecture.md). It defines
the wire shapes and invariants that Rust, Ruby, Python, TypeScript, moxml and
mn2pdf implementations must agree on. Implementations may add typed fields,
but must not change the meaning or ordering of the fields below without a
version bump.

## 1. Streaming layout protocol (`FlowEvent` → `PageEvent` → `PdfSink`)

### 1.1 Envelope and versioning

Every event is a canonically serialized JSON object
(`canonical_compact_json`: object keys sorted recursively, deterministic
numbers) with this envelope:

```json
{
  "protocol": 1,
  "seq": 42,
  "kind": "flow.text_run",
  "payload": { }
}
```

- `protocol` (integer, required): protocol major version. Version `1` is the
  wave-2 wire format. A consumer that receives another major version fails
  with a typed `UnsupportedProtocolVersion` error; it never guesses.
- `seq` (unsigned integer, required): zero-based, strictly increasing by one
  per event within a stream. Duplicate, skipped or regressing `seq` is a
  typed error.
- `kind` (string, required): namespaced event kind (`flow.*`, `page.*`,
  `artifact.*`, `sink.*`). Unknown kinds fail closed with
  `UnknownEventKind`.
- `payload` (object, required): kind-specific data. Geometry uses points
  (1/72 in) in page space with origin at the top-left of the media box,
  matching PSM/PPS (`03-paged-stream-model.md`, `04-rendering-model.md`).
- Optional `extensions` object is reserved for future additive metadata;
  consumers ignore unknown extension keys only when they are namespaced
  (`x-*`), never unknown core fields.

Transport is a byte stream; events are delimited in JSON Lines (one canonical
JSON object per `\n`). Framing over the C ABI/wasm carries the same bytes in
chunks.

### 1.2 Event kinds (v1)

Input stream (`FlowEvent`):

| Kind | Purpose |
|---|---|
| `flow.document_start` | Document metadata overlaid on the layout rules metadata (title, author, lang, …). Must be the first event. |
| `flow.style_def` | Named style override (`attrs` in flavor `layout_spec.yml` style keys). |
| `flow.paragraph_start` / `flow.paragraph_end` | Block paragraph boundaries with optional style id and anchor id. |
| `flow.text_run` | Styled inline text run (`text`, optional character style id). |
| `flow.inline_break` | Explicit line break (`line`) or forced page break (`page`). |
| `flow.heading` | Block heading (`level`, `title`, optional `number`, `id`, `style`) recorded for outlines/TOC/anchors. |
| `flow.note_ref` | Footnote reference and body (`id`, `marker`, `body`); registered as deferred footnote. |
| `flow.marker` | Running-element marker (`name`, `text`, style): `position: running(name)`. |
| `flow.anchor` | Deferred anchor id for the next block (link target, cross-reference, TOC entry). |
| `flow.link` | Deferred link (`id`, `target` anchor id, optional `source` anchor id). |
| `flow.page_break` | Forced page break with optional named page master for following content. |
| `flow.document_end` | End of input; triggers layout, deferred resolution and sink finalization. |

Output stream (`PageEvent` / `PageArtifact`):

| Kind | Purpose |
|---|---|
| `page.start` | Page index (1-based), page master id, media width/height. |
| `page.box` | One placed PSM box (`page`, `region`, `item`) with final coordinates. |
| `page.deferred` | Deferred items still pending when the page was emitted (forward anchors, links, TOC/outline targets, page totals, footnotes). |
| `page.footnote` | Resolved footnote annotation on its page (`page`, `id`, `anchor`, `rect`). |
| `page.end` | Page complete; carries the page artifact digest and dimensions. |
| `artifact.page` | Immutable `PageArtifact` (PPS page, geometry, SHA-256 digest) handed to `PdfSink`. |
| `page.deferred_resolved` | All deferred items after the final page with their resolved page/value. |
| `stream.end` | Finalization summary: total pages, diagnostics count, PDF SHA-256 digest. |

Deferred items are keyed by stable ids (`anchor`, `link`, `toc`, `outline`,
`page_total`, `footnote`); every registered anchor/link/footnote/TOC/outline
must resolve or the stream fails with a typed `ModelError::Stream` error at
`document_end` (never a silent drop). Page totals resolve to the final page
count; forward links carry their source page so they appear pending only on
that page.

### 1.3 `PdfSink` and `PageStore`

- `PdfSink` is the only boundary to PDF bytes; in production it is
  `EikogramPdfSink` backed by the eikogram-pdf document renderer (fonts,
  conformance profiles, outlines, diagnostics). The layout core never writes
  PDF bytes itself.
- `PageStore` holds emitted `PageArtifact`s (PPS page, geometry, canonical
  SHA-256 digest) until sink finalization:
  - `memory` (typed structs, tests and small documents),
  - `wasm` (canonical JSON bytes in memory for builds without a filesystem),
  - `file` (one canonical JSON file per page in a private temp directory
    owned and cleaned up by the store).
- Sink contract: `begin(doc) -> begin_page(page, w, h) ->
  append_content(artifact) -> end_page(artifact) -> finalize(doc) -> bytes`.
  Page numbers are strictly sequential from 1; `finalize` returns the PDF
  bytes and renderer diagnostics. Optional provenance binds the PDF SHA-256
  digest into a C2PA-style manifest.
- Backpressure: sinks process artifacts synchronously; bounded stores and
  explicit limits reject excess pages/events with typed errors without
  reordering or dropping events.

### 1.4 Bounded-buffer and determinism rules

- Explicit limits are enforced with typed errors:
  - `ModelError::Stream` for protocol/state errors (version mismatch, sequence
    gap, unknown event kind, duplicate/missing block transitions, unresolved
    deferred items);
  - `ModelError::StreamLimit` for event count, flowable count, deferred item
    count, JSON-line size and page-store page limits.
- Batch (pushing every event directly) and streaming (`push_bytes` fed in any
  chunking of the same JSON Lines byte sequence) produce identical
  `PageEvent` sequences, artifacts, PSM/PPS and PDF bytes. Chunk boundaries
  inside a JSON line or in the middle of a UTF-8 code point do not change
  output.
- Deterministic ids: derived from document id + stable source path/counter;
  no randomness, wall-clock time, pointer addresses, or hash-map iteration
  order.
- Timestamps appear only when supplied by metadata (same rule as existing
  XMP dates); archives use fixed timestamps (`mtime=0`) via omnizip.

## 2. Frame/story document model (DesignCraft `crates/doc` port)

### 2.1 Model shape

The headless `doc` model (`arrolio-rs#186`) contains:

```
Document {
  id, version, metadata,
  preferences, sections[],
  layers[], conditions[], swatches[], gradients[], colors[],
  styles { paragraph[], character[], object[], table[], cell[] },
  parent_spreads[] (masters), spreads[],
  stories[], hyperlinks[], bookmarks[], variables[], cross_refs[]
}

Spread { id, pages[], page_items[], spread_applied_master() }
Page   { id, name, bounds, margins, columns, master_ref, page_items[] }
PageItem = TextFrame { id, story_ref, bounds, transform, fill/stroke,
                       columns, inset, vertical_justification, first_baseline,
                       text_wrap, threading { prev, next } }
         | Shape | GraphicLine | Image | Group | Button ...
Story  { id, paragraphs[], notes[], tables[], anchored_items[] }
Paragraph { style_ref, character_ranges[], tabs, align, list, indents,
            space_before/after, hyphenation, keep, rules }
CharacterRange { style_ref, content[] }   # Content | Br | Anchor | NoteRef | Table | Hyphen
Note   { id, kind: footnote|endnote, body: StoryRef, placement }
Table  { id, header_rows, body_rows, footer_rows, column_widths, cells[],
         row/column spans, borders, style_ref }
```

- Values (lengths, colors, matrices) are typed, not raw strings; all
  references resolve to ids in the document and unresolved references yield
  typed diagnostics (`ARO-IDML-004` equivalent for model imports).
- The model is serializable with canonical JSON; equal models produce equal
  JSON and equal layout output.

### 2.2 Frame/story composition

- Frames are threaded (`prev`/`next`); composition flows story content across
  frames in reading order, then records explicit continuations per frame.
- Anchored wrap (text wrap around shapes/frames) uses the fixed-point
  algorithm: `MIN_PASSES = 4`, `MAX_PASSES = 64`, `epsilon = 0.01`; non-
  convergence is a typed diagnostic, not a silent approximation.
- Footnotes: per-column/span placement with explicit continuation rules;
  endnotes resolve at story/document end.
- Tables: split across frames/pages with repeated headers, kept spans, and
  border reconciliation.
- Overset: content that cannot fit its frame chain is reported as overset
  with the exact story/frame/offset (`ARO-ENGINE-001`/`002` family), never
  truncated silently.

### 2.3 IDML mapping

IDML import/export (`arrolio-rs#194`) uses **omnizip** for the ZIP package
and **moxml** for XML parsing/serialization — never `craft-zip` or
`craft-xml`. Package rules:

- `mimetype` is the first local entry, stored uncompressed, no extra field,
  payload `application/vnd.adobe.indesign-idml-package`; `META-INF/container.xml`
  and `designmap.xml` follow; deterministic ordering and fixed timestamps
  produce byte-identical packages for identical models.
- Bounds: at most 100,000 entries, 512 MiB per part, 2 GiB total, XML depth
  256, with explicit node/attribute caps; violations are typed errors
  (`ARO-IDML-*` / zip limit errors).
- Part mapping: `designmap.xml` root/namespace includes; `Spreads/Spread_*.xml`
  and `MasterSpreads/*` ↔ spreads/parent spreads and page items; `Stories/*`
  ↔ paragraphs/character ranges/notes/tables; `Resources/Styles.xml`,
  `Resources/Graphic.xml`, `Resources/Fonts.xml`, `Resources/Preferences.xml`,
  `Layers.xml`, `Sections.xml`, `XML/*` ↔ styles, swatches/gradients,
  layers, sections, variables/xrefs. Unknown parts/attributes produce
  `ARO-IDML-001..005` diagnostics rather than being dropped.
- `<?ACE n?>` anchors and special characters (`&#x...;`, `<?...?>`) map to
  anchors/ranges losslessly enough for round-trip; write produces
  text-preserving pretty XML with ordered parts.

## 3. Vertical/CJK composition matrix

Owners: Arrolio Rust (`arrolio-rs#188`), FOP fork port (`arrolio-rs#190`),
existing Arrolio Ruby features. Source of truth for FOP work is
`metanorma/xmlgraphics-fop`; references are preserved, not modified.

### 3.1 FOP fork ledger (inventory → Arrolio semantics)

| FOP fork commit / PR | Capability | Arrolio target | Status |
|---|---|---|---|
| `7d3c1094b` (PRs #1/#62/#81) | Vertical writing: `Characters`, `WordArea`/`TextArea`, glyph mapping/substitution/positioning, vertical script processors, layout managers, `IFRenderer` | PSM writing mode (`tb_rl`/`tb_lr`/`rl_tb`), vertical glyph advances/orientations, ruby/kenten/warichu/mojikumi/shatai | Port tracked in arrolio-rs#190; existing Ruby vertical specs are regression baseline |
| `f7c5e66da` (PRs #9/#35/#78) | Japanese page numbers (`JapaneseToNumbers`, `NumberConverter`) | `numerals::japanese_numeral`, `PageNumberFormat`/`format_page_number`, page-sequence `format` + `initial-page-number` | Ported (`arrolio-rs#190`); fixture parity `一 二 二十 二十一` verified |
| `1958ca013` (PRs #40/#42) | Rotated Japanese page numbers (`ResolvedPageNumber`/`UnresolvedPageNumber`, page-number citation) | PPS page-number runs with vertical/rotated orientation and deferred resolution | Port tracked in arrolio-rs#190; test `19feafc01` (`PDFVert.fo`, `PDFVertTestCase`) |
| `f64cff9c7` / `faaf0b905` (PR #99) | Missing glyph / `GlyphSubstitutionTable` fix (#98) | Font glyph substitution + missing-glyph fallback diagnostics (`ARO-RENDERER-001` family) | Port tracked in arrolio-rs#190 |
| fixtures | `vertical_writing.fo`, `PDFVert.fo`, `page-number_japanese_issue7.xml` | Committed fixture corpus + derived goldens (`arrolio-rs#190`, harness `arrolio-ruby#279`) | Fixtures committed with origin README; Japanese page-number parity test green, other fixtures compile with typed diagnostics |

DesignCraft `crates/compose` CJK modules (`ruby`, `kenten`, `warichu`,
`mojikumi`, `shatai`, `grid`) port under `arrolio-rs#188`; shaping uses
Fontisan's own GSUB/GPOS engine, not harfrust. Feature rows to track in the
matrix: vertical writing modes, tate-chu-yoko, ruby (mono/jukugo/group),
kenten (sesame/plain), warichu, mojikumi (punctuation compression/kinsoku/
line-end processing), shatai (oblique/italic transform), baseline/frame grid
(gyoudori 行取り), Japanese and rotated Japanese page numbers, missing glyph
substitution. Every unsupported item must have a typed diagnostic and a
matrix row.

## 4. Extension namespace contract (`fox:*`, `pdf:*`, `axf:*`)

### 4.1 Namespace table

| Prefix | Namespace URI / owner | Scope |
|---|---|---|
| `fox` | FOP extension namespace (`http://xmlgraphics.apache.org/fop/extensions`) + Metanorma fork additions | `fox:alt-text`, `fox:placement`, `fox:shrink-to-fit`, vertical/CJK additions in the fork |
| `pdf` | FOP PDF extensions (`http://xmlgraphics.apache.org/fop/extensions/pdf`) | `pdf:catalog`, `pdf:embedded-file`, `pdf:Keywords` and related metadata/attachment output options |
| `axf` | `http://www.antennahouse.com/names/XSL/Extensions` (external Antenna House Formatter) | Published matrix: `docs/axf-compatibility.md` + `arrolio::axf` catalog (`data/axf-extensions.json`, 186 extensions) — mapped/preserved/unsupported with rationale |

### 4.2 Mapping and diagnostics

- Extensions are parsed by the FO front end into typed model fields (layout
  controls) or output options (catalog/metadata/attachments), mapped through
  the same registry as core FO constructs; no flavor code in core.
- AXF statuses (catalog `arrolio.axf-compat`):
  - **mapped** — applied to an active model field (`axf:text-orientation` →
    `TextStyle.text_orientation`, `axf:text-combine-horizontal` →
    `text_combine_upright`, `axf:text-autospace` → `text_autospace`,
    `axf:kerning-mode` → `font_kerning`);
  - **preserved** — stored losslessly as typed `axf_*` extras on
    `Style.extra` (vertical/CJK typography, pagination/flow) or
    `LayoutSpec.generated.extra["axf_page_sequence"]` (page numbering);
  - **unsupported** — recognized but not representable; emits a typed
    `ARO-FO-003` diagnostic naming the extension, category and rationale.
    Unknown `axf:*` names also emit `ARO-FO-003`; never silently dropped.
- Transform-scoped extension functions/instructions (`xalan:nodeset`,
  Java helpers such as `replaceAll`/`matches`/character case/`Variables.getVariable`
  for OIML/EVS/ELF/WMO/IALA) are registered with leptris per transform and
  exposed through moxml in every runtime (leptris#2693, moxml-rs#111 and
  binding issues). CSA is excluded from the Java-free path.
- The extension registry is immutable per transform and deterministic;
  unknown function/instruction calls fail as typed transformation errors,
  not runtime panics.

### 4.3 Error codes

Wave-2 additions use the existing registry pattern in
`crates/arrolio/data/diagnostic-codes.json` (`ARO-<STAGE>-<NNN>`). The
implementation PR that adds each code updates the registry and its `docs`
links; proposal for assignment in the implementing issues:

- `ARO-FO-004..` — known AXF/FOP extension recognized but not implemented
  (message names the extension and matrix row).
- `ARO-ENGINE-008..` — streaming/layout bounds: non-convergent wrap,
  lookup/continuation limit, invalid protocol sequence (implementation may
  choose a dedicated `ARO-STREAM-*` stage if added to the registry).
- `ARO-IDML-006..` — package/part limits, malformed XML part, duplicate or
  dangling model ids, unsupported version.
- `ARO-PSM-005..` — unresolved deferred anchor/link/TOC/outline/page-total at
  stream end.

## 5. Migration and verification

- arrolio-rs#198 is the parity gate: batch vs streaming, Rust vs Ruby
  reference, FOP vertical/CJK fixtures normalized parity, IDML round-trips,
  malformed/limit corpora.
- arrolio-rs#197 defines the cross-runtime event protocol fixture manifest
  and SHA-256 goldens shared by Ruby, Python, TypeScript and WASM.
- Public specifications and compatibility matrices are published through
  arrolio/docs#4; evidence pages through arrolio/arrolio.github.io#24.
