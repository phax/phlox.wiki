# News and noteworthy

0.5.2 — work in progress
* Spanish labels (`phlox-labels_es.properties`, `--lang es` in the CLI).
  The terminology follows the Spanish names of the EN 16931 terms in Annex I of Orden HAC/1028/2026.
  Contributed by @greedwhale in [#2](https://github.com/phax/phlox/pull/2).
* UBL: an additional supporting document (BG-24) without a description (BT-123) no longer fails with an `IndexOutOfBoundsException` (UBL 2.1 and 2.5).
  Reported in [#5](https://github.com/phax/phlox/issues/5).

0.5.1 — 2026-10-28
* PDF/A output: `PdfRenderContext.setPdfALevel` (PDF/A-2b, -2u, -3a, -3b, -3u; `--pdfa` in the CLI).
  PDF/A requires embedded fonts, so a font family must be set.
  See [[PDF/A and ZUGFeRD|PDF-A]].
* PDF/A-3a is a tagged PDF: headings (H1 to H6), paragraphs, tables with header cells, lists, figures with alternate text, links, groups and quotes are in the logical structure; decoration, the watermark and the page footer are artifacts.
  The tests check it with veraPDF against PDF/A-3a and PDF/UA-1.
* PDF/UA-1 output (accessible PDF): `PdfRenderContext.setPdfUA (true)`, `--pdfua` in the CLI, alone or together with PDF/A.
  The tests check it with veraPDF.
* Embedding the attached documents (BG-24) with the relationship `Supplement`: `PdfRenderContext.setEmbedAttachments (true)`, `--embed-attachments` in the CLI (PDF/A-3).
* Embedding the source XML: `PdfRenderContext.setEmbeddedSource (PdfEmbeddedSource.ofSource (...))` embeds the UBL or CII input with the relationship `Source` (PDF/A-3; `--embed-source` in the CLI).
* ZUGFeRD / Factur-X hybrid invoices: `PdfEmbeddedSource.ofFacturX (...)` embeds a CII invoice of EN 16931:2017 as `factur-x.xml` (`xrechnung.xml` for XRechnung) with the Factur-X XMP metadata.
  The profile is derived from BT-24 (`EFacturXConformanceLevel`) or set explicitly (`--zugferd`, `--zugferd-profile` in the CLI).
  The output is checked with veraPDF and kaltblut in the tests.
* `PdfRenderContext.setDocumentCreationDateTime` sets the creation date of the PDF metadata, for reproducible output.
* PDF: the user watermark is drawn with `PLTextWatermark` of `ph-pdf-layout` (the output does not change).
* PDF: with a custom font family, `code` text now uses the font of the family instead of the standard Courier font, so no standard font is left in the PDF.
* PDF: list markers (bullet "•" and numbers) are drawn in the body font on the baseline of the item text; before, they were about 2 pt too high and the bullet used the Symbol font.
  The text of a bullet list starts 6 pt closer to the bullet.
* Requires `ph-pdf-layout` 8.4.0.

0.5.0 — 2026-10-26
* Project bootstrapped in specification phase. See [[Architecture Overview]] for the shape and [[Roadmap]] for the content of this release.
* Three-stage pipeline: source readers (UBL, CII) → intermediate model (`PhloxInvoice`) → output writers (HTML, PDF, plain text).
* Initial language support: English and German.
