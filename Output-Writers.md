# Output Writers

A **writer** consumes a `PhloxInvoice` plus an output-typed `RenderContext` subclass and produces an output artifact. Writers contain all the presentation logic: layout, label lookup, locale-aware formatting.

## SPI

```java
package com.helger.phlox.api.write;

public interface IInvoiceWriter <O, CTX extends RenderContext>
{
  @Nonnull
  O write (@Nonnull PhloxInvoice aInvoice, @Nonnull CTX aCtx);
}
```

Each writer binds its own `CTX` type so the compiler rejects accidental mixups (e.g. passing a `PdfRenderContext` to the HTML writer).

The base `RenderContext` lives in `phlox-api` and carries only the syntax-neutral knobs (locale, label resolver, logo, format options, annotate-IDs, and an optional `IPhloxTemplate` for layout customization — see [[Template Language]]). Output-specific extras live on subclasses defined alongside the writer: `HtmlRenderContext` in `phlox-html`, `PdfRenderContext` in `phlox-pdf`. See [[Configuration Properties]] for the full setter inventory.

## Layout

Both writers render through a template, so an HTML and a PDF rendering of the same invoice look like cousins. Without `RenderContext.setTemplate (...)` the writers use the default template, `PhloxTemplate.getDefault ()`. A caller who needs a different structure supplies a `.ptpl` and the writers walk that instead - see [[Template Language]].

The default template is laid out as follows:

- **Header:** document kind, number and a table with the dates, currency and type, next to the optional logo, closed by a rule in the accent colour.
- **Parties:** seller and buyer side by side; delivery, payee and tax representative below.
- **References, notes and period**, then the **invoice lines** with the line-level allowances and charges in tables of their own.
- **Document-level allowances and charges**, then the **VAT breakdown** next to the **totals** with the highlighted amount due.
- **Payment** and **payment terms**, **supporting documents** and a footer with the specification and process identifiers.

Amounts and percentages are always in right-aligned columns, and the number never separates from its currency or percent sign. The look is defined in the stylesheet `phlox-default.tcss` (HTML) and in the block styles of `PdfRenderContext` (PDF).

## Concrete writers

### `HtmlInvoiceWriter` (module `phlox-html`)

`implements IInvoiceWriter <String, HtmlRenderContext>`. Produces a complete HTML5 document.

```java
final HtmlRenderContext aCtx = new HtmlRenderContext ().setLocale (Locale.GERMAN);
final HCHtml aHtml = new HtmlInvoiceWriter ().writeAsHcHtml (aInvoice, aCtx);
final String sHTML = HCRenderer.getAsHTMLString (aHtml, HCSettings.getMutableConversionSettings ());
// or
new HtmlInvoiceWriter ().writeTo (aInvoice, aCtx, aOutputStream);
```

Built on `ph-oton-html`:

- Root element: `com.helger.html.hc.html.root.HCHtml` with `HCHead` (CSS) + `HCBody` (layout).
- Sections built from `HCDiv`, `HCTable`, `HCSpan` (from `ph-oton-html` subpackages).
- CSS: a single embedded stylesheet (`<style>` in `<head>`) with class names prefixed by `HtmlRenderContext.m_sCssClassPrefix` (default `phlox-`). Inline styles only where strictly needed. Driven by `setEmbeddedStylesheet(...)` / `setCustomStylesheet(...)` on the context.
- Rendering: `HCRenderer.getAsHTMLString(...)` for a `String`, `HCRenderer.writeHtmlTo(...)` for streaming output.

**Why HC and not raw strings:** safety (auto-escapes), reuse, no template language to learn. The same approach the Helger stack already uses.

### `PdfInvoiceWriter` (module `phlox-pdf`)

`implements IInvoiceWriter <Void, PdfRenderContext>`. Produces a PDF.

```java
final PdfRenderContext aCtx = new PdfRenderContext ().setLocale (Locale.GERMAN);
new PdfInvoiceWriter ().writeTo (aInvoice, aCtx, aOutputStream);
// or
new PdfInvoiceWriter ().writeTo (aInvoice, aCtx, aOutputFile);
```

Built on `ph-pdf-layout`:

- Top-level: `com.helger.pdflayout.PageLayoutPDF` containing one `com.helger.pdflayout.base.PLPageSet`. Page size and margins come from `PdfRenderContext.setPageSize(...)` / `.setMargins(...)` (default A4 portrait, 20 mm margins).
- Layout primitives: `PLVBox`, `PLHBox` for the section grid, `PLTable` for tabular data (invoice lines, VAT breakdown), `PLText` for everything else.
- Fonts: `com.helger.pdflayout.spec.FontSpec` instances on `PdfRenderContext` (`setBodyFont`, `setHeaderFont`, `setTableHeaderFont`). Defaults: Helvetica 10pt body, Helvetica-Bold 12pt section headings. The font family (`setFontFamily`, or `pdf.fonts` in a theme) replaces Helvetica by embedded fonts; this is needed for text that is not Western European, see [[Styling]].
- Rendering: `PageLayoutPDF.renderTo(outputStream)` or `.renderTo(file)`.

**Page break policy:** `ph-pdf-layout` handles line-wrapping inside `PLTable` automatically; the writer adds explicit `PLPageBreak` only before the invoice-line table when the header would otherwise crowd it.

## Locale-aware formatting

Both writers route every formatted value through `PhloxFormat` helpers in `phlox-api`:

| Value type | Helper | Behaviour |
|------------|--------|-----------|
| `BigDecimal` amount | `PhloxFormat.amount (val, currency, locale)` | Group separators, fraction digits from currency; currency symbol position from locale (e.g. `1.234,56 €` for `de-DE`, `€1,234.56` for `en-US`). |
| `BigDecimal` percentage | `PhloxFormat.percent (val, locale)` | Two decimals, `%` suffix. |
| `LocalDate` | `PhloxFormat.date (val, locale)` | `DateTimeFormatter.ofLocalizedDate (FormatStyle.MEDIUM)` per locale. |
| Code-list value | `PhloxFormat.codeListLabel (listName, code, locale)` | Looks up a human label from a code-list resource bundle; falls back to the code itself. |

This is the only place where `Locale` enters the call graph. Models contain raw values.

## Label lookup

Both writers fetch human-readable text from a `IPhloxLabelResolver` whose default implementation reads a Java `ResourceBundle`. Keys are EN 16931 IDs (`BT-1`, `BG-4`, etc.) plus a small set of compound keys for sub-section titles. See [[Localization]] for the full list and the resource-bundle layout.

`RenderContext.m_bAnnotateBtIDs` (default `false`) wraps every label with its BT/BG identifier for debugging:

```
Invoice number  →  Invoice number [BT-1]
Rechnungsnummer →  Rechnungsnummer [BT-1]
```

## Watermarks

Both writers honour `RenderContext.setUserWatermark(...)` and the static `PhloxProgramWatermark`. In HTML this is implemented via embedded CSS (`position: fixed`, `@media print`); in PDF via a `ph-pdf-layout` page decorator that draws rotated `PLText` over every page. Full design in [[Watermarking]].

## What writers do **not** do

- They don't fetch external resources (logos, attachments). The caller passes binary content in `RenderContext` or in BG-24 attachments embedded in the model.
- They don't recompute totals. They render BT-106 through BT-115 verbatim. Discrepancies between displayed numbers reflect discrepancies in the source.
- They don't honor `xml:lang` from the source. The output language is dictated by `RenderContext.m_aLocale`, not by the invoice payload.

## Testing strategy

What exists today: for both writers a corpus smoke test (parse every example file, render it in EN and DE, assert a non-empty result with the right invoice number, and write the output to `generated/`), content assertions for the 2026 terms, and the same for the template path. The PDF template tests also read the PDF back with PDFBox (text, page count, fonts, stroke operators).

**Reference files (masters).** `HtmlMastersTest` and `PdfMastersTest` render the invoices of `MockPhloxTestFiles.getMasterFiles ()` (20 invoices) in English and German, plus one invoice with a logo, and compare the result with the files in `src/test/resources/masters` of the module. A difference fails the test and names the file.

- **HTML:** the reference file is the HTML itself. The version of phlox is replaced by `@VERSION@`, so a release does not change the files.
- **PDF:** two reference files per case. The text file describes the layout, not the PDF bytes (which contain the creation date): the number and size of the pages, one `T` line for every piece of text (page, position, size, font, text) and one `G` line for every drawing operator (lines, boxes, colours, images). It is readable in a diff and says *what* changed. The PDF file is compared with [pdfcompare](https://github.com/red6/pdfcompare) (the pages are rendered and compared pixel by pixel, as in ph-pdf-layout) and says *whether it looks different*. On a difference the PDF of the run and a PDF with the differences marked are written to `target/masters-actual`.
- **Change on purpose:** write the files again with `mvn test -Dtest=HtmlMastersTest -Dphlox.updateMasters=true` (and `PdfMastersTest`), then look at the `git diff` of the masters before you commit them. That diff is the review of the new look.
- **Cyrillic and Greek:** the PDF of this invoice is rendered with Roboto, because the standard fonts have no such letters.

What is still planned: reference files for the blue theme.
