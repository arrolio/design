# 09 — Han annotation lanes (CHAM, ruby, 雙行小注, 眉批, 評點)

Han-style annotations are **layouts**, not CSS decorations. They are modelled
generically as **lanes**: a placement track around an anchor's base span.

## The annotation primitive

```
Annotation { target: range, kind, payload, layer }        # Content (01)
PlacedAnnotation { annotation, kind, layer, anchor, lane, rect }   # PSM (03)
```

- `kind` from an **open registry** (the 21 CHAM kinds): `pron`, `pinyin`, `bpmf`,
  `jyutping`, `fanqie`, `zhiyin`, `tone`, `meaning`, `person`, `place`, `event`,
  `date`, `allusion`, `commentary`, `translation`, `collation`, `variant`,
  `skqs-variant`, `see-also`, `speaker`; display order per the kind registry
  (pron → phonetic → semantic → entity → literary → commentary → translation →
  textual criticism → cross-ref → speaker).
- `layer` = visibility set (multi-scholar commentary: 郭璞 / 吳任臣; 王弼 /
  河上公) → PDF OCG layer.
- Lane geometry is a LayoutSpec **LaneSpec** (kind → lane, ratio, gap,
  orientation, collision, allow-break).

## The lane vocabulary

| Construct | Lane | Behaviour |
|---|---|---|
| ruby / furigana / 注音 / pinyin | `over` (vertical: beside) | 0.5em, centered on base, group ruby, breaks with base |
| 雙行小注 / 夾注 (interlinear note) | `inline-after` | small block, 2 sub-columns, wraps with the stream, splits only with its base |
| 眉批 / 旁批 (marginalia) | `margin` | page margin lane, leader/anchor, collision-stacked, stays on the anchor's page |
| 圈點 / 評點 marks | `marks` | per-glyph side marks (dots/circles) in the glyph lane |
| 校勘 collation | `interlinear` | aligned variant lane under the column |
| commentary layers | layer | visibility set → OCG |
| footnotes / endnotes | footnote stream | standard secondary stream |
| annotation markers `{N}` | `marker` | numbered marker at range start; superscript horizontal, right-side vertical |
| 專名號 / 書名號 | `side-line` | line along the name: vertical left, horizontal under; straight (專名) or wavy (書名) |
| 著重號 (emphasis dots) | `marks` | dot beside each glyph (text-emphasis) |
| 句讀 (句/讀 marks) | `marks` | old-style reading marks |
| annotation body stream | `annotation` stream | page-bottom/margin stream, like footnote |

### Han kinds → lane

| Kind family | Kinds | Lane |
|---|---|---|
| pronunciation | `pron`, `pinyin`, `bpmf`, `jyutping`, `fanqie`, `zhiyin`, `tone` | `over` (vertical: right side) |
| semantic | `meaning`, `commentary`, `translation`, `allusion` | `annotation` stream / `inline-after` |
| entity | `person`, `place`, `event`, `date` | `annotation` stream (xref link) |
| textual criticism | `collation`, `variant`, `skqs-variant` | `interlinear` / `margin` |
| cross-reference | `see-also` | anchor/link only |
| speaker | `speaker` | `inline-after` / `marker` |

- The `{N}` marker is a **layout object** (lane `marker`): the annotation number
  is drawn at the range start — superscript in horizontal, side/right in vertical.
- Annotation body shape: `number · headword · pron segments (per lang) · definition`.
- Annotation bodies can flow to an `annotation` stream (page bottom/margin), like
  the footnote stream.

- Lanes exist in both writing modes (horizontal and vertical — 10).
- Anchors are content ranges → PSM `Anchor` (box/line/glyph range), so an
  annotation travels across page breaks with its anchor.
- Ruby is also sugar in Content (`Ruby { base, annotation }`), compiling to an
  `over` lane.

## What this beats

- **CSS / browser**: no 雙行小注, no collision-managed 眉批, no per-character
  marks lane; constructing them needs hacky floats/inline-blocks that break on
  reflow and cannot split with the base. CSS has ruby/emphasis but not the rest.
- **FOP**: XSL-FO 1.1 has no lanes; metanorma's ruby is an FO hack
  (`fo:inline-container`, `space-before: -1.4em`, `java:…Util.getStringWidthByFontSize`).
- **AH**: proprietary vertical formatter; no generic annotation-lane model.

## Acceptance

- Every CHAM kind is expressible as a LaneSpec entry (data), no engine edit.
- metanorma-jis vertical ruby and the CHAM commentary samples render correctly
  in both orientations; the layout.json shows lane geometry.


## SOTA 2027 — CHAM JSON adapter and corpus

`Frontend::Cham.parse_json` / `compile_json` adapt `arrolio.content` JSON into
Content::Document with the complete target union (`char_range`, `marker`,
`node_ref` title/full, `verse_range`, `text_quote`), inline marker stripping
with duplicate/unmatched diagnostics, hierarchy (部·卷·篇·章·節·段·句),
scholar annotation layers with contributor validation, multi-part documents,
inline spans/links/xrefs/note_ref/ruby sugar, lists, tables, figures, formulas,
notes, examples and definitions. Typed `ARO-CONTENT-*` diagnostics cover
malformed input, unresolved/out-of-range targets, ambiguous quotes, missing
resources and empty bodies. Text syntax also accepts `@[text]` and `@N[text]`
quote targets. Hanology corpus fixtures (靜夜思, 老子·第一章, 鹽鐵論·本議)
validate against schemas and pass horizontal/vertical PSM + OCG rendering
with performance and determinism budgets.
Tracked: arrolio/arrolio-ruby#261.
