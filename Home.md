![Logo](https://github.com/phax/phlox/blob/main/docs/logo/phlox-logo-644-180.png)

Welcome to the **phlox** wiki!

`phlox` is a Java library for **visualizing electronic invoices**. It reads invoices in either UBL or CII syntax, lifts them into a syntax-neutral intermediate model that carries every EN 16931 business term (BG/BT), and serializes that model into HTML, PDF (optionally as PDF/A, PDF/UA or ZUGFeRD / Factur-X hybrid invoice) or plain text — in multiple human languages.

The name is taken from the flower [phlox](https://en.wikipedia.org/wiki/Phlox) — it starts with "ph" like the other projects of the same author, and it fits a project about visualization.

## At a glance

```
┌────────────────┐     ┌──────────────────┐     ┌────────────────┐
│ UBL 2.1 / 2.5  │ ──▶ │                  │ ──▶ │ HTML output    │
│ Invoice and    │     │   PhloxInvoice   │     │                │
│ CreditNote     │     │  (EN 16931 BGs)  │ ──▶ │ PDF output     │
│ CII D16B / D25A│ ──▶ │                  │     │                │
│                │     │                  │ ──▶ │ PDF/A output   │
│                │     │                  │     │ (+ PDF/UA,     │
│                │     │                  │     │ ZUGFeRD)       │
│                │     │                  │     │                │
│                │     │                  │ ──▶ │ Plain text     │
└────────────────┘     └──────────────────┘     └────────────────┘
  Source readers        Intermediate model            Writers
```

The intermediate model is the heart of the design: every reader populates the same shape; every writer consumes the same shape. New source syntaxes and new output formats can be added without touching either side of the pipeline.

## Table of contents

* [[News and noteworthy]]
* [[Architecture Overview]]
  * [[Domain Model]] — the EN 16931 BGs and BTs `phlox` represents
  * [[Source Readers]] — UBL 2.1 / 2.5 and CII D16B / D25A
  * [[Output Writers]] — HTML, PDF and plain text
  * [[Template Language]] — customise the output without writing Java
  * [[Themes]] — colours, fonts, page layout and defaults from one JSON file
  * [[Styling]] — change the look of HTML and PDF, with a complete example in blue
  * [[Template Processing]] — how a .ptpl flows through the engine
  * [[Localization]] — Dutch, English, French, German, Spanish, and adding more
* [[Watermarking]] — user watermarks and the program/edition watermark
* [[PDF/A and ZUGFeRD|PDF-A]] — PDF/A, PDF/UA and ZUGFeRD / Factur-X hybrid invoices
* [[Maven Module Structure]]
* [[Configuration Properties]]
* [[Roadmap]]
* [[Contributing]]

## Scope

**In scope (initial release):**

| Concern | Supported |
|---------|-----------|
| Source syntax | UBL 2.1 and CII D16B (EN 16931:2017); UBL 2.5 and CII D25A (EN 16931:2026); edition auto-detected from BT-24 |
| Source validation | XSD only (Schematron is out of scope — use `phive-rules-en16931`) |
| Output format | HTML5, PDF (also PDF/A-2/3, PDF/UA-1 and ZUGFeRD / Factur-X, see [[PDF/A and ZUGFeRD|PDF-A]]), plain text |
| Languages | Dutch (`nl`), English (`en`), French (`fr`), German (`de`), Spanish (`es`) |
| EN 16931 coverage | All BGs (BG-1..BG-39) and BTs (BT-1..BT-220) of EN 16931:2017 and EN 16931:2026. All data of the XML appears in the output of the default template, every occurrence of a repeated element, and `PdfAllDataShownTest` enforces it on all test invoices; the exceptions are listed there |
| Watermarking | User watermark + program/edition watermark (HTML, PDF and plain text) — see [[Watermarking]] |
| QR codes | Any text from a template, and the EPC QR code (SEPA credit transfer) in the default template — see [[Template Language]] |
| Customisation | Optional `.ptpl` templates (JMustache + CommonMark) — see [[Template Language]]; for HTML, PDF and plain text, also from the CLI with `--template` |
| Look | A JSON theme with colour variables, fonts, page size, margins, block styles, language, logo and watermark — see [[Themes]]; from the CLI with `--theme`; fonts with `--font` |

**Out of scope (initial release):**

- Writing (creating) invoices — `phlox` only reads.
- Validation of business rules — use `phorm` based on `phive-rules-en16931` upstream.
- Conversion between syntaxes — use `en16931-cii2ubl` for that.
- XSLT-based visualizations (e.g. ZUGFeRD, Peppol) — `phlox` builds output programmatically, not from stylesheets.

## Licence

Apache License 2.0.
