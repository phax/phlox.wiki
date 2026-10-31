# Roadmap

This page tracks the planned evolution of `phlox`. Items are grouped by milestone; nothing here is committed-to until it lands.

A box is checked when the headline deliverable is in the repo (code shipped, or design ratified for design-only bullets). When a bullet covers both code and tests, partial progress is noted in an indented sub-bullet rather than ticking the box prematurely.

## 0.5.0 — First release

The first release contains all of the following. The work was done in steps, which are kept here as sub-sections.

### Foundations (EN 16931:2017)

- [x] `phlox-parent-pom` BOM with pinned `ph-commons`, `ph-ubl21`, `ph-cii-d16b`, `ph-oton-html`, `ph-pdf-layout`.
- [x] `phlox-api` with the full intermediate model (every BG/BT from [[Domain Model]]), the base `RenderContext`, and the `WatermarkSpec` / `PhloxProgramWatermark` types.
- [x] `phlox-api` resource bundles for English and German.
- [x] `phlox-testfiles` module seeded with the curated EN 16931:2017 examples for UBL and CII; folder layout per [[Maven Module Structure]].
- [x] `phlox-ubl` reader for UBL 2.1 Invoice + CreditNote with golden-file tests sourced from `phlox-testfiles`.
  - reader code shipped (`UblInvoiceReader`); the reference files of `HtmlMastersTest` and `PdfMastersTest` are the golden files: a change of the reader output shows up as a difference there.
- [x] `phlox-cii` reader for CII D16B with golden-file tests sourced from `phlox-testfiles`.
  - reader code shipped (`CiiInvoiceReader`); shape-coverage suite shipped (`CiiInvoiceReaderTest` — one test per corpus tier, asserts every file parses and carries the EN 16931 mandatory fields BT-1/2/5/27/44, BG-22, and at least one BG-25 line; 104 files green); the golden files are the reference files of `HtmlMastersTest` and `PdfMastersTest`, as for UBL.
- [x] `phlox-html` writer + `HtmlRenderContext` with golden-file tests in both languages. Watermarking implemented via embedded CSS (`position: fixed`, `@media print`) — see [[Watermarking]].
  - writer + CSS-based watermarking shipped (`HtmlInvoiceWriter`); golden-file tests in `en` / `de` by `HtmlMastersTest` (byte comparison, the HTML output is deterministic).
- [x] `phlox-pdf` writer + `PdfRenderContext` with visual-regression baseline in both languages. Watermarking implemented via a `ph-pdf-layout` page decorator drawing rotated `PLText`.
  - writer + PLText-decorator watermarking shipped (`PdfInvoiceWriter`); visual-regression baseline in `en` / `de` by `PdfMastersTest` (a text description of the layout plus an image comparison with pdfcompare, because the PDF bytes differ from run to run).
- [x] `phlox-cli` shaded fat JAR with `--watermark` / `--watermark-opacity` / `--watermark-rotation` flags.
  - CLI shipped (`PhloxCli`, with `--theme`, `--template`, `--logo`); the watermark flags are tested by `PhloxCliTest` (HTML text, PDF text, rotation and opacity).
- [x] CI: GitHub Actions workflow (`.github/workflows/maven.yml`) builds with Java 17, 21 and 25 and deploys the snapshot from the default branch.

### Polish & coverage

- [x] Test corpus expansion: pull example files from `en16931-cii2ubl/src/test/resources/external/cii/` and equivalent UBL sources.
  - CII side: 89 files imported into `phlox-testfiles/2017/cii/{xrechnung,issues}/`, exposed via `MockPhloxTestFiles.getCiiD16BXRechnung*Files()` / `getCiiD16BTechnicalFiles()` / `getCiiD16BIssueFiles()`; total CII corpus now 104 files. Provenance documented in `2017/cii/README.md`.
  - UBL side: 9 files imported from `en16931-ubl2cii/src/test/resources/external/ubl21/{inv,cn}/peppol/` under the `peppol-` prefix; exposed via the existing `getUbl21InvoiceFiles()` / `getUbl21CreditNoteFiles()` accessors. Provenance documented in `2017/ubl/README.md`.

### EN 16931:2026 support

- [x] `phlox-ubl` `fromUbl25()` factory — adds the UBL 2.5 binding alongside the UBL 2.1 binding (same module, one reader per edition — see [[Source Readers]]).
- [x] `UblInvoiceReader.autoDetect()` — determines the edition from BT-24 (`EEN16931Edition` of `en16931-basics`) and fails with a clear error when BT-24 is missing.
- [x] `phlox-cii` D25A reader (`CiiInvoiceReader.fromD25A()`, `autoDetect()`) — EN 16931:2026 uses CII D25A.
- [x] Superset intermediate model: BG-33 to BG-39 and BT-166 to BT-220 (see [[Domain Model]]).
- [x] 2026 test corpus in `phlox-testfiles` (`2026/ubl`: 22 files, `2026/cii`: 16 files), imported from `en16931-ubl2cii` / `en16931-cii2ubl`.
- [x] Labels (EN, DE) and code lists for the 2026 terms.
- [x] HTML and PDF writers and the default template render the 2026 terms; `phlox-cli --en-version`.
- [x] 2026 test corpus: the imported files stand in for the official EN 16931:2026 example files, which are not published yet (see Future).
- [x] German wording for BG-39, BT-215 to BT-220, BT-167-1/-2, BT-177-1 and BT-193-1: the German draft of EN 16931-1 does not contain them, so `phlox-labels_de.properties` has our own translation (all 309 keys are translated). Compare it with the official German text once that is published.
- [x] German names of code list values (invoice type, allowance and charge reasons, VAT categories, payment means): they come from `en16931-basics` and are translated (done in `en16931-basics` 1.0.3).

### Customizable templates

- [x] **New Maven module `phlox-template`** (see [[Maven Module Structure]]) — JMustache + commonmark-java + GFM extensions. `phlox-html`, `phlox-pdf` and `phlox-text` depend on it at compile scope.
- [x] [[Template Language]] and [[Template Processing]] written; a single `.ptpl` template renders HTML, PDF and plain text. Grammar: **JMustache** for placeholders/loops/conditionals, **commonmark-java** (+ GFM tables and strikethrough) for block structure.
- [x] `IPhloxTemplate` marker interface in `phlox-api`; `AbstractRenderContext.setTemplate(IPhloxTemplate)`. Without a template the writers use the default template.
- [x] Mustache adapter (`PhloxInvoiceMustacheContext`, `PhloxModelRegistry` in `phlox-template`): BT/BG path resolution, format modifiers (`amount`, `date`, `percent`, `code:<list>`, …), `{{label:…}}` lookup through `IPhloxLabelResolver`, synthesised booleans (`logo`, `references_present`, `line_extras_present`). Modifiers are separated by a plain `|`.
- [x] A language-independent default template `default.ptpl`; every literal string goes through `{{label:…}}`, so a new language only needs new `.properties` files.
- [x] CommonMark post-pass for `{{class:…}}` (before a block or a table row) / `{{pagebreak}}` sentinels and image URL resolution (`data:`, `attachment:logo`, `attachment:BG-24[i]`, `classpath:`).
- [x] `HtmlTemplateEmitter` and `PdfTemplateEmitter`. PDF inline styling uses `ph-pdf-layout-richtext`; `PdfRenderContext.putBlockStyle (name, PdfBlockStyle)` sets fill and text colour of `{{class:name}}` blocks and rows.
- [x] `phlox-cli --template default|classpath:<path>|<file>`.
- [x] Reference files (masters) for HTML and PDF, see [[Output Writers]]. The corpus smoke tests with content assertions stay.
- [x] PDF template limits documented in [[Output Writers]] (known limits of the `PdfInvoiceWriter`): images inside running text are skipped, SVG logos are not supported, a heading can end up alone at the bottom of a page, and the first words of a section can end up on one page and the rest on the next.

### Styling and sample coverage

- [x] `phlox-theme`: one JSON file for the colours, fonts, page layout and block styles of HTML and PDF, `--theme` in the CLI. See [[Themes]].
- [x] [[Styling]] page with a complete example in blue, tested by `BlueThemeTest` (HTML and PDF, API and CLI).
- [x] `AbstractPhloxAstVisitor`: one handler per node type of the template AST, so that every output format has to handle every node type.
- [x] Custom PDF fonts: `PdfFontFamily`, `PdfRenderContext.setFontFamily`, `pdf.fonts` in a theme (TTF and OTF, embedded). Without them the standard fonts draw every character outside Western European languages as `?`.
- [x] Synthetic sample invoices (`phlox-testfiles/.../synthetic`, generated by `tools/generate-synthetic.py`): 120 lines (pagination), Cyrillic and Greek, Japanese yen. Rendered to HTML and PDF by `HtmlSyntheticInvoiceTest` and `PdfSyntheticInvoiceTest`.
- [x] The phoss logo as the sample logo of the tests (`MockPhloxTestFiles.getLogo ()`), HTML and PDF.
- [x] Fixed: amounts in a currency that has no 2 decimals (JPY has 0, BHD has 3) were shown with 2 decimals.
- [x] Fixed: the HTML page declares UTF-8 (`<meta charset>`), so that a browser shows umlauts, Cyrillic and Greek correctly when it opens the file.
- [x] Decided: the PDF keeps the standard fonts as default. A Bulgarian or Greek invoice needs a custom font (`PdfFontFamily`, `pdf.fonts` in a theme, `--font` in the CLI).
- [x] Comparison against reference files: 20 invoices (both editions and syntaxes, credit notes, attachments, allowances, 120 lines, Cyrillic and Greek, yen) in EN and DE, plus one with a logo, with the default layout, for HTML and PDF. `HtmlMastersTest`, `PdfMastersTest`.
- [x] Decided: no reference files for the blue theme. It only demonstrates the styling and is covered by `BlueThemeTest`.
- [x] The German reference files contain the German names of the code lists of `en16931-basics`.

### Plain-text output

- [x] `phlox-text` — plain-text renderer (handy for accessibility and email previews). Consumes the same template AST as HTML/PDF; inline styling markers are stripped.
  - `TextInvoiceWriter`, `TextRenderContext` (line width) and `TextTemplateEmitter`: tables in aligned columns, paragraphs wrapped at 80 characters, groups and rows stacked, images as their alternative text, watermarks as the first and last line. See [[Output Writers]].
  - Reference files of 20 invoices in EN and DE plus one with a logo (`TextMastersTest`); `phlox-cli --format TEXT`.

## PDF/A and ZUGFeRD — 0.5.1

PDF/A, PDF/UA and ZUGFeRD / Factur-X output of `phlox-pdf`, see [[PDF/A and ZUGFeRD|PDF-A]]. Default output stays unchanged.

Generic PDF/A work is in `ph-pdf-layout`; `phlox` keeps only the invoice-specific parts.

- [x] `ph-pdf-layout`: configurable PDF/A part and conformance (today hard-coded `3` / `A`), `pdf:Keywords` in the XMP, configurable output intent, Print flag on link annotations, error for non-embedded standard 14 fonts, CMYK images in PDF/A mode. Enables PDF/A-2b and -3b.
  - Shipped in `ph-pdf-layout` 8.4.0 (`com.helger.pdflayout.pdfa`). Dropped as not needed: `pdf:Keywords` (veraPDF does not flag it), configurable output intent, CMYK conversion (`PLImage` always writes RGB).
- [x] `ph-pdf-layout`: tagged PDF — structure role per element with defaults per element type, marked content, structure tree, page headers / footers as artifacts. Prerequisite for level A.
- [x] `ph-pdf-layout`: generic page watermark drawn as an artifact (moved from `phlox-pdf`).
- [x] `ph-pdf-layout`: associated files with `AFRelationship` and a helper for XMP extension schemas.
- [x] `phlox-pdf`: PDF/A level and creation date on `PdfRenderContext`; heading levels and alternative texts from `PdfTemplateEmitter`; watermark through `ph-pdf-layout`.
  - PDF/A level (2b, 2u, 3a, 3b, 3u) and creation date; standard fonts rejected; code and bullets use the custom font family; heading levels, alternative texts and roles of groups, rows and quotes; the user watermark is a `PLTextWatermark`.
- [x] `phlox-pdf`: embed the source XML (UBL or CII) with `AFRelationship` `Source` (opt-in, PDF/A-3 only).
- [x] `phlox-pdf`: ZUGFeRD / Factur-X for CII D16B — `factur-x.xml`, Factur-X XMP values, conformance level from BT-24 (opt-in).
- [x] `phlox-cli`: options for PDF/A, embedding and ZUGFeRD.
- [x] PDF/UA-1: `PageLayoutPDF.setCreatePdfUA` in `ph-pdf-layout` (PDF/UA identification in the XMP metadata, also combined with PDF/A); `PdfRenderContext.setPdfUA` and `--pdfua` in `phlox`. veraPDF reports no failure.
- [x] `phlox-pdf`: embed the attached documents (BG-24) with `AFRelationship` `Supplement` (`--embed-attachments`).
- [x] Tests: veraPDF in `ph-pdf-layout` per feature, and in `phlox-pdf` over the master invoices in EN and DE; extraction tests for the embedded XML; Factur-X XMP tests.
  - `ph-pdf-layout`: `PageLayoutPDFPdfATest`; `phlox-pdf`: `PdfInvoiceWriterPdfATest` (veraPDF and kaltblut, UBL, CII, XRechnung), `EFacturXConformanceLevelTest`; `phlox-cli`: `PhloxCliTest`. All master invoices pass as PDF/A-3a; the tagged output passes PDF/UA-1 apart from the PDF/UA identification.
- [x] Documentation: `ph-pdf-layout` README; [[Output Writers]], [[Configuration Properties]], [[PDF/A and ZUGFeRD|PDF-A]].

## Future / unscheduled

- [ ] Replace the imported 2026 corpus by the official EN 16931:2026 example files once they are published.
- [ ] `phlox-markdown` — GitHub-flavored Markdown renderer (Markdown tables for the line and VAT-breakdown sections); `commonmark-java` already contains a Markdown renderer for the standard nodes, tables and strikethrough. Maybe later.
- [ ] `phlox-asciidoc` — AsciiDoc renderer (`|===` tables) for Asciidoctor pipelines. Maybe later.
- [ ] Validation hook: optional integration with `phive-rules-en16931` so renderers can surface BR-* failures inline (off by default; opt-in via `RenderContext`).
- [ ] Side-by-side bilingual rendering (one column EN, one DE) for cross-border audits.
- [ ] EN 16931 extension support: render Peppol BIS Billing 3.0 extension fields when present in the source.
- [ ] Optional embedded XSLT-FO comparison renderer for sanity-checking the PDF layout against the EU "Common View" stylesheet.
- [ ] Additional language packs beyond `de`, `en`, `es`, `fr` and `nl` (e.g. `it`) — each new language is one `phlox-labels_<lang>.properties` file in `phlox-api`; the names of the code list values come from `en16931-basics` and `ph-codelists-unit`.
- [ ] `phlox-docx` (stretch goal) — Word-document renderer for users who need to edit the output. Consumes the same template AST.

## What is intentionally **not** on the roadmap

- Writing/generating invoices. `phlox` only reads.
- Validation of business rules — that's `phorm` and `phive-rules-en16931`.
- Conversion between syntaxes — that's `en16931-cii2ubl` or `en16931-ubl2cii`.
- Web UI / hosted service.
