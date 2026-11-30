# Template Processing

This page is the **implementation companion** to [[Template Language]]. That page defines the `.ptpl` grammar;
this one describes the engine that turns a `.ptpl` source file plus a `PhloxInvoice` into rendered output.

> **Status:** All stages are implemented: localize, substitute, parse + post-pass, and the HTML, PDF and plain-text emitters. Besides the corpus smoke tests with content assertions, the output of each emitter is compared with reference files (`HtmlMastersTest`, `PdfMastersTest`, `TextMastersTest`).

## Pipeline overview

```
   ┌──────────────────┐                          ┌──────────────────┐
   │  .ptpl source    │                          │  RenderContext   │
   │  (one string)    │                          │  (locale, label  │
   │                  │                          │   resolver, …)   │
   └─────────┬────────┘                          └────────┬─────────┘
             │                                            │
             └────────────────────┬───────────────────────┘
                                  ▼
   ┌────────────────────────────────────────────────────────────────┐
   │  STAGE 0 — Localize  (phlox-template)                          │
   │  ─ strips {{! comment }} blocks                                │
   │  ─ substitutes every {{label:KEY}} via IPhloxLabelResolver     │
   │  ─ encodes {{?X}}…{{/X}} presence-check directives             │
   │  ─ no Mustache compile yet; output is still a String           │
   └─────────────────────────────────┬──────────────────────────────┘
                                     ▼
                       Locale-baked source (String)
                                     │
                                     ▼
   ┌────────────────────────────────────────────────────────────────┐
   │  STAGE 0a — Compile  (phlox-template)                          │
   │  ─ JMustache.compile(localeBaked) → Template                   │
   │  ─ output is a compiled, locale-baked, thread-safe artifact    │
   └─────────────────────────────────┬──────────────────────────────┘
                                     ▼
                  PhloxLocalizedTemplate  (compiled, cacheable)
                                     │
   ┌──────────────────┐              │
   │  PhloxInvoice    │──────────────┤
   └──────────────────┘              ▼
   ┌────────────────────────────────────────────────────────────────┐
   │  STAGE 1 — Substitute  (phlox-template)                        │
   │  Template.execute(invoice) + PhloxInvoiceMustacheContext       │
   │  ─ resolves {{BT-X}}, {{BG-X.BT-Y}}, format modifiers          │
   │  ─ expands {{#BG-X}}…{{/BG-X}} loops                           │
   │  ─ drops {{?BT-X}}…{{/BT-X}} blocks whose target is empty      │
   │  ─ leaves {{class:…}}, {{group:…}}, {{row:…}}, {{end}} and     │
   │    {{pagebreak}} as sentinel tokens                            │
   └─────────────────────────────────┬──────────────────────────────┘
                                     ▼
                  Substituted CommonMark document (String)
                                     │
                                     ▼
   ┌────────────────────────────────────────────────────────────────┐
   │  STAGE 2 — Parse  (phlox-template)                             │
   │  commonmark-java + TablesExtension + StrikethroughExtension    │
   └─────────────────────────────────┬──────────────────────────────┘
                                     ▼
                            commonmark Node tree
                                     │
                                     ▼
   ┌────────────────────────────────────────────────────────────────┐
   │  STAGE 2a — Post-pass  (phlox-template)                        │
   │  ─ builds PhloxGroupNodes from the group/row/end sentinels     │
   │  ─ lifts {{class:…}}/{{pagebreak}} sentinels out of Text nodes │
   │    and attaches them as sidecar Node properties                │
   │  ─ resolves image URLs (data:, attachment:, classpath:,        │
   │    qrcode:); rejects http/https/file at parse time             │
   └─────────────────────────────────┬──────────────────────────────┘
                                     ▼
                       PhloxTemplateAst (Node + sidecars)
                                     │
             ┌───────────────────────┼───────────────────────┐
             ▼                       ▼                       ▼
   ┌───────────────────┐   ┌───────────────────┐   ┌───────────────────┐
   │ STAGE 3a — HTML   │   │ STAGE 3b — PDF    │   │ STAGE 3c — text   │
   │ HtmlTemplate-     │   │ PdfTemplate-      │   │ TextTemplate-     │
   │   Emitter         │   │   Emitter         │   │   Emitter         │
   │ → HCNode          │   │ → PLPageSet       │   │ → lines of text   │
   │ inline:           │   │ inline: PLRichText│   │ inline:           │
   │ ph-oton-html types│   │ markup            │   │ StringBuilder     │
   └───────────────────┘   └───────────────────┘   └───────────────────┘
             │                       │                       │
             ▼                       ▼                       ▼
      HCHtml / String        OutputStream (PDF,            String
                             PDF/A, PDF/UA, ZUGFeRD)
```

Each stage has well-defined inputs and outputs and is independently testable. Stages 0/0a depend only on the template + locale; stages 1, 2 and 2a depend on those + the invoice; stage 3 diverges per output format.

## Artifacts and caching

Every stage produces an immutable, cacheable artifact. The shape of the cache key tells you when each cache helps:

| Artifact | Produced by | Cache key | Hit rate in practice |
|---|---|---|---|
| `PhloxTemplate` | `PhloxTemplate.fromString/Classpath/File` | the source path | per process — typically one per template |
| `PhloxLocalizedTemplate` | `PhloxTemplate.localize(Locale, IPhloxLabelResolver, boolean)` or `localize(ctx)` (stage 0 + 0a) | template + locale + label-resolver identity + `annotateBtIDs` | very high for a server: N templates × M locales is small |
| substituted `String` (CommonMark) | `localized.renderSubstituted(invoice, ctx)` (stage 1) | localised + invoice + context | low — invoice-specific. Cache only when an upstream layer pre-computes invoices that will be re-rendered |
| `PhloxTemplateAst` | `localized.renderAst(invoice, ctx)` (stages 1 + 2 + 2a) | same as above + image-bag identity | low for the same reason; high when the same invoice is rendered to more than one format (HTML, PDF, plain text) — the AST is reused across the emitters |
| rendered HTML / PDF / text | `HtmlInvoiceWriter` / `PdfInvoiceWriter` / `TextInvoiceWriter` (stage 3) | same as AST + format flags | one-shot; callers cache the bytes themselves if needed |

The biggest practical win is `PhloxLocalizedTemplate`: every `{{label:…}}` lookup happens once at `localize()` time and the result is interpolated into the source. A server rendering the same template in the same locale for N invoices pays the label-resolver cost once instead of N × `labelCount` times.

`PhloxTemplate.renderAst(invoice, ctx)` is a one-line convenience that calls `localize(ctx)` and then `renderAst(invoice, ctx)`. The engine keeps a small internal cache keyed by (this template, locale, label-resolver identity, `annotateBtIDs`) so callers who don't manage the localised variant explicitly still get the benefit. Callers who want explicit control hold on to a `PhloxLocalizedTemplate` and call `renderAst(invoice, ctx)` on it directly — bypassing the cache lookup.

## Stage 0 — Localize

### What it does

The localize stage is a pure string transformation. It walks the raw `.ptpl` source and:

1. **Strips `{{! comment }}` blocks**, both inline single-line and block (closing `}}` on its own line). Removing comments up front avoids a parser pitfall — a multi-line comment that contains a literal `{{label:…}}` example would otherwise terminate at the inner `}}` and leak the rest of the comment text into the substitution stream.
2. **Substitutes every `{{label:KEY}}`** by looking `KEY` up via `IPhloxLabelResolver.getLabel(KEY, locale)`. The lookup uses the locale and resolver from the supplied `RenderContext`. A key that is missing in the language falls back to English, and a key that is missing there logs a WARN and emits the key itself. With `annotateBtIDs` the labels of BTs and BGs get their identifier here.
3. **Encodes `{{?X}}…{{/X}}` directives** into `{{#¤PRESENT¤ENCODED}}…{{/¤PRESENT¤ENCODED}}`, with the dots of the path replaced by `§`, so JMustache sees a single name even for a dotted path. The encoding is undone by the runtime fetcher when it evaluates the presence check during stage 1. Sections get the same treatment with the prefix `¤SECTION¤`, which tells the fetcher that a single object may open a scope. Tags that do not balance are logged as warnings here.

Output: a plain `String` that is still a `.ptpl`-shaped document — placeholders, loops, conditionals all intact — but with no `{{label:…}}` calls left and no `{{! … }}` comment regions. The string is then handed to stage 0a.

### Why bake at this stage

Labels are the **only** template construct that depends on locale but **not** on the invoice. Pulling them into a dedicated stage gives them a cache key that doesn't include the invoice, which is the largest source of cache-miss noise. Pre-baking also lets the rest of the engine treat the substituted text as a plain Mustache template — no special-case handling for dotted label keys, no need to escape `.` inside `{{label:section.foo.bar}}`.

## Stage 0a — Compile

JMustache compiles the locale-baked source into a `Template`. The `Template` is internally a re-entrant interpreter state; one instance can serve many threads.

The compilation step is **separate** from stage 0 because the locale-baked source is itself a useful artifact (snapshot tests, debugging, hot-reload). Callers who want only the substituted text can stop after stage 0; the engine API exposes both.

`PhloxLocalizedTemplate` wraps both the locale-baked source (kept for diagnostics) and the compiled `Template`. It is immutable after construction.

## Stage 1 — Substitute

### What it does

JMustache walks the compiled `Template` and substitutes placeholders for actual values, producing a **plain `String`** that is itself a valid CommonMark document.

Because labels were already resolved in stage 0, the only constructs the runtime fetcher sees are:

- `{{BT-X}}`, `{{BG-X.BT-Y}}` — model paths.
- `{{BT-X | modifier}}` — formatted leaves.
- `{{#¤SECTION¤ENCODED}}…{{/¤SECTION¤ENCODED}}` — sections: iteration over a list, or the scope of a single object that has content.
- `{{#¤PRESENT¤ENCODED}}…{{/¤PRESENT¤ENCODED}}` — presence checks emitted by stage 0.
- `{{class:…}}`, `{{group:…}}`, `{{row:…}}`, `{{end}}`, `{{header}}`, `{{footer}}`, `{{page}}`, `{{pages}}`, `{{pagebreak}}`, `{{color:…}}`, `{{endcolor}}`, `{{bg:…}}`, `{{endbg}}` — sentinels.
- `logo`, `is_invoice`, `is_credit_note`, `references_present`, `line_extras_present`, `line_allowances_present`, `line_charges_present` — synthesised booleans.
- `epc_payload` — the text of the EPC QR code.
- `{{..X}}` — like `X`, but JMustache continues with the enclosing context if the current one has no value. The invoice ends the search, so a value that is missing everywhere stays empty.

### `PhloxInvoiceMustacheContext`

The runtime fetcher held by every compiled `Template`. It receives `(ctx, name)` from JMustache and dispatches by name shape, walking the BG/BT registry against `ctx`. Per-render state (invoice, render context, locale, label resolver, format options) lives in a `PhloxRenderEnv` bound to the thread via a `ThreadLocal` during `Template.execute(…)`.

### Resolution algorithm

For a placeholder `{{name | modifier:arg}}`:

1. **Parse the placeholder.** Split on `|`; trim whitespace. First token is the name path; remaining tokens are modifiers.
2. **Dispatch by shape:**
   - `class:foo` → emit the sentinel `⟦PHLOX:CLASS=foo⟧` (post-pass picks this up).
   - `group:foo`, `row:foo`, `end` → emit the sentinels `⟦PHLOX:GROUP=foo⟧`, `⟦PHLOX:ROW=foo⟧`, `⟦PHLOX:END⟧`.
   - `pagebreak` → emit the sentinel `⟦PHLOX:PAGEBREAK⟧`.
   - `header`, `footer`, `page`, `pages` → emit `⟦PHLOX:HEADER⟧`, `⟦PHLOX:FOOTER⟧`, `⟦PHLOX:PAGE⟧`, `⟦PHLOX:PAGES⟧`. The post-pass builds a `PhloxPageMarginNode` up to the matching `{{end}}`, and a `PhloxPageNumberNode` for each page tag in it.
   - `color:#rrggbb`, `bg:#rrggbb`, `endcolor`, `endbg` → emit `⟦PHLOX:COLOR=rrggbb⟧`, `⟦PHLOX:BG=rrggbb⟧`, `⟦PHLOX:ENDCOLOR⟧`, `⟦PHLOX:ENDBG⟧`. The post-pass turns the inline nodes between them into a `PhloxSpanNode`.

   In this page `⟦` and `⟧` both stand for the Unicode noncharacter U+FDD0 (`PhloxInvoiceMustacheContext.SENTINEL_MARKER`), which delimits a sentinel. That character is removed from every invoice value before anything else happens to it, in every modifier path, so invoice data cannot forge a sentinel.
   - `label:…` → `PhloxTemplateException`: labels are replaced in stage 0, so this only happens for a `{{label:…}}` with a modifier.
   - `BT-N` or `BG-N.BT-M` or `BG-N.BG-M.BT-K` → walk the model.
   - `logo`, `is_invoice`, … → synthesised booleans (see below).
3. **Walk the model.** Split the path on `.`. Each segment is either a BG name (push into the BG instance) or a BT name (resolve to a field value).
4. **Without a modifier, apply the default formatter** based on the Java type of the value:
   - `LocalDate` → `PhloxFormat.date(val, locale, options)`, with the date style of the format options
   - `BigDecimal` → `toPlainString()`, so amounts and percentages need a modifier
   - `PhloxIdentifier` → `scheme:value`, or only the value if it has no scheme
   - Anything else (`String`, codes, …) → `toString()`
   - A list is handed to JMustache as it is, so that `{{#BG-X}}` iterates
   - `PhloxAttachment` (BT-125) → use `{{BT-125.filename}}` or the image URL `attachment:BG-24[i]`
5. **With modifiers, apply them** in left-to-right pipe order instead. Each modifier is a pure function of (value, locale, options) → String.
6. **Escape the Markdown characters** of the result (`\*`, `\|`, `\(`, a block marker at the start of a line, …) and turn line breaks into `<br>`, so that invoice data cannot change the structure of the document. Leading white space of the value is dropped, because it could indent a code block or hide a block marker. Backslash escapes also work in a link destination, so a `)` in a value cannot end it. The modifiers `raw`, `url` and `codespan` skip this.

### Synthesised boolean keys

The Mustache adapter exposes a handful of synthesised keys that are convenient for templates but don't correspond to a single BT. They live alongside the model and are computed on each lookup:

| Key | Truthy when |
|---|---|
| `logo` | `RenderContext.getLogo() != null` — gates the `attachment:logo` image at the top of the default template. |
| `is_invoice` / `is_credit_note` | The document is an invoice / a credit note — selects the title of the default template. |
| `references_present` | Any of BT-11..BT-19 or BT-197 are non-empty, **or** BG-3 is non-empty — gates the References section. |
| `line_allowances_present` / `line_charges_present` | Any line in BG-25 has a BG-27 / a BG-28 — gates the tables of the line allowances and charges. |
| `line_extras_present` | Any line in BG-25 has a non-empty BT-127, BT-128, BT-132, BT-133, BT-188..BT-192, BT-196, BT-198..BT-201, an exemption reason (BT-194, BT-195), BG-26, BG-37 or BG-39 — gates the extras block under the line table. |

`epc_payload` is not a boolean but the text of the [EPC QR code](Template-Language#epc-qr-code), and it is empty if the invoice cannot have one. So it can gate a block as well: `{{?epc_payload}}…{{/epc_payload}}`.

These are exposed to the template as ordinary truthy values: `{{?references_present}}…{{/references_present}}` works exactly like a BT presence check.

### Format modifiers

A modifier is `name` or `name:arg`. The adapter ships with:

| Modifier | Implementation |
|---|---|
| `date` / `date:short` / `date:medium` / `date:long` / `date:full` | `PDTFormatter.getFormatterDate(<style>, locale, PRINT)`; without an argument, or with an unknown one, the style is medium |
| `amount` | `PhloxFormat.amount(val, BT-5, locale, options)` |
| `amount:BT-6` | Same but currency comes from BT-6 — used for BT-111. Only `BT-5` and `BT-6` are known; with another BT the amount has no currency. |
| `percent` | `PhloxFormat.percent(val, locale, options)`: `NumberFormat.getPercentInstance(locale)`, two decimals by default. |
| `code:<listName>` | `RenderContext.codeLabel(<listName>, val)`, which asks `IPhloxLabelResolver.getCodeLabel(...)`. Without a list name the value stays as it is. |
| `raw` | Returns the value's `toString()` without Markdown escaping or formatting. Only the sentinel marker is removed. |
| `codespan` | Returns a complete code span. Backslashes are literal in a code span, so nothing is escaped, and the delimiter is one backtick longer than the longest run in the value. |
| `label` | `RenderContext.label(val)`: the label of the key, for the name `term` of an additional term. |
| `upper` / `lower` / `title` | `String.toUpperCase(locale)` / `.toLowerCase(locale)` / a simple title case that upper-cases the first character of each word and lower-cases the others. |
| `url` | Percent-encodes the value as UTF-8, everything but the unreserved characters of RFC 3986, without Markdown escaping. An identifier gives its value, a date the formatted date, a number its plain form. |

The set of modifiers is fixed. It is checked when the template is loaded.

### Output of stage 1

A `String` containing valid CommonMark. Looking at one fully-substituted line:

Source (in `.ptpl`):
```
| {{BT-126}} | **{{BG-31.BT-153}}** | {{BT-129}} {{BT-130 | code:unit}} | {{BG-29.BT-146 | amount}} |
```

After substitution (assuming line 1, "Widget A", quantity 10 pieces, unit price €5.00):
```
| 1 | **Widget A** | 10 piece | €5.00 |
```

That second string is what stage 2 receives.

## Stage 2 — Parse, and Stage 2a — Post-pass

`PhloxLocalizedTemplate.renderAst` runs the two stages back-to-back: first the commonmark-java parser, then `PhloxTemplatePostParser`. They appear separately in the diagram because they have different cache-key shapes (stage 2 depends only on the substituted string; stage 2a additionally depends on the invoice's image attachments and the render context's logo).

### Standard commonmark-java

```java
final List <Extension> exts = List.of (TablesExtension.create (), StrikethroughExtension.create ());
final Parser parser = Parser.builder ().extensions (exts).build ();
final Node root = parser.parse (sSubstituted);
```

The resulting `Node` tree is standard commonmark-java — `Document`, `Paragraph`, `Heading`, `BulletList`, `OrderedList`, `TableBlock`, `TableRow`, `TableCell`, `Text`, `Emphasis`, `StrongEmphasis`, `Strikethrough`, `Code`, `Link`, `Image`, etc.

### Sentinel post-pass

After the standard parse, a `PhloxTemplatePostParser` walks the tree and processes the phlox-specific sentinels stage 1 emitted. It starts with the layout sentinels:

1. **`GROUP=name`, `ROW=name`, `END`** — only in a paragraph at the top level of the document that holds nothing else. The blocks up to the matching `END` move into a `PhloxGroupNode`, and `name` goes into the block-class map. Nesting deeper than `MAX_GROUP_DEPTH` (16) is a `PhloxTemplateException`.

Then it visits the blocks:

1. **`CLASS=name`** — appears as content of a `Text` node, often standalone in a `Paragraph`. The post-pass:
   - Removes the sentinel from the `Text` node.
   - If the `Text` is now empty, removes the enclosing `Paragraph`.
   - Attaches `name` as the `class` property on the **next sibling block** (via a sidecar map keyed by `Node` identity, since commonmark-java `Node` doesn't expose arbitrary user properties). If the paragraph keeps other text, the class goes to that paragraph.

2. **`PAGEBREAK`** — same treatment, but produces a synthetic `PhloxPageBreakNode` (a custom `Node` subclass) in place of the original paragraph. Emitters recognise this type.

A sentinel that is left after that has no effect: a layout tag next to text or below the top level, or a class tag in a heading. It is removed from the text and logged at WARN.

Several classes on a block are kept in the sidecar map separated by a space; `PhloxTemplateAst.getBlockClasses (node)` returns them one by one. A document that has no content left at the end is a `PhloxTemplateException`.

### Image URL post-pass

In the same post-pass, every `Image` node's `destination` is normalised:

| URL scheme | Action |
|---|---|
| `data:` | Decoded into a `PhloxResolvedImage` (base64 or percent encoding). No comma, invalid data, no content or a MIME type that does not start with `image/` → `PhloxTemplateException`. |
| `attachment:logo` | Replaced with a `PhloxResolvedImage` that carries the bytes of `RenderContext.getLogo()`. Without a logo: logged at WARN, the image is left out. |
| `attachment:BG-24[i]` | Replaced with a `PhloxResolvedImage` that carries the bytes of `aInvoice.supportingDocuments().get(i).getAttachment()`. Out-of-bounds or no inline binary → `PhloxTemplateException`. |
| `classpath:/…` | Read via `ClassPathResource`; replaced with a `PhloxResolvedImage` that carries the bytes. A path that does not end in `.png`, `.jpg`, `.jpeg`, `.gif` or `.svg`, or a missing resource → `PhloxTemplateException`. |
| `qrcode:…` | The percent-decoded text becomes a PNG (`PhloxQrCodeGenerator`) in a `PhloxResolvedImage`. If the text is empty or too long for a QR code the image is left out. Invalid `%` sequence → `PhloxTemplateException`. |
| `http:` / `https:` / `file:` | Rejected at this stage — `PhloxTemplateException` with the URL as path. |
| Anything else | `PhloxTemplateException`. |

Resolution happens here, not in stage 3, so the two emitters share the URL-scheme validation and so an out-of-bounds attachment index fails fast for any output format.

### Output of stage 2

A `PhloxTemplateAst` value object holding:

- `root` — the (post-processed) commonmark `Node` tree.
- `blockClassMap : Map<Node, String>` — block-attribute classes.
- `imageMap : Map<Image, PhloxResolvedImage>` — resolved image references.
- `invoice` — the source `PhloxInvoice` (so emitters can re-resolve things like the currency for any explicit fall-back, though most resolution is already done).
- `context` — the `RenderContext` reference (so emitters can read the CSS prefix, font specs, etc.).

`PhloxTemplateAst` is immutable after construction.

## Stage 3 — Emit

Each writer module ships an emitter that extends `AbstractPhloxAstVisitor` (`phlox-template`). The base class owns the one mapping from a node type to a handler: it has an abstract `visitXxx` method for every block node (heading, paragraph, lists, block quote, code blocks, thematic break, table, block-level image, HTML block, `PhloxGroupNode`, `PhloxPageBreakNode`) and for every inline node (text, soft and hard line break, emphasis, strong emphasis, strikethrough, code, link, inline image, inline HTML). A node type that is added to the base class therefore fails to compile in every emitter until the emitter handles it, so the output formats cannot drift apart.

Block nodes are dispatched with `visitBlock` / `visitBlockChildren` and inline nodes with `visitInline` / `visitInlineChildren`. Each emitter chooses the type of the context that is passed down while it walks the tree: the HTML emitter passes the parent `HCNode`, the PDF emitter passes a sink for the block objects and a list of markup lines for the inline nodes, the text emitter passes a sink for blocks of lines and a `StringBuilder` for the inline nodes. The children of a node are visited by its handler, not automatically, and the handlers of lists and tables walk their items, rows and cells themselves. A node of a type without a handler (for example a link reference definition) is logged as a warning by `visitUnknownBlock` / `visitUnknownInline`; its children are still visited.

The emitters differ only in the output API.

### `HtmlTemplateEmitter` (phlox-html)

Walks the AST and builds an `HCNode` tree. Mapping:

| AST node | `HCNode` output |
|---|---|
| `Heading(level=1)` | `HCH1` with `addClass("phlox-title")` |
| `Heading(level=2)` | `HCH2` with `addClass("phlox-section-title")` |
| `Heading(level=3)` | `HCH3` with `addClass("phlox-subsection-title")` |
| `Heading(level=4..6)` | `HCH4` .. `HCH6` |
| `Paragraph` | `HCP` |
| `StrongEmphasis` | `HCStrong` |
| `Emphasis` | `HCEM` |
| `Strikethrough` | `HCS` |
| `Code` | `HCCode` |
| `Link(destination=url)` | `HCA` for absolute `http://`, `https://` and `mailto:` targets (`PhloxLinkHelper.isSafeLink`); any other target, also a relative one, only keeps the text |
| `BulletList` / `OrderedList` | `HCUL` / `HCOL` (`HCLI` for items) |
| `BlockQuote` | `HCBlockQuote` |
| `FencedCodeBlock` / `IndentedCodeBlock` | `HCPre` with nested `HCCode` |
| `ThematicBreak` | `HCHR` |
| `TableBlock` / `TableHead` / `TableBody` / `TableRow` / `TableCell` | `HCTable` with `addClass("phlox-table")` etc., with column alignment styles |
| `Image` (resolved via image map) | `HCImg` with a data-URI `src`; class `phlox-logo` for `attachment:logo`; `height-px` as an inline style |
| `PhloxGroupNode` | `HCDiv` with the class of the name; a row also has `phlox-row` |
| `PhloxPageBreakNode` | `HCDiv` with `style="page-break-after: always"` |
| `PhloxSpanNode` | `HCSpan` with the `color` or `background-color` style |
| Text | `HCTextNode` (escapes automatically) |
| `SoftLineBreak` / `HardLineBreak` | `HCBR` — a line break in the template is a line break in the output |
| `<br>` (raw inline HTML) | `HCBR` — the only way to break a line inside a table cell. All other raw HTML is emitted as escaped text |

A `{{class:name}}` line inside a table is parsed by GFM as a one-cell row; the post-pass removes that row and attaches the class to the row that follows it (emitted as `<tr class="phlox-name">`). The block-class map is consulted at each block visit and the corresponding class is prefixed with `HtmlRenderContext.getCssClassPrefix()` and added to the emitted `HCNode`.

### `PdfTemplateEmitter` (phlox-pdf)

Walks the AST and builds the content of a `PLPageSet` (page size and margins from `PdfRenderContext`) via `ph-pdf-layout`:

| AST node | `ph-pdf-layout` output |
|---|---|
| `Heading(level=1)` | `PLRichText` in bold 18 pt |
| `Heading(level=2)` | `PLRichText` with `PdfRenderContext.getHeaderFont()`, the text in capitals |
| `Heading(level=3)` | `PLRichText` with the bold body font, 1 pt larger |
| `Heading(level=4..6)` | `PLRichText` with the bold body font |
| `Paragraph` | One `PLRichText`; a paragraph that only holds an `Image` becomes a block image |
| `BulletList` / `OrderedList` | `PLBulletPointList` (filled dot / numbers starting at the list's start number) |
| `BlockQuote` | `PLBox` with a grey left border |
| `FencedCodeBlock` / `IndentedCodeBlock` | `PLBox` with grey fill around monospace `PLText` lines |
| `TableBlock` | `PLTable`; alignment per column from the AST; each column gets the width of its longest word, and the rest is shared in proportion to the longest content of the columns (limits: at least 9, at most 40 characters of weight); header cells use `PdfRenderContext.getTableHeaderFont()`, in capitals, with a line in `--phlox-ink` below; a header row without text is left out and a row with fewer cells is filled up |
| `ThematicBreak` | A thin grey line |
| `Image` (resolved) | `PLImage`; the logo is scaled to 40 pt height, other images to at most 200 pt width; only raster formats that `ImageIO` reads (PNG, JPEG, GIF) are supported |
| `PhloxGroupNode` | A group: `PLVBox` in a `PLBox`. A row: `PLHBox`, one column per cell group, with the width of `widthPercent` or an equal share of the rest. The block style goes to the box |
| `HtmlBlock` | `PLText` with the literal text |
| `PhloxPageBreakNode` | `PLPageBreak` |
| `PhloxSpanNode` | The markup `{color:#rrggbb}` and `{bg:#rrggbb}…{bg}`. A colour stays until the next one, so the end of a span sets the previous colour again |

### Inline strategy

`ph-pdf-layout` itself has a single style per text element. The optional module **`ph-pdf-layout-richtext`** adds `PLRichText`, which takes a small markup string. The emitter therefore folds the inline nodes of each paragraph, heading or table cell into that markup and lets `PLRichText` (built with `PLRichTextRunBuilder.buildFromMarkup`) do the wrapping:

| Inline node | Result |
|---|---|
| `StrongEmphasis` / `Emphasis` | `**bold**` / `*italic*` (the bold and italic font of the font family of the context, Helvetica by default) |
| `Link` | `{link[uri]}…{link}` for absolute `http://`, `https://` and `mailto:` targets (`PhloxLinkHelper.isSafeLink`, the same check as in HTML); any other target (for example `attachment:BG-24[0]`) stays plain text |
| `SoftLineBreak` / `HardLineBreak` / `<br>` | A hard line break |
| `Strikethrough` | `~~strikethrough~~` |
| `Code` | `` `code` `` — the monospace font (Courier of the standard 14 fonts); with a custom font family the regular font of the family, because the standard fonts lack most scripts and are not embedded |
| inline `Image` | Skipped (only block level images are supported) |

Table rows are not vertically splittable, so a table moves whole rows to the next page rather than splitting a row.

### Block styles

A `{{class:name}}` hint (before a block, or before a table row) is looked up with `PdfRenderContext.getBlockStyle(name)`. A `PdfBlockStyle` holds a fill colour, a text colour, a padding, a line above and below, a font size, bold text, the width in percent of a cell in a row and the flag to keep a group on one page. The default context registers the styles listed in [[Styling]]. Add your own with `PdfRenderContext.putBlockStyle("warn", new PdfBlockStyle(PLColor.YELLOW, PLColor.RED))`, or with `PdfBlockStyle.builder()`. A class without a style is logged at DEBUG and rendered unstyled; the default template names many classes that only have a CSS rule.

### `TextTemplateEmitter` (phlox-text)

Walks the AST and builds plain text. The block handlers add blocks of lines to a sink (the blocks are separated by an empty line); the inline handlers append to a `StringBuilder`, with `\n` for a line break.

| AST node | Plain text |
|---|---|
| `Heading(level=1)` / `Heading(level=2)` | The text, underlined with `=` / `-` |
| `Heading(level=3..6)` | The text |
| `Paragraph` | The text, wrapped at `TextRenderContext.getLineWidth()` |
| `BulletList` / `OrderedList` | `- ` / `n. ` in front of each item (numbers from the list's start number); the item content is indented by the width of the marker and wrapped at the remaining width |
| `BlockQuote` | Indented by two spaces |
| `FencedCodeBlock` / `IndentedCodeBlock` / `HtmlBlock` | The literal lines |
| `TableBlock` | Aligned columns (two spaces apart, width of the longest line), aligned as in the AST; a dashed line under a header row with text; a cell with `<br>` takes several lines. Not wrapped |
| `ThematicBreak` / `PhloxPageBreakNode` | A line of `-` as wide as the line width (80 if the width is unlimited) |
| `Image` | `[alt text]`; an unresolved `attachment:` or `qrcode:` image is left out |
| `PhloxGroupNode` | The children, stacked |
| `StrongEmphasis` / `Emphasis` / `Strikethrough` / `Code` | The text only |
| `Link` | The text, then ` (destination)` for absolute `http://`, `https://` and `mailto:` targets (without the `mailto:`) unless the text already shows it |
| `SoftLineBreak` / `HardLineBreak` / `<br>` | A line break |

Block classes (`{{class:name}}`) are ignored.

## Threading and caching

- **`PhloxTemplate` is immutable after construction.** A single instance can be used concurrently from many threads without synchronisation. It holds the raw `.ptpl` source plus a commonmark-java `Parser`; the compiled JMustache `Template` lives one layer down, on `PhloxLocalizedTemplate`.
- **`PhloxLocalizedTemplate` is immutable after construction.** Produced by `PhloxTemplate.localize(Locale)`; carries the locale-baked source string and the compiled JMustache `Template`. Safe to share across threads.
- **Internal localisation cache.** `PhloxTemplate` keeps a ph-cache `ProviderCache<CacheKey, PhloxLocalizedTemplate>` keyed by (locale, label-resolver identity). The default label resolver is a singleton so the key is effectively just `Locale`; callers using a custom resolver must pass the same instance to benefit from caching. The cache holds at most 1,000 entries.
- **commonmark-java's `Parser`** is cached as a field on `PhloxTemplate`. `Parser` is thread-safe per commonmark-java's documentation. An emitter has state, so the writers create a new one per render.
- **Per-render allocations:** one `PhloxRenderEnv`, one substituted `String`, one `Node` tree, one `PhloxTemplateAst`. Nothing on the hot path requires locking once the localised template is cached.

For a server rendering many invoices through the same template in the same locale — the expected workload for an embedded `phlox` — the steady-state cost per invoice is **one stage 1 + 2 + 2a pass**, with stages 0 / 0a and the Parser construction amortised over the JVM's lifetime. Cross-locale rendering for the same template costs one localize per locale, paid lazily on first use.

## Error handling

Errors carry a `PhloxTemplateException` that includes:

| Field | Source |
|---|---|
| `stage` | `LOAD`, `SUBSTITUTE`, `PARSE`, or `EMIT`. No code raises `EMIT` so far. |
| `path` | What was being resolved when the error fired: the placeholder, the modifier name or the image URL. Empty if the error has none. |
| `message` | Human-readable explanation. |
| `cause` | The underlying exception, if any. |

### What raises an error

| Stage | Trigger | Behaviour |
|---|---|---|
| Load | Template does not show all BTs | `EPhloxTemplateCoverageMode.WARN`: logged at WARN. `REJECT`: `PhloxTemplateException`. See [[Template Language]]. |
| Load | Template file or resource cannot be read | `PhloxTemplateException`. |
| Load | Unknown placeholder name (no term of any model class has it), `{{.}}` or `{{this}}` | `PhloxTemplateException`, whatever the invoice holds. |
| Load | Format modifier not recognised | `PhloxTemplateException`, whatever the invoice holds. |
| Load | Partial (`{{> name}}`) or change of the delimiters | `PhloxTemplateException`. |
| Load | Template is not valid for JMustache (for example a section without a closing tag) | `PhloxTemplateException`, at the first render in a locale. |
| Substitute | `{{label:…}}` with a modifier | `PhloxTemplateException`. |
| Substitute | `{{label:foo}}` returns the key (resolver miss) | Logged at WARN when the template is localised, output is the key itself. **Not an error.** |
| Substitute | BT value is `null` / empty for `{{BT-X}}` | Renders empty. **Not an error.** |
| Substitute | `{{?BT-X}}` block — target falsy | Skipped silently. **Not an error.** |
| Parse | Delimiter row does not fit the header row of a GFM table | commonmark-java does not see a table, the lines stay a paragraph. **Not an error.** |
| Parse | Image URL uses rejected scheme (`http:`, `https:`, `file:`) or an unknown one | `PhloxTemplateException`. |
| Parse | `attachment:BG-24[i]` index out of range, or the document has no inline binary | `PhloxTemplateException`. |
| Parse | `classpath:` resource does not exist or is no image file | `PhloxTemplateException`. |
| Parse | Invalid `data:` image | `PhloxTemplateException`. |
| Parse | Groups and rows nested deeper than 16 levels | `PhloxTemplateException`. |
| Parse | The template produces no content for this invoice | `PhloxTemplateException`. |
| Parse | Layout tag next to text or below the top level | Logged at WARN, the tag is dropped. **Not an error.** |
| Parse | `attachment:logo` without a logo | Logged at WARN when the image is left out. **Not an error.** |
| Parse | Image title other than `height-px:N`, or invalid `%` sequence in a `qrcode:` URL | `PhloxTemplateException`. |
| Parse | Text of a `qrcode:` URL is empty or too long | Logged at WARN when the image is left out. **Not an error.** |
| Emit | Block class referenced but no entry in style map | Logged at DEBUG; block renders unstyled. **Not an error.** |
| Emit | PDF: image that `ImageIO` cannot read (for example SVG) | Logged at WARN; the image is left out. **Not an error.** |

The principle: data-shape errors that originate in the **invoice** (missing BTs, unset optional sections) are silent — that's the normal case. Errors that originate in the **template** (unknown name, bad modifier, bad URL) fail fast — that's a developer bug and we want it visible.

## Integration with writers

All output is template driven. Every writer takes the template of the context, or the default template if the context has none, and hands the AST to its emitter. `HtmlInvoiceWriter`:

```java
public HCHtml writeAsHcHtml (@NonNull final PhloxInvoice aInvoice, @NonNull final HtmlRenderContext aCtx)
{
  final IPhloxTemplate aTemplate = aCtx.getTemplate () != null ? aCtx.getTemplate () : PhloxTemplate.getDefault ();
  if (!(aTemplate instanceof final PhloxTemplate aPhloxTemplate))
    throw new PhloxRuntimeException ("Unsupported template implementation " + aTemplate.getClass ().getName ());
  // renderAst localizes on demand and uses the internal (locale -> PhloxLocalizedTemplate) cache
  return new HtmlTemplateEmitter (aCtx).emit (aPhloxTemplate.renderAst (aInvoice, aCtx));
}
```

`PdfInvoiceWriter` follows the same shape with `PdfTemplateEmitter` and `PdfRenderContext` (`emit` returns a `PLPageSet`), and `TextInvoiceWriter` with `TextTemplateEmitter` and `TextRenderContext` (`emit` returns a `String`). When the same invoice is rendered into more than one format, a caller can build the `PhloxTemplateAst` once and pass it to each emitter's `emit (ast)`, paying stages 1 and 2 only once.

## Loading the default template

```java
// Shorthand for the default template shipped in phlox-template
final IPhloxTemplate aDefault = PhloxTemplate.getDefault ();

new HtmlInvoiceWriter ().writeAsString (aInvoice,
    new HtmlRenderContext ().setLocale (Locale.GERMAN).setTemplate (aDefault));
```

`getDefault()` returns a singleton `PhloxTemplate` built from the classpath resource `templates/default.ptpl`. The same instance is shared across all callers (immutable after construction).

The writers use this template when `getTemplate() == null`, so setting it explicitly is only needed to make the choice visible. The CLI selects a template with `--template default|classpath:<path>|<file>`.

## Performance

Asymptotics per pipeline stage:

| Stage | Per | Cost | Allocations |
|---|---|---|---|
| 0 Localize | (template, locale) | O(template size) + N label lookups (N = number of `{{label:…}}` occurrences) | one locale-baked `String` |
| 0a Compile | (template, locale) | O(locale-baked size) — the JMustache compile | one `Template` |
| 1 Substitute | (template, locale, invoice) | O(locale-baked size) | one substituted `String` |
| 2 Parse | substituted string | O(substituted size) | the `Node` tree |
| 2a Post-pass | (Node tree, invoice) | O(node count) | a few `Map` entries per `{{class:…}}` / image |
| 3 Emit (HTML) | `PhloxTemplateAst` | O(node count) | the `HCNode` tree |
| 3 Emit (PDF) | `PhloxTemplateAst` | O(node count) + ph-pdf-layout's layout pass | `PLPageSet` content + per-page line breaks |

For a typical EN 16931 invoice (~50 lines of source, 15-20 lines in the output) all stages combined fit in milliseconds on commodity hardware. The cost is dominated by the PDF layout pass; templates add a few percent overhead.

Stages 0 and 0a are amortised by the localize cache — for a server rendering the same template repeatedly in the same locale, those stages run once at first use and never again.

## See also

- [[Template Language]] — the `.ptpl` grammar (Mustache + CommonMark + GFM).
- [[Output Writers]] — the writers and the layout of the default template.
- [[Domain Model]] — the BG/BT inventory the Mustache adapter resolves against, plus the semantic-type vocabulary that picks the default formatter.
- [[Localization]] — `IPhloxLabelResolver` and the resource bundles `{{label:…}}` reads from.
- [[Configuration Properties]] — `setTemplate(...)` on `AbstractRenderContext`.
- [[Maven Module Structure]] — where each pipeline stage lives (`phlox-template`, `phlox-html`, `phlox-pdf`, `phlox-text`).
