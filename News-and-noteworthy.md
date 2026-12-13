# News and noteworthy

0.7.1 — work in progress
* Requires at least ph-commons 12.9.2

* `CPhloxVersion` now reads the version via `BuildVersionInfo` from ph-commons 12.9.2

0.7.0 — 2026-12-09

**Functionality**

* Added the Docker image `phelger/phlox` of the command line client (`phlox-cli/Dockerfile`, built with `docker/build-all.sh [version]`), always built from the JAR of the GitHub release. The heap follows a memory limit of the container (`-XX:MinRAMPercentage=50 -XX:MaxRAMPercentage=80`).
  It contains the Liberation fonts, so that PDFBox no longer logs a fallback font warning for Helvetica, Times and Courier.
  It contains an AOT cache of JDK 25 and the PDFBox font cache, both created when the image is built, so that a run starts about 40% faster.
* The 26 samples of the ZUGFeRD 2.6 profile EN 16931 are test invoices (`2017/cii/zugferd/2.6/en16931` in `phlox-testfiles`, `MockPhloxTestFiles.getCiiD16BZugferd26Files`), three of them with reference files.
* A tab in a value of the invoice is shown as a space in the PDF, as in HTML, instead of `?`.
* A ZUGFeRD / Factur-X PDF is no longer created if an attached document (`--embed-attachments`) has a format that Factur-X does not permit (only PDF, TXT, GIF, TIFF, JPG, CSV, XML, JSON, XLS, XLSX and ODS), or a MIME type that does not match its content (BR-HYBRID-19 of ZUGFeRD 2.6).
  `PdfRenderContext.setForceAttachments`, the theme key `pdf.forceAttachments` and `--force-attachments` in the CLI embed it anyway.
* An attached document named like the invoice XML of any ZUGFeRD generation (`factur-x.xml`, `xrechnung.xml`, `zugferd-invoice.xml`, `ZUGFeRD-invoice.xml`, ignoring case) gets `.orig` before its extension, e.g. `factur-x.orig.xml`, in every PDF.
* `fx:Version` stays `1.0` for the XRECHNUNG profile, although ZUGFeRD 2.6 asks for the XRechnung version; see the README.
* The ZUGFeRD / Factur-X PDFs of the tests are checked with kaltblut 1.1.0 against the rules of ZUGFeRD 2.3.2 and of ZUGFeRD 2.6 (Factur-X 1.10, applies from 2027-01-04).

**Security**

* A link target that contains invoice data can no longer become a link to anything but an absolute `http://`, `https://` or `mailto:` target, in HTML and in PDF alike.
  HTML, PDF and text now share `PhloxLinkHelper.isSafeLink`.
  Relative targets (such as `//host`, `../path` or `#anchor`) are no longer links in HTML, and the PDF no longer follows the JVM-wide scheme list of ph-pdf-layout, so `tel:`, `ftp:` and `ftps:` stay plain text there.

0.6.1 — 2026-11-04

**Functionality**

* `phlox-testfiles` is now published to Maven Central as well.

0.6.0 — 2026-11-03

**Functionality**

* All data of the XML that is valid under the EN 16931 rules now appears in the output of the default template (PDF, HTML and text): a reader, the model and the template must not drop a value, and every occurrence of a repeated element is shown.
  `PdfAllDataShownTest` in `phlox-pdf` enforces this over all test invoices with an explicit list of exceptions, and changes the value of each XPath once to prove that it reaches the PDF.
* The default template now shows all BTs.
  New in the output: BT-32-1 (seller tax registration scheme), BT-128, BT-132, BT-133, BG-26 with BT-134 and BT-135 (per invoice line) and BT-193-1.
* `cbc:InstructionNote` of a payment means, `cbc:NetworkID` of a card account and the line level `ram:TotalAllowanceChargeAmount` are shown as additional terms, although they are no terms of EN 16931.
* A character that a font does not have, which the PDF shows as `?`, starts an action: `PdfRenderContext.setMissingCodePointCallback`.
  Without a callback the first one of a document is logged as a warning.
  This holds for all fonts.
* New terms: BT-11-1 project name (`getProjectName`), BT-122-1 document type other than `916` (`PhloxSupportingDocument.getDocumentTypeCode`) and BT-179-1 line identifier (`PhloxThirdPartyCharge.getLineID`).
  The MIME type of an attachment (BT-125-1) is shown next to the file name.
* Spanish labels (`phlox-labels_es.properties`, `--lang es` in the CLI).
  The terminology follows the Spanish names of the EN 16931 terms in Annex I of Orden HAC/1028/2026.
  Contributed by @greedwhale in [#2](https://github.com/phax/phlox/pull/2).
* Dutch and French labels (`phlox-labels_nl.properties`, `phlox-labels_fr.properties`, `--lang nl` and `--lang fr` in the CLI).
  The BG and BT terminology follows the translated EN 16931-1:2026 published by the Belgian NBN.
  Contributed by @Karting06 in [#4](https://github.com/phax/phlox/pull/4).
* QR codes in templates: `![alt](qrcode:text)` shows the percent-encoded text as a QR code (UTF-8, error correction level M, in HTML and PDF; the alternative text in plain text).
  The new modifier `url` encodes a value for it: `![Link](qrcode:https://example.org/{{BT-1 | url}})`.
  Requires ZXing `core` in `phlox-template`.
  See [[Template Language]].
* EPC QR code ("GiroCode") in the default template: an invoice in EUR that can be paid by SEPA credit transfer now shows a QR code in the payment block, built according to EPC069-12 v3.1.
  The rules and how to use `epc_payload` in a custom template are in [[Template Language]].
  New label: `section.payment.epcqrcode`.
* Amounts and percentages are no longer rounded: a unit price of `0.1212` stays that.
  The fraction digits are now a minimum, so the options are renamed: `setAmountMinFractionDigits`, `setPercentMinFractionDigits`, the theme keys `amountMinFractionDigits` and `percentMinFractionDigits`, and the CLI options `--amount-min-fraction-digits` and `--percent-min-fraction-digits`.
  The old names are gone.
* The item price base quantity (BT-149) is always shown, also if it is 1.
* `dateStyle` of the format options now has an effect: the modifier `date` without argument uses it, and the default template shows all dates that way.
  The default is `LONG`, so the output of the default template only changes for the two dates that were medium (BT-26 and BT-218).
  `date:short` and the like stay explicit.
* New theme part `text` with the key `lineWidth`, new CLI option `--line-width`.
* New keys of the theme part `pdf`: `pdfALevel`, `pdfUA`, `embedAttachments` and `documentCreationDateTime`.
  The command line keeps them unless an option names another value.

**Security**

* Invoice data can no longer forge layout tags.
  A note like `[[PHLOX:ROW=x]]` could change the layout, make the PDF layout take exponential time, overflow the stack, abort the rendering or fill the memory of a server.
  Sentinels now use the noncharacter U+FDD0, which is removed from every invoice value, also with `raw`.
  See [[Template Language]].
* Groups and rows can be nested up to 16 levels (`PhloxTemplatePostParser.MAX_GROUP_DEPTH`).
* Markdown block injection: leading white space in a value no longer defeats the escaping of headings, lists and thematic breaks, it can no longer indent a code block, a line of `=` can no longer turn the line above into a heading, and a `)` can no longer end a link destination.
  Leading white space of a value is dropped now.
* The EPC QR code no longer takes quadratic time on a long run of spaces in BT-83, BT-85 or a name.
* The PDF writer no longer takes quadratic time on a long run of currency symbols or spaces.
  The fix is in ph-pdf-layout 8.4.1.
* A `classpath:` image must have the file extension of an image.
  A warning about `| raw` with invoice data is in [[Template Language]].
* Curly braces in a value are shown as they are in the PDF, and no longer as round ones.
  They are escaped now, so a brace cannot start a directive of the rich text.
  This needs ph-pdf-layout 8.4.2.
* Values of the invoice in the log messages of phlox and in the warnings of the readers go through the new `PhloxLogHelper.sanitise`, which replaces newlines and control characters and caps the length, so they cannot forge log lines.
* The plain-text output removes control characters (C0 except line feed and tab, DEL, C1) and the bidirectional controls U+202A to U+202E and U+2066 to U+2069 from every text, so an invoice cannot send terminal escapes or reorder an IBAN.
  The marks U+200E and U+200F stay.
* The PDF writer reads the size of an image before it decodes the pixels.
  Images above 25 million pixels and damaged images are skipped with a warning, also if the decoder fails with something else than an `IOException`.
* Embedded attachments get a safe base name instead of the file name of the invoice, and a MIME type with an invalid syntax becomes `application/octet-stream`.
* The input-size responsibility of embedders is documented in [[Source Readers]] and [[Output Writers]], and that a theme is trusted input in [[Themes]].

**API**

* New `PhloxAdditionalTerm` and `additionalTerms ()` on `PhloxInvoice`, `PhloxSeller`, `PhloxBuyer`, `PhloxPaymentInstructions` and `PhloxInvoiceLine`: the first occurrence of a term stays in its field, every other value (second contract, invoicing period, delivery, payment means, card, mandate, price allowance, tax registration, ...) is an additional term.
  A custom template shows them with `{{#additional_terms}}{{term | label}}: {{value}}{{/additional_terms}}`, and loses them without it.
  New modifier `label`.
* New API: `UblInvoiceReader.readInvoice` and `readCreditNote` with an `ErrorList`, the public constructor `UblInvoiceReader ()`, `PhloxSupportingDocument.isEmpty ()`, `PhloxCreditTransfer.isEmpty ()`, `PhloxCreditTransfer.getPaymentMeansCode ()` (filled by all readers), `PhloxReaderHelper`, `PhloxSpanNode`, `PhloxPageMarginNode`, `PhloxPageNumberNode`, the page header and footer switches of `AbstractRenderContext`, and `AbstractPhloxAstVisitor.visitSpan`, `visitPageMargin` and `visitPageNumber`, which a visitor of its own must implement.
* HTML and TEXT share `PhloxLinkHelper.isSafeLink`; `PhloxAttachment.createLogo` and `getImageMimeCodeOrNull` are the shared logo handling.
  An SVG logo now has the right MIME type.
* `PhloxTemplate.localize` has an overload with the annotation, which is part of the cache key.
* `RenderContext` copies no longer share the `PhloxFormatOptions` with their source (`PhloxFormatOptions.getClone ()`), so applying a theme to a copy does not change the original.
* Removed the classes from `phlox-default.tcss` that no template and no writer uses, among them `totals-due`, and the block style `totals-due` of `PdfRenderContext`.
  A custom template that relied on one needs its own rule.
  The unused labels `section.totals.title`, `.subtotal`, `.vat` and `.total` are gone from all bundles.

**Readers**

* UBL: an additional supporting document (BG-24) without a description (BT-123) no longer fails with an `IndexOutOfBoundsException` (UBL 2.1 and 2.5).
  Reported in [#5](https://github.com/phax/phlox/issues/5).
* The readers of UBL 2.1 and CII D16B read the terms of the 2026 model where their XSD has the element, among them `cbc:IssueTime`, the VAT exchange rate, the line references, BG-35, BG-36, BG-37, BG-39 and the exemption reason of allowances, charges and lines.
* Documents of the 2017 binding read with `--en-version 2026`, `fromUbl25 ()` or `fromD25A ()` keep `cbc:Note`, `cbc:BuyerReference`, `PaymentMeans/PaymentDueDate` of a credit note, `ram:BuyerReference` and `ram:ID` in addition to the elements of the binding.
* A date that cannot be read, an unsupported date format and the time of a date with format `208` are shown as text, a time of UBL without an offset as well.
  In CII the first two are warnings in the `ErrorList` instead of log messages, and D16B reads format 208.
* CII: date format 103 no longer depends on the default locale of the JVM, and reads ISO weeks with Monday as day 1, as UNTDID 2379 defines.
* XSD errors are in the `ErrorList` of the readers, as `IInvoiceReader` promises, and no longer in the log.
  Which documents are rejected does not change; the first error ends the reading.
* All readers trim all texts and add no empty rows.
  CII D16B prefers `GlobalID` for BT-60, as it does for BT-71.
* BT-20: every payment terms element of the source gives its own entry in all four readers.
  UBL 2.1 kept only the first one, CII D16B joined them into one text.
* A bank assigned creditor identifier (BT-90) without a mandate reference (BT-89) is kept in all four readers.
  It joins BG-19 if a payment means is a direct debit (code 49 or 59) or, in CII, there is a payer account.
  Otherwise, as on a credit transfer invoice, it is shown as a plain line and creates no direct debit block.
  In UBL it was lost before, in neither BT-29 nor BT-90.
  A SEPA creditor identifier in UBL stays out of BT-29 and BT-60.
* BT-8 has one value for both syntaxes: the CII readers map their code to the UNTDID 2005 code of the UBL binding (5 to 3, 29 to 35, 72 to 432).
* UBL: BT-3 now decides the document kind, as in CII.
  A UBL `Invoice` with BT-3 = 381 is shown as a credit note and gets no EPC QR code.
  The root element only decides if BT-3 is missing or unknown, an unknown code adds the same warning as in CII.
* UBL: the filler `None` of the binding and the filler `NA` of Peppol are treated as not present for BT-13, BT-132, BT-190, BT-192, BT-199 and BT-201.
* UBL: BT-128 needs the document type code 130.
  A line `DocumentReference` with another code is no longer shown as the object identifier.
* UBL 2.1: a VAT subtotal in another currency is no longer ignored with a warning, but shown with its currency.
  An amount of a VAT breakdown with BT-184 shows that currency instead of the symbol of BT-5.
* UBL 2.1 credit note: BT-18 is read from `cbc:DocumentType` = `ATS`, as the binding says.
  `ATS` in `cbc:DocumentTypeCode` no longer counts.
* UBL 2.5 credit note: BT-18 is also read from `cbc:DocumentType` = `ATS`, the form of the 2017 binding that the migration table of the 2026 binding accepts.
  It was shown as a supporting document (BG-24) before.
* UBL: the currency of the taxable amount (BT-116-1, `cbc:TaxableAmount/@currencyID`) was lost.
  If it differs from the currency of the breakdown (BT-184 or BT-5), it is set in the new field `PhloxVatBreakdown.getTaxableAmountCurrency ()` and the default template shows the taxable amount with it.
* UBL 2.1 credit note: an `AdditionalDocumentReference` with only an ID is BT-11, as the binding has no `cac:ProjectReference` there.
  The first one wins; any others stay in BG-24.
* UBL 2.5: a line charge code without `@listID` is BT-193 if it is only part of UNTDID 5153, because the binding allows to omit BT-193-1.
  A code of both lists stays BT-145.
* CII: `DepartmentName` is shown together with `PersonName` for BT-41 and BT-56, and BT-84 and BT-91 keep `ProprietaryID` next to `IBANID`.
* CII: a payment card (BG-18) in another payment means than the first one is no longer lost, a payment card alone now creates BG-16, and the check for a direct debit looks at all payment means.
* CII: a supporting document with another type code than 916 is no longer dropped.
  Only 50 (BT-17) and 130 (BT-18) are excluded.
* CII D16B: the document kind comes from `EEN16931InvoiceTypeCode` like in D25A.
  BT-3 = 502 and 503 are credit notes now.
* CII D16B: BT-91 without BT-89, BT-83 without a payment means.
* CII D25A: BT-184 is only set if it differs from BT-5, as in UBL.

**Templates**

* Page header and footer: `{{header}}` … `{{end}}` and `{{footer}}` … `{{end}}` with `{{page}}` and `{{pages}}`.
  The PDF shows them on every page, the HTML on every printed page through CSS page margin boxes; plain text has none.
  The default template has a header with the seller and the invoice number from the second page on, and a footer with the invoice number and "Page 1 of 2" on every page, so all PDF and HTML output changes.
  `setShowPageHeader`, `setShowPageFooter`, `setShowPageHeaderOnFirstPage` and `setShowPageFooterOnFirstPage`, the theme keys of the same names and `--no-page-header`, `--no-page-footer`, `--page-header-on-first-page` and `--page-footer-on-first-page` change that.
  New labels `page.footer.page` and `page.footer.of`, new block styles `page-header` and `page-footer`.
  See [[Template Language]].
* Templates are checked at load time for whether they show all BTs: `EPhloxTemplateCoverageMode.WARN` logs the missing BTs (the default), `REJECT` refuses the template with a `PhloxTemplateException` of the new stage `LOAD`.
  The mode is an additional parameter of `PhloxTemplate.fromString`, `fromClasspath` and `fromFile`; `--template-coverage` in the CLI.
  `PhloxTemplate.getMissingBTs ()` lists the gaps, `PhloxTemplate.checkCoverage (...)` applies a mode to a loaded template.
  See [[Template Language]].
  Implements [#6](https://github.com/phax/phlox/issues/6).
* A template with an unknown placeholder or an unknown modifier now fails when it is loaded, with a `PhloxTemplateException` of stage `LOAD`, also if the invoice has no such value.
  The same holds for `{{.}}`, `{{this}}`, a partial and a change of the delimiters, which never worked as intended.
* Failures while loading a template have the stage `LOAD`, also a template that JMustache cannot compile.
* The height of any image can be set in the image title: `![alt](url "height-px:120")`, the same size in HTML and PDF.
  An image title with any other content is now an error.
* Text colour and text background in a template: `{{color:#rrggbb}}` … `{{endcolor}}` and `{{bg:#rrggbb}}` … `{{endbg}}`, in HTML and PDF, without a theme.
  See [[Template Language]].
* New modifier `codespan` for a code span that shows a value as it is: `_` no longer shows as `\_`, and a backtick cannot end the span.
  The default template uses it for BT-84, BT-89 and BT-91.
* `{{#BG-22}}` on a single object now opens a scope, and is skipped if the BG has no content at all; `{{?BG-22}}` tests the same condition.
* `{{..X}}` no longer crashes if X has no value anywhere.
* `{{group:}}`, `{{row:}}` and `{{end}}` next to text are dropped with a warning instead of showing up in the output, and a template without any content for an invoice gives a clear `PhloxTemplateException` in all formats.
* Page breaks at the start and at the end of the document are removed in all formats, so a `{{pagebreak}}` in a loop leaves no empty page.
  `{{pagebreak}}` next to text logs a warning.
* Default template: phone and e-mail of a contact (BT-42, BT-43, BT-57, BT-58) are shown without a contact name, and BT-6 without BT-111.
  BT-158-2 is registered and shown with BT-158.
  BT-8 shows the name of the code (`code:vatpointdate`).

**Output**

* `AbstractRenderContext.setAnnotateBtIDs` works now, and `PhloxFormatOptions.setNegativeStyle` as well.
* Several classes on one block work in HTML and PDF: `{{class:a b}}` or two tags.
  `PhloxTemplateAst.getBlockClasses (node)` returns them, and in PDF all block styles apply (`PdfBlockStyle.getOverlaidWith`).
* `data:` images are shown in PDF too and keep their alternative text in HTML.
  Only `image/*` is accepted.
* A label that is missing in a language falls back to English.
* The alternative texts of the logo and of images without one are translated (`image.alt.logo`, `image.alt.default`).
* HTML: `HtmlRenderContext.setEmitDoctype (false)` really omits the doctype.
* HTML: `setEmbeddedStylesheet (false)` only drops the default stylesheet: custom stylesheet, CSS variables and fonts stay.
* HTML: the `<html>` element has a `lang` attribute with the language of the render context.
* HTML: `{{class:}}` works on code blocks.
* HTML: sized images no longer log a warning of ph-css.
* HTML honours `position` and `fontSize` of the user watermark, and `repeatPerPage` works: with `false` the PDF has the watermark on the first page only, and HTML uses `position: absolute`.
  What the program watermark uses is documented in [[Watermarking]].
* PDF: a block that must not be split and is higher than a page no longer makes the whole PDF fail with "Internal error rendering PDF".
  Headings, rows, table rows and `keepTogether` groups are split in that case, one very long word wraps in its table column, and an image is limited to the height of a page.
* PDF: `{{pagebreak}}` in a group splits the group, also nested stacked groups, and every part keeps the style of its group.
  In a row, list or block quote it is ignored with a warning.
* PDF: block styles apply to tables, lists, block quotes, code blocks and `{{row:}}`, the padding and the lines of a style to table rows, and groups pass their font size and bold to their blocks.
  So the amount due of the default template is bold now.
* PDF: code blocks use the font family when one is set, so PDF/A with `--font` and a fenced block works.
  Courier is only used with the standard fonts.
* PDF: inline raw HTML is shown as text, as in the other formats.
* PDF: a template that gives no PDF content at all, for example only an SVG image, fails with a clear `PhloxRuntimeException`.

**CLI**

* New options `--annotate-bt-ids`, `--date-style`, `--amount-min-fraction-digits`, `--percent-min-fraction-digits`, `--negative-style` and `--creation-date-time`.
* New options `--no-page-header` and `--no-page-footer` leave out the page header or footer of the template, and `--page-header-on-first-page <true|false>` and `--page-footer-on-first-page <true|false>` decide whether they are on the first page too (default: header `false`, footer `true`).
  They work for `PDF` and `HTML`.
* `--watermark` merges over the watermark of the theme, and `--watermark-opacity` and `--watermark-rotation` work on it on their own; without any watermark they are an error.
* `-l` with a language other than `en`, `de`, `es`, `fr` and `nl` is an error (new: `DefaultPhloxLabelResolver.isSupportedLocale`), and the `--font` options are an error with `TEXT`.
* The warnings of the reader go to stderr, and on a failure the errors line by line.
  The exit code does not change.
* The decision between UBL and CII uses the root element of the parsed document instead of a text search: a UBL note that contains `rsm:CrossIndustryInvoice` no longer sends the document to the CII reader.
* Malformed input is logged once and not twice.

**Dependencies**

* Updated to en16931-basics 1.0.4, ph-css 8.3.0, ph-pdf-layout 8.4.3 and kaltblut 0.9.6 (tests only).
  Spanish and French names of the code lists are used.
* `pdfcompare`, `commons-cli` and `config` are no longer dependencies of `phlox-pdf` at runtime, so they are not in the CLI JAR any more.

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
* Project bootstrapped in specification phase.
  See [[Architecture Overview]] for the shape and [[Roadmap]] for the content of this release.
* Three-stage pipeline: source readers (UBL, CII) → intermediate model (`PhloxInvoice`) → output writers (HTML, PDF, plain text).
* Initial language support: English and German.
