# 14 — Magazine and academic article layouts (OIML Bulletin)

Reference corpus: `~/src/oimlsmart/bulletin-data` — the OIML Bulletin
(ISSN 0473-2812), quarterly, ~230 issues 1960→present, PDFs + GLM-OCR text
(`ocr.md`); `~/src/oimlsmart/bulletin` — the digitalization platform (issue
taxonomy, article metadata, EN/FR pairing, issue building).

## Publication model (Content extension)

```
Publication (series) { title, issn, languages[], hierarchy: HierarchySchema }
  └─ Volume → Issue { pubid, date, number, cover, masthead, toc, page_range,
                      sections: [ Section { kind, title, articles: [Article] } ] }
       Article { id, kind (article | editorial | column | news | interview |
                          report | booknotice | errata | …),
                 lang, title, subtitle, kicker,
                 byline { authors[ name, affiliation, orcid, ror ] },
                 abstract, keywords, doi, page_range, license,
                 body: Block[], references }
```

- The content-type taxonomy is **configurable** — `article`, `introduction/
  foreword`, `column`, `news & events`, `interview`, `meeting/committee
  report`, `booknotice/announcements`, `errata`; new types are config, not code.
- EN/FR pairs: one article per language; paired by the issue builder.
- Page ranges are continuous across an issue (`page_range`).

## Configurable text hierarchy (every document)

`HierarchySchema` is data, attached at series → document → collection level:

```
HierarchySchema { levels: [ { name, label?, numbering?, prefix?, suffix?,
                              toc?, page_template?, style? } ] }
```

- CHAM: 部 · 卷 · 篇 · 章 · 節 · 段 · 句 (`book.yaml` hierarchy, piece
  `hierarchy{level,index,label}`).
- Journal: volume · issue · section · article · subsection.
- Book: part · chapter · section.

Every `Section` carries `level_name`, `index`, `label`; numbering, TOC and page
templates read the schema. **Never hard-code a level list.**

## Magazine / academic page constructs

- **Multi-column body** (2–3 columns; column rules; column span for title and
  abstract; balanced end columns; column breaks; per-column widow/orphan).
- **Article open**: kicker/eyebrow, display title, subtitle/standfirst, byline
  with affiliation superscripts, abstract, keywords, DOI/citation line, drop cap.
- **Byline / affiliation block** — author–affiliation links; first-page footnote.
- **Pull quotes**, **sidebars / callout boxes**, **boxes**; figure/table span
  across columns.
- **Footnotes** at column bottom; **endnotes / references**; bibliography style.
- **Running heads / folios**: verso/recto variants; section title; issue line;
  page number; continuous issue page ranges; TOC dot leaders via target-counter.
- **Issue furniture**: cover (full-bleed, masthead, cover lines), masthead page,
  TOC page (section groups, page numbers), section dividers.
- **Page templates per content type** — template selected by article kind /
  section.
- **Bilingual**: per-article `lang`; EN/FR pairing.
- **Errata / reprints** as linked content.

## Model consequences

- **PSM**: `PageLabel` / issue page ranges; article-boundary anchors; column
  boxes; running-head keys (`string-set` from section titles); page template by
  section.
- **LayoutSpec**: `hierarchy`, `publication` templates; `ColumnSpec` (count,
  gap, rule, span, balance); float specs for pull quotes/sidebars; TOC spec.
- **Content**: publication structure (above); per-article `lang`; byline /
  affiliation; abstract / keywords / DOI.

## Acceptance

- Rebuild one modern OIML Bulletin issue (e.g. 2024/01) from article data →
  HTML/PDF: TOC, masthead, cover, 2-column articles, pull quotes, footnotes.
- One academic article sample (title, Abstract, `#`-numbered sections,
  references).
- EN/FR pair + running-head / page-range checks.
- CHAM sample with a custom hierarchy schema (部·卷·篇·章) to prove
  configurability.
