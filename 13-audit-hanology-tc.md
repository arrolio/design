# 13 — Audit: Traditional Chinese texts and hanology (5 passes)

Scope: audit the design set (00–12) against the real CHAM corpus and the
hanology project (`~/src/hanology`: `cham-format` spec, `cham-js` model,
`library` content). Five passes; every defect has a severity and a fix.

Severity: **H** = blocks TC/hanology output, **M** = wrong or missing construct,
**L** = polish.

## Pass 1 — CHAM content-model conformance

| # | Finding | Sev | Fix |
|---|---|---|---|
| 1.1 | Content `target` is `Range \| AnchorRef`; CHAM has **8 target syntaxes**: `{N}` marker, `@title`, `@full`, `@verse:N:C-E`, `@position:N:C-E`, `@v:N`, `@[text]`, `@N[text]`; ranges overlap and nest; markers are file-scoped & unique; offsets are zero-based on the **marker-stripped merged** block text (punctuation counted, line breaks in continuation not counted) | H | Content `Target` union: `CharRange` (source offsets) · `NodeRef(title/full)` · `VerseRange` · `TextQuote(quote, verse_hint?)`; offsets defined on marker-stripped text; overlapping ranges allowed — annotations overlay, not tree |
| 1.2 | Annotation **sections** carry layer metadata: `@contributor`, `@role` (annotator\|translator\|editor), `@dynasty`, `@era`, `@era_year`, `@iso`, `@nature` (annotation\|commentary\|translation\|exegesis\|notes) — model has only `layer` | H | add `AnnotationLayer { id, title, contributor?, role?, dynasty?, era?, era_year?, iso?, nature? }`; section-level metadata |
| 1.3 | **Precedence / override rules** not modelled: 3-layer (global lexicon default reading → inline main → subordinate); different kinds coexist; same kind same position → more specific wins; inline `pron` overrides lexicon default; lexicon generates default-reading annotations | H | Content resolution pass: precedence table; explicit vs lexicon-derived annotations distinguished; `resolved` view |
| 1.4 | Kind registry incomplete: add `pinyin`, `bpmf`, `jyutping`, `fanqie` (`upper`, `lower`), `zhiyin`, `tone` (上聲/去聲/平聲/入聲/如字) → 21 kinds; `pron.type` ∈ hom/jyut/pinyin/bopomofo, `lang` ∈ yue/cmn | M | registry = `cham-js AnnotationKindRegistry` (21 kinds) as authority |
| 1.5 | Entry shape: CHAM value is `[explanation]` or `[headword][explanation]`; `params` are `key:value`; 2-bracket form not modelled | M | `Annotation { headword?, value }` |
| 1.6 | `skqs-variant` payload = `image` path + `unicode` codepoint; payload may be an image | M | payload union `Inline[] \| String \| ImageRef` |
| 1.7 | Cross-reference syntax: `#N`, `#N@B:O-E`, `work-id`, `work-id/path`, `ctext:ID`; `sourceRef` for allusion; resolvers + warnings | M | `Xref` target union + resolver; `see-also`/`allusion`/`speaker` map to it |
| 1.8 | **Text hierarchy**: 部 · 卷 · 篇 · 章 · 節 · 段 · 句; `book.hierarchy`, piece `hierarchy{level,index,label}` | M | `Section { level_name, index, label }` |
| 1.9 | **Text blocks**: 0 blank lines = continuation (merge; offsets unaffected), 1 = block boundary (verse/paragraph), 2+ = structural break (stanza/section); `genre` poetry\|prose\|mixed\|drama | M | block kinds `TextBlock`/`VerseLine`/`Stanza`; continuation merge; genre metadata |
| 1.10 | **Multi-part** pieces: `part`, `group`, `title`, `source`; parts ordered by number | L | `Part { number, group?, title?, source? }` |
| 1.11 | Frontmatter + registries: contributors {ref, role}, date{dynasty,…}, genre; authors/places/events/dynasties/eras/sources/works/lexicon | L | Content meta + `resources` registry; refs resolve + warn |
| 1.12 | Annotation **display order** (kind registry `displayOrder` 1–12: pron → phonetic → semantic → entity → literary → commentary → translation → textual criticism → cross-ref → speaker) | L | `order`/`display_order` on annotations |

## Pass 2 — Traditional Chinese typography

| # | Finding | Sev | Fix |
|---|---|---|---|
| 2.1 | Chinese punctuation repertoire + vertical placement: ，、。；：？！「」『』（）〔〕《》〈〉【】…—·; `。、` upper-right of the em box in vertical; quotes rotated; line-start/line-end prohibition | H | vertical doc: punctuation table + placement; kinsoku list |
| 2.2 | **專名號 / 書名號** line marks (straight/wavy line beside a name, left in vertical, under/above horizontal) — not modelled; so is **著重號** (emphasis dots) and 波浪線 | H | new `side-line` decoration/lane: `RunDecoration { kind: underline \| overline \| side-line \| emphasis-dot \| wavy, side, style }` |
| 2.3 | **句讀 marks** (old-style 句/讀, 圈點, 評點) | H | `marks` lane + glyph table |
| 2.4 | **注音符號 (bopomofo) ruby**, 粵拼 (jyutping), pinyin, 同音 (hom), 反切 (fanqie), 直音, 聲調; vertical: ruby on the right side; tone marks; group ruby | H | lane mapping for phonetic kinds; zhuyin vertical side; ruby grouping |
| 2.5 | **Character grid (字格 / 行格)**: chars per line, line pitch, char pitch, line-end alignment — absent from LayoutSpec and PSM | H | `CharacterGrid { char_pitch, line_pitch, chars_per_line, lines_per_page }` in LayoutSpec + PSM |
| 2.6 | CJK line breaking: break anywhere except kinsoku; Latin words unbreakable; punctuation avoid line start/end; hanging punctuation | M | engine breaking rules (UAX #14 + kinsoku) |
| 2.7 | **標點擠壓** (punctuation compression): adjacent marks, line-end compression | M | explicit compression rules |
| 2.8 | **中西文間隔** (Han–Latin spacing), tate-chu-yoko for numbers, Latin rotation in vertical | M | add to vertical doc |
| 2.9 | **異體字 / IVS** (U+E0100–E01EF), locale glyph forms (`zh-Hant`), `locl`, `skqs-variant` glyph images; CJK Ext B–H fallback fonts | M | shaping/variation section; font fallback policy |
| 2.10 | Classical page furniture (古籍版式): 版框 frame, 界行 column rules, 魚尾/版心, 書眉, 牌記 | M | constructs: frame, column rules, leaf-center furniture |
| 2.11 | `zh-Hant` language tagging, PDF `/Lang`, Chinese numeral page numbers (一、二), 卷/頁 pagination | L | lang field + page-number format registry |
| 2.12 | 直排/橫排 **mirror** (hanology site principle: all-vertical or all-horizontal, no mixing) | L | preview/site acceptance criterion |

## Pass 3 — Han annotation layout

| # | Finding | Sev | Fix |
|---|---|---|---|
| 3.1 | **Annotation markers `{N}`** are rendered as numbered markers (superscript horizontal; side/right marker in vertical) — not in any lane | H | `marker` lane: numbered glyph anchored to range start |
| 3.2 | 雙行小注 in vertical = two small sub-columns within one column width, after the lemma, splitting only with base | H | `inline-after` lane detail (2 sub-columns, vertical) |
| 3.3 | **Annotation entry presentation**: number + headword + pronunciation segments + definition (`AnnotationParsedEntry`) | M | annotation payload structure |
| 3.4 | Where annotation bodies print: page-bottom annotation stream, margin, inline — an `annotation` stream/region is not in the model | M | `annotation` stream (like footnote stream) + region binding |
| 3.5 | **Layers** per scholar (郭璞/吳任臣, 顏師古/宋咸/吳祕/司馬光/柳宗元, 王弼/河上公) → visibility sets | M | layer → OCG; toggle acceptance |
| 3.6 | Display ordering by kind (displayOrder) | L | lane ordering rule |
| 3.7 | Multi-scholar prefix markers (郭曰/任臣案) are content, not layout | L | note in adapter |

## Pass 4 — Engine / PSM / rendering adequacy

| # | Finding | Sev | Fix |
|---|---|---|---|
| 4.1 | PSM lacks `CharacterGrid` and `RunDecoration` (2.2, 2.5) | H | add to PSM |
| 4.2 | `PlacedAnnotation` needs `base_range`, continuation across pages, collision/stack policy | M | extend record |
| 4.3 | Anchors must record **source offsets over marker-stripped text** + content node id | M | `Anchor.source = (node, offset range)` |
| 4.4 | Shaping/font: `vert`/`vrt2`, `locl`, IVS, fallback chain, vertical metrics (vmtx/VORG) | M | text-engine requirements |
| 4.5 | Tagging for TC: `/Lang` (zh-Hant), ruby structure (Ruby/RB/RT), ActualText; vertical text reading order | M | structure model |
| 4.6 | CJK justification: inter-character spacing, compression; line-end alignment | M | justification rules |
| 4.7 | Search/copy: ToUnicode, vertical extraction order | L | ToUnicode requirement |
| 4.8 | Long classical texts (SKQS: 64 chapters, 2,685 annotations) — performance budget | L | perf gate with CHAM sample |

## Pass 5 — Program readiness

| # | Finding | Sev | Fix |
|---|---|---|---|
| 5.1 | No concrete **CHAM → Content adapter** task (cham-js JSON → Content) | H | roadmap item + adapter |
| 5.2 | No **hanology acceptance corpus/gate** (e.g. 靜夜思, 老子, 鹽鐵論 excerpt with layers) | H | golden corpus + gate in M3 |
| 5.3 | Registry resolution (authors/places/events/eras/lexicon) not in scope | M | resolution + warnings |
| 5.4 | Spec/registry authority not pinned: CHAM spec (cham-format) + cham-js `AnnotationKindRegistry` | M | pin in 01/09 |
| 5.5 | TOC from text hierarchy (部/卷/篇/章) not planned | M | TOC from Section hierarchy |
| 5.6 | Genre-specific layout (poetry lines/stanza spacing) | L | genre presets |
| 5.7 | Default-reading generation from lexicon | L | adapter step |

## Eikogram gaps → candidate issues (claricle/vectory)

Audit of `eikogram` (the VIM crate, claricle/vectory `crates/eikogram`): it
carries `DrawBody::{Shape, Path, Text(TextDraw), Image}` — a drawing-level text
run (`content: String`, `face`, `font_height`, anchor, rotation, …) and raster
references, but not what a PDF page needs:

1. glyph-level text run (per-glyph ids/advances/offsets, direction
   ltr/rtl/ttb, orientation upright/rotated) — or a PPS-level GlyphRun
2. font resource model (program ref, CID/widths, ToUnicode, subset)
3. marked content / structure-reference op (struct_id, tag, MCID)
4. annotation/link op (and placement)
5. layer/OCG op
6. run decorations (underline/overline/emphasis-dot/side-line 專名號/書名號)
7. character grid / vertical metrics hooks
8. IVS / variation selector support in text runs
9. deterministic text-run ids/anchors for source mapping
10. renderer gap: PPS lowering contract (PSM → PPS) tests

These are eikogram-side issues — the PPS (04) is the consuming contract.

## Amendment — configurable hierarchy (2026-12-19)

Audit 1.8 named the CHAM hierarchy levels; it is **one instance of a
configurable `HierarchySchema`** (per series / document / collection) — never a
hard-coded list. See 02 and 14. Also added: publication / article structures
(magazine / academic, OIML Bulletin) — see 14.

