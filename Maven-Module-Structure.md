# Maven Module Structure

## Overview

`phlox` is a multi-module Maven project. The root POM is a **BOM** (Bill of Materials) — it pins versions for `ph-commons`, `ph-ubl`, `ph-cii`, `ph-oton`, `ph-pdf-layout`, `picocli`, etc. — and all submodules inherit from it.

Group ID: `com.helger.phlox`. First release: `0.5.0`.

## Module dependency diagram

```mermaid
graph TD
    parent[phlox-parent-pom]
    api[phlox-api]
    ubl[phlox-ubl]
    cii[phlox-cii]
    template[phlox-template]
    theme[phlox-theme]
    html[phlox-html]
    pdf[phlox-pdf]
    text[phlox-text]
    cli[phlox-cli]
    testfiles[phlox-testfiles]

    api       --> parent
    ubl       --> parent
    cii       --> parent
    template  --> parent
    theme     --> parent
    html      --> parent
    pdf       --> parent
    text      --> parent
    cli       --> parent
    testfiles --> parent

    ubl       --> api
    cii       --> api
    template  --> api
    theme     --> api
    theme     --> template
    html      --> api
    html      --> template
    html      --> theme
    pdf       --> api
    pdf       --> template
    pdf       --> theme
    text      --> api
    text      --> template
    text      --> theme

    cli  --> ubl
    cli  --> cii
    cli  --> template
    cli  --> theme
    cli  --> html
    cli  --> pdf
    cli  --> text

    ubl      -. test scope .-> testfiles
    cii      -. test scope .-> testfiles
    template -. test scope .-> testfiles
    html     -. test scope .-> testfiles
    pdf      -. test scope .-> testfiles
    text     -. test scope .-> testfiles
    cli      -. test scope .-> testfiles

    template -. test scope .-> ubl
    template -. test scope .-> cii
    html     -. test scope .-> ubl
    html     -. test scope .-> cii
    pdf      -. test scope .-> ubl
    pdf      -. test scope .-> cii
    text     -. test scope .-> ubl
    text     -. test scope .-> cii
```

Arrows mean "depends on" (solid = compile, dotted = test-scope). Notice that **no reader depends on a writer and vice versa** at compile scope — they only share `phlox-api`; the writer tests use the readers. This is what lets a caller pull only HTML rendering for UBL onto its classpath, leaving `ph-cii` and `ph-pdf-layout` out. Writers additionally depend on `phlox-template`, which holds the JMustache + commonmark-java machinery and the default `.ptpl` resource — see [[Template Language]] — and on `phlox-theme`.

## Modules

### `phlox-parent-pom`

The root POM. Acts as the BOM for all dependency version management. Pins:

- `ph-commons` (via `ph-commons-parent-pom` import scope).
- `ph-ubl` (via `ph-ubl-parent-pom` import scope).
- `ph-cii` (via `ph-cii-parent-pom` import scope).
- `ph-oton` (via `ph-oton-parent-pom` import scope).
- `ph-pdf-layout` (via `ph-pdf-layout-parent-pom` import scope).
- `en16931-basics` and `ph-codelists-unit`.
- `picocli`.
- `jmustache`, `commonmark` with its GFM extensions and ZXing `core`.
- `pdfcompare` and `kaltblut` for tests. `ph-pdf-layout` declares `pdfcompare` at compile scope, but only its own tests use it, so `phlox-pdf` excludes it; `config` and `commons-cli` go with it.

No source code in this module. Modeled on `en16931-cii2ubl-parent-pom`.

### `phlox-api`

The contract layer. Contains:

- **Intermediate model:** `PhloxInvoice` and all `Phlox*` child types (one per BG, plus reusable value objects). See [[Domain Model]].
- **SPIs:**
  - `IInvoiceReader<SRC>` — implemented by `phlox-ubl` and `phlox-cii`.
  - `IInvoiceWriter<CTX>` — implemented by `phlox-html`, `phlox-pdf` and `phlox-text`.
  - `IPhloxLabelResolver` — default implementation included; can be replaced.
  - `IPhloxTemplate` — implemented by `phlox-template` (small marker interface so `AbstractRenderContext.setTemplate(...)` stays in `phlox-api` without pulling JMustache or commonmark-java).
- **Render context:** `AbstractRenderContext`, `PhloxFormatOptions`.
- **Formatting helpers:** `PhloxFormat` (date/amount/percent/code-label formatting).
- **Resource bundles:** `phlox-labels_de.properties`, `phlox-labels_en.properties`, `phlox-labels_es.properties`, `phlox-labels_fr.properties`, `phlox-labels_nl.properties`. See [[Localization]].

**Dependencies:** `ph-commons`, `com.helger:en16931-basics` (for `EEN16931Edition`, the 2017/2026 edition enum, and the code lists) and `com.helger.codelists:ph-codelists-unit`. No JAXB, no PDF, no HTML libraries.

### `phlox-ubl`

Reads UBL Invoice and CreditNote documents into a `PhloxInvoice`. Supports **both** UBL versions that EN 16931 has a syntax binding for:

- **UBL 2.1** — EN 16931:2017.
- **UBL 2.5** — EN 16931:2026.

No other UBL versions are in scope. Both bindings live in this single module, behind one public facade; the mapping itself is implemented once per edition — see [[Source Readers]].

**Contains:**

- `UblInvoiceReader implements IInvoiceReader<InputStream>` with `fromUbl21()`, `fromUbl25()`, and `autoDetect()` factory methods (BT-24 based edition detection).
- Package-private `Ubl21InvoiceReader` (EN 2017) and `Ubl25InvoiceReader` (EN 2026), each walking its own JAXB tree.

**Dependencies:** `phlox-api`, `com.helger.ubl:ph-ubl21`, `com.helger.ubl:ph-ubl25`.

### `phlox-cii`

Reads CII `CrossIndustryInvoice` documents into a `PhloxInvoice`: D16B (EN 16931:2017) and D25A (EN 16931:2026).

**Contains:**

- `CiiInvoiceReader implements IInvoiceReader<InputStream>` with `fromD16B()`, `fromD25A()`, and `autoDetect()` factory methods (BT-24 based edition detection).
- Package-private `CiiD16BInvoiceReader` and `CiiD25AInvoiceReader`, each walking its own JAXB tree.

**Dependencies:** `phlox-api`, `com.helger.cii:ph-cii-d16b`, `com.helger.cii:ph-cii-d25a`.

### `phlox-template`

Holds everything that turns a `.ptpl` source file plus a `PhloxInvoice` into a renderable AST. See [[Template Language]] for the grammar.

**Contains:**

- `PhloxTemplate implements IPhloxTemplate` with factory methods `fromClasspath(String)`, `fromString(String)`, `fromFile(File)`.
- The JMustache wiring: a `Mustache.Collector` that resolves BT/BG paths and format modifiers against a `PhloxInvoice`, plus the `{{label:...}}` adapter that routes through `IPhloxLabelResolver`.
- The commonmark-java configuration: `Parser` with `TablesExtension` and `StrikethroughExtension` enabled, plus a tiny post-pass that lifts `{{class:...}}` block attributes and `{{pagebreak}}` markers out of the parsed AST into sidecar maps.
- The default template `default.ptpl` (language-independent — all literal strings route through `{{label:...}}` resource bundles in `phlox-api`).
- `PhloxTemplateAst` — the value type the three emitter modules consume.
- `AbstractPhloxAstVisitor` — the base class of the emitters: one abstract handler per node type of the AST, so that every output format has to handle every node type.

**Dependencies:** `phlox-api`, `com.helger.commons:ph-cache`, `com.samskivert:jmustache`, `org.commonmark:commonmark`, `org.commonmark:commonmark-ext-gfm-tables`, `org.commonmark:commonmark-ext-gfm-strikethrough`, `com.google.zxing:core` (QR codes). No HTML or PDF libraries — those live in the emitter modules.

**Why a separate module:** code organisation and reuse — the parser, the Mustache-to-`PhloxInvoice` adapter, and the default `.ptpl` are shared by all writers, so they belong in one place. It also draws a clean line between the template engine and the model: `phlox-template` depends on `phlox-api` but the reverse is not true, so the model stays free of JMustache/commonmark-java types. A consumer who only reads invoices (`phlox-api` + `phlox-ubl` or `phlox-cii`) does not pick up the template-engine jars at all; a consumer who writes invoices via `phlox-html` or `phlox-pdf` does pick them up transitively (~950 KB total), even if they never call `setTemplate(...)`.

### `phlox-theme`

Reads the JSON theme that defines the layout parameters of the HTML, the PDF and the plain-text output. See [[Themes]] for the file format.

**Contains:** `PhloxThemeReader`, the immutable `PhloxTheme` with typed access (`PhloxThemeObject`), the variable resolution (`var(--name)`) and `PhloxThemeApplier`, which applies the `common` part to a render context. `HtmlRenderContext.applyTheme` and `PdfRenderContext.applyTheme` apply the rest.

**Dependencies:** `phlox-api`, `phlox-template` (for the `template` parameter) and `ph-json`. The writers depend on it, so a caller can set the whole look from one file.

### `phlox-html`

Renders a `PhloxInvoice` to HTML5.

**Contains:**

- `HtmlInvoiceWriter implements IInvoiceWriter<HtmlRenderContext>` (`writeAsString`, `writeAsHcHtml`, and `writeTo` for an `OutputStream`).
- `HtmlTemplateEmitter` — walks the CommonMark tree of a `PhloxTemplateAst` and produces an `HCHtml` document (head, stylesheet, watermarks and page wrapper come from the package-private `HtmlDocumentSupport`). Used by `HtmlInvoiceWriter`.
- A default CSS stylesheet, loaded from a classpath resource.

**Dependencies:** `phlox-api`, `phlox-template`, `phlox-theme`, `com.helger.photon:ph-oton-html`.

### `phlox-pdf`

Renders a `PhloxInvoice` to PDF.

**Contains:**

- `PdfInvoiceWriter implements IInvoiceWriter<PdfRenderContext>` (writes to a supplied `OutputStream` or `File`).
- `PdfTemplateEmitter` — walks the CommonMark tree of a `PhloxTemplateAst` and produces `PLPageSet` content; inline styling goes through `PLRichText` from `ph-pdf-layout-richtext`. Used by `PdfInvoiceWriter`; `PdfRenderContext.putBlockStyle (...)` styles `{{class:name}}` blocks.
- Default `FontSpec` set (Helvetica regular + bold).

**Dependencies:** `phlox-api`, `phlox-template`, `phlox-theme`, `com.helger:ph-pdf-layout`, `com.helger:ph-pdf-layout-richtext`.

### `phlox-text`

Renders a `PhloxInvoice` to plain text, e.g. for accessibility or the preview of an email.

**Contains:**

- `TextInvoiceWriter implements IInvoiceWriter<TextRenderContext>` (returns a `String` or writes UTF-8 to an `OutputStream`).
- `TextRenderContext` — adds the line width (`setLineWidth`, default 80, 0 = no wrapping); `applyTheme` applies only the `common` part of a theme.
- `TextTemplateEmitter` — walks the CommonMark tree of a `PhloxTemplateAst` and produces the text: inline styling is stripped, tables are laid out in aligned columns, groups and rows are stacked. See [[Output Writers]].

**Dependencies:** `phlox-api`, `phlox-template`, `phlox-theme`. No third-party library of its own.

### `phlox-cli`

A command-line wrapper. Picocli-based, shaded into a fat JAR for `java -jar` use.

**Synopsis:**

```
java -jar phlox-cli-full.jar -i invoice.xml -o invoice.html -l de
java -jar phlox-cli-full.jar -i invoice.xml -o invoice.pdf  -f PDF -l en
java -jar phlox-cli-full.jar -i invoice.xml -o invoice.txt  -f TEXT
java -jar phlox-cli-full.jar -i invoice.xml -f TEXT        # to stdout (HTML and TEXT only)
```

Auto-detects source syntax (UBL vs CII) from the root element.

**Dependencies:** `phlox-ubl`, `phlox-cii`, `phlox-template`, `phlox-theme`, `phlox-html`, `phlox-pdf`, `phlox-text`, `picocli`, `jaxb-impl`, `slf4j-simple`. Produces `phlox-cli/target/phlox-cli-full.jar` via the Maven shade plugin, matching the layout of `en16931-cii2ubl-cli`.

### `phlox-testfiles`

A shared corpus of example invoices used by every reader and writer test. Modeled directly on `ph-cii-testfiles` from `../ph-cii/ph-cii-testfiles/` — packaging is plain `jar` (not `test-jar`), so consumers depend on it with `<scope>test</scope>`. The files are real EN 16931-conformant instances, hand-curated as "good cases" for regression testing.

**Folder layout** under `src/main/resources/external/en16931/`:

```
phlox-testfiles/src/main/resources/external/en16931/
├── 2017/                            # EN 16931:2017 (current edition)
│   ├── ubl/
│   │   ├── invoice/                 # *.xml — UBL 2.1 Invoice (22 files)
│   │   └── creditnote/              # *.xml — UBL 2.1 CreditNote (2 files)
│   └── cii/                         # CII D16B CrossIndustryInvoice (104 files; see README.md there)
│       ├── *.xml                    # core hand-curated examples (15 files)
│       ├── xrechnung/
│       │   ├── 1.2.2/               # XRechnung 1.2.2 corpus (21 files)
│       │   ├── 2.0.0/               # XRechnung 2.0.0 corpus (19 files)
│       │   ├── 3.0.2/               # XRechnung 3.0.2 corpus (33 files)
│       │   └── technical/           # comprehensive + minimal stress tests (6 files)
│       └── issues/                  # bug-regression fixtures (10 files; all well-formed CII)
├── 2026/                            # EN 16931:2026 (upcoming edition)
│   ├── ubl/
│   │   ├── invoice/                 # *.xml — UBL 2.5 Invoice
│   │   └── creditnote/              # *.xml — UBL 2.5 CreditNote
│   └── cii/                         # *.xml — CII D25A Invoice and CreditNote (flat)
└── synthetic/                       # written for phlox, partly generated by tools/generate-synthetic.py; not part of the EN 16931 examples
    └── ubl/invoice/                 # *.xml — UBL 2.1 Invoice (3 files)
```

Everything under `2017/cii/xrechnung/` and `2017/cii/issues/` is imported from `../en16931-cii2ubl/en16931-cii2ubl/src/test/resources/external/cii/`, preserving filenames and subdirectory structure. Provenance is documented in `2017/cii/README.md`.

**Java side:** `MockPhloxTestFiles` in `com.helger.phlox.testfiles` exposes typed lookups (`getUbl21InvoiceFiles()`, `getCiiD16BCoreFiles()`, `getCiiD16BXRechnung302Files()`, `getCiiD16BIssueFiles()`, `getCiiD16BFiles()` — the last returns every CII file across all sub-tiers). Test classes iterate those lists rather than walking the filesystem directly.

**Dependencies:** `ph-commons` only — this module deliberately has no dependency on `phlox-api`, so it can be consumed even by experiments outside this project.

**Why a separate module:** keeping test data out of `phlox-ubl` / `phlox-cii` test resources avoids duplicating the corpus across modules, keeps reader-test artifacts tiny, and gives the corpus its own version life so adding files doesn't churn the reader Jar.

## Why this split

| Decision | Rationale |
|----------|-----------|
| `api` separate from readers/writers | A consumer that only writes HTML for UBL pulls `phlox-api` + `phlox-ubl` + `phlox-html` (≈ ph-commons + ph-ubl21 + ph-ubl25 + ph-oton-html + the template engine), not the world. |
| Readers split per syntax (not per version) | `phlox-ubl` handles UBL 2.1 (EN 16931:2017) and UBL 2.5 (EN 16931:2026) together — those are the only two UBL versions EN 16931 has a binding for, and they share one public facade. CII binding lives in its own module. |
| Writers split per format | Adding a DOCX writer is one module with no cross-cutting changes. |
| `phlox-template` separate from `phlox-api` | JMustache and commonmark-java are pulled onto the classpath only for consumers of a writer (all writers render through a template). Marker `IPhloxTemplate` interface stays in `phlox-api` so `setTemplate(...)` is typed everywhere without dragging the parsers in. |
| CLI in its own module | The fat JAR is awkward and shouldn't be on consumers' classpaths. Same shape as `en16931-cii2ubl-cli`. |

## Build commands

```bash
mvn clean compile                # Compile all modules
mvn clean test                   # Run all tests
mvn clean package                # Build all JARs + the CLI fat JAR
mvn test -pl phlox-ubl           # Run only the UBL reader tests
mvn test -pl phlox-pdf -Dtest=PdfInvoiceWriterTest#testRenderUblToPdf
```

Requires Java 17+ (matches `en16931-cii2ubl`).
