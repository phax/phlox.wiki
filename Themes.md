# Themes

See also [[Styling]] for a walk-through with a complete example.

A **theme** is a JSON file that defines the layout parameters of the HTML, the PDF and the plain-text output: colours, fonts, page size, margins, line width, the look of the blocks of the template, and the defaults of the render context (language, formats, template, logo, watermark). One file serves all outputs. The plain-text output uses only the `common` and the `text` part, because colours, fonts and pages have no meaning in plain text.

```java
final PhloxTheme aTheme = PhloxThemeReader.read (Path.of ("my-theme.json"));
final HtmlRenderContext aHtmlCtx = new HtmlRenderContext ().applyTheme (aTheme);
final PdfRenderContext aPdfCtx = new PdfRenderContext ().applyTheme (aTheme);
final TextRenderContext aTextCtx = new TextRenderContext ().applyTheme (aTheme);
```

From the command line: `--theme my-theme.json`. The other options of the command line (`--lang`, `--template`, `--logo`, `--font`, `--watermark`, `--line-width`) win over the theme. The `--watermark` options change only their own value of a watermark in the theme.

phlox stays stateless: nothing is read implicitly. A theme only changes a context when the caller applies it, and only the values that are in the theme.

## Rules of the file

- **Comments:** JSON has none, so every key that starts with `$` is ignored, at any level: `"$comment": "..."`.
- **Strict keys:** an unknown key is an error with the place of the key (`pdf.pageSzie`), so a typo is found. `PhloxThemeReader` checks the top level and the variables; the keys and the values of `common`, `html`, `pdf` and `text` are checked by `applyTheme`, so only the parts that a context applies (plain text: `common` and `text`).
- **Variables:** the object `variables` defines values like CSS custom properties. A name starts with `--`. A value is used in any text value, also in the value of another variable, with `var(--name)` or `var(--name, fallback)`. The fallback may contain balanced parentheses, for example another `var(...)`. A variable that is not defined and has no fallback, and a variable that refers to itself, are errors.
- **Numbers:** a value that has to be a number can be a JSON number or a text, so it can be `"var(--size)"`.
- **Colours:** `#rgb`, `#rrggbb`, `#rrggbbaa` (the alpha value is ignored), `rgb(r, g, b)`, `white` and `black`.
- **Lengths:** a number of points, or a number with `mm`, `cm`, `in`, `pt` or `px` (0.75 pt): `"20mm"`.
- **Relative paths** (logo, template, stylesheet, fonts) are relative to the folder of the theme file; `classpath:path` reads a resource.
- **A theme is trusted input.** A path may leave the folder of the theme and `classpath:` may name any resource, so `"logo": "../../etc/hosts"` puts the content of that file into the output. If your application takes themes from users or tenants, check the paths in them yourself; phlox has no base folder restriction.

## The default colours

The default layout takes its colours from seven variables. Define them in a theme to change the look of the HTML **and** the PDF at once:

| Variable | Meaning | Default |
|----------|---------|---------|
| `--phlox-ink` | text, and the line below table headers | `#1d2433` |
| `--phlox-muted` | secondary text, labels | `#667085` |
| `--phlox-faint` | the faintest text | `#98a2b3` |
| `--phlox-rule` | thin lines | `#e4e7ec` |
| `--phlox-wash` | light background (totals) | `#f6f7f9` |
| `--phlox-accent` | accent colour (rule, amount due) | `#245c64` |
| `--phlox-accent-wash` | light background in the accent colour (payment) | `#e8f1f2` |

The HTML writer writes all variables into the page as CSS custom properties (`:root{--brand:#8a1538;}`), after the default stylesheet and before a custom one, so a custom stylesheet can use them too.

## `common` - all outputs

| Key | Value |
|-----|-------|
| `locale` | language tag, like `de` or `de-AT` |
| `dateStyle` | `short`, `medium`, `long`, `full` |
| `amountMinFractionDigits`, `percentMinFractionDigits` | minimum number of decimals; a value that has more shows them |
| `negativeStyle` | how negative numbers are shown (`minus-sign`, `parentheses`) |
| `annotateBtIDs` | `true` or `false` |
| `showPageHeader`, `showPageFooter` | `true` (the default) or `false`: the page header and footer of the template in the PDF and the printed HTML |
| `showPageHeaderOnFirstPage`, `showPageFooterOnFirstPage` | `true` or `false`: show them on the first page too; the defaults are `false` for the header and `true` for the footer |
| `template` | `default`, `classpath:path` or the path of a `.ptpl` file. It is loaded with the coverage mode `WARN`; use `--template-coverage REJECT` or `PhloxTemplate.checkCoverage (...)` to be stricter (see [[Template Language]]) |
| `logo` | path of a PNG, JPEG or GIF file, or `classpath:path` |
| `watermark` | object: `text` (required), `opacity`, `rotation`, `color`, `position` (`center`, `top`, `bottom`, `footer-right`), `fontSize`, `repeatPerPage` |

The label resolver is code and cannot be set in a theme.

## `html`

| Key | Value |
|-----|-------|
| `cssClassPrefix` | prefix of all CSS classes, default `phlox-` |
| `embeddedStylesheet` | `true` or `false` |
| `emitDoctype` | `true` or `false` |
| `customStylesheet` | CSS text that is added after the default stylesheet |
| `customStylesheetFile` | path of a CSS file; if both are given, the file comes first |
| `fonts` | object: `regular` (required), `bold`, `italic`, `boldItalic`; each is the path of a `.ttf`, `.otf`, `.woff` or `.woff2` file or `classpath:path`. The fonts are embedded as `data:` URIs and used for the body; they need `embeddedStylesheet`. See [[Styling]] |

## `pdf`

| Key | Value |
|-----|-------|
| `pageSize` | `a0` to `a6`, `letter`, `legal`; `landscape`: `true` or `false` |
| `margins` | a length for all sides, or an object with `top`, `right`, `bottom`, `left` (a side that is not named keeps its value) |
| `fonts` | object: `regular` (required), `bold`, `italic`, `boldItalic`; each is the path of a `.ttf` or `.otf` file or `classpath:path`. The fonts are embedded. A style without a file uses the closest style that has one. See [[Styling]] |
| `bodyFont`, `headerFont`, `tableHeaderFont` | object: `size`, `bold`, `color` (`bold` selects the bold font of `fonts`) |
| `pdfALevel` | PDF/A level: `2b`, `2u`, `3a`, `3b` or `3u` |
| `pdfUA` | `true` creates a PDF/UA-1; `false` is the default |
| `embedAttachments` | `true` embeds the attached documents (BG-24); needs PDF/A-3 (the command line then selects `3b` unless a level is named) |
| `forceAttachments` | `true` embeds attached documents into a ZUGFeRD / Factur-X PDF even if Factur-X does not permit them (see [[PDF/A and ZUGFeRD|PDF-A]]); `false` is the default |
| `documentCreationDateTime` | creation date and time in the metadata, ISO 8601 with offset, like `2026-11-01T10:15:30+01:00` |
| `blockStyles` | the look of the blocks that the template names with `{{class:name}}`, `{{group:name}}` and `{{row:name}}` (see [[Template Language]]) |

A block style has the keys `fill`, `text`, `padding`, `borderTop` and `borderBottom` (objects with `color`, which is required, and `width`; both lines share one width, 0.75 pt by default), `fontSize`, `bold`, `widthPercent` (the width of a cell in a row) and `keepTogether` (`true` moves the group to the next page as a whole instead of splitting it; the default style `pay` does that; a group that is higher than a page is split anyway). A style **changes the style of the same name**, so `{"due": {"padding": 10}}` keeps the colours of the default. `extends` starts from another style, and `reset: true` starts from nothing.

The colour variables register the block styles and the section header fonts of the default template again, so the explicit values of the `pdf` part are applied after them.

## `text`

| Key | Value |
|-----|-------|
| `lineWidth` | The width in characters at which paragraphs are wrapped, `0` for no wrapping. Must not be negative. |

## Example

```json
{
  "$comment": "A theme in burgundy",
  "variables": {
    "--brand": "#8a1538",
    "--brand-light": "#f7e9ed",
    "--phlox-accent": "var(--brand)",
    "--phlox-accent-wash": "var(--brand-light)"
  },
  "common": {
    "locale": "de",
    "watermark": { "text": "MUSTER", "opacity": 0.08, "color": "var(--brand)" }
  },
  "html": { "customStylesheet": ".phlox-title{letter-spacing:.02em}" },
  "pdf": {
    "margins": { "top": "18mm", "right": "20mm", "bottom": "18mm", "left": "20mm" },
    "bodyFont": { "size": 9.5 },
    "blockStyles": {
      "due": { "padding": 10 },
      "pay": { "borderTop": { "color": "var(--brand)", "width": 1 } }
    }
  }
}
```
