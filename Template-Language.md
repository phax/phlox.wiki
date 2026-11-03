# Template Language

`phlox` ships with a small **template language** that lets a caller customise the rendered invoice without writing Java. One template produces HTML, PDF and plain text — the template is the **single source of truth** for layout and styling, and each writer maps it to its medium.

> **Status:** Implemented in 0.5.0 for HTML, PDF and plain text. Use it with `HtmlRenderContext.setTemplate (…)` / `PdfRenderContext.setTemplate (…)` / `TextRenderContext.setTemplate (…)` or the CLI option `--template` (see [[Roadmap]]).

## Why

Without a template of their own, the writers use the default template, which lays out invoices as described in [[Output Writers]].
That covers the "show me a readable invoice" case. It does **not** cover:

- "Use our brand fonts and brand colours."
- "Hide the project reference for non-public-sector invoices."
- "Render allowances and charges inline inside the line, not as a separate section."
- "Add a custom footer block under payment instructions."

Users currently solve this by post-processing the HTML (fragile) or forking the writer (heavy).
The template language replaces both: load a `.ptpl` (phlox template) file, hand it to any writer, get the customised output.

## Composition (no new syntax invented)

A `.ptpl` file is a stack of three well-known grammars. None of them is invented by phlox; we wire them together and add a small invoice-aware data binding.

```
┌─ JMustache                         ← {{BT-X}}, {{#BG-X}}, {{?BT-X}}, {{label:...}}
├─ CommonMark + GFM extension        ← # / ## headings, **bold**, *italic*, lists, |…| tables
└─ Markup of ph-pdf-layout-richtext  ← inline text of the paragraphs, rendered to PDF
```

Stage 1 is **JMustache 1.16+** (BSD, ~80 KB, zero transitive deps). It substitutes data values and expands loops/conditionals, producing a plain-text document.

Stage 2 is **commonmark-java 0.31+** (`org.commonmark`, BSD-2-Clause) with the GFM `tables` and `strikethrough` extensions. It parses the substituted document into a block-level AST.

Stage 3 is the **three emitters** — `HCNode` (HTML, built on `ph-oton-html`), `PLPageSet` content (PDF, built on `ph-pdf-layout`) and plain text. The PDF emitter folds the inline nodes of the parsed document into the markup of `ph-pdf-layout-richtext`, so the same `**bold**` / `*italic*` / `[text](url)` markup yields the same visual result in both media.

The upshot: a developer who knows Mustache and Markdown already knows the template language. No new lexer, no new parser, no new spec to learn.

## At a glance

```ntpl
# {{label:BT-1}}: {{BT-1}}

**{{label:BT-2}}:** {{BT-2 | date:long}}

{{?BT-10}}Buyer reference: {{BT-10}}{{/BT-10}}

## Seller

{{BG-4.BT-27}}
{{BG-4.BG-5.BT-35}}
{{BG-4.BG-5.BT-37}} {{BG-4.BG-5.BT-38}}, {{BG-4.BG-5.BT-40 | code:country}}

## Lines

| # | Item | Qty | Unit price | Net |
|---|------|----:|-----------:|----:|
{{#BG-25}}| {{BT-126}} | {{BG-31.BT-153}} | {{BT-129}} {{BT-130 | code:unit}} | {{BG-29.BT-146 | amount}} | {{BT-131 | amount}} |
{{/BG-25}}

## Totals

| | |
|---|---:|
| {{label:BT-109}} | {{BG-22.BT-109 | amount}} |
| {{label:BT-110}} | {{BG-22.BT-110 | amount}} |
| **{{label:BT-115}}** | **{{BG-22.BT-115 | amount}}** |
```

The same file renders to HTML (semantic `<h1>`, `<h2>`, `<table>`, `<strong>`, `<em>`) and to PDF (`PLRichText` headings, `PLTable` for the line grid, bold runs inside `PLRichText` for the totals row).

## Design constraints

| Constraint | Consequence |
|---|---|
| Inline styling is **CommonMark + GFM** | `**bold**`, `*italic*`, `` `code` ``, `~~strike~~`, `[text](url)` and line breaks work in both media. HTML maps them to elements; the PDF emitter folds them into the markup of `ph-pdf-layout-richtext` (`**`, `*`, `` ` ``, `~~`, `{link[uri]}`), which `PLRichText` wraps and draws. |
| `commonmark-java` parses block structure (headings, lists, blockquote, fenced code, tables) | Block-level AST is shared; emitters diverge only on the output API call. |
| CommonMark does **not** define inline colour, underline, font size, or background | Text colour and text background are phlox tags (see "Inline colours"), underline and font size are absent from the template grammar. Block-level colour comes from a per-block attribute syntax (see "Block attributes"); document-wide colours come from `HtmlRenderContext.setCustomStylesheet(...)` / `PdfRenderContext` font setters. |
| Tables can't nest paragraphs of arbitrary block content | GFM tables are single-line cells with inline-only content — matches what `PLTable` supports natively. |
| Templates must not leak BT-empty placeholders | Empty placeholders disappear; `{{?BT-X}}` sections drop whole blocks (see below). |

## Syntax overview

| Construct | Source grammar | Example |
|---|---|---|
| Value placeholder | JMustache | `{{BT-1}}` |
| Path placeholder | JMustache (custom resolver) | `{{BG-4.BT-27}}` |
| Label placeholder | JMustache (custom resolver) | `{{label:BT-1}}` |
| Format modifier | phlox extension | `{{BT-2 \| date:long}}` |
| Optional block | phlox extension (presence check, rewritten to a JMustache section) | `{{?BT-10}}…{{/BT-10}}` |
| Inverted block | JMustache `{{^...}}` | `{{^BG-10}}…{{/BG-10}}` |
| Loop block | JMustache `{{#...}}` over iterable | `{{#BG-25}}…{{/BG-25}}` |
| Comment | JMustache | `{{! anything }}` |
| Page heading | CommonMark ATX heading | `# title` |
| Section heading | CommonMark ATX heading | `## title` |
| Sub-section heading | CommonMark ATX heading | `### title` |
| Paragraph | `<p>…</p>` | one `PLRichText`; a line break in the template is a line break in the output |
| Unordered list | CommonMark | `- item` |
| Ordered list | CommonMark | `1. item` |
| Blockquote | CommonMark | `> note` |
| Fenced code | CommonMark | ` ``` …  ``` ` |
| Thematic break | CommonMark | `---` |
| Inline strong | CommonMark | `**bold**` |
| Inline emphasis | CommonMark | `*italic*` |
| Inline code | CommonMark | `` `code` `` |
| Inline strikethrough | GFM extension | `~~text~~` |
| Inline link | CommonMark | `[text](https://example.com)` |
| Auto-link | CommonMark | `<https://example.com>` |
| Hard line break | CommonMark | trailing `\` or two spaces |
| Image | CommonMark | `![alt](data:…)` (rendered in HTML and PDF, as its alternative text in plain text; see "Images" below) |
| Table | GFM tables extension | `\| col \| col \|` … |
| Backslash escape | CommonMark | `\*`, `\_`, `\\`, `\|` |
| Page break | phlox directive | `{{pagebreak}}` |
| Block attributes | phlox directive (optional) | `{{class:totals-row}}` before a block |
| Layout group | phlox directive | `{{group:name}}` … `{{end}}` |
| Layout row | phlox directive | `{{row:name}}` … `{{end}}` |
| Page header and footer | phlox directive | `{{header}}` … `{{end}}`, `{{footer}}` … `{{end}}` with `{{page}}` and `{{pages}}` |

The grammar is a strict superset of CommonMark 0.30 with the two GFM extensions enabled. The phlox additions are all Mustache placeholders, so they're invisible to plain CommonMark tools and don't break syntax highlighting.

## Placeholders

Every EN 16931 BT and BG defined in [[Domain Model]] is addressable.

### Resolution

`{{BT-1}}` goes through the phlox Mustache resolver, which:

1. Parses the placeholder name as a BT or BG identifier (or a `label:` / format modifier).
2. Walks the `PhloxInvoice` to the matching getter.
3. Applies a default formatter chosen from the Java type.
4. Escapes the Markdown characters of the value, so that invoice data cannot change the structure of the document (the modifiers `raw`, `url` and `codespan` have their own rules). Leading white space of a value is dropped, because a value can start a line of the template. The value is not HTML-escaped at this point: the emitters escape text for their medium.

| Java type on the model | Default formatter | Source |
|---|---|---|
| `String` | as-is | direct |
| `LocalDate` | `PhloxFormat.date (val, locale, options)` — style from the format options, medium by default | [[Output Writers]] |
| `BigDecimal` | `toPlainString ()`, for example `1234.50` | amounts and percentages need the modifier `amount` or `percent` |
| Code BTs (UNTDID 1001, 5305, etc.) | the code as-is | the modifier `code:listName` gives its name |
| `PhloxIdentifier` | `scheme:value` if a scheme is set, otherwise the value | as in the default template |
| `ICommonsList<…>` | meant for a loop block | a plain placeholder prints the Java `toString ()` of the list |

### Path syntax

JMustache resolves `{{a.b.c}}` left-to-right. The phlox resolver overloads dot to also walk into BGs.

- `{{BG-4.BT-27}}` — seller name.
- `{{BG-4.BG-5.BT-37}}` — seller postal-address city.
- `{{BG-22.BT-115}}` — payable amount.
- A name is only looked up in the current context, so a BT needs the path of its BGs from there: `{{BG-22.BT-115}}`, not `{{BT-115}}`.
- Inside `{{#BG-25}}…{{/BG-25}}`, unqualified `{{BT-126}}` refers to the **current line's** BT-126, and the item name is `{{BG-31.BT-153}}`.
- The prefix `..` also asks the enclosing contexts: `{{..BT-1}}` is the invoice number inside a line, `{{..BT-126}}` is the line number inside `{{#BG-27}}`. A presence check does not know the prefix: `{{?..BT-1}}` is always false.

### Format modifiers

A trailing `| modifier` selects an explicit formatter, the pipe convention of most templating engines. Several modifiers are applied from left to right:

| Modifier | Effect | Example |
|---|---|---|
| `date` | Date style of the format options (`dateStyle` of the theme, `--date-style`; default long) | `{{BT-2 \| date}}` |
| `date:short` / `date:medium` / `date:long` / `date:full` | Explicit style, whatever the format options say (any other argument means medium) | `{{BT-9 \| date:long}}` |
| `amount` | Amount with invoice currency (BT-5). Never rounded: more fraction digits than the currency has are shown if the value has them | `{{BT-115 \| amount}}` |
| `amount:BT-6` | Amount in a different currency BT (only `BT-5` and `BT-6` are known) | `{{BT-111 \| amount:BT-6}}` |
| `percent` | Percentage, with the number of decimals of the format options (default 2), and more if the value has them | `{{BT-119 \| percent}}` |
| `code:listName` | Name of the code in the list `allowancereason`, `chargereason`, `country`, `currency`, `doctype`, `eas`, `icd`, `itemtype`, `notesubject`, `paymentmeans`, `referencequalifier`, `unit`, `vatcategory`, `vatexemption` or `vatpointdate` (BT-8, the UNTDID 2005 codes and the ones of the CII binding); a code that is not found stays as it is | `{{BT-3 \| code:doctype}}` |
| `codespan` | A complete code span (monospaced, nothing inside it is Markdown) with a delimiter that fits the value, so no backticks around it. Line breaks become spaces. Not for a table cell: a `\|` in the value would end the cell | `{{BT-84 \| codespan}}` |
| `label` | The label of the key that the value is, for the name `term` of an additional term | `{{term \| label}}` |
| `raw` | Skip formatting and Markdown escaping; print the underlying value. **Read the warning below** | `{{BT-2 \| raw}}` |
| `upper` / `lower` / `title` | Letter case | `{{BG-4.BT-27 \| upper}}` |
| `url` | Percent-encode as UTF-8, for use in a URL, in particular a [QR code](Template-Language#qr-codes) | `{{BT-1 \| url}}` |

Modifiers are pure functions over the resolved value and the active `RenderContext.Locale`. They do not see neighboring template state.

> **`raw` and invoice data.** The invoice is untrusted input, and `raw` hands its text to the Markdown parser as it is. With `{{BT-22 | raw}}` an invoice can add headings, tables, fake totals and links to the document, and as the URL of an image (`![x]({{BT-22 | raw}})`) it chooses what is shown: any `data:` image or any image on the classpath. Use `raw` only for values that are not under the control of the sender of the invoice. A link destination needs no `raw`: `[x]({{BT-124}})` is safe, because the backslashes of the escaping are removed there. Only the layout tags stay out of reach in any case, see [Sentinels and invoice data](Template-Language#sentinels-and-invoice-data).

### EN 16931:2026 terms

All BGs and BTs of EN 16931:2026 (BG-33 to BG-39, BT-166 to BT-220) resolve like the 2017 ones; they are empty for EN 16931:2017 documents, so wrap them in `{{?…}}` / `{{#…}}` sections. Notes:

- `{{BT-10}}` renders the buyer references comma-joined, each followed by its scheme identifier in parentheses (BT-10 is a list since 2026).
- BT-20 is addressed inside BG-33: `{{#BG-33}}{{BT-20}}{{/BG-33}}`. BG-35 and BG-36 are lists inside BG-33; BG-34 is a list inside BG-22; BG-37 is a single object and BG-39 a list inside BG-25.
- List-valued paths (`{{#BG-x}}`) reach JMustache unchanged, so sections iterate over the elements. Modifiers are always separated by a plain `|`, also inside Markdown table rows: placeholders are substituted before the Markdown is parsed, so no `\|` escape is needed (the escaped pipes in the tables of this wiki page are only for GitHub's own table renderer).

### Labels

`{{label:BT-1}}` returns the localised label for the BT, resolved through `IPhloxLabelResolver`. `{{label:BG-4}}` works the same way for BGs. `{{label:section.parties.title}}` reads an arbitrary key from the resource bundle, so templates can use the same translation file as the rest of the library. A label takes no modifier: `{{label:BT-1 | upper}}` is a `PhloxTemplateException`.

### Derived values

Some names are no EN 16931 terms:

| Name | Value |
|---|---|
| `logo`, `is_invoice`, `is_credit_note`, `references_present`, `line_allowances_present`, `line_charges_present`, `line_extras_present` | Booleans for `{{?…}}`, see [Template Processing](Template-Processing#synthesised-boolean-keys) |
| `epc_payload` | The text of the [EPC QR code](Template-Language#epc-qr-code) |
| `address` of BG-5, BG-8, BG-12, BG-15 and BG-38 | All parts of the address except for the country, on several lines: `{{BG-4.BG-5.address}}` |
| `BT-149-if-not-one` of BG-29 | BT-149, empty if it is 1. The default template no longer uses it, because it shows all data |
| `additional_terms` of the invoice, BG-4, BG-7, BG-16 and BG-25 | The values that the model has no place for, each with `term` and `value`: `{{#additional_terms}}{{term \| label}}: {{value}}{{/additional_terms}}`. A custom template that leaves them out loses data. `value` is formatted by its kind: an amount with the currency, a date, a code by its name |
| `filename`, `mimeCode` of BT-125 | `{{BT-125.filename}}` |
| `value`, `schemeID` of an identifier | `{{BT-18.value}}`, the parts of `{{BT-18}}` |

### Missing values

A BT may be `null`, an empty `String`, or — for lists — empty. By default the placeholder renders as the empty string and surrounding whitespace is preserved.

Empty placeholders disappear; CommonMark then collapses empty paragraphs during AST construction. Use `{{?BT-X}}…{{/BT-X}}` to drop a whole line, row or block when a value is missing.

## Sections and loops

### Optional and inverted blocks

```ntpl
{{?BT-10}}Buyer reference: {{BT-10}}{{/BT-10}}
{{^BG-10}}No payee specified.{{/BG-10}}
```

`{{?...}}` is a phlox extension, not JMustache syntax. It is rewritten to a JMustache section over a boolean presence check (non-null `String` of length > 0, non-null scalar, non-empty list, non-null BG), so unlike `{{#...}}` it does not iterate over a list and does not change the scope. `{{^...}}` is JMustache's native inverted section.

### Loops

```ntpl
{{#BG-25}}
- {{BT-126}}: {{BT-153}}
{{/BG-25}}
```

JMustache iterates every entry of a list-typed BG. Inside the loop, the current entry is the **default scope**, so unqualified BT references resolve against it. The full set of list-typed BGs:

| BG | Java field | Iterates over |
|---|---|---|
| BG-1 | `m_aInvoiceNotes` | `PhloxInvoiceNote` |
| BG-3 | `m_aPrecedingInvoiceRefs` | `PhloxPrecedingInvoiceRef` |
| BG-20 | `m_aDocumentAllowances` | `PhloxDocumentAllowance` |
| BG-21 | `m_aDocumentCharges` | `PhloxDocumentCharge` |
| BG-23 | `m_aVatBreakdowns` | `PhloxVatBreakdown` |
| BG-24 | `m_aSupportingDocuments` | `PhloxSupportingDocument` |
| BG-25 | `m_aLines` | `PhloxInvoiceLine` |
| BG-33 | `m_aPaymentTerms` | `PhloxPaymentTerms` |
| BG-17 | nested in BG-16 | `PhloxCreditTransfer` |
| BG-34 | nested in BG-22 | `PhloxThirdPartyCharge` |
| BG-35 / BG-36 | nested in BG-33 | `PhloxEarlyPaymentDiscount` / `PhloxLatePaymentPenalty` |
| BG-27 / BG-28 / BG-39 | nested in BG-25 | `PhloxLineAllowance` / `PhloxLineCharge` / `PhloxLinePrecedingInvoiceRef` |
| BG-32 | nested in BG-31 | `PhloxItemAttribute` |

Nested loops are allowed: a `BG-25` loop can contain a `BG-27` (line-level allowances) loop. A list inside a single object takes the full path: `{{#BG-16.BG-17}}`.

Inside a loop JMustache also knows `{{-first}}`, `{{-last}}` and `{{-index}}` (counting from 1).

All other BGs are single objects. On them `{{#BG-22}}…{{/BG-22}}` works like a loop with one element: the block is skipped if the BG has no content at all, and otherwise it is the scope of its terms, so `{{#BG-22}}{{BT-115}}{{/BG-22}}` is the same as `{{BG-22.BT-115}}`. `{{?BG-22}}` tests the same condition without opening a scope, so inside it the terms need the full path, as in `{{?BG-13}}{{BG-13.BT-70}}{{/BG-13}}`.

### Sections

CommonMark ATX headings (`#`, `##`, `###`) are the section primitive. The renderer maps the heading level to the natural output:

- HTML: `<h1>` / `<h2>` / `<h3>` with the configured CSS class prefix.
- PDF: `PLRichText`, bold 18 pt for level 1, `PdfRenderContext.getHeaderFont()` in capitals for level 2, and the bold body font below that (1 pt larger for level 3).

There is no separate "section" directive; a heading marks a section. For an explicit page break in the PDF output, use the placeholder `{{pagebreak}}`, at the top level or in a group, also a nested one. The groups around it are split, each part with the style of its group. In a row, a list or a block quote the PDF cannot break the page, so it is ignored with a warning. CommonMark `---` (thematic break) renders as `<hr>` in HTML and as a thin horizontal rule in PDF — it is **not** a page break.

## Tables

GFM-tables syntax — recognised by `commonmark-java` with the `org.commonmark:commonmark-ext-gfm-tables` extension enabled. Combined with a loop block:

```ntpl
| # | Item | Qty | VAT % | Net |
|---|------|----:|------:|----:|
{{#BG-25}}| {{BT-126}} | {{BG-31.BT-153}} | {{BT-129}} | {{BG-30.BT-152 | percent}} | {{BT-131 | amount}} |
{{/BG-25}}
```

- The header row defines column count.
- The alignment row chooses left/right/centre per column (`:--`, `--:`, `:-:`). PDF maps these to `EHorzAlignment.LEFT / RIGHT / CENTER`; HTML maps them to a `text-align` style.
- A row inside `{{#BG-X}}…{{/BG-X}}` is repeated once per entry of the list.
- Inline CommonMark markup inside cells works as elsewhere — bold, italic, links, code.
- A blank line ends the table.
- A header row without any text (`| | |`) makes a table of key-value pairs: PDF and plain text do not show it, HTML has an empty `<thead>`.

HTML: `<table><thead><tr><th>…</th></tr></thead><tbody><tr><td>…</td></tr></tbody></table>` with the CSS class prefix from `HtmlRenderContext.setCssClassPrefix(...)`.
PDF: a `PLTable` with the same column count, the header row styled with `PdfRenderContext.tableHeaderFont` and set in capitals, body rows styled with the body font, and column widths derived from the content of the columns.

## Block attributes (optional)

Some block-level customizations have no CommonMark equivalent — most obviously the per-row background fill on the totals ladder. The template engine recognizes an optional `{{class:name}}` placeholder; on the HTML side it becomes a class attribute, on the PDF side it looks up a block style registered on `PdfRenderContext`. In a paragraph of its own it applies to the next block, on a line of its own inside a table to the next row, and in a paragraph with text to that paragraph. Together with the layout tags below this is the only place where per-block style escapes the CommonMark grammar.

```ntpl
| | |
|---|---:|
| {{label:BT-109}} | {{BG-22.BT-109 | amount}} |
{{class:totals-due}}
| **{{label:BT-115}}** | **{{BG-22.BT-115 | amount}}** |
```

The class needs a CSS rule for HTML and a block style for PDF, as in `{{class:name}}`; neither of them ships a `totals-due`.

## Inline colours

A template can set the colour and the background of text itself, without a theme:

```markdown
Status: {{color:#cc0000}}**overdue**{{endcolor}}, see {{bg:#ffee00}}the note{{endbg}}.
```

- `{{color:#rrggbb}}` … `{{endcolor}}` sets the text colour, `{{bg:#rrggbb}}` … `{{endbg}}` the background behind the text. Both in one span are two nested tags.
- A colour has exactly the form `#rrggbb`; anything else, also `var(--name)` of a theme, fails with a `PhloxTemplateException` of stage `LOAD`.
- The tags work in paragraphs, headings, list items and table cells, around values and around inline markup, and they can be nested. The end tag must match the last open tag and be in the same inline content: `{{color:#cc0000}}**a{{endcolor}}b**` does not work.
- A span without an end ends with its block, and an end without a start is ignored, both with a warning. In a code span or an image text the tags have no effect, also with a warning.
- HTML: `<span style="color:#cc0000">`. PDF: colours of the rich text. Plain text: only the text.
- For the fill of a whole block use `{{class:name}}` with a block style and a CSS rule.

## Layout: groups and rows

CommonMark only stacks blocks. To put blocks side by side or to box them, the template engine knows three tags, each on a line of its own:

| Tag | Meaning |
|-----|---------|
| `{{group:name}}` | Starts a group. The blocks up to the matching `{{end}}` are stacked inside it. |
| `{{row:name}}` | Starts a row. The groups up to the matching `{{end}}` are its cells and are laid out side by side. |
| `{{end}}` | Closes the innermost group or row. |

```ntpl
{{row:parties}}

{{group:party}}

{{class:label}}

{{label:BG-4}}

{{BG-4.BT-27}}

{{end}}

{{group:party}}

{{class:label}}

{{label:BG-7}}

{{BG-7.BT-44}}

{{end}}

{{end}}
```

- Put a blank line in front of every `{{end}}` that follows a table or a list, otherwise the tag becomes a row of that table.
- A tag only works at the top level of the document, in a paragraph that holds nothing but tags. Next to text or inside a list or a block quote it has no effect: it is dropped and logged as a warning.
- Groups and rows can be nested up to 16 levels (`PhloxTemplatePostParser.MAX_GROUP_DEPTH`). A deeper template is a `PhloxTemplateException`.
- The name works like `{{class:name}}`, and like there several names separated by a space are several classes: it is the CSS class in HTML (a row also gets the class `phlox-row`) and the key of the block style in PDF (`PdfRenderContext.putBlockStyle (name, style)`). `PdfBlockStyle` has a builder (`PdfBlockStyle.builder ()`, `style.toBuilder ()`) for the fill, text colour, padding, lines, font size, bold text, the width in percent of a cell and keeping a group on one page.
- A group without a matching `{{end}}`, an `{{end}}` without a group and mismatched section tags are logged as warnings. A section that is never closed is logged too, and then fails as a `PhloxTemplateException` when JMustache compiles the template.
- In PDF a row is not split over two pages; it moves to the next page as a whole. Only a row that is higher than a page is split.

## Page header and footer

`{{header}}` and `{{footer}}` up to their `{{end}}` are the page header and the page footer: they are not part of the flow of the document, but repeated at the top and the bottom of every page. The default template has both:

```ntpl
{{header}}

{{BG-4.BT-27}} · {{?is_invoice}}{{label:section.header.title.invoice}}{{/is_invoice}}{{?is_credit_note}}{{label:section.header.title.creditnote}}{{/is_credit_note}} {{BT-1}}

{{end}}

{{footer}}

{{BT-1}} · {{label:page.footer.page}} {{page}} {{label:page.footer.of}} {{pages}}

{{end}}
```

- `{{page}}` is the number of the current page, `{{pages}}` the number of pages. They only work in the header and the footer; anywhere else they are dropped with a warning.
- A template has at most one header and one footer, at the top level, each on a line of its own like the other layout tags. A second one, or one in a group or row, is a `PhloxTemplateException` of stage `PARSE`.
- They have the block classes `page-header` and `page-footer`. In PDF the default block styles of these names set them in `--phlox-faint`, 7.5 pt; a theme can change them like any block style.
- PDF: the page header and footer of the page set (`PLPageSet.setPageHeader`, `setPageFooter`); the header sits in the top margin, the attribution of the program below the footer. A value of the invoice never becomes a page number, even if it contains `${total-page-number}`.
- HTML: CSS page margin boxes (`@page{@top-left{...}@bottom-left{...}}`) with `counter(page)` and `counter(pages)`, so a browser that supports page margin boxes (Chrome 131 and later, print engines) shows them on every printed page. They are plain text: the styling, links and images are not shown; blocks become lines. On screen they are not visible.
- Plain text: no pages, so no header and no footer.
- A value that is only shown in the header or footer does not count for the coverage of the BTs, because plain text does not show it.

| Switch | Default | Render context | Theme (`common`) | CLI |
|--------|---------|----------------|------------------|-----|
| Show the header | on | `setShowPageHeader` | `showPageHeader` | `--no-page-header` |
| Header on the first page too | off, because the first page starts with the invoice number | `setShowPageHeaderOnFirstPage` | `showPageHeaderOnFirstPage` | `--page-header-on-first-page <true\|false>` |
| Show the footer | on | `setShowPageFooter` | `showPageFooter` | `--no-page-footer` |
| Footer on the first page too | on | `setShowPageFooterOnFirstPage` | `showPageFooterOnFirstPage` | `--page-footer-on-first-page <true\|false>` |

Without the first page, PDF uses a different first page header or footer that is empty (the attribution of the program stays), and HTML adds `@page:first` without the margin box.

### Sentinels and invoice data

A layout tag becomes a sentinel in the substituted text, which the post-pass turns into the layout. A sentinel is delimited by the Unicode noncharacter U+FDD0 (`PhloxInvoiceMustacheContext.SENTINEL_MARKER`), for example `\uFDD0PHLOX:GROUP=party\uFDD0`. That character is removed from every value of an invoice, with all modifiers including `raw`, so only a template can produce a sentinel. A note like `[[PHLOX:ROW=x]]` is plain text.

## Images

CommonMark image syntax — `![alt](url)` — renders as an image in the HTML and the PDF writer (as its alternative text in plain text), but with one structural difference the template author must understand: **`PLImage` is a block element in ph-pdf-layout — it cannot sit inside a `PLRichText` run.** HTML has no such restriction; an `<img>` sits inside `<p>` happily.

### Asymmetric handling

| Source paragraph | HTML emitter | PDF emitter |
|---|---|---|
| Pure text, no image | one `<p>` | one `PLRichText` |
| Text + `![alt](url)` + text on the same line | one `<p>` containing two text runs around an inline `<img>` | one `PLRichText` with the text; the image is **skipped** |
| `![alt](url)` alone on its own line (CommonMark block-level image) | one `<p><img></p>` | one `PLImage` block |

The PDF emitter never tries to flow text around the image; an image inside running text is simply not drawn. This visibly differs from HTML, where the image sits on the same baseline as the surrounding text.

In plain text an image becomes its alternative text in brackets (`[Logo]`), in running text as well as on its own line.

**Recommendation:** put images on their own line (i.e. as a CommonMark block-level image) whenever the HTML and PDF outputs need to look the same. Inline-with-text only when the HTML/PDF divergence is acceptable — typically: small inline icons in HTML that can be missing in PDF.

### URL schemes

Per [[Output Writers]], **writers never fetch external resources**. Only these schemes are accepted; everything else fails fast at parse time.

| Scheme | Resolves to | HTML side | PDF side |
|---|---|---|---|
| `data:` | Inline image, base64 or percent encoded. The MIME type must start with `image/` | rendered as a data-URI `<img>` | decoded into a `PLImage` |
| `attachment:logo` | The `PhloxAttachment` set via `RenderContext.setLogo(...)`; without a logo the image is left out, with a WARN in the log | rendered as a data-URI `<img>` | wrapped in a `PLImage` |
| `attachment:BG-24[i]` | The i-th entry of BG-24 supporting documents (if it carries inline binary) | rendered as a data-URI `<img>` | wrapped in a `PLImage` |
| `classpath:/path` | A resource on the writer's classpath, which must end in `.png`, `.jpg`, `.jpeg`, `.gif` or `.svg` | inlined as a data URI | wrapped in a `PLImage` |
| `qrcode:text` | A QR code of the percent-encoded text, see [QR codes](Template-Language#qr-codes) | rendered as a data-URI `<img>` | wrapped in a lossless `PLImage` |
| `http:`, `https:`, `file:` | (rejected at parse time) | — | — |

### Image height

The title of an image sets its height in CSS pixels, for every scheme:

```markdown
![Logo](attachment:logo "height-px:60")
```

The value is a positive integer with at most five digits. HTML sets the height directly and lifts the limits of the logo class; PDF uses 0.75 points per pixel, so both have the same size, and only limits the width to the content width of the page. Plain text ignores it. Without a title an image keeps the default size of the writer, and a QR code is 120 pixels high. Any other title is a `PhloxTemplateException` at parse time.

### QR codes

`qrcode:` shows the text after it as a QR code, so a template can hold any number of them, each with its own height:

```markdown
![Invoice in the portal](qrcode:https://portal.example.com/inv/{{BT-1 | url}} "height-px:100")

{{?BT-124}}
![Attachment](qrcode:{{BT-124 | url}})

{{/BT-124}}
```

- Values go through the modifier `url`, so that line breaks, spaces and `|` cannot break the Markdown.
- Literal text can be written as it is, except for spaces, `%`, `|` and unbalanced parentheses, which are written as `%20`, `%25`, `%7C`, `%28` and `%29`.
- The text is encoded as UTF-8 with error correction level M.
- Text that is empty or too long for a QR code comes from the invoice, so it is not an error: the image is left out, with a WARN in the log. An invalid `%` sequence is an error of the template and a `PhloxTemplateException`.
- In plain text the QR code becomes its alternative text in brackets, like every image.
- A value with the modifier `url` does not count as shown for [the coverage of the BTs](Template-Language#coverage-of-the-bts), because it cannot be read on the page.

### EPC QR code

The EPC QR code ("GiroCode") holds the data of a SEPA credit transfer, so that a banking app can fill in the payment from a printed or displayed invoice. The format is defined by the European Payments Council in [EPC069-12](https://www.europeanpaymentscouncil.eu/document-library/guidance-documents/quick-response-code-guidelines-enable-data-capture-initiation); phlox follows version 3.1 and writes the payload version `002` with the character set UTF-8.

The default template shows it in the payment block, below the accounts. phlox has no separate image type for it: the value `epc_payload` holds the text, and it is shown like any other QR code. So a custom template decides about the place and the height, or leaves it out:

```markdown
{{?epc_payload}}
![{{label:section.payment.epcqrcode}}](qrcode:{{epc_payload | url}} "height-px:140")

{{/epc_payload}}
```

The elements of the payload come from the invoice:

| Element of EPC069-12 | Source |
|---|---|
| BIC | BT-86, left out unless it has 8 or 11 characters |
| Name of the beneficiary | BT-85, otherwise BT-59, otherwise BT-27 |
| IBAN | BT-84, without spaces |
| Amount | BT-115 with two decimals, e.g. `EUR12.30` |
| Remittance information (structured) | BT-83, if it is an ISO 11649 reference (`RF…`) |
| Remittance information (unstructured) | BT-83 otherwise, on one line and cut after 140 characters |
| Purpose, beneficiary to originator information | not used |

`epc_payload` is only set, and the QR code only shown, if all of this holds. Otherwise the invoice simply has no QR code. This is no validation, phlox only checks whether the data fits into the format:

- The document is an invoice, not a credit note, and BT-5 is `EUR`.
- BT-115 is between 0.01 and 999999999.99 and has at most two decimals. It is never rounded.
- There is an account (BG-17) whose payment means has the code 30 or 58. Each account keeps the code of its own payment means, see `PhloxCreditTransfer.getPaymentMeansCode ()` in the [[Domain Model]], because BT-81 only has the code of the first payment means.
- The **first** such account has an IBAN. If it has another identifier there is no QR code; a later account is not tried.
- The name of the beneficiary exists and has at most 70 characters. It is not cut, because a bank may compare it.
- The payload has at most 331 bytes as UTF-8.

EPC069-12 is meant for documents that also show the data as plain text, so that the payer can compare it; the default template does that. The error correction level M and the UTF-8 encoding are the same for all QR codes of phlox. The document does not define a minimum print size, so check that a code stays readable if a template makes it smaller than the default of 120 pixels.

## Defaults

The default template (`default.ptpl`) produces the layout described in [[Output Writers]]. Callers don't have to write a template to get a usable invoice — they only set one when they want to override layout. The default template ships as a single language-independent resource under `phlox-template/src/main/resources/templates/default.ptpl` and is loaded if no other template is set on the context. All localised strings inside it route through `{{label:...}}` placeholders, so new languages are added by dropping in a new `phlox-labels_<lang>.properties` file in `phlox-api` — never a new template. See [[Localization]] for the resource-bundle layout.

## Integration

A setter on `AbstractRenderContext`:

```java
public IMPLTYPE setTemplate (@Nullable IPhloxTemplate aTemplate);
```

`IPhloxTemplate` is a small interface so the same template can be loaded from a classpath resource, a `String`, or a file. The engine parses the template (Mustache compile + CommonMark parse of the post-substitution document) into an AST per render; the Mustache compile is cached on the `IPhloxTemplate` instance, so reusing the same template across many invoices is cheap.

```java
final IPhloxTemplate aTpl = PhloxTemplate.fromClasspath ("/templates/my-brand.ptpl");
final HtmlRenderContext aCtxHtml = new HtmlRenderContext ()
    .setLocale (Locale.GERMAN)
    .setTemplate (aTpl);
final String sHtml = new HtmlInvoiceWriter ().writeAsString (aInvoice, aCtxHtml);

final PdfRenderContext aCtxPdf = new PdfRenderContext ()
    .setLocale (Locale.GERMAN)
    .setTemplate (aTpl);
new PdfInvoiceWriter ().writeTo (aInvoice, aCtxPdf, aOutputStream);

final TextRenderContext aCtxText = new TextRenderContext ()
    .setLocale (Locale.GERMAN)
    .setTemplate (aTpl);
final String sText = new TextInvoiceWriter ().writeAsString (aInvoice, aCtxText);
```

All writers consult `RenderContext.getTemplate()`. When it is `null`, they use the default template, `PhloxTemplate.getDefault ()`.

## Coverage of the BTs

An invoice that carries a BT which the template does not show is rendered without it. Every template is therefore checked once, when it is loaded, against all BTs of `PhloxModelRegistry` (`PhloxModelRegistry.getAllBTs ()`). The mode decides what happens with a template that has gaps:

| `EPhloxTemplateCoverageMode` | Behaviour |
|---|---|
| `WARN` (default, `PhloxTemplate.DEFAULT_COVERAGE_MODE`) | Logs one warning that lists the missing BTs. The template is used. |
| `REJECT` | The factory throws a `PhloxTemplateException` of stage `LOAD` that lists the missing BTs. |

```java
final IPhloxTemplate aTpl = PhloxTemplate.fromFile (aFile, EPhloxTemplateCoverageMode.REJECT);
```

`fromString` and `fromClasspath` have the same overload. `PhloxTemplate.getMissingBTs ()` returns the gaps in numerical order, whatever the mode. `PhloxTemplate.checkCoverage (eMode)` applies a mode to a template that is already loaded, for example the one of a theme. In the CLI the option is `--template-coverage WARN|REJECT`, which also covers a template from `--theme`.

What counts as shown:

- Only a placeholder that prints a value: `{{BT-1}}`, `{{BG-22.BT-115 | amount}}`, `{{..BT-126}}`. `{{label:BT-1}}` prints the name of the term and `{{?BT-1}}` prints nothing, so neither counts.
- `{{…BG-5.address}}` shows all parts of the address except for the country, also inside `{{#BG-5}}`. The same holds for BG-8, BG-12, BG-15 and BG-38.
- `{{BT-149-if-not-one}}` shows BT-149, `{{BT-125.filename}}` shows BT-125, and the modifier `amount:BT-6` shows BT-6.

Business groups are only containers and are not checked. Neither are the scheme sub-terms without a name of their own in `PhloxModelRegistry`, such as BT-29-1: they are printed together with their BT. The check does not know the edition of the invoices, so a template written for EN 16931:2017 only is reported as missing the terms that are new in EN 16931:2026. The default template shows all BTs; a test enforces that.

## Output mapping

How each CommonMark / GFM / Mustache construct lands in the three output formats:

| Template construct | HTML | PDF (via `ph-pdf-layout`) | Plain text |
|---|---|---|---|
| `# title` | `<h1 class="phlox-title">title</h1>` | `PLRichText`, bold 18 pt | the text, underlined with `=` |
| `## title` | `<h2 class="phlox-section-title">title</h2>` | `PLRichText` with `headerFont`, in capitals | the text, underlined with `-` |
| `### title` | `<h3 class="phlox-subsection-title">title</h3>` | `PLRichText`, bold body font, 1 pt larger | the text |
| Paragraph | `<p>…</p>` | `PLRichText`, built from the markup of `ph-pdf-layout-richtext` | the text, wrapped at the line width (default 80) |
| `**bold**` | `<strong>` | bold run inside `PLRichText` | the text, without markers |
| `*italic*` | `<em>` | italic run inside `PLRichText` | the text, without markers |
| `~~strike~~` (GFM) | `<s>` | strikethrough run inside `PLRichText` | the text, without markers |
| `` `code` `` | `<code>` | Courier (standard 14 font) run inside `PLRichText`; with a custom font family the regular text font | the text, without markers |
| `[text](uri)` | `<a href="uri">text</a>` for `http`, `https`, `mailto` and relative targets (`PhloxLinkHelper`); other targets stay plain text | link inside `PLRichText` for `http`, `https`, `mailto`, `tel`, `ftp`, `ftps`; other targets (e.g. `attachment:…`) stay plain text | `text (uri)` for `http`, `https`, `mailto` and relative targets (just `text` when it already shows the target); other targets stay plain text |
| `<https://…>` (autolink) | `<a href="…">…</a>` | link, as above | the URL |
| `- item` (unordered list) | `<ul><li>…</li></ul>` | `PLBulletPointList` with filled dots | `- item`, following lines indented |
| `1. item` (ordered list) | `<ol><li>…</li></ol>` | `PLBulletPointList`, numbered from the list's start number | `1. item`, numbered from the list's start number |
| `> quote` | `<blockquote>…</blockquote>` | `PLBox` with a grey left rule | indented by two spaces |
| ` ``` …  ``` ` | `<pre><code>…</code></pre>` | block with a light grey background in monospace font | the lines as they are |
| `---` (thematic break) | `<hr>` | thin grey line | a line of `-` as wide as the line width |
| GFM table | `<table class="phlox-table">…</table>` | `PLTable`; the header row is in capitals and repeats on every page; columns share the width in proportion to their longest content | aligned columns, a dashed line under the header; never wrapped |
| Image `![alt](url)` | `<img src="…" alt="…">` | `PLImage` as a standalone block when it is alone in its paragraph (PNG, JPEG, GIF); an image inside running text is skipped in PDF | `[alt]` |
| `{{pagebreak}}` | `<div style="page-break-after:always"></div>` | `PLPageBreak` | a line of `-` as wide as the line width |
| `{{color:#rrggbb}}` … `{{endcolor}}` | `<span style="color:#rrggbb">` | coloured run inside `PLRichText` | the text |
| `{{bg:#rrggbb}}` … `{{endbg}}` | `<span style="background-color:#rrggbb">` | background behind the run inside `PLRichText` | the text |
| `{{group:name}}` … `{{end}}` | `<div class="phlox-name">` | `PLVBox` in a `PLBox`, styled with the block style `name` | the content |
| `{{row:name}}` … `{{end}}` | `<div class="phlox-row phlox-name">`, laid out as a CSS grid | `PLHBox`; one column per cell group | the groups stacked |
| `{{header}}` / `{{footer}}` … `{{end}}` | `@page` margin box (`@top-left` / `@bottom-left`) with `counter(page)` / `counter(pages)`, only when printed | page header / footer of the `PLPageSet`, with the block style `page-header` / `page-footer` | left out |
| `{{class:name}}` before a block (or before a table row) | class `phlox-name` on the next block / table row | fill and text colour from `PdfRenderContext.putBlockStyle (name, new PdfBlockStyle (fill, text))`. With several classes (`{{class:a b}}`, or two tags) all styles apply, and a later class wins for what it sets | no effect |

## Limitations

A direct consequence of "CommonMark is the grammar":

- **No inline underline**, **no inline font size** — CommonMark doesn't define them. Use `{{class:...}}` on the enclosing block, a `setCustomStylesheet(...)` (HTML only), or the body/header font setters (PDF only).
- **No nested block content inside table cells** — GFM tables permit inline-only cell content. A multi-paragraph cell isn't expressible. This matches `PLTable`'s capabilities and the EU "Common View" stylesheet conventions for invoices.
- **No subscript / superscript** — CommonMark has neither. Use Unicode (`m²`, `H₂O`) when needed.
- **No raw HTML pass-through** — raw HTML in a template is emitted as escaped text in HTML and PDF (and as text in plain text), so templates cannot inject markup. The one exception is `<br>`, which is a line break; it is the only way to break a line inside a table cell.
- **No template includes / partials** — JMustache supports partials (`{{> name}}`); we leave them disabled to keep templates single-file, and a template with one is refused when it is loaded. May relax in a later milestone. The same holds for a change of the delimiters (`{{=<% %>=}}`).
- **No `{{.}}` and `{{this}}`** — they would print a model object as it is, past the escaping.

An unknown placeholder and an unknown modifier raise a `PhloxTemplateException` of stage `LOAD`, whether the invoice has the value or not; an unsupported image URL and an invalid image option one of stage `PARSE`. A name that is registered but has no value stays empty. See [Error handling](Template-Processing#error-handling).

## Resolution algorithm

1. **Localize** (stage 0) — strip the comments, replace every `{{label:...}}` with its label and compile the result with JMustache. The result is cached per locale and label resolver.
2. **Substitute** (stage 1, JMustache) — execute the compiled template with the `PhloxInvoice`-aware `Mustache.Collector` of `PhloxInvoiceMustacheContext`, applying default formatters and modifiers. Output: a CommonMark document as a `String`. Loops have been expanded; conditionals have been resolved; placeholders have been replaced with locale-aware formatted values.
3. **Parse** (stage 2, commonmark-java with `TablesExtension` + `StrikethroughExtension`) — turn the document into a `Node` AST. Standard CommonMark parser, no phlox-specific modifications. `PhloxTemplatePostParser` then builds the groups, lifts the sentinels and resolves the images.
4. **Emit** (stage 3) — visit the AST through one of three `AbstractPhloxAstVisitor` subclasses:
   - `HtmlTemplateEmitter` builds an `HCNode` tree (`ph-oton-html` types).
   - `PdfTemplateEmitter` builds `PLPageSet` content (`ph-pdf-layout` types). Paragraphs fold their inline content into the markup of `ph-pdf-layout-richtext`.
   - `TextTemplateEmitter` builds plain text.

Each stage is independently testable:

- Stage 1 by snapshot-testing the substituted CommonMark output for a fixture invoice.
- Stage 2 covered by `commonmark-java`'s own spec suite — we trust it.
- Stage 3 by the existing writer harness — golden HTML and visual-regression PDF (see [[Output Writers]]).

## Dependencies added

| Module | New dep | Version | Size | Licence |
|---|---|---|---|---|
| `phlox-api` | (none — only the marker interface `IPhloxTemplate` is added; zero new transitive deps) | — | — | — |
| `phlox-template` | `com.samskivert:jmustache` | 1.16 | ~80 KB | BSD (Apache 2.0-compatible) |
| `phlox-template` | `org.commonmark:commonmark` | 0.31.0 | ~220 KB | BSD-2-Clause |
| `phlox-template` | `org.commonmark:commonmark-ext-gfm-tables` | 0.31.0 | ~25 KB | BSD-2-Clause |
| `phlox-template` | `org.commonmark:commonmark-ext-gfm-strikethrough` | 0.31.0 | ~13 KB | BSD-2-Clause |
| `phlox-template` | `com.google.zxing:core` | 3.5.4 | ~610 KB | Apache 2.0 |
| `phlox-html` | `phlox-template` (compile) | (this project) | — | Apache 2.0 |
| `phlox-pdf` | `phlox-template` (compile) + (existing) `ph-pdf-layout` + `ph-pdf-layout-richtext` | 8.4.0 | ~90 KB | Apache 2.0 |
| `phlox-text` | `phlox-template` (compile) | (this project) | — | Apache 2.0 |

No JRuby, no servlet container, no template-engine framework. All five new third-party deps are pure Java and version-stable.

Because `phlox-template` is a compile-scope dependency of `phlox-html`, `phlox-pdf` and `phlox-text`, the five jars are transitively pulled onto the classpath of any consumer of a writer (~950 KB total, ~1 MB with `phlox-template` itself). All output is template driven, so the writers need them even without `setTemplate(...)`. Consumers of `phlox-api`, `phlox-ubl`, or `phlox-cii` alone (e.g. an embedding that only parses invoices) get neither `phlox-template` nor its deps.

## See also

- [[Template Processing]] — the implementation companion: pipeline stages, threading, error handling, integration with writers.
- [[Output Writers]] — the section grammar the default template reproduces.
- [[Domain Model]] — the full BG/BT catalogue addressable from a template, plus the EN 16931 semantic-type vocabulary that picks default formatters.
- [[Localization]] — labels, code-lists, and locale-aware formatters.
- [[Configuration Properties]] — `setTemplate(...)` on `AbstractRenderContext`.
- [JMustache](https://github.com/samskivert/jmustache) — Mustache implementation.
- [commonmark-java](https://github.com/commonmark/commonmark-java) — CommonMark parser.
- [CommonMark spec](https://spec.commonmark.org/0.30/) — authoritative inline + block grammar.
- [GFM tables extension](https://github.github.com/gfm/#tables-extension-) — the table syntax we adopt.
