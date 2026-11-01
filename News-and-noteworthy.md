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
* UBL: BT-3 now decides the document kind, as in CII. A UBL `Invoice` with BT-3 = 381 is shown as a credit note and gets no EPC QR code. The root element only decides if BT-3 is missing or unknown, an unknown code adds the same warning as in CII.
* CII D16B: the document kind comes from `EEN16931InvoiceTypeCode` like in D25A. BT-3 = 502 and 503 are credit notes now.
* UBL 2.1 credit note: BT-18 is read from `cbc:DocumentType` = `ATS`, as the binding says. `ATS` in `cbc:DocumentTypeCode` no longer counts.
* BT-8 has one value for both syntaxes: the CII readers map their code to the UNTDID 2005 code of the UBL binding (5 to 3, 29 to 35, 72 to 432).
* UBL: the filler `None` of the binding and the filler `NA` of Peppol are treated as not present for BT-13, BT-132, BT-190, BT-192, BT-199 and BT-201.
* CII: a payment card (BG-18) in another payment means than the first one is no longer lost, and the check for a direct debit looks at all payment means.
* BT-90 without a mandate reference (BT-89) is kept in all four readers, if a payment means is a direct debit (code 49 or 59) or, in CII, there is a payer account. A SEPA creditor identifier in UBL stays out of BT-29 and BT-60.
* CII D16B: `DepartmentName` for BT-41 and BT-56, BT-91 and BT-90 without BT-89, `ProprietaryID` for BT-91, BT-83 without a payment means.
* BT-20: every payment terms element of the source gives its own entry in all four readers. UBL 2.1 kept only the first one, CII D16B joined them into one text.
* CII: a supporting document with another type code than 916 is no longer dropped. Only 50 (BT-17) and 130 (BT-18) are excluded.
* UBL: BT-128 needs the document type code 130. A line `DocumentReference` with another code is no longer shown as the object identifier.
* CII D25A: BT-184 is only set if it differs from BT-5, as in UBL.
* CII: a date that cannot be read and an unsupported date format are warnings in the `ErrorList` instead of log messages. D16B reads format 208.
* The CLI prints the warnings of the reader to stderr, and on a failure the errors line by line. The exit code does not change.
* Documents of the 2017 binding read with `--en-version 2026`, `fromUbl25 ()` or `fromD25A ()` keep `cbc:Note`, `cbc:BuyerReference`, `PaymentMeans/PaymentDueDate` of a credit note and `ram:BuyerReference`.
* XSD errors are in the `ErrorList` of the readers, as `IInvoiceReader` promises, and no longer in the log. Which documents are rejected does not change; the first error ends the reading.
* The CLI decides between UBL and CII by the root element of the parsed document instead of a text search: a UBL note that contains `rsm:CrossIndustryInvoice` no longer sends the document to the CII reader.
* All readers trim all texts and add no empty rows. If a 0..1 term repeats, the first one counts (BT-32, BT-128, BT-147, BT-148). CII D16B prefers `GlobalID` for BT-60, as it does for BT-71.
* UBL 2.1: a VAT subtotal in another currency than BT-5 is ignored with a warning. It looked like a breakdown in the invoice currency, and EN 16931:2017 has no BT-184.
* New API: `UblInvoiceReader.readInvoice` and `readCreditNote` with an `ErrorList`, the public constructor `UblInvoiceReader ()`, `PhloxSupportingDocument.isEmpty ()`, `PhloxCreditTransfer.isEmpty ()`, `PhloxReaderHelper`.
* Security: values of the invoice in the log messages of phlox and in the warnings of the readers go through the new `PhloxLogHelper.sanitise`, which replaces newlines and control characters and caps the length, so they cannot forge log lines.
* Security: the PDF writer no longer takes quadratic time on a long run of currency symbols or spaces. The fix is in ph-pdf-layout 8.4.1.
* A block that must not be split and is higher than a page no longer makes the whole PDF fail with "Internal error rendering PDF". Headings, rows, table rows and `keepTogether` groups are split in that case, one very long word wraps in its table column, and an image is limited to the height of a page.
* Security: the plain-text output removes control characters (C0 except line feed and tab, DEL, C1) and the bidirectional controls U+202A to U+202E and U+2066 to U+2069 from every text, so an invoice cannot send terminal escapes or reorder an IBAN. The marks U+200E and U+200F stay.
* Security: the PDF writer reads the size of an image before it decodes the pixels. Images above 25 million pixels and damaged images are skipped with a warning, also if the decoder fails with something else than an `IOException`.
* Security: embedded attachments get a safe base name instead of the file name of the invoice, and a MIME type with an invalid syntax becomes `application/octet-stream`.
* The input-size responsibility of embedders is documented in [[Source Readers]] and [[Output Writers]], and that a theme is trusted input in [[Themes]].
* `pdfcompare`, `commons-cli` and `config` are no longer dependencies of `phlox-pdf` at runtime, so they are not in the CLI JAR any more.
* `HtmlRenderContext.setEmitDoctype (false)` really omits the doctype.
* `setEmbeddedStylesheet (false)` only drops the default stylesheet: custom stylesheet, CSS variables and fonts stay.
* The `<html>` element has a `lang` attribute with the language of the render context.
* HTML honours `position` and `fontSize` of the user watermark, and `repeatPerPage` works: with `false` the PDF has the watermark on the first page only, and HTML uses `position: absolute`. What the program watermark uses is documented in [[Watermarking]].
* PDF: code blocks use the font family when one is set, so PDF/A with `--font` and a fenced block works. Courier is only used with the standard fonts.
* PDF: `{{pagebreak}}` directly in a group at the top level splits the group. In any other nested place it is ignored with a warning.
* PDF: block styles apply to tables, lists, block quotes, code blocks and `{{row:}}`, the padding and the lines of a style to table rows, and groups pass their font size and bold to their blocks. So the amount due of the default template is bold now.
* HTML: `{{class:}}` works on code blocks.
* PDF: inline raw HTML is shown as text, as in the other formats.
* A template that gives no PDF content at all, for example only an SVG image, fails with a clear `PhloxRuntimeException`.
* HTML: sized images no longer log a warning of ph-css.
* New theme part `text` with the key `lineWidth`, new CLI option `--line-width`.
* `dateStyle` of the format options now has an effect: the modifier `date` without argument uses it, and the default template shows all dates that way. The default is `LONG`, so the output of the default template only changes for the two dates that were medium (BT-26 and BT-218). `date:short` and the like stay explicit.
* Page breaks at the start and at the end of the document are removed in all formats, so a `{{pagebreak}}` in a loop leaves no empty page. `{{pagebreak}}` next to text logs a warning.
* UBL 2.1 credit note: an `AdditionalDocumentReference` with only an ID is BT-11, as the binding has no `cac:ProjectReference` there. The first one wins; any others stay in BG-24.
* UBL 2.5: a line charge code without `@listID` is BT-193 if it is only part of UNTDID 5153, because the binding allows to omit BT-193-1. A code of both lists stays BT-145.
* HTML and TEXT share `PhloxLinkHelper.isSafeLink`; `PhloxAttachment.createLogo` and `getImageMimeCodeOrNull` are the shared logo handling. An SVG logo now has the right MIME type.
* Updated to en16931-basics 1.0.4, ph-css 8.2.4 and ph-pdf-layout 8.4.1. Spanish and French names of the code lists are used; CII date format 103 reads ISO weeks with Monday as day 1, as UNTDID 2379 defines.
* New keys of the theme part `pdf`: `pdfALevel`, `pdfUA`, `embedAttachments` and `documentCreationDateTime`. The command line keeps them unless an option names another value.
* New CLI options `--annotate-bt-ids`, `--date-style`, `--amount-fraction-digits`, `--percent-fraction-digits`, `--negative-style` and `--creation-date-time`.
* CLI: `--watermark` merges over the watermark of the theme, and `--watermark-opacity` and `--watermark-rotation` work on it on their own; without any watermark they are an error.
* CLI: `-l` with a language other than `en`, `de`, `es`, `fr` and `nl` is an error (new: `DefaultPhloxLabelResolver.isSupportedLocale`), and the `--font` options are an error with `TEXT`.
* CLI: malformed input is logged once and not twice.
* CII: date format 103 no longer depends on the default locale of the JVM.
* Removed the classes from `phlox-default.tcss` that no template and no writer uses, among them `totals-due`, and the block style `totals-due` of `PdfRenderContext`. A custom template that relied on one needs its own rule. The unused labels `section.totals.title`, `.subtotal`, `.vat` and `.total` are gone from all bundles.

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
