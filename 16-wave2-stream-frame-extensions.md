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
| `flow.document_start` | Document id, language, default direction, layout spec reference/version. |
| `flow.style_def` | Named style/rule definition (paragraph, character, table, cell, page, area). Idempotent per name. |
| `flow.story_start` / `flow.story_end` | Begin/end of an authored story (frame threading identity, `story_id`). |
| `flow.text_run` | Styled inline text run (`text`, style ref, inline boxes/marks, source range). |
| `flow.inline_break` | Explicit line break or forced column/page/region break. |
| `flow.note_ref` | Footnote/endnote reference with anchor id and note body stream id. |
| `flow.float_ref` | Float/figure/table reference with anchor id; body may follow. |
| `flow.anchor` | Deferred anchor (link target, cross-reference, TOC entry, structure marker). |
| `flow.marker` | Named running-content marker (headers, footers, string-set). |
| `flow.page_break` | Forced page/column/region break with optional page master. |
| `flow.document_end` | End of input; triggers finalization of remaining deferred work. |

Output stream (`PageEvent` / `PageArtifact`):

| Kind | Purpose |
|---|---|
| `page.start` | Page index (1-based), page master id, media/crop/bleed boxes, rotation, writing mode. |
| `page.box` | Placed box/line/run/glyph-level content for a region (coordinates final). |
| `page.deferred` | Deferred resolution still pending at this point: anchors, links, TOC entries, page totals, outlines, footnotes, floats. |
| `page.footnote` | Resolved footnote body content placed in a page region. |
| `page.end` | Page complete; carries `page_artifact` id/hash for downstream sinks. |
| `artifact.page` | Immutable page artifact boundary (bytes or canonical PPS page JSON) handed to `PdfSink`. |
| `stream.end` | Finalization summary: total pages, diagnostics, final hashes. |

Deferred items are keyed by stable ids; a `page.deferred` item is resolved
exactly once by a subsequent event or fails with a typed error at
`stream.end` (never a silent drop). Two-pass totals (page counts, cross
references) are emitted as resolved events before `stream.end`.

### 1.3 `PdfSink` and `PageStore`

- `PdfSink` is the only boundary to PDF bytes; in production it is backed by
  eikogram-pdf (via arrolio-rs). The layout core never writes PDF bytes.
- `PageStore` holds emitted `PageArtifact`s until sink emission:
  - file spool (streaming, bounded memory),
  - memory store (tests and small documents),
  - wasm spool (bounded in-memory/file fallback for `wasm` builds).
- Sink contract: `open(document_meta) -> begin_page(page_meta) ->
  append_content(ops) -> end_page(page_artifact) -> finalize() -> bytes`.
  `finalize` is the only call that may emit the final PDF for non-streaming
  sinks; streaming sinks may flush incrementally as long as output is
  byte-identical for identical inputs.
- Backpressure: `append_content` returns `WouldBlock` when bounded buffers are
  full; the composer resumes without reordering or dropping events.

### 1.4 Bounded-buffer and determinism rules

- Bounded lookahead and continuation queues with explicit limits:
  open stories/frames, deferred anchors/links/notes/floats, unresolved
  cross-references, and sink buffers. Exceeding a limit is a typed error
  (`LayoutLimitExceeded`), never unbounded memory growth.
- Batch (`layout(content, spec)`) and streaming (`StreamLayout` fed in any
  chunking of the same event sequence) must produce identical `PageEvent`
  sequences and identical bytes. Chunk boundaries inside a JSON line or in
  the middle of a UTF-8 code point must not change output.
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
| `f7c5e66da` (PRs #9/#35/#78) | Japanese page numbers (`JapaneseToNumbers`, `NumberConverter`) | `numerals`/page-number citation formatter with language-tagged numerals | Port tracked in arrolio-rs#190 |
| `1958ca013` (PRs #40/#42) | Rotated Japanese page numbers (`ResolvedPageNumber`/`UnresolvedPageNumber`, page-number citation) | PPS page-number runs with vertical/rotated orientation and deferred resolution | Port tracked in arrolio-rs#190; test `19feafc01` (`PDFVert.fo`, `PDFVertTestCase`) |
| `f64cff9c7` / `faaf0b905` (PR #99) | Missing glyph / `GlyphSubstitutionTable` fix (#98) | Font glyph substitution + missing-glyph fallback diagnostics (`ARO-RENDERER-001` family) | Port tracked in arrolio-rs#190 |
| fixtures | `vertical_writing.fo`, `PDFVert.fo`, `page-number_japanese_issue7.xml` | Committed fixture corpus + derived goldens (`arrolio-rs#190`, harness `arrolio-ruby#279`) | Pending |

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
| `axf` | `http://www.antennahouse.com/names/XSL/Extensions` (external Antenna House Formatter) | Priority vertical/CJK page-number, keep/break, columns, leaders, footnotes, PDF options; full matrix published under arrolio-rs#191 / docs#4 |

### 4.2 Mapping and diagnostics

- Extensions are parsed by the FO front end into typed model fields (layout
  controls) or output options (catalog/metadata/attachments), mapped through
  the same registry as core FO constructs; no flavor code in core.
- Recognized but unimplemented extension → explicit typed diagnostic with
  namespace, local name and source path. Unknown/unsupported extension →
  `ARO-FO-003` (vendor extension has no mapped construct) or the more specific
  AXF code added to the registry; never silently dropped.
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
