# 05 — Output artifacts

Everything that leaves the stack is an explicit artifact; nothing is implicit
in a renderer.

## PDF 2.0 (primary)

Written by `claricle-pdf` from the PPS + PSM:

- **Tagged PDF 2.0**: `StructTreeRoot` with the PDF 2.0 standard structure
  namespace `http://iso.org/pdf2/ssn` (Document, Sect, Hn, P, L/LI, Table,
  Figure, Caption, Formula, FENote, …), MathML namespace, ActualText/Alt,
  `/Artifact` marked content, MCIDs from PSM anchors.
- **Conformance**: PDF/A-4 (`4`, `4f`, `4e`), PDF/UA-2 (`ua2`), WTPDF 1.0
  (`wt1r`, `wt1a`) — veraPDF 1.30.4 gates in CI.
- **PDF 1.7 option**: PDF/A-3 + PDF/UA-1 fallback (ISO internal tooling is
  1.7-only; Peter Wyatt's requirement is an *option*).
- **Layers**: annotation layers → OCG (`/OCProperties`) toggles.
- **Annotations / links**: from PSM anchors and placed annotations.
- **Outline / TOC**, metadata/XMP, OutputIntent ICC, page labels.

## Other artifacts

| Artifact | Produced from | Use |
|---|---|---|
| `layout.json` | PSM serialized (schema-versioned) | golden/diff harness, debug, tests |
| SVG page | PPS → SVG writer | preview, visual diff |
| `diagnostics.json` | PSM.Diagnostics | loss ledger, parity reports |
| `content.json` | Content model | read-back / diff |
| PS | PPS → PS writer (future) | print projection |
| outline / index / links | PSM.structure + anchors | navigation, extraction |

## Determinism gates

- Same Content + LayoutSpec → byte-identical PDF and identical `layout.json`.
- `layout.json` is the golden format for the layout test suite.
- Every diagnostic has a stable code; no silent loss.


## SOTA 2027 — provenance / content credentials

Rendered PDFs can carry an opt-in deterministic C2PA-style content credential
manifest (`arrolio-provenance.json`, associated file `/AF` relationship
`/Data`). The manifest carries generator/issuer, explicit timestamp, actions,
assertions (`c2pa.actions`, `c2pa.hash.data`, `arrolio.ingredients` with
SHA-256 of Content, LayoutSpec and PSM), claims, manifest id and an OpenSSL
signature (RSA PKCS#1 deterministic, EC ES256, EdDSA). Verification API:
`Arrolio::Provenance.verify` / `verify!` / `extract_manifest`; CLI:
`arrolio-provenance verify|extract`. Missing/malformed manifests raise typed
`ProvenanceError`; signature or PDF asset hash mismatches yield an invalid
result. Provenance works with PDF/UA-2, WTPDF and PDF/A-4f claims.
Tracked: arrolio/arrolio-ruby#263.
