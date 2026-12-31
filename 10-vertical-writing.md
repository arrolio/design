# 10 — Vertical writing (first-class, not a CSS subset)

Vertical writing is a **writing mode of the layout model**, not a CSS trick.
LayoutSpec carries it; the PSM geometry uses it; the layout engine lays out in
it.

## Modes

| mode | inline axis | block axis | use |
|---|---|---|---|
| `lr_tb` | → | ↓ | Latin, default |
| `rl_tb` | ← | ↓ | Arabic / Hebrew |
| `tb_rl` | ↓ | ← | CJK vertical (縦書き) |
| `tb_lr` | ↓ | → | Mongolian vertical |

`writing-mode` / `text-orientation` (CSS) and `writing-mode` (FO) both compile
to the same LayoutSpec value.

## Typographic rules

- **UAX #50** text orientation: `mixed` (MVO: Han upright, Latin rotated) and
  `upright` (SVO).
- **OpenType vertical**: `vert` / `vrt2` glyph substitution; `vmtx` / `vhea` /
  `VORG` vertical metrics; vertical alternates.
- **tate-chu-yoko** (`text-combine-upright: all`), **ruby** (over/beside lane),
  **emphasis marks** (bokuto), **kinsoku shori** (禁則), hanging punctuation,
  **line-end punctuation compression** / mojikumi-like spacing.
- Punctuation placement: U+301D / U+301E / U+301F, U+309B; vertical page
  numbers (一, 二, …).
- Mixed bidi within vertical lines; rotated-Latin run grouping (idml TODO 142).

## Traditional Chinese specifics (audit 13)

- **Punctuation** (，、。；：？！「」『』（）〔〕《》〈〉【】…—·): vertical placement —
  `。、` upper-right of the em box; quotes rotated; line-start/line-end
  prohibition (kinsoku); hanging punctuation; **標點擠壓** (adjacent-mark and
  line-end compression).
- **專名號 / 書名號** — line marks beside the name (vertical: left; horizontal:
  under), straight or wavy; **著重號** (emphasis dots); **句讀** reading marks.
- **注音符號 (bopomofo) / 粵拼 / pinyin ruby** — vertical: right side of the
  column; tone marks; group ruby (`pinyin`, `bpmf`, `jyutping`, `pron` kinds).
- **Character grid (字格 / 行格)**: chars per line, line pitch, char pitch,
  line-end alignment → `CharacterGrid` in LayoutSpec and PSM.
- **Glyphs**: 異體字 IVS (U+E0100–E01EF), `locl` forms for `zh-Hant`,
  `skqs-variant` glyph images, CJK Ext B–H fallback fonts.
- **中西文間隔** (Han–Latin spacing), upright numerals via tate-chu-yoko,
  rotated Latin runs; classical page furniture: 版框, 界行, 魚尾/版心, 書眉, 牌記.
- **Language**: `/Lang zh-Hant`, Chinese numeral page numbers (一、二), 卷/頁
  pagination.
- **Reading direction**: vertical-rl column progression; 直排/橫排 never mixed
  (hanology site mirror principle) in preview.

## Model consequences

- The layout model is axis-agnostic: "inline" and "block" directions come from
  the writing mode; `Line`/`TextRun` carry `orientation` (upright/rotated) and
  `direction` (`ttb`).
- Regions and lanes are defined in logical terms, resolved per writing mode.
- Anchors and annotation lanes work the same way in both orientations.

## Existing implementations to match

- `idml` gem text engine: `vertical_layout.rb`, `vertical_text_layout.rb`,
  `cjk_layout.rb` (kinsoku, ruby, tate-chu-yoko).
- metanorma FOP fork: vertical writing patch (`writing-mode="tb-rl"`), Japanese
  page numbers; open issues fop#36, mn2pdf#306, metanorma-jis#267/#268.
- Antenna House: the quality bar (UAX #50 text-orientation, ruby, emphasis).

## Acceptance

- metanorma-jis vertical sample, CHAM vertical sample, and the idml-gem CJK
  fixtures render correctly (glyph orientation + column progression).
- Parity fixture vs the FOP-fork vertical output.


## SOTA 2027 — OpenType/CJK depth acceptance

`Typography::VerticalForms` applies `vrt2` before `vert`, `locl` language forms
(zh-Hant/ja/zh-Hans), IVS cluster preservation and language-aware upright
forms. Spacing handles Han-Latin quarter-em gaps; punctuation modules implement
normal/strict compression, squeezing, hanging and line-end compression; Ruby
handles group ruby, line-break splitting, pinyin and zhuyin/bopomofo tone
marks and horizontal/vertical beside placement; Emphasis provides dot/circle/
sesame marks, 句讀 reading marks and straight/wavy 專名號/書名號 side-lines;
VerticalBidi groups upright Han/Kana/Hangul versus rotated Latin/RTL runs.
`Typography::VerticalMetrics` models `vmtx`/`vhea`/`VORG`;
`Typography::PageNumbers` formats Chinese/Roman numerals and leaf-centre
furniture. Missing glyphs emit typed `ARO-RENDERER-001` diagnostics.
Tracked: arrolio/arrolio-ruby#260.
