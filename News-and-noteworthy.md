# News and noteworthy

0.1.0 — Unreleased
* Project bootstrapped in specification phase. See [[Architecture Overview]] for the agreed shape and [[Roadmap]] for the planned 0.1.0 deliverables.
* Three-stage pipeline: source readers (UBL, CII) → intermediate model (`PhloxInvoice`) → output writers (HTML, PDF).
* Initial language support: English and German.
* New base class `AbstractPhloxAstVisitor` in `phlox-template`. `HtmlTemplateEmitter` and `PdfTemplateEmitter` extend it, so that a new node type has to be handled by every output format.
