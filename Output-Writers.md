# Output Writers

A **writer** consumes a `PhloxInvoice` plus an output-typed `AbstractRenderContext` subclass and produces an output artifact. The template (`phlox-template`) resolves the labels and formats the values; the emitter of the writer turns the result into the medium.

## SPI

```java
package com.helger.phlox.api.write;

public interface IInvoiceWriter <CTX extends AbstractRenderContext <CTX>>
{
  void writeTo (@NonNull PhloxInvoice aInvoice, @NonNull CTX aCtx, @NonNull @WillClose OutputStream aOut) throws Exception;
}
```

Each writer binds its own `CTX` type so the compiler rejects accidental mixups (e.g. passing a `PdfRenderContext` to the HTML writer). The stream is closed by the writer, and text formats are UTF-8 encoded. Concrete writers add convenience methods on top.

The base `AbstractRenderContext` lives in `phlox-api` and carries only the syntax-neutral knobs (locale, label resolver, logo, format options, annotate-IDs, user watermark, and an optional `IPhloxTemplate` for layout customisation — see [[Template Language]]). Output-specific extras live on subclasses defined alongside the writer: `HtmlRenderContext` in `phlox-html`, `PdfRenderContext` in `phlox-pdf`, `TextRenderContext` in `phlox-text`. See [[Configuration Properties]] for the full setter inventory.

## Layout

All writers render through the same template, so the HTML, PDF and plain-text renderings of an invoice show the same content in the same order. Without `AbstractRenderContext.setTemplate (...)` the writers use the default template, `PhloxTemplate.getDefault ()`. A caller who needs a different structure supplies a `.ptpl` and the writers walk that instead - see [[Template Language]].

The default template is laid out as follows:

- **Header:** document kind, number and a table with the dates, currency and type, next to the optional logo, closed by a rule in the accent colour.
- **Parties:** seller and buyer side by side; delivery, payee and tax representative below.
- **References, notes and period**, then the **invoice lines** with the line-level allowances and charges in tables of their own.
- **Document-level allowances and charges**, then the **VAT breakdown** next to the **totals** with the highlighted amount due.
- **Payment** and **payment terms**, **supporting documents** and a footer with the specification and process identifiers.

Amounts and percentages are always in right-aligned columns, and the number never separates from its currency or percent sign. The look is defined in the stylesheet `phlox-default.tcss` (HTML) and in the block styles of `PdfRenderContext` (PDF).

## Concrete writers

### `HtmlInvoiceWriter` (module `phlox-html`)

`implements IInvoiceWriter <HtmlRenderContext>`. Produces a complete HTML5 document.

```java
final HtmlRenderContext aCtx = new HtmlRenderContext ().setLocale (Locale.GERMAN);
final String sHTML = new HtmlInvoiceWriter ().writeAsString (aInvoice, aCtx);
// or, UTF-8 encoded
new HtmlInvoiceWriter ().writeTo (aInvoice, aCtx, aOutputStream);
// or the tree, without serialising it
final HCHtml aHtml = new HtmlInvoiceWriter ().writeAsHcHtml (aInvoice, aCtx);
```

Built on `ph-oton-html`:

- Root element: `com.helger.html.hc.html.root.HCHtml` with `HCHead` (CSS) + `HCBody` (layout). `lang` is the language of the render context.
- Sections built from `HCDiv`, `HCTable`, `HCP` (from `ph-oton-html` subpackages).
- CSS: a single embedded stylesheet (`<style>` in `<head>`) with class names prefixed by `HtmlRenderContext.getCssClassPrefix ()` (default `phlox-`). Inline styles only where strictly needed. Driven by `setEmbeddedStylesheet(...)` / `setCustomStylesheet(...)` on the context: the first drops only the default stylesheet.
- Rendering: `HCRenderer.getAsHTMLString(...)` for a `String`; `writeTo` writes this string as UTF-8.

**Why HC and not raw strings:** safety (auto-escapes), reuse. The same approach the Helger stack already uses.

### `PdfInvoiceWriter` (module `phlox-pdf`)

`implements IInvoiceWriter <PdfRenderContext>`. Produces a PDF.

```java
final PdfRenderContext aCtx = new PdfRenderContext ().setLocale (Locale.GERMAN);
new PdfInvoiceWriter ().writeTo (aInvoice, aCtx, aOutputStream);
// or
new PdfInvoiceWriter ().writeTo (aInvoice, aCtx, aOutputFile);
```

Built on `ph-pdf-layout`:

- Top-level: `com.helger.pdflayout.PageLayoutPDF` containing one `com.helger.pdflayout.base.PLPageSet`. Page size and margins come from `PdfRenderContext.setPageSize(...)` / `.setMargins(...)` (default A4 portrait, 20 mm margins).
- Layout primitives: `PLVBox`, `PLHBox` for the section grid, `PLTable` for tabular data (invoice lines, VAT breakdown), `PLRichText` from `ph-pdf-layout-richtext` for text.
- Fonts: `com.helger.pdflayout.spec.FontSpec` instances on `PdfRenderContext` (`setBodyFont`, `setHeaderFont`, `setTableHeaderFont`). Defaults: Helvetica 10pt body, Helvetica-Bold 8pt section headings, Helvetica-Bold 7.5pt table headers. The font family (`setFontFamily`, or `pdf.fonts` in a theme) replaces Helvetica by embedded fonts; this is needed for text that is not Western European, see [[Styling]].
- Rendering: `PageLayoutPDF.renderTo(outputStream)` or `.renderTo(file)`.

**Page header and footer:** the `{{header}}` and `{{footer}}` of the template are the page header and footer of the page set, with the page number and the number of pages; the attribution of the program goes below the footer. By default the header starts on the second page. `setShowPageHeader`, `setShowPageFooter`, `setShowPageHeaderOnFirstPage` and `setShowPageFooterOnFirstPage` change that.

**Page break policy:** `ph-pdf-layout` breaks the pages itself. The writer adds a `PLPageBreak` only for a `{{pagebreak}}` of the template. On top of that:

- A table row is not cut in two, and the header row of a table repeats on every page.
- A `{{row:}}` (the columns side by side) and a heading are kept on one page.
- A `{{group:}}` whose block style has `keepTogether` (the default `pay` style) moves to the next page instead of being split.
- All of these are split after all if they are higher than a page (more exactly: than 90 % of the content height), so that one very long value cannot make the whole PDF fail.
- A `{{pagebreak}}` at the start or at the end of the document is removed in all formats, so a page break in a loop leaves no empty page.
- `{{pagebreak}}` works at the top level of the template and in groups, also nested ones; the groups around it are split, each part with the style of its group. In any other place (a row or anything in it, a list, a block quote) `ph-pdf-layout` cannot break the page, so it is ignored with a warning.

**Known limits:**

| Limit | Effect | Workaround |
|---|---|---|
| Images inside running text | An image that shares its paragraph with text is skipped; only an image that stands alone in its paragraph is drawn. | Put the image in a paragraph of its own. |
| Image formats | Only raster images that `javax.imageio` reads (PNG, JPEG, GIF, BMP) are drawn. An SVG logo (or any other format) is skipped with a warning in the log. | Convert the logo to PNG. |
| Image size | A damaged image and one of more than 25 million pixels are skipped with a warning in the log. The size is checked before the pixels are decoded. | Scale the image down. |
| Heading at the bottom of a page | A heading is not kept with the block that follows it, so it can end up alone at the bottom of a page. | `{{pagebreak}}` before the heading, or a `{{group:}}` with `keepTogether` around the heading and its block. |
| Text split across pages | A paragraph can be split between two pages, so the first words of a section can end up on one page and the rest on the next. | Same as for headings. |

The HTML writer has none of these limits: the browser lays out the page, and an `<img>` takes any format the browser shows.

**PDF/A and ZUGFeRD:** `PdfRenderContext.setPdfALevel (...)` creates PDF/A-2b, -2u, -3a (tagged PDF), -3b or -3u; `setEmbeddedSource (...)` embeds the source XML or creates a ZUGFeRD / Factur-X hybrid invoice. PDF/A needs an embedded font family. See [[PDF/A and ZUGFeRD|PDF-A]].

```java
final PdfRenderContext aCtx = new PdfRenderContext ().setFontFamily (PdfFontFamily.of (EFontResourceRoboto.ROBOTO_NORMAL,
                                                                                        EFontResourceRoboto.ROBOTO_BOLD,
                                                                                        EFontResourceRoboto.ROBOTO_NORMAL_ITALIC,
                                                                                        EFontResourceRoboto.ROBOTO_BOLD_ITALIC))
                                                     .setPdfALevel (EPdfALevel.PDF_A_3B)
                                                     .setEmbeddedSource (PdfEmbeddedSource.ofFacturX (aCiiBytes));
new PdfInvoiceWriter ().writeTo (aInvoice, aCtx, aOutputStream);
```

### `TextInvoiceWriter` (module `phlox-text`)

`implements IInvoiceWriter <TextRenderContext>`. Produces plain text, e.g. for accessibility or the preview of an email.

```java
final TextRenderContext aCtx = new TextRenderContext ().setLocale (Locale.GERMAN).setLineWidth (72);
final String sText = new TextInvoiceWriter ().writeAsString (aInvoice, aCtx);
// or, UTF-8 encoded
new TextInvoiceWriter ().writeTo (aInvoice, aCtx, aOutputStream);
```

It renders the same template as HTML and PDF; `TextTemplateEmitter` turns the template into text:

| Template element | Plain text |
|---|---|
| Strong, emphasis, strikethrough, inline code | The text only, without markers |
| Heading level 1 / 2 | The text, underlined with `=` / `-` |
| Heading level 3 and below | The text |
| Paragraph | Wrapped at `TextRenderContext.getLineWidth ()` (default 80, 0 = no wrapping); a line break in the template is a line break in the output |
| GFM table | Aligned columns, two spaces apart, aligned as in the template (`---:` right); a dashed line under the header; a header row without text (key-value tables) is left out; `<br>` in a cell starts a new line in the cell. Tables are never wrapped |
| Bullet / ordered list | `- ` / `1. ` in front of each item; the following lines are indented |
| Block quote | Indented by two spaces |
| Link | The text, followed by the destination in brackets unless the text already shows it (`mailto:` is left out) |
| Image | The alternative text in brackets, e.g. `[Logo]`; an attachment that is not set (no logo) is left out |
| `{{group:}}`, `{{row:}}` | Stacked: plain text has no columns |
| `---`, `{{pagebreak}}` | A line of `-` as wide as the line width |
| `{{class:name}}` | No effect |

Blocks are separated by one empty line, the line separator is `\n`, and the text ends with a line separator. The user watermark is the first line (`*** DRAFT ***`), the program watermark the last line.

A theme applies only its `common` part (`TextRenderContext.applyTheme`); colours, fonts and the `html` and `pdf` parts have no meaning in plain text.

In the CLI: `--format TEXT`, written to stdout when `--out` is omitted.

## Locale-aware formatting

The values of a template are formatted by the `PhloxFormat` helpers in `phlox-api` (called from `PhloxInvoiceMustacheContext` in `phlox-template`), so all writers get the same text:

| Value type | Helper | Behaviour |
|------------|--------|-----------|
| `BigDecimal` amount | `PhloxFormat.amount (val, currency, locale, options)` | Group separators, fraction digits from currency unless `PhloxFormatOptions` overrides them; currency symbol position from locale (e.g. `1.234,56 €` for `de-DE`, `€ 1,234.56` for `en-US`). The spaces are non-breaking. |
| `BigDecimal` percentage | `PhloxFormat.percent (val, locale, options)` | Two decimals unless `PhloxFormatOptions` overrides them, percent sign from locale (`19.00%`, `19,00 %`). |
| `LocalDate` | `PhloxFormat.date (val, locale, options)` | `PDTFormatter.getFormatterDate (style, locale, EDTFormatterMode.PRINT)`; the style comes from `PhloxFormatOptions` (default `FormatStyle.MEDIUM`). |
| Code-list value | `AbstractRenderContext.codeLabel (listName, code)` | Asks `IPhloxLabelResolver.getCodeLabel`; falls back to the code itself. |

Models contain raw values; the locale only enters at render time.

## Label lookup

All writers fetch human-readable text from a `IPhloxLabelResolver` whose default implementation reads a Java `ResourceBundle`. Keys are EN 16931 IDs (`BT-1`, `BG-4`, etc.) plus a small set of compound keys for sub-section titles. See [[Localization]] for the full list and the resource-bundle layout.

`AbstractRenderContext.m_bAnnotateBtIDs` (default `false`) appends the BT/BG identifier to every label of a BT or BG for debugging. This happens when the labels are baked into the template, so the localised template is cached separately for the two settings:

```
Invoice number  →  Invoice number [BT-1]
Rechnungsnummer →  Rechnungsnummer [BT-1]
```

## Watermarks

All writers honour `AbstractRenderContext.setUserWatermark(...)` and the static `PhloxProgramWatermark`. In HTML this is implemented via CSS (`position: fixed`, `@media print`, inline styles from the `WatermarkSpec`); in PDF the user watermark is a `PLTextWatermark` of `ph-pdf-layout` drawn behind the content of every page, and the program watermark is the page footer. In plain text the user watermark is the first line and the program watermark the last line. Full design in [[Watermarking]].

## Size of the input

phlox sets no limit on the size of an invoice. The time and the memory of a render grow with it, and the PDF writer is the most expensive one: a note of 1 MB takes several seconds. If your application renders invoices from untrusted sources, cap the size of the XML before you read it. The readers and the writers say so in their Javadoc.

## Plain text and terminals

The output of the plain-text writer may go to a terminal, so all control characters except line feed and tab (C0, DEL, C1) and the bidirectional controls U+202A to U+202E and U+2066 to U+2069 are removed from every text. The marks U+200E and U+200F stay.

## What writers do **not** do

- They don't fetch external resources (logos, attachments). The caller passes binary content in `AbstractRenderContext` or in BG-24 attachments embedded in the model.
- They don't recompute totals. They render BT-106 through BT-115 verbatim. Discrepancies between displayed numbers reflect discrepancies in the source.
- They don't honour `xml:lang` from the source. The output language is dictated by `AbstractRenderContext.m_aLocale`, not by the invoice payload.

## Testing strategy

What exists today: for HTML and PDF a corpus smoke test (parse every example file, render it in EN and DE, assert a non-empty result with the right invoice number, and write the output to `generated/`), content assertions for the 2026 terms, and the same for the template path. For plain text, `TextTemplateEmitterTest` renders every example file in EN and DE and checks each template element on its own. The PDF template tests also read the PDF back with PDFBox (text, page count, fonts, stroke operators).

**Reference files (masters).** `HtmlMastersTest`, `PdfMastersTest` and `TextMastersTest` render the invoices of `MockPhloxTestFiles.getMasterFiles ()` (23 invoices) in English and German, plus one invoice with a logo, and compare the result with the files in `src/test/resources/masters` of the module. A difference fails the test and names the file.

- **HTML:** the reference file is the HTML itself. The version of phlox is replaced by `@VERSION@`, so a release does not change the files.
- **Plain text:** the reference file is the text itself (`.txt`), handled like HTML.
- **PDF:** two reference files per case. The text file describes the layout, not the PDF bytes (which contain the creation date): the number and size of the pages, one `T` line for every piece of text (page, position, size, font, text) and one `G` line for every drawing operator (lines, boxes, colours, images). It is readable in a diff and says *what* changed. The PDF file is compared with [pdfcompare](https://github.com/red6/pdfcompare) (the pages are rendered and compared pixel by pixel, as in ph-pdf-layout) and says *whether it looks different*. On a difference the PDF of the run and a PDF with the differences marked are written to `target/masters-actual`. The PDF masters of the ZUGFeRD samples (`2017_cii_zugferd_*`) are real ZUGFeRD / Factur-X invoices: PDF/A-3b with the Roboto fonts and the source XML as `factur-x.xml`. kaltblut checks them in the test, so they also serve as test files for other tools.
- **Change on purpose:** write the files again with `mvn test -Dtest=HtmlMastersTest -Dphlox.updateMasters=true` (and `PdfMastersTest`, `TextMastersTest`), then look at the `git diff` of the masters before you commit them. That diff is the review of the new look.
- **Cyrillic and Greek:** the PDF of this invoice is rendered with Roboto, because the standard fonts have no such letters.

The blue theme has no reference files: it only demonstrates the styling and is covered by `BlueThemeTest`.
