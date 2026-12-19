# 01 — Content model (input content)

The Content model is the semantic document: **what the text is**. It carries no
geometry, no fonts, no pages, no styles.

## Shape

```
Content
├─ meta          { id, title, lang, direction, … }
├─ body          Block[]
├─ annotations   Annotation[]          ← first class, anchored to content ranges
└─ resources     { assets, registry, … }

Block  = Section { id, level, title: Inline[], blocks: Block[] }
       | Para    { id, inlines: Inline[] }
       | List    { ordered?, items: ListItem[] }
       | Table   { rows: Row[], header_rows }
       | Figure  { content: Image|Drawing, caption: Inline[] }
       | Formula { mathml }
       | Note | Example | Definition | …

Inline = Text(string)
       | Span  { role, inlines }
       | Link  { target }
       | Xref  { target }
       | NoteRef { annotation_id }
       | Ruby  { base: Inline[], annotation: Inline[] }   ← sugar for a lane annotation
```

## Annotations are first-class anchored ranges

```
Annotation {
  id
  target   : Target                    # see Target union below
  kind     : Symbol                    # OPEN registry (CHAM: 21 kinds)
  params   : Map                       # CHAM key:value params
  headword : Inline[]?                 # CHAM [headword][explanation] two-bracket form
  payload  : Inline[] | String | ImageRef?
  layer    : LayerId?                  # annotation section / scholar layer
  order    : int                       # display order (kind displayOrder)
  contributor: Ref?                    # @contributor
}

Target = CharRange                       # {N}…{/N} marker range, zero-based on the
                                         #   marker-stripped merged block text
       | NodeRef(title | full)           # @title, @full
       | VerseRange                      # @verse:N:C-E, @position:N:C-E, @v:N
       | TextQuote(quote, verse_hint?)   # @[text], @N[text]  (resolved by index)

AnnotationLayer {                        # a `##` annotation section
  id, title, contributor?, role?,        # role: annotator | translator | editor
  dynasty?, era?, era_year?, iso?,
  nature?                                # annotation|commentary|translation|exegesis|notes
}
```

- **Overlapping and nested ranges** are allowed: annotations overlay the text,
  they are not a tree. Marker ids are file-scoped and unique; `@[text]` quotes
  resolve through a text index (ambiguity = warning).
- **Kinds are data, not code.** The registry is `cham-js AnnotationKindRegistry`
  (21 kinds): `pron`, `pinyin`, `bpmf`, `jyutping`, `fanqie`, `zhiyin`, `tone`,
  `meaning`, `person`, `place`, `event`, `date`, `allusion`, `commentary`,
  `translation`, `collation`, `variant`, `skqs-variant`, `see-also`, `speaker` —
  unknown kinds round-trip unchanged; new kinds need no engine edit.
- **Precedence** (CHAM three layers): global lexicon (default reading) →
  inline main → subordinate; different kinds coexist; same kind at the same
  position → the more specific source wins; inline `pron` overrides the lexicon.
  Explicit and lexicon-derived annotations are distinguished in the resolved view.
- **Layers** (multi-scholar commentary: 郭璞 / 吳任臣; 王弼 / 河上公) are a
  visibility set, not a separate document. They become OCG layers in output.
- **Text hierarchy is configurable** (per document / series / collection):
  `HierarchySchema` is an ordered list of levels — CHAM's 部·卷·篇·章·節·段·句
  is one schema; a journal's volume·issue·section·article·subsection is
  another; a book's part·chapter·section is another. `Section { level_name,
  index, label }` carries position; the schema (LayoutSpec, 02/14) supplies
  level labels, numbering, TOC display and page template.
- **Publication structures** (optional): `Publication → Volume → Issue →
  Section(taxonomy) → Article` — byline (authors, affiliations, ORCiD/ROR),
  abstract, keywords, DOI, page range, language, EN/FR pair (see 14).
- **Text blocks**: 0 blank lines = continuation (merge; offsets unaffected),
  1 = block boundary (verse line / paragraph), 2+ = structural break (stanza /
  section); `genre`: poetry | prose | mixed | drama.
- **Multi-part** pieces: `Part { number, group?, title?, source? }`.
- The same annotation primitive covers: footnote/endnote, han commentary, ruby
  (as `Ruby` sugar), collation, marks, cross-reference targets. Payload can be
  an image (`skqs-variant` glyph image).

## Adapters (content in)

| Source | Adapter |
|---|---|
| Metanorma presentation XML | IsoDoc → Content |
| CHAM (hanology) | CHAM document → Content (kinds → registry) |
| HTML / EPUB | tag mapping → Content |
| IDML | Story → Content (see 06) |

## Invariants

- Content is **presentation-free**: no font, size, coordinate, colour, page.
- Every node has a stable id; every annotation range is checked at compile time.
- Content is serializable and diffable (`content.json`).
- Layout intent belongs to LayoutSpec (02), never to Content.
