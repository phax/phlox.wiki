# Configuration Properties

`phlox` itself is **stateless** — it reads no configuration files at startup. All tuning is done by passing values to one of the output-specific subclasses of `AbstractRenderContext` at render time.

This page lists every knob a caller can turn.

## Context-class hierarchy

```
AbstractRenderContext       (phlox-api — syntax-neutral knobs only; abstract)
   ├─ HtmlRenderContext     (phlox-html — adds CSS/stylesheet options)
   ├─ PdfRenderContext      (phlox-pdf  — adds page-size/margin/font options)
   └─ TextRenderContext     (phlox-text — adds the line width)
```

Each writer's `writeTo(...)` accepts its own context subtype, so the compiler rejects accidental mixups like passing a `PdfRenderContext` to the HTML writer. The base class lives in `phlox-api` so it never pulls `ph-pdf-layout` or `ph-oton-html` types onto the API classpath.

## `AbstractRenderContext` (phlox-api)

Shared by every writer.

| Setter | Type | Default | Effect |
|--------|------|---------|--------|
| `setLocale(Locale)` | `Locale` | `Locale.ENGLISH` | Selects the resource bundle for labels and the formatter for dates/amounts/percents. See [[Localization]]. |
| `setFormatOptions(PhloxFormatOptions)` | `PhloxFormatOptions` | `PhloxFormatOptions.defaults()` | Per-call overrides for the date style, the fraction digits and the style of negative amounts, see [`PhloxFormatOptions`](Configuration-Properties#phloxformatoptions). |
| `setLogo(PhloxAttachment)` | `PhloxAttachment` | `null` | Image to draw in the header. Each writer adapts it to its medium (HTML data-URI, PDF `PLImage`, plain text the alternative text, e.g. `[Logo]`). |
| `setLabelResolver(IPhloxLabelResolver)` | `IPhloxLabelResolver` | `DefaultPhloxLabelResolver.INSTANCE` | Replace the resource-bundle lookup with a custom one (useful for branding). |
| `setAnnotateBtIDs(boolean)` | `boolean` | `false` | When true, every label is suffixed with its EN 16931 ID (`Invoice number [BT-1]`). Debug aid. |
| `setShowPageHeader(boolean)`, `setShowPageFooter(boolean)` | `boolean` | `true` | Show the page header and footer of the template (`{{header}}`, `{{footer}}`): in PDF on every page, in HTML on every printed page. Plain text has no pages. See [[Template Language]]. |
| `setShowPageHeaderOnFirstPage(boolean)`, `setShowPageFooterOnFirstPage(boolean)` | `boolean` | `false` for the header, `true` for the footer | Show them on the first page too. |
| `setUserWatermark(WatermarkSpec)` | `WatermarkSpec` | `null` | A caller-defined watermark drawn on every page ("DRAFT", "PRELIMINARY", ...). Separate from the library's program watermark. See [[Watermarking]]. |
| `setTemplate(IPhloxTemplate)` | `IPhloxTemplate` | `null` | Optional custom `.ptpl` template. When set, `HtmlInvoiceWriter`, `PdfInvoiceWriter` and `TextInvoiceWriter` render through it (`HtmlTemplateEmitter` / `PdfTemplateEmitter` / `TextTemplateEmitter`); when `null`, they use the default template (`PhloxTemplate.getDefault ()`). The `IPhloxTemplate` marker interface lives in `phlox-api`; the parser implementation lives in the `phlox-template` module. Whether a template that does not show all BTs is accepted is decided when it is loaded, not here. See [[Template Language]]. |

All setters return the **concrete** context type (Helger `IMPLTYPE` pattern), so fluent chains stay typed across the hierarchy:

```java
final HtmlRenderContext aCtx = new HtmlRenderContext ()
    .setLocale (Locale.GERMAN)        // returns HtmlRenderContext, not AbstractRenderContext
    .setEmbeddedStylesheet (false);   // HTML-only setter still in chain
```

## `HtmlRenderContext` (phlox-html)

Inherits all `AbstractRenderContext` knobs and adds:

| Setter | Type | Default | Effect |
|--------|------|---------|--------|
| `setCssClassPrefix(String)` | `String` | `"phlox-"` | Prefix applied to every CSS class emitted by `HtmlInvoiceWriter`. |
| `setEmbeddedStylesheet(boolean)` | `boolean` | `true` | Embed the default stylesheet in the `<style>` block; when false it is left out and the caller supplies it externally. The custom stylesheet, the CSS variables and the fonts are still written. |
| `setFontFamily(HtmlFontFamily)` | `HtmlFontFamily` (regular, bold, italic and bold italic font file) | `null` (the font stack of the default stylesheet) | Fonts that are embedded as `@font-face` rules with `data:` URIs and used for the body, independent of `EmbeddedStylesheet`, see [[Styling]]. |
| `setCustomStylesheet(String)` | `String` | `null` | Additional CSS text appended after the default stylesheet, independent of `EmbeddedStylesheet`. |
| `setEmitDoctype(boolean)` | `boolean` | `true` | When false, `writeAsString` and `writeTo` write just the `<html>...</html>` subtree without `<!DOCTYPE html>` — useful for embedding. |
| `putCssVariable(String, String)` | name including `--`, value | none | A CSS custom property written into the page after the default stylesheet, e.g. `--phlox-accent`. The name must match `--[A-Za-z0-9_-]+`, the value must not contain `;`, `{`, `}` or `<`; otherwise an `IllegalArgumentException` is thrown. Written independent of `EmbeddedStylesheet`. |

`applyTheme (PhloxTheme)` applies the `common` part, the variables (as CSS custom properties) and the `html` part of a theme, see [[Themes]].

## `PdfRenderContext` (phlox-pdf)

Inherits all `AbstractRenderContext` knobs and adds:

| Setter | Type | Default | Effect |
|--------|------|---------|--------|
| `setPageSize(PDRectangle)` | `org.apache.pdfbox.pdmodel.common.PDRectangle` | `PDRectangle.A4` | Page size. |
| `setMargins(MarginSpec)` | `com.helger.pdflayout.spec.MarginSpec` | 20 mm on all sides | Page margins. |
| `setFontFamily(PdfFontFamily)` | `PdfFontFamily` (regular, bold, italic and bold italic font) | `PdfFontFamily.STANDARD` (Helvetica) | The fonts of the output. The standard fonts only contain the characters of Western European languages; a text in Cyrillic, Greek or another script needs a font with these characters, see [[Styling]]. The three fonts below switch to the new family, so call it first. |
| `setMissingCodePointCallback(IPLMissingCodePointCallback)` | callback of `ph-pdf-layout` | `null` (a warning in the log for the first character) | Called once per font and character for a character that the font cannot show and that appears as `?`. An exception of the callback ends the rendering. |
| `setBodyFont(FontSpec)` | `com.helger.pdflayout.spec.FontSpec` | Helvetica 10pt black | Default font for body text. |
| `setHeaderFont(FontSpec)` | `FontSpec` | Helvetica-Bold 8pt in the muted colour of the palette | Default font for section headings. |
| `setTableHeaderFont(FontSpec)` | `FontSpec` | Helvetica-Bold 7.5pt in the muted colour of the palette | Font for table column headers (line table, VAT breakdown). |
| `setPalette(PdfPalette)` | `PdfPalette` (ink, muted, faint, rule, wash, accent, accent wash) | `PdfPalette.DEFAULT` | The colours of the default layout. Registers the block styles of the default template again and resets the header font and the table header font, so call it before these are changed. |
| `putBlockStyle(String, PdfBlockStyle)` | `PdfBlockStyle` (fill and text colour, padding, top and bottom border, font size, bold, width percent, keep together; from `PdfBlockStyle.builder ()`) | The styles of the default template (`kind`, `label`, `muted`, `party-name`, `rule`, `head-logo`, `totals-col`, `totals`, `due`, `pay`, `foot`, `page-header`, `page-footer`) | Look of the template blocks and table rows marked with `{{class:name}}`, `{{group:name}}` or `{{row:name}}`. A class without a style is logged at DEBUG and rendered unstyled. |
| `setPdfALevel(EPdfALevel)` | `com.helger.pdflayout.pdfa.EPdfALevel` | `null` (no PDF/A) | PDF/A level of the output: `PDF_A_2B`, `PDF_A_2U`, `PDF_A_3A` (tagged PDF), `PDF_A_3B` or `PDF_A_3U`. Requires a font family other than `PdfFontFamily.STANDARD`. See [[PDF/A and ZUGFeRD|PDF-A]]. |
| `setDocumentCreationDateTime(ZonedDateTime)` | `java.time.ZonedDateTime` | `null` (the current time) | Creation date of the PDF metadata. A fixed value makes the output reproducible. |
| `setPdfUA(boolean)` | `boolean` | `false` | Create a PDF/UA-1 (accessible, tagged PDF with the PDF/UA identification). Can be combined with any PDF/A level. Requires a font family other than `PdfFontFamily.STANDARD`. |
| `setEmbedAttachments(boolean)` | `boolean` | `false` | Embed the attached documents (BT-125 of BG-24) with the relationship `Supplement`. The file name is reduced to a safe base name, a missing or duplicate one is replaced by a unique one, and a MIME type with an invalid syntax becomes `application/octet-stream`. Requires PDF/A-3. |
| `setEmbeddedSource(PdfEmbeddedSource)` | `PdfEmbeddedSource` | `null` (nothing embedded) | Source XML embedded into the PDF: `PdfEmbeddedSource.ofSource (bytes, fileName)` (relationship `Source`) or `PdfEmbeddedSource.ofFacturX (bytes)` (ZUGFeRD / Factur-X). Requires PDF/A-3. |

These setters expose `ph-pdf-layout` types directly — fine because `PdfRenderContext` lives in `phlox-pdf`, which already depends on that library.

`applyTheme (PhloxTheme)` applies the `common` part, the colours and the `pdf` part of a theme, see [[Themes]].

## `TextRenderContext` (phlox-text)

Inherits all `AbstractRenderContext` knobs and adds:

| Setter | Type | Default | Effect |
|--------|------|---------|--------|
| `setLineWidth(int)` | `int` (&ge; 0) | `80` | Width in characters at which paragraphs are wrapped; `0` means no wrapping. Tables are never wrapped. |

`applyTheme (PhloxTheme)` applies the `common` part of a theme and `text.lineWidth`.

## `PhloxFormatOptions`

Optional fine-tuning of locale-driven formatting. Held by `AbstractRenderContext.setFormatOptions(...)`; shared across writers.

| Setter | Type | Default | Effect |
|--------|------|---------|--------|
| `setDateStyle(FormatStyle)` | `FormatStyle` | `FormatStyle.LONG` | Date format of the `date` modifier without argument (e.g. `MEDIUM` = `Mar 14, 2025` / `14.03.2025`). |
| `setAmountMinFractionDigits(Integer)` | `Integer` | `null` (use currency default) | Minimum number of decimal places (an amount that has more shows them, nothing is rounded) for amounts. |
| `setPercentMinFractionDigits(int)` | `int` | `2` | Minimum decimal places for VAT rates and discount percentages; a value that has more shows them. |
| `setNegativeStyle(ENegativeStyle)` | `ENegativeStyle` | `MINUS_SIGN` | `MINUS_SIGN` (`-1.234,56`) or `PARENTHESES` (`(1.234,56)`). |

## Reusing a configuration across formats

A small helper on each subclass copies the base settings into the other subclass:

```java
final HtmlRenderContext aHtmlCtx = new HtmlRenderContext ()
    .setLocale (Locale.GERMAN)
    .setAnnotateBtIDs (true);

// Same shared settings, different output-specific extras:
final PdfRenderContext aPdfCtx = PdfRenderContext.copyFrom (aHtmlCtx)
    .setHeaderFont (new FontSpec (PreloadFont.REGULAR_BOLD, 14f));
```

`copyFrom(AbstractRenderContext)` is a static factory on each subclass, built on `copyBaseFieldsFrom(AbstractRenderContext)`; it copies only the base fields and leaves the format-specific knobs at their defaults.

## Worked example

```java
final PdfRenderContext aCtx = new PdfRenderContext ()
    .setLocale (Locale.GERMAN)
    .setAnnotateBtIDs (false)
    .setFormatOptions (new PhloxFormatOptions ()
        .setDateStyle (FormatStyle.LONG)
        .setNegativeStyle (ENegativeStyle.PARENTHESES))
    .setHeaderFont (new FontSpec (PreloadFont.REGULAR_BOLD, 14f));

new PdfInvoiceWriter ().writeTo (aInvoice, aCtx, aOutputStream);
```

## Program watermark — set once, not per-render

`PhloxProgramWatermark.setInstance(...)` (in `phlox-api`) installs a library-wide attribution watermark that all writers draw on every output. It is **not** part of `AbstractRenderContext` because it is a distribution-time choice, not a render-time one:

```java
// Typically called once at JVM startup — e.g. from a commercial distribution's bootstrap:
PhloxProgramWatermark.setInstance (null);          // suppress entirely
// or
PhloxProgramWatermark.setInstance (WatermarkSpec.text ("ACME Invoicing v4.2").setOpacity (0.35f).setFontSizePt (6f));
```

The open-source build ships with a small low-opacity attribution in the corner; the commercial build typically replaces or suppresses it. See [[Watermarking]] for the full design and the rendered appearance in HTML vs PDF.

## Command line (`phlox-cli`)

`PhloxCli` (`java -jar phlox-cli-full.jar`) fills a render context from its options. They win over the values of a theme.

| Option | Default | Effect |
|--------|---------|--------|
| `-i`, `--in <file>` | stdin | Input invoice XML. |
| `-o`, `--out <file>` | stdout | Output file. Required for `PDF`. |
| `-f`, `--format <format>` | `HTML` | `HTML`, `PDF` or `TEXT`. |
| `-s`, `--syntax <syntax>` | `AUTO` | Source syntax: `AUTO` (parses the document and looks at the root element, so a note that mentions `rsm:CrossIndustryInvoice` has no influence), `UBL` or `CII`. |
| `--en-version <version>` | `auto` | EN 16931 edition of the input: `auto` (reads BT-24), `2017` or `2026`. |
| `-l`, `--lang <code>` | the language of the theme, else `en` | Output language: `en`, `de`, `es`, `fr` or `nl`, optionally with a country like `de-AT`. Any other language is an error (exit code 2). |
| `-t`, `--template <template>` | `default` | `default`, `classpath:<path>` or the path of a `.ptpl` file. |
| `--template-coverage <mode>` | `WARN` | What to do with a template that does not show all BTs: `WARN` or `REJECT`. |
| `--theme <file>` | none | A JSON theme, see [[Themes]]. |
| `--logo <file>` | none | Logo image (PNG, JPEG or GIF). |
| `--font <file>` | none | Regular font file (TTF or OTF; WOFF and WOFF2 for HTML only) for HTML and PDF. Needed for PDF/A and for characters outside Western European languages. The font options are an error with `TEXT` (exit code 2). |
| `--font-bold <file>`, `--font-italic <file>` | the regular font | Bold and italic font files. Require `--font`. |
| `--font-bold-italic <file>` | the bold font | Bold italic font file. Requires `--font`. |
| `--watermark <text>` | the theme, else none | User watermark text, see [[Watermarking]]. All other settings of a watermark in the theme stay. |
| `--watermark-opacity <value>` | the theme, else `0.10` | Opacity from 0.0 to 1.0, for `--watermark` or the watermark of the theme. Without either it is an error (exit code 2). |
| `--watermark-rotation <degrees>` | the theme, else `-45` | Rotation in degrees, likewise. |
| `--line-width <characters>` | the theme, else `80` | `TEXT` only: width at which paragraphs are wrapped; `0` means no wrapping. |
| `--annotate-bt-ids` | off, or the theme | Show the Business Term number after each label, like `Invoice number [BT-1]`. |
| `--no-page-header` | the theme, else shown | PDF and HTML: leave out the page header of the template (seller and invoice number). |
| `--page-header-on-first-page <true\|false>` | the theme, else `false` | PDF and HTML: show the page header on the first page too. |
| `--no-page-footer` | the theme, else shown | PDF and HTML: leave out the page footer of the template (invoice number and page number on every page). |
| `--page-footer-on-first-page <true\|false>` | the theme, else `true` | PDF and HTML: show the page footer on the first page too. |
| `--date-style <style>` | the theme, else `LONG` | Style of formatted dates: `SHORT`, `MEDIUM`, `LONG` or `FULL`. |
| `--amount-min-fraction-digits <n>` | the theme, else the digits of the currency | Minimum fraction digits of amounts; must not be negative. |
| `--percent-min-fraction-digits <n>` | the theme, else `2` | Minimum fraction digits of percentages; must not be negative. |
| `--negative-style <style>` | the theme, else `MINUS_SIGN` | Negative amounts: `MINUS_SIGN` or `PARENTHESES`. |
| `--creation-date-time <value>` | the theme, else the current time | `PDF` only: creation date and time in the metadata, ISO 8601 with offset like `2026-11-01T10:15:30+01:00`. A fixed value makes the output reproducible. |
| `--pdfa`, `--pdfua`, `--embed-source`, `--embed-attachments`, `--force-attachments`, `--zugferd`, `--zugferd-profile` | off | PDF only, see [[PDF/A and ZUGFeRD|PDF-A]]. |
| `-h`, `--help`, `-V`, `--version` | | Show the help or the version. |

The warnings of the reader go to stderr, and so does each error if the input cannot be parsed. Control characters in them are replaced and the length is capped, because they can contain values of the invoice. A warning does not change the exit code.

| Exit code | Meaning |
|-----------|---------|
| `0` | Success. |
| `1` | The input could not be parsed, or an unexpected error such as a failed write of the output file. |
| `2` | Invalid usage: an unknown option or value, an unsupported language, an option that does not fit the format, a missing input, font or logo file, an invalid theme or template, PDF without `--out`, or a failed rendering. |

## What `phlox` does **not** configure

- **No system properties.** Nothing reads `System.getProperty(...)`.
- **No environment variables.** Same.
- **No `application.properties`.** `phlox` does not depend on `ph-commons` config or Spring.
- **No service-loader knobs.** Readers and writers are instantiated by the caller directly.

The intent: `phlox` should be safe to embed inside any host application without inheriting global state.
