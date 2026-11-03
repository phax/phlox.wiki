# Styling

This page shows how to change the look of the HTML and the PDF output, from a new colour scheme to your own blocks. The tool for it is the [[Themes]] file, a JSON file that serves both outputs. The page walks through a complete example, a layout in blue, and then lists what can be changed where. The plain-text output has no look to change: it only takes the `common` part of a theme (language, formats, template, watermark), see [[Output Writers]].

There are three levels. Start at the first one; go further only when you need to.

| You want to | Use | Effort |
|-------------|-----|--------|
| Change the colours | The seven `--phlox-*` variables of a theme | One block of JSON, both outputs at once |
| Fine-tune one output | `html.customStylesheet` for HTML; `pdf.bodyFont`, `pdf.headerFont`, `pdf.tableHeaderFont`, `pdf.blockStyles` and `pdf.margins` for PDF | A few lines per output |
| Change the structure | Your own `.ptpl` template, see [[Template Language]] | A template, plus block styles for the names it uses |

## Example: a layout in blue

The theme below makes blue the central colour of the whole layout. It defines a scale of seven blues once, maps them onto the seven colours of the default layout, and adds a few touches for each output.

```json
{
  "$comment": "A theme in blue: all hues of the layout come from one blue scale. Every key that starts with a dollar sign is ignored.",
  "variables": {
    "--navy": "#0b1f3a",
    "--slate-blue": "#4a6285",
    "--mist": "#8aa0bf",
    "--ice": "#d3def0",
    "--frost": "#f3f7fd",
    "--blue": "#1a56db",
    "--sky": "#e6effd",

    "--phlox-ink": "var(--navy)",
    "--phlox-muted": "var(--slate-blue)",
    "--phlox-faint": "var(--mist)",
    "--phlox-rule": "var(--ice)",
    "--phlox-wash": "var(--frost)",
    "--phlox-accent": "var(--blue)",
    "--phlox-accent-wash": "var(--sky)"
  },
  "html": {
    "$comment": "The variables above already restyle the page; the stylesheet adds what they do not reach.",
    "customStylesheet": "@media screen{body{background:var(--phlox-accent-wash)}} .phlox-title{color:var(--phlox-accent)} .phlox-table th{border-bottom-color:var(--phlox-accent)}"
  },
  "pdf": {
    "bodyFont": { "color": "var(--navy)" },
    "headerFont": { "color": "var(--blue)" },
    "tableHeaderFont": { "color": "var(--blue)" },
    "blockStyles": {
      "party-name": { "text": "var(--navy)" },
      "pay": { "borderTop": { "color": "var(--blue)", "width": 1 } }
    }
  }
}
```

The same file is used by the test `BlueThemeTest` (`phlox-cli/src/test/resources/blue-theme.json`), so it is known to work.

What the parts do:

| Part | Effect |
|------|--------|
| `--navy` ... `--sky` | The blue scale. The names are free; a name starts with `--`. |
| `--phlox-ink` ... `--phlox-accent-wash` | The seven colours of the default layout, each set to a value of the scale with `var(--name)`. This alone turns the HTML and the PDF blue. |
| `html.customStylesheet` | HTML only: a light blue background around the page on screen, a blue invoice title and a blue line below the table headers. |
| `pdf.bodyFont` | PDF only: navy text instead of black. |
| `pdf.headerFont`, `pdf.tableHeaderFont` | PDF only: the section headers and the table headers are blue instead of grey. |
| `pdf.blockStyles.party-name` | PDF only: the party names are navy. |
| `pdf.blockStyles.pay` | PDF only: a blue line above the payment block, in addition to its light blue background. |

### Using the theme

```java
final PhloxTheme aTheme = PhloxThemeReader.read (Path.of ("blue-theme.json"));
final String sHtml = new HtmlInvoiceWriter ().writeAsString (aInvoice, new HtmlRenderContext ().applyTheme (aTheme));
new PdfInvoiceWriter ().writeTo (aInvoice, new PdfRenderContext ().applyTheme (aTheme), aOutputStream);
```

From the command line:

```bash
java -jar phlox-cli-full.jar -i invoice.xml -o invoice.html --theme blue-theme.json
java -jar phlox-cli-full.jar -i invoice.xml -o invoice.pdf -f PDF --theme blue-theme.json
```

### Checking the result

`BlueThemeTest` renders an example invoice with the theme and checks, for both outputs, that blue is the only hue:

- HTML: the variables of the theme are written after the default stylesheet, so they win, and the custom stylesheet comes last.
- PDF: the content of the page is searched for colours. The accent, the light accent and the navy text are there, the teal of the default layout is gone, and every colour that is not grey is blue.

Run it with `mvn -pl phlox-cli -am -Dtest=BlueThemeTest -Dsurefire.failIfNoSpecifiedTests=false test`. The two rendered files are left in `phlox-cli/generated/blue/` (`blue.html` and `blue.pdf`), so that you can look at them. To test your own theme the same way, copy the test and the JSON file.

## Level 1: the seven colours

The default layout takes all its colours from seven variables. A theme that defines them changes the HTML and the PDF at once; a colour that the theme does not define keeps its default.

| Variable | Default | In the HTML | In the PDF |
|----------|---------|-------------|------------|
| `--phlox-ink` | `#1d2433` | Text colour of the page; line below the table headers | Line below the table headers. The text stays black unless `pdf.bodyFont.color` is set |
| `--phlox-muted` | `#667085` | Section titles, labels, table headers, secondary text, quotes | The same, through the header fonts and the block styles `label`, `muted` and `foot` |
| `--phlox-faint` | `#98a2b3` | The footer text | Not used |
| `--phlox-rule` | `#e4e7ec` | Thin lines (rules, table rows, quotes) | The lines between table rows |
| `--phlox-wash` | `#f6f7f9` | Background of the totals | Background of the totals (block style `totals`) |
| `--phlox-accent` | `#245c64` | Links, the document kind, the line below the header, the amount due, the labels of the payment block | The document kind, the line below the header and the amount due: block styles `kind`, `rule`, `due` |
| `--phlox-accent-wash` | `#e8f1f2` | Background of the payment block | Background of the payment block (block style `pay`) |

Pick the colours of the scale so that the text stays readable: `--phlox-ink` on white, white on `--phlox-accent` (the amount due is white on the accent), and `--phlox-muted` on `--phlox-wash`.

Rules for the values (colour formats, `var()`) are on the [[Themes]] page.

## Level 2: HTML

### The classes

The HTML writer puts a class on every block. The classes of the default layout are in the stylesheet that ships with phlox (`phlox-default.tcss` in `phlox-html`, where `{p}` stands for the prefix). The prefix is `phlox-`; it can be changed with `html.cssClassPrefix`.

| Class | Element |
|-------|---------|
| `phlox-page` | The page |
| `phlox-logo` | The image `attachment:logo` |
| `phlox-watermark-user`, `phlox-watermark-program` | The watermarks |
| `phlox-title`, `phlox-section-title`, `phlox-subsection-title` | Headings of level 1, 2 and 3 |
| `phlox-table` | Every table |
| `phlox-row` | A `{{row:name}}` of the template; it also has the class `phlox-name` |
| `phlox-` + a name | Every block that the template names with `{{class:name}}`, `{{group:name}}` or `{{row:name}}`, for example `phlox-due`, `phlox-pay`, `phlox-totals`, `phlox-party-name` |

### Where the CSS goes

| Setting | Meaning |
|---------|---------|
| `html.customStylesheet` | CSS text, added after the default stylesheet |
| `html.customStylesheetFile` | Path of a CSS file, relative to the theme file. If both are given, the file comes first |
| `html.embeddedStylesheet` | `false` leaves the default stylesheet out of the document. The custom stylesheet, the variables and the fonts stay |
| `html.cssClassPrefix` | Prefix of all classes |

The variables of the theme are also written into the page as CSS custom properties (`:root{--blue:#1a56db;...}`), after the default stylesheet and before the custom one.

The default stylesheet is written for A4: `@page{size:A4}` and a `.phlox-page` of 210 mm by 297 mm. `pdf.pageSize` has no effect on it, because the HTML output does not read the `pdf` part of a theme. For another paper size add the rules to the custom stylesheet, for example `@page{size:letter}.phlox-page{width:216mm;min-height:279mm}`.

There is a difference between the two ways to add CSS, which is easy to miss:

- In `customStylesheet`, `var(--name)` is replaced **when the theme is applied**, as in every text value of the theme. The generated CSS contains the colour (`.phlox-title{color:#1a56db}`). The variable must be defined in the theme, otherwise applying the theme fails.
- A CSS file is not changed. `var(--name)` stays as it is and is resolved by the browser, so the file can also use the variables of the default stylesheet that the theme does not define.

## Level 2: PDF

The PDF is not drawn from CSS, so it has its own settings. They are in the `pdf` part of the theme.

| Key | Meaning |
|-----|---------|
| `pageSize`, `landscape`, `margins` | Page size and margins |
| `bodyFont` | Size, weight and colour of the text. Default: 10 pt, regular, black |
| `headerFont` | The section headers. Default: 8 pt, bold, `--phlox-muted` |
| `tableHeaderFont` | The table headers. Default: 7.5 pt, bold, `--phlox-muted` |
| `blockStyles` | The look of the blocks that the template names, see below |

A font setting has the keys `size`, `bold` and `color`; only the keys that are named change. The font family is set with `pdf.fonts`, see [Fonts and other scripts](Styling#fonts-and-other-scripts).

### Block styles

A block that the template names with `{{class:name}}`, `{{group:name}}` or `{{row:name}}` is styled by the block style of that name. A block with several names gets all their styles, and a later one wins for what it sets. The default layout registers these styles:

| Name | Look |
|------|------|
| `kind` | The document kind above the title: accent colour, 8.5 pt, bold |
| `label` | Small labels: muted, 7.5 pt, bold |
| `muted` | Secondary text: muted, 8.5 pt |
| `party-name` | The name of a party: 11 pt, bold |
| `rule` | The line below the header: 1.5 pt, accent colour |
| `totals` | The totals: `--phlox-wash` background, padding 8 |
| `due` | The amount due: accent background, white bold text, padding 8 |
| `pay` | The payment block: `--phlox-accent-wash` background, padding 10 |
| `foot` | The footer: muted, 7.5 pt |
| `head-logo`, `totals-col` | The width of a cell in a row: 25 % and 42 % |

A block style has the keys `fill`, `text`, `padding`, `borderTop`, `borderBottom` (objects with `color` and `width`), `fontSize`, `bold`, `widthPercent` and `keepTogether` (the group is not split between two pages unless it is higher than a page; the default `pay` style has it). The text colour, the font size and the bold of a group, row, table, list or block quote apply to the text inside it, unless that has an own value; headings and table header rows keep their font size. Fill, padding and lines work on all of them, on a table row and on a code block as well. A style in a theme **changes the style of the same name** and keeps the rest, so `{"pay": {"padding": 14}}` only changes the padding. `extends` starts a new style from another one, and `reset: true` starts from nothing. All keys are described on the [[Themes]] page.

What the PDF cannot do: there is no inline colour, underline or font size, because CommonMark has no syntax for it. Colour a block, not a word. The level 1 heading is black, bold and 18 pt; to colour it, give it a name in your own template (`{{class:invoice-title}}` in front of the heading) and register a block style for that name.

## Fonts and other scripts

**HTML** uses the fonts of the browser, and the page declares UTF-8, so any script works as long as the reader has a font for it. To make the invoice look the same everywhere, embed a font with `html.fonts` (same keys as `pdf.fonts`; `.ttf`, `.otf`, `.woff` and `.woff2` files work). The files become `@font-face` rules with `data:` URIs inside the stylesheet, so the HTML stays one file and gets larger, and `body` uses the font before the default font stack. A style without a file is synthesised by the browser from the regular font. The fonts are part of the embedded stylesheet, so they need `embeddedStylesheet` (the default). In Java, use `HtmlRenderContext.setFontFamily (HtmlFontFamily)`.

**Command line:** `--font <file>` (with `--font-bold`, `--font-italic` and `--font-bold-italic`) sets the fonts of HTML **and** PDF in one go; the options win over the theme. The PDF needs a `.ttf` or `.otf` file.

**PDF** is different. The default fonts are the standard fonts of PDF (Helvetica), and they only contain the characters of Western European languages. Every other character, such as the Cyrillic letters of a Bulgarian company name or the Greek letters of an Athens address, is drawn as `?`. The text is lost in the PDF. By default a warning in the log names the first such character of a document; `PdfRenderContext.setMissingCodePointCallback` replaces it by your own action, which is called once per font and character, for example to collect the characters or, with an exception, to refuse the PDF. The same holds for a custom font without the character. Use a font that contains the characters. The fonts are embedded into the PDF, so it looks the same everywhere, and it gets larger.

In a theme, name a file for each style (the regular file is required; a style without a file uses the closest style that has one):

```json
{
  "pdf": {
    "fonts": {
      "regular": "fonts/Roboto-Regular.ttf",
      "bold": "fonts/Roboto-Bold.ttf",
      "italic": "fonts/Roboto-Italic.ttf",
      "boldItalic": "fonts/Roboto-BoldItalic.ttf"
    }
  }
}
```

A path is relative to the theme file; `classpath:path` reads a resource. Only `.ttf` and `.otf` files work. The key `bold: true` of `bodyFont`, `headerFont` and `tableHeaderFont` then selects the bold font of the family, and the sizes and colours of these fonts stay.

In Java, use the fonts of the [ph-fonts](https://github.com/phax/ph-fonts) project (one Maven artefact per font family, for example `com.helger.font:ph-fonts-roboto`) or any other font resource:

```java
final PdfFontFamily aFonts = PdfFontFamily.of (EFontResourceRoboto.ROBOTO_NORMAL,
                                               EFontResourceRoboto.ROBOTO_BOLD,
                                               EFontResourceRoboto.ROBOTO_NORMAL_ITALIC,
                                               EFontResourceRoboto.ROBOTO_BOLD_ITALIC);
final PdfRenderContext aCtx = new PdfRenderContext ().setFontFamily (aFonts);
```

Call `setFontFamily` before you change the sizes and colours of the fonts; it switches the body font, the header font and the table header font to the new family.

Things to know:

- **Choose the font by its characters.** Roboto contains Latin, Cyrillic and Greek and the euro and rouble signs; it is what the tests use (`PdfSyntheticInvoiceTest`). Open Sans has the same scripts, but not the rouble sign. Other fonts of ph-fonts cover Chinese (Noto Sans SC, TC, HK) and Arabic (Markazi); these are not tested with phlox.
- **Code uses the family too.** Text in backticks (the IBAN in the default template, for example) and fenced or indented code blocks use the family, so with a custom family nothing is drawn in Courier. Only the standard fonts use Courier for code. A family has no monospace font, so code is not monospaced then.
- **Licences are yours.** phlox does not ship any font. Check the licence of the font you embed; the ph-fonts project lists the licence of each family.
- **Watermarks follow the family.** A user watermark in Cyrillic or Greek needs the family as well.

## Level 3: your own template

When the structure has to change, and not only the look, write your own `.ptpl` template and select it with `common.template` in the theme or `--template` on the command line. The template names its blocks with `{{class:name}}`, `{{group:name}}` and `{{row:name}}`, and the same names are the CSS classes in HTML and the block styles in PDF. So a new block needs a CSS rule for HTML and a `pdf.blockStyles` entry for PDF; both can live in the theme. See [[Template Language]].

## More in the theme

| Setting | Page |
|---------|------|
| Language, date style, number of decimals | [[Themes]] (`common`) |
| Logo | [[Themes]] (`common.logo`) |
| Watermark | [[Watermarking]] |

## Mistakes the reader catches

- An unknown key is an error with its place (`pdf.pageSzie`), so a typo does not silently do nothing. The keys of `common`, `html`, `pdf` and `text` are checked when the theme is applied.
- A variable that is not defined, and has no fallback, is an error.
- A name in `blockStyles` that the template never uses is not an error; it simply has no effect.
- A font file that is missing, is not a `.ttf` or `.otf` file or cannot be loaded is an error with the place of the key (`pdf.fonts.regular`, `html.fonts`). For HTML `.woff` and `.woff2` files work as well.
