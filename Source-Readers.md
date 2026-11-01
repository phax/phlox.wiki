# Source Readers

A **reader** parses an electronic invoice in one of the supported syntaxes and populates a [[Domain Model|Domain-Model]] `PhloxInvoice`. Readers do not validate business rules; they only translate the source structure into the syntax-neutral intermediate model.

## SPI

```java
package com.helger.phlox.api.read;

public interface IInvoiceReader <SRC>
{
  @Nullable
  PhloxInvoice read (@NonNull SRC aSource, @NonNull ErrorList aErrors);
}
```

- Returns `null` when parsing failed catastrophically (malformed XML, wrong root element, a document that the XSD rejects).
- Adds warnings to `aErrors` for recoverable problems and still returns a model: an unknown BT-3 code, a CII date that cannot be read or has an unsupported format, a UBL 2.5 issue time without offset, a UBL 2.1 VAT subtotal in another currency than BT-5. The value concerned stays empty. A value of the invoice in such a message goes through `PhloxLogHelper.sanitise`, which replaces control characters and caps the length; the same holds for every log message that contains one.
- Caller treats the result as **successful** only if both: result is non-null AND `aErrors.containsAtLeastOneError()` is `false`. Same rule as `en16931-cii2ubl`.

## Concrete readers

### `UblInvoiceReader` (module `phlox-ubl`)

Reads UBL `Invoice` and `CreditNote` documents. The module supports **the two UBL versions that EN 16931 has a syntax binding for**:

| UBL version | EN 16931 edition | ph-ubl artifact | Package-private reader |
|-------------|------------------|-----------------|------------------------|
| **UBL 2.1** | EN 16931:2017 | `com.helger.ubl:ph-ubl21` | `Ubl21InvoiceReader` |
| **UBL 2.5** | EN 16931:2026 | `com.helger.ubl:ph-ubl25` | `Ubl25InvoiceReader` |

No other UBL versions are in scope — EN 16931 only specifies bindings for these two. Both bindings live in **the same `phlox-ubl` module**, but the 2026 mapping is **not** a renamed copy of the 2017 one: the semantic model gained 52 BTs and 7 BGs and several XPaths changed (BT-10, BT-21/22, BT-32, BT-90, BT-161, credit note BT-9/BT-11/BT-18). `UblInvoiceReader` is therefore a thin public facade that delegates to one dedicated reader per edition.

```java
// EN 16931:2017 binding (UBL 2.1)
final PhloxInvoice aModel = UblInvoiceReader.fromUbl21 ().read (aXMLStream, aErrors);

// EN 16931:2026 binding (UBL 2.5)
final PhloxInvoice aModel = UblInvoiceReader.fromUbl25 ().read (aXMLStream, aErrors);

// Edition taken from BT-24 (Specification identifier)
// The public no-arg constructor is equivalent
final PhloxInvoice aModel = UblInvoiceReader.autoDetect ().read (aXMLStream, aErrors);
```

Internally:

1. Sniff the root element (`Invoice` vs `CreditNote`) to pick the right marshaller variant for the chosen UBL version.
2. Use `com.helger.ubl21.UBL21Marshaller` or `com.helger.ubl25.UBL25Marshaller` to obtain the typed JAXB object (`..._21` or `..._25` packages).
3. Determine the document kind from BT-3, with the same helper as in CII (`PhloxReaderHelper.getDocumentKind`, based on `EEN16931InvoiceTypeCode` from `en16931-basics`). So a UBL `Invoice` with BT-3 = 381 is a credit note, and it gets no EPC QR code. The root element only decides if BT-3 is missing or unknown; an unknown code also adds the warning that CII adds.
4. Walk the JAXB tree and populate the model. Element paths come from the **UBL Invoice** and **UBL Credit Note** columns of the EN 16931 three-way mappings (`../en16931-cii2ubl/docs/en16931-2017-syntax.md`, `en16931-2026-syntax.md`).

**Credit-Note-specific paths.** A handful of BTs sit at different element paths in `CreditNote` than in `Invoice`. The readers handle them with small dispatch helpers that take the appropriate JAXB type. Notable cases:

- BT-3 — `InvoiceTypeCode` vs `CreditNoteTypeCode`.
- BT-9 — header `DueDate` (Invoice) vs `PaymentMeans/PaymentDueDate` (Credit Note, 2017 only; 2026 uses `DueDate` for both).
- BG-25 — `InvoiceLine` vs `CreditNoteLine`.
- BT-129 — `InvoicedQuantity` vs `CreditedQuantity`.
- BT-18 — `DocumentTypeCode` = `130` (Invoice) vs `DocumentType` = `ATS` (Credit Note, 2017 only; 2026 uses `130` for both). The 2017 credit note also accepts `130`.

**BT-11 in the credit note of UBL 2.1.** That version has no `cac:ProjectReference` in a credit note, so the binding uses `cac:AdditionalDocumentReference/cbc:ID` without a discriminator. The reader takes the first reference that has only an ID as BT-11. Every other reference stays in BG-24; so a supporting document that has nothing but an ID is read as BT-11.

**BT-193 without `@listID`.** BT-145 and BT-193 share `cbc:AllowanceChargeReasonCode`, and the binding allows to omit BT-193-1 because `5153` is its only value. A code without `@listID` is BT-193 if it is part of UNTDID 5153 (`EEN16931DutyTaxFeeTypeCode`) and neither `VAT` nor part of UNTDID 7161. A code of both lists stays BT-145. BT-193-1 is then `5153`. The document level has no such rule: BT-177-1 cannot be omitted.

**The filler `None`.** Where a UBL element is mandatory but the business term is absent, the binding prescribes the value `None` (`EN16931CodeLists.MISSING_VALUE_PLACEHOLDER`). The readers treat it as not present for BT-13, BT-132, BT-190, BT-192, BT-199 and BT-201. The filler `NA` of Peppol documents, which the binding does not know, is treated the same way.

**BT-90.** The bank assigned creditor identifier is a `PartyIdentification` of the seller or the payee with `@schemeID` = `SEPA`. It is never a BT-29 or BT-60. It ends up in BG-19 if there is a mandate or if any payment means is a direct debit (code 49 or 59), also without BT-89; otherwise it is not shown. CII uses the same rule.

**BT-128.** The first line `DocumentReference` with `DocumentTypeCode` = `130`; a reference with another code is not the object identifier.

**Auto-detection.** `UblInvoiceReader.autoDetect()` parses the document once and asks `EEN16931Edition.detect (Node)` (from [`en16931-basics`](https://github.com/phax/en16931-basics)) for the edition behind BT-24. The XML namespaces cannot be used for this, because UBL 2.1 and 2.5 share them. When BT-24 is missing or is not an EN 16931 identifier, the reader returns `null` and adds an error that names BT-24 and the explicit factories; use `fromUbl21()` / `fromUbl25()` for such documents. The explicit factories never inspect BT-24.

### `CiiInvoiceReader` (module `phlox-cii`)

Reads CII `CrossIndustryInvoice` documents:

| CII release | EN 16931 edition | ph-cii artifact | Package-private reader |
|-------------|------------------|-----------------|------------------------|
| **D16B** | EN 16931:2017 | `com.helger.cii:ph-cii-d16b` | `CiiD16BInvoiceReader` |
| **D25A** | EN 16931:2026 | `com.helger.cii:ph-cii-d25a` | `CiiD25AInvoiceReader` |

```java
final PhloxInvoice aModel2017 = CiiInvoiceReader.fromD16B ().read (aXMLStream, aErrors);
final PhloxInvoice aModel2026 = CiiInvoiceReader.fromD25A ().read (aXMLStream, aErrors);
// Edition taken from BT-24; the public no-arg constructor is equivalent
final PhloxInvoice aModelAuto = CiiInvoiceReader.autoDetect ().read (aXMLStream, aErrors);
```

CII D16B and D25A use identical namespaces, and a D16B instance also validates against the D25A schema, so BT-24 is the only reliable discriminator — see the auto-detection rules above, which apply unchanged.

Internally:

1. Use `CIID16BCrossIndustryInvoiceTypeMarshaller` or `CIID25ACrossIndustryInvoiceTypeMarshaller`.
2. Determine document kind (`INVOICE` vs `CREDIT_NOTE`) from `ExchangedDocument/TypeCode` with `PhloxReaderHelper.getDocumentKind`, for both releases.
3. Walk the JAXB tree and populate the model from the **CII D16B** or **CII D25A** column of the mapping doc.

**CII gotchas the readers have to deal with:**

- **Discriminators.** Multiple BTs share the same parent element and are told apart by `TypeCode` (BT-17/18/BG-24), `ChargeIndicator` (BG-20/BG-21), `schemeID` (BT-31 VAT vs BT-32 tax-reg via `"VA"`/`"FC"`), or `@currencyID` (BT-110 vs BT-111). The readers filter by these on the way in.
- **Date formats.** CII dates are `udt:DateTimeString` with `@format` `102` (`yyyyMMdd`); since 2026 BT-166 uses `208` (date and time with offset). All dates are normalised to `LocalDate`, BT-166 to `OffsetTime`. Both releases read the formats of `EEN16931DateFormatCode`, `102` if `@format` is missing. A date that cannot be read stays empty and adds a warning.
- **BT-8.** The binding uses UNTDID 2475 (5, 29, 72), UBL uses UNTDID 2005 (3, 35, 432). The readers map it with `EN16931CodeLists.mapDueDateTypeCodeCIIToUBL`, so the model holds the same code for both syntaxes.
- **BG-18 and BG-19.** The card is taken from the first payment means that has one, as in UBL. BT-91 and BT-90 do not need a BT-89: BG-19 exists if there is a mandate or a payer account, and BT-90 joins it then or if any payment means is a direct debit (code 49 or 59). BT-91 is `IBANID` if present, `ProprietaryID` otherwise, in both releases.
- **BT-83.** It sits on the settlement, so it is kept without any payment means.
- **BG-24.** Every `AdditionalReferencedDocument` that is neither `50` (BT-17) nor `130` (BT-18) is a supporting document, as in UBL. The binding only knows `916`; phlox validates nothing, so another code does not make the document vanish.
- **BT-184.** Only set if it differs from BT-5, as in UBL.
- **D25A changes.** `BuyerReferenceID` instead of `BuyerReference`, `GlobalID` only for the party identifiers BT-29/46/60/71, `Value` or `ValueMeasure` for item attributes.
- **Contacts and identifiers.** `PersonName` or `DepartmentName` for BT-41 and BT-56, in both releases. For BT-60 and BT-71 `GlobalID` wins over `ID`, because only `GlobalID` has a scheme identifier.
- **Sign of amounts.** CII credit notes carry positive amounts; the EN 16931 model also treats them as positive. No sign manipulation in the readers.

## Editions and the model

Both readers fill the same superset model. EN 16931:2026 terms stay empty for 2017 documents; `PhloxInvoice.getEdition ()` records the edition that was used. Two 2017 terms changed shape in the model for both editions: BT-10 is a list of identifiers (0..n since 2026) and BT-20 moved into BG-33 `PhloxPaymentTerms`. See [[Domain Model]].

All four readers share these rules:

- Every text is trimmed; a value that is empty after that is absent.
- No empty rows: a note, identifier, preceding invoice reference, supporting document, credit transfer, item attribute or item classification without a value is not added.
- One `PhloxPaymentTerms` per payment terms element of the source.
- If a term is 0..1 and the source repeats it, the first one counts: BT-32, BT-128, BT-147 and BT-148. The readers only differ where the bindings differ: BT-32 is `TaxScheme/ID` not `VAT` in UBL (2026: `LOC`, others are accepted), `@schemeID` = `FC` in D16B, and in D25A any scheme other than `VA`, because BT-32-1 allows ISO/IEC 6523 schemes.

**Documents of the 2017 binding with a forced edition.** The readers of the 2026 edition first read the element of their binding, and only if that gives nothing the one of the 2017 binding: `cbc:Note` for BG-1, `cbc:BuyerReference` and `ram:BuyerReference` for BT-10, `cac:PaymentMeans/cbc:PaymentDueDate` for BT-9 of a credit note, `ram:ID` for the party identifiers. So `--en-version 2026` on such a document loses none of them. If a document has both elements, only the one of the binding counts.

## What readers **do** validate

- **XSD.** The underlying `ph-ubl` and `ph-cii` marshallers perform XSD validation by default, and `phlox` keeps that on. Malformed-against-schema documents are rejected — the reader returns `null` and adds the JAXB validation event to the `ErrorList` (`GenericJAXBMarshaller.setCollectErrors`), followed by a generic error that names the syntax. The first error ends the reading, so one XSD error is reported per run. The event is no longer logged as well. The `ErrorList` holds the original text, which can contain values of the invoice.
- That's it on the validation side.

## What readers do **not** do

- **Limit the size of the input.** The XML parser and the time and memory of reading and rendering have no phlox limit. If your application reads invoices from untrusted sources, cap the size of the XML before you call the reader.
- They don't apply **Schematron** rules. EN 16931 business rules (BR-CO-*, BR-S-*, BR-CL-*, BR-AE-* …) live in Schematron and are out of scope here. Run `phive-rules-en16931` upstream if you need them.
- They don't reconcile arithmetic (e.g. confirming BT-115 = BT-112 − BT-113 + BT-114). The writer renders whatever the source contains; reconciliation is out of scope.
- They don't enrich with code-list values. The reader stores `"S"` for "Standard rate" verbatim; if the writer wants to print "Standardsatz" it looks that up itself (see [[Localization]]).

## Testing strategy

Each reader has a parallel JUnit test class that:

1. Loads every example file from the shared `phlox-testfiles` module (see [[Maven Module Structure]]). The module organises files as `external/en16931/<edition>/<syntax>/...` for `<edition>` ∈ {`2017`, `2026`} and `<syntax>` ∈ {`ubl`, `cii`}.
2. Parses it with the explicit factory of its edition and with `autoDetect ()` where the file carries a BT-24, and asserts that there are no errors and that the edition and the document kind are right.
3. Spot-checks the new EN 16931:2026 terms on the `d25a-new-*` files (payment terms, third-party charges, line delivery, line references, ...).
4. Checks the failure paths: `autoDetect ()` on a document without BT-24 and, for UBL, on input that is not XML.

`UblInvoiceReaderSyntheticTest` and `CiiInvoiceReaderSyntheticTest` cover the edge cases with hand-written files in `synthetic/` that are valid against the XSD but not against EN 16931. Each test runs over all files of its syntax, so that the readers of the two editions cannot drift apart.

JSON snapshots of the whole `PhloxInvoice` are not implemented yet; the assertions above catch mapping regressions for the terms they name.
