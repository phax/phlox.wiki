# News and noteworthy

0.1.0 — Unreleased
* Project bootstrapped in specification phase. See [[Architecture Overview]] for the agreed shape and [[Roadmap]] for the planned 0.1.0 deliverables.
* Three-stage pipeline: source readers (UBL, CII) → intermediate model (`PhloxInvoice`) → output writers (HTML, PDF, plain text).
* Initial language support: English and German.
* Fonts: `--font`, `--font-bold`, `--font-italic` and `--font-bold-italic` in the CLI set embedded fonts for HTML and PDF. HTML gets `HtmlFontFamily`, `HtmlRenderContext.setFontFamily` and the theme key `html.fonts` (`@font-face` with `data:` URIs); PDF gets `PdfFontFamily.ofFiles`.
* PDF: the block style key `keepTogether` (`PdfBlockStyle.Builder.keepTogether`) moves a group to the next page instead of splitting it. The default `pay` style uses it, so the payment block is no longer cut in two.
* Tests: reference files (masters) for the HTML and the PDF output of 20 invoices in EN and DE (`HtmlMastersTest`, `PdfMastersTest`); `-Dphlox.updateMasters=true` writes them again.
* PDF: a table row is never split between two pages (needs ph-pdf-layout 8.3.6).
* Tests: the PDF reference files also contain a PDF that is compared with pdfcompare (`target/masters-actual` shows the differences).
* HTML: the user watermark takes its colour, opacity and rotation from the `WatermarkSpec` (`--watermark-opacity`, `--watermark-rotation`); before, the stylesheet fixed them.
* Tests: `PhloxCliTest` covers the watermark options of the CLI for HTML and PDF.
* New module `phlox-text`: plain-text output from the same template as HTML and PDF (`TextInvoiceWriter`, `TextRenderContext` with the line width), e.g. for accessibility or the preview of an email. In the CLI: `--format TEXT`.
* Wiki: the known layout limits of the PDF output are documented in [[Output Writers]].
