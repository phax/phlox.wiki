# News and noteworthy

0.5.2 — work in progress
* Spanish labels (`phlox-labels_es.properties`, `--lang es` in the CLI).
  The terminology follows the Spanish names of the EN 16931 terms in Annex I of Orden HAC/1028/2026.
  Contributed by @greedwhale in [#2](https://github.com/phax/phlox/pull/2).
* UBL: an additional supporting document (BG-24) without a description (BT-123) no longer fails with an `IndexOutOfBoundsException` (UBL 2.1 and 2.5).
  Reported in [#5](https://github.com/phax/phlox/issues/5).
* Dutch and French labels (`phlox-labels_nl.properties`, `phlox-labels_fr.properties`, `--lang nl` and `--lang fr` in the CLI).
  The BG and BT terminology follows the translated EN 16931-1:2026 published by the Belgian NBN.
  Contributed by @Karting06 in [#4](https://github.com/phax/phlox/pull/4).
* Templates are checked at load time for whether they show all BTs: `EPhloxTemplateCoverageMode.WARN` logs the missing BTs (the default), `REJECT` refuses the template with a `PhloxTemplateException` of the new stage `LOAD`.
  The mode is an additional parameter of `PhloxTemplate.fromString`, `fromClasspath` and `fromFile`; `--template-coverage` in the CLI.
  `PhloxTemplate.getMissingBTs ()` lists the gaps, `PhloxTemplate.checkCoverage (...)` applies a mode to a loaded template. See [[Template Language]].
  Implements [#6](https://github.com/phax/phlox/issues/6).
* QR codes in templates: `![alt](qrcode:text)` shows the percent-encoded text as a QR code (UTF-8, error correction level M, in HTML and PDF; the alternative text in plain text).
  The new modifier `url` encodes a value for it: `![Link](qrcode:https://example.org/{{BT-1 | url}})`.
  Requires ZXing `core` in `phlox-template`. See [[Template Language]].
* EPC QR code ("GiroCode") in the default template: an invoice in EUR that can be paid by SEPA credit transfer now shows a QR code in the payment block, built according to EPC069-12 v3.1.
  The rules and how to use `epc_payload` in a custom template are in [[Template Language]].
  New in the model: `PhloxCreditTransfer.getPaymentMeansCode ()`, filled by all readers. New label: `section.payment.epcqrcode`.
* The height of any image can be set in the image title: `![alt](url "height-px:120")`, the same size in HTML and PDF.
  An image title with any other content is now an error.
* The default template now shows all BTs.
  New in the output: BT-32-1 (seller tax registration scheme), BT-128, BT-132, BT-133, BG-26 with BT-134 and BT-135 (per invoice line) and BT-193-1.
* Security: invoice data can no longer forge layout tags. A note like `[[PHLOX:ROW=x]]` could change the layout, make the PDF layout take exponential time, overflow the stack, abort the rendering or fill the memory of a server.
  Sentinels now use the noncharacter U+FDD0, which is removed from every invoice value, also with `raw`. See [[Template Language]].
* Groups and rows can be nested up to 16 levels (`PhloxTemplatePostParser.MAX_GROUP_DEPTH`).
* Security: Markdown block injection. Leading white space in a value no longer defeats the escaping of headings, lists and thematic breaks, it can no longer indent a code block, a line of `=` can no longer turn the line above into a heading, and a `)` can no longer end a link destination.
  Leading white space of a value is dropped now.
* Security: the EPC QR code no longer takes quadratic time on a long run of spaces in BT-83, BT-85 or a name.
* Security: a `classpath:` image must have the file extension of an image.
  A warning about `| raw` with invoice data is in [[Template Language]].
* New modifier `codespan` for a code span that shows a value as it is: `_` no longer shows as `\_`, and a backtick cannot end the span. The default template uses it for BT-84, BT-89 and BT-91.
* A template with an unknown placeholder or an unknown modifier now fails when it is loaded, with a `PhloxTemplateException` of stage `LOAD`, also if the invoice has no such value. The same holds for `{{.}}`, `{{this}}`, a partial and a change of the delimiters, which never worked as intended.
* Failures while loading a template have the stage `LOAD`, also a template that JMustache cannot compile.
* `{{#BG-22}}` on a single object now opens a scope, and is skipped if the BG has no content at all; `{{?BG-22}}` tests the same condition.
* `{{..X}}` no longer crashes if X has no value anywhere.
* `{{group:}}`, `{{row:}}` and `{{end}}` next to text are dropped with a warning instead of showing up in the output, and a template without any content for an invoice gives a clear `PhloxTemplateException` in all formats.
* `AbstractRenderContext.setAnnotateBtIDs` works now, and `PhloxFormatOptions.setNegativeStyle` as well.
  `PhloxTemplate.localize` has an overload with the annotation, which is part of the cache key.
* `RenderContext` copies no longer share the `PhloxFormatOptions` with their source (`PhloxFormatOptions.getClone ()`), so applying a theme to a copy does not change the original.
* Several classes on one block work in HTML and PDF: `{{class:a b}}` or two tags. `PhloxTemplateAst.getBlockClasses (node)` returns them, and in PDF all block styles apply (`PdfBlockStyle.getOverlaidWith`).
* `data:` images are shown in PDF too and keep their alternative text in HTML. Only `image/*` is accepted.
* A label that is missing in a language falls back to English.
* The alternative texts of the logo and of images without one are translated (`image.alt.logo`, `image.alt.default`).
* Default template: phone and e-mail of a contact (BT-42, BT-43, BT-57, BT-58) are shown without a contact name, and BT-6 without BT-111. BT-158-2 is registered and shown with BT-158.
  BT-8 shows the name of the code (`code:vatpointdate`).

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
