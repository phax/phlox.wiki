# PDF/A and ZUGFeRD

`phlox-pdf` can create archivable PDF files (PDF/A), accessible PDF files (PDF/UA) and hybrid invoices that carry the invoice XML (ZUGFeRD / Factur-X). All of it is opt-in: without these options the PDF is the same as before. The PDF/A, tagging and embedding mechanics come from `ph-pdf-layout` 8.4.0 (packages `com.helger.pdflayout.pdfa` and `com.helger.pdflayout.tagging`, see its README); `phlox` adds the invoice-specific parts.

## Usage

```java
final PdfRenderContext aCtx = new PdfRenderContext ().setFontFamily (PdfFontFamily.of (EFontResourceRoboto.ROBOTO_NORMAL,
                                                                                        EFontResourceRoboto.ROBOTO_BOLD,
                                                                                        EFontResourceRoboto.ROBOTO_NORMAL_ITALIC,
                                                                                        EFontResourceRoboto.ROBOTO_BOLD_ITALIC))
                                                     .setPdfALevel (EPdfALevel.PDF_A_3A)
                                                     .setPdfUA (true)
                                                     // either the plain source (UBL or CII) ...
                                                     .setEmbeddedSource (PdfEmbeddedSource.ofSource (aXmlBytes, "invoice.xml"))
                                                     // ... or a ZUGFeRD / Factur-X hybrid invoice (CII, EN 16931:2017)
                                                     // .setEmbeddedSource (PdfEmbeddedSource.ofFacturX (aCiiBytes))
                                                     .setEmbedAttachments (true);
new PdfInvoiceWriter ().writeTo (aInvoice, aCtx, aOutputStream);
```

The setters are listed in [[Configuration Properties]].

| CLI option | Meaning |
|------------|---------|
| `--pdfa 2b\|2u\|3a\|3b\|3u` | PDF/A level |
| `--pdfua` | PDF/UA-1; alone or with `--pdfa` |
| `--embed-source` | Embed the input XML with the relationship `Source` |
| `--embed-attachments` | Embed the attached documents (BG-24) with the relationship `Supplement` |
| `--force-attachments` | With `--zugferd`: embed attached documents that ZUGFeRD / Factur-X does not permit |
| `--zugferd` | Create a ZUGFeRD / Factur-X hybrid invoice from a CII invoice |
| `--zugferd-profile <profile>` | Override the profile derived from BT-24: `MINIMUM`, `'BASIC WL'`, `BASIC`, `'EN 16931'`, `EXTENDED` or `XRECHNUNG` |

`--embed-source`, `--embed-attachments` and `--zugferd` use PDF/A-3b unless `--pdfa` is given. `--embed-source` and `--zugferd` exclude each other, and `--zugferd-profile` requires `--zugferd`. All options need `--font` (or `pdf.fonts` in the theme) and `--format PDF`.

```
java -jar phlox-cli-full.jar -i invoice-cii.xml -f PDF -o invoice.pdf --zugferd --pdfa 3a --pdfua --font Roboto-Regular.ttf --font-bold Roboto-Bold.ttf
```

## Levels

| Level | What it is |
|-------|------------|
| PDF/A-2b, -2u | Archivable PDF (ISO 19005-2). No embedded files. |
| PDF/A-3b, -3u | Archivable PDF (ISO 19005-3). Allows embedded files - required for the embedded source, the attachments and ZUGFeRD. |
| PDF/A-3a | PDF/A-3 as tagged PDF: the logical structure is in the PDF (see below). |
| PDF/UA-1 | Accessible PDF (ISO 14289-1): a tagged PDF with the PDF/UA identification in the XMP metadata. Alone or with any PDF/A level. |

**Fonts:** PDF/A and PDF/UA require all fonts to be embedded. With `PdfFontFamily.STANDARD` (the default) the writer fails with a clear message, so set a font family. With any other family, `code` text and code blocks use the font of the family and list markers use the body font, so no standard font is used at all.

## Tagged PDF

For PDF/A-3a and PDF/UA the PDF is tagged. The structure follows the template:

| Template | Structure |
|----------|-----------|
| `#` to `######` headings | `H1` to `H6` |
| Paragraphs, table cells, list item text | `P` |
| Tables | `Table` / `TR` / `TD`; cells of the header row `TH` with the scope column |
| Bullet and numbered lists | `L` / `LI` / `Lbl` / `LBody` |
| Images (logo, QR code, attachments) | `Figure` with the alternative text of the template (`Logo` or `Image` if it has none) |
| Links | `Link` with the link annotation and its target as description |
| `{{group:}}` / `{{row:}}` | `Div` |
| Quotes | `BlockQuote` |

The watermark, the page footer with the program attribution, fills, borders, lines and table header rows repeated on following pages are artifacts. The link of the program attribution is still in the structure, as PDF/UA requires.

## Embedding

- `PdfEmbeddedSource.ofSource (bytes, fileName)` embeds the source XML (UBL or CII) unchanged with the relationship `Source` and the MIME type `text/xml`.
- `setEmbedAttachments (true)` embeds the attached documents (BT-125 of BG-24) with their MIME type and the relationship `Supplement`. The file name of the invoice is reduced to a safe base name, a missing or duplicate one is replaced by a unique one, and a MIME type with an invalid syntax becomes `application/octet-stream`.
- Both require PDF/A-3.

## ZUGFeRD / Factur-X

`PdfEmbeddedSource.ofFacturX (bytes)` turns the PDF into a hybrid invoice.

| Aspect | Rule |
|--------|------|
| Source | Only CII invoices of EN 16931:2017. ZUGFeRD / Factur-X always embeds CII, also for the XRECHNUNG profile. A UBL invoice or an EN 16931:2026 invoice is rejected; embed it with `ofSource` instead. Since ZUGFeRD 2.3 / Factur-X 1.0.07 the specification uses CII D22B, since ZUGFeRD 2.6 / Factur-X 1.10 CII D25A-1; both have the same namespace as the D16B invoices phlox reads, and BT-24 stays EN 16931:2017. The XML is embedded unchanged. |
| Profile | Derived from BT-24 (`EFacturXConformanceLevel`): `urn:cen.eu:en16931:2017` → EN 16931, `urn:cen.eu:en16931:2017#compliant#urn:factur-x.eu:1p0:basic` → BASIC, `urn:cen.eu:en16931:2017#conformant#urn:factur-x.eu:1p0:extended` → EXTENDED, `urn:factur-x.eu:1p0:minimum` → MINIMUM, `urn:factur-x.eu:1p0:basicwl` → BASIC WL, `urn:cen.eu:en16931:2017#compliant#urn:xeinkauf.de:kosit:xrechnung_*` → XRECHNUNG. Any other BT-24 is an error unless the profile is set with `withConformanceLevel` / `--zugferd-profile`. |
| File name | `factur-x.xml`; `xrechnung.xml` for XRECHNUNG |
| Relationship | `Alternative` (the only value allowed in Germany); `Data` for MINIMUM and BASIC WL. Overridable with `withRelationship`. |
| XMP metadata | Namespace `urn:factur-x:pdfa:CrossIndustryDocument:invoice:1p0#`, prefix `fx`: `DocumentType` `INVOICE`, `DocumentFileName`, `Version` `1.0`, `ConformanceLevel`; with the PDF/A extension schema description. |
| Attachments | `setEmbedAttachments (true)` adds the BG-24 attachments next to the invoice XML, with the MIME type the invoice declares. An attachment must be PDF, TXT, GIF, TIFF, JPG, CSV, XML, JSON, XLS, XLSX or ODS, and from ZUGFeRD 2.6 its MIME type must match the content (BR-HYBRID-19). phlox detects the format from the content (`EFacturXAttachmentFormat`, the same logic as kaltblut; TXT and CSV cannot be told apart). An attachment that fails, such as a PNG, which EN 16931 allows, stops the creation with a `PhloxRuntimeException`, unless `PdfRenderContext.setForceAttachments (true)` (`--force-attachments`, theme key `pdf.forceAttachments`) embeds it anyway with a warning in the log; the PDF then does not conform to ZUGFeRD / Factur-X. |
| Reserved file names | An attachment named like the invoice XML of any generation - `factur-x.xml`, `xrechnung.xml`, `zugferd-invoice.xml` (ZUGFeRD 2.0 to 2.2) or `ZUGFeRD-invoice.xml` (1.0), ignoring case - gets `.orig` before its extension, e.g. `factur-x.orig.xml`, so it is never taken for the invoice (BR-HYBRID-16). This applies to every PDF with embedded attachments, also without ZUGFeRD. `factur-xubl.xml` and `factur-xedifact.edi`, reserved for the UBL and EDIFACT representations, keep their names. |
| `fx:Version` of XRECHNUNG | Always `1.0`. ZUGFeRD 2.6 asks for the XRechnung version (e.g. `3.0`), but BR-HYBRID-09 requires a value of the code list HybridDocumentVersion, which does not contain it yet; see the README. |

The values follow the carrier rules of ZUGFeRD 1.0 to 2.6 / Factur-X 1.10 as collected in the `kaltblut` project (`docs/comparison.md`).

## What phlox does not do

- It does not create or change invoice data. The embedded XML is the unchanged input; phlox does not convert UBL to CII.
- It does not validate. Whether the embedded XML is valid for its Factur-X profile is checked by `phive-rules-zugferd` / `phive-rules-en16931`; phlox only maps BT-24 to the profile.
- It does not add the reserved alternative representations of Factur-X (`factur-xubl.xml`, `factur-xedifact.edi`).
- PDF/UA has checks that need a human: whether the alternative texts and the reading order of a custom template make sense has to be checked by its author.

## Tests

- `PdfInvoiceWriterPdfATest` (`phlox-pdf`) checks the output with veraPDF (through `kaltblut-verapdf`) and the ZUGFeRD carrier rules with `kaltblut-core` (Germany, with the rules of ZUGFeRD 2.3.2 and of ZUGFeRD 2.6, each with its effective date as reference date): all master invoices in EN and DE as PDF/A-3a with the source and the attachments embedded, PDF/UA-1 without a failure, Factur-X for EN 16931 and XRechnung, extraction of the embedded XML, and the error cases.
- `EFacturXConformanceLevelTest` checks the BT-24 mapping, `PhloxCliTest` the CLI options.
- `ph-pdf-layout` has its own veraPDF tests for PDF/A, tagging, PDF/UA, embedded files and XMP extension schemas.
