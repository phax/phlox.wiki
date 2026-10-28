# Localization

The intermediate model carries **no human text** — only EN 16931 identifiers and raw values. Writers translate those identifiers into a chosen language at render time. The same translation path is exposed to custom templates through the `{{label:...}}` placeholder — see [[Template Language]] — so a single language-independent template renders correctly in every supported locale.

## Supported languages

| Locale | Status | Resource bundle |
|--------|--------|-----------------|
| `en` (English) | First class | `phlox-labels_en.properties` |
| `de` (German) | First class | `phlox-labels_de.properties` |
| `es` (Spanish) | First class | `phlox-labels_es.properties` |
| anything else | Falls back to `en` | — |

Adding a language is a matter of dropping a translated properties file onto the classpath. No code changes.

## Resource bundle structure

There are **two** bundles, both packaged in `phlox-api`:

### `phlox-labels` — section titles and BG/BT labels

Keyed by EN 16931 identifier:

```properties
# phlox-labels_en.properties
BT-1   = Invoice number
BT-2   = Invoice issue date
BT-5   = Currency
BG-4   = Seller
BG-7   = Buyer
BG-22  = Document totals
BG-25  = Invoice lines
# ... one entry per BG and per BT used by writers
```

```properties
# phlox-labels_de.properties
BT-1   = Rechnungsnummer
BT-2   = Rechnungsdatum
BT-5   = Währung
BG-4   = Verkäufer
BG-7   = Käufer
BG-22  = Dokumentensummen
BG-25  = Rechnungspositionen
```

Plus a small set of synthetic keys for things that don't correspond to a single BT:

```properties
section.header.title.invoice      = Invoice
section.header.title.creditnote   = Credit Note
section.parties.title             = Parties
section.references.title          = References
section.payment.title             = Payment
section.notes.title               = Notes
section.lines.column.number       = #
section.lines.column.description  = Description
section.lines.column.quantity     = Qty
section.lines.column.unitprice    = Unit price
section.lines.column.linetotal    = Line total
section.totals.subtotal           = Subtotal
section.totals.vat                = VAT
section.totals.total              = Total
section.totals.due                = Amount due
```

### Code list values

The names of code list values are not part of phlox. They come from the code lists themselves, see the [code-list lookup chain](Localization#code-list-lookup-chain) below.

## API

```java
package com.helger.phlox.api.i18n;

public interface IPhloxLabelResolver
{
  /** Looks up a section/BG/BT label. Returns the key itself on miss. */
  @Nonnull
  String getLabel (@Nonnull String sKey, @Nonnull Locale aLocale);

  /** Looks up a code-list value description. Returns the code itself on miss. */
  @Nonnull
  String getCodeLabel (@Nonnull String sListName, @Nonnull String sCode, @Nonnull Locale aLocale);
}

public final class DefaultPhloxLabelResolver implements IPhloxLabelResolver
{
  // ResourceBundle-backed; used by all writers when none is supplied.
}
```

A caller who needs labels for branded terminology (e.g. "Invoice #" instead of "Invoice number") can supply a custom `IPhloxLabelResolver` through `RenderContext.setLabelResolver (...)` without rewriting any rendering code.

## Code-list lookup chain

`DefaultPhloxLabelResolver.getCodeLabel (list, code, locale)` finds the code in the list and asks it for `getDisplayText (locale)`. A dotted list name such as `vat.category` is the same as `vatcategory`.

| List name | Source |
|-----------|--------|
| `allowancereason`, `chargereason`, `doctype`, `eas`, `icd`, `itemtype`, `notesubject`, `paymentmeans`, `referencequalifier`, `vatcategory`, `vatexemption`, `country`, `currency` | the enums `EEN16931*Code` of [`en16931-basics`](https://github.com/phax/en16931-basics) |
| `unit` | `UnitCodes` of [`ph-codelists-unit`](https://github.com/phax/ph-codelists) (UN/ECE Recommendation 20 and 21); English names plus a German translation (`ph-codelists-unit_de.properties`) |

Every list falls back to the English name if it has no text in the requested language. At the moment German names exist for the VAT categories, the payment means, the invoice type role (Rechnung / Gutschrift) and the unit codes; countries and currencies take the names of the JDK; the document types and all other lists are English only. A code that is in no list is shown as the code itself, with a WARN in the log. Translations are added in `en16931-basics` and `ph-codelists`, not in phlox, so every project benefits.

## Label policy for the German bundle

The German BG/BT labels follow the German draft of EN 16931-1. Terms that the draft does not contain (BG-39, BT-215 to BT-220, the scheme and list identifier sub-terms BT-167-1/-2, BT-177-1, BT-193-1) are proposals that follow the wording of related terms (for example *Vorhergehende Rechnungsreferenz* for BG-3, *Zahlungsdienstleister* and *Belastetes Konto* for BG-19, *Auftragsreferenz* for sales orders). Replace them when the official German text is published.

## Label policy for the Spanish bundle

The Spanish BG/BT labels follow the Spanish names of the EN 16931 terms in Annex I of Orden HAC/1028/2026 (BOE-A-2026-20587), the Spanish e-invoicing order, where they match the meaning of the European term.

## Fallback rules

| Situation | Behaviour |
|-----------|-----------|
| Locale not present in bundle | `ResourceBundle.getBundle` falls back through the standard parent chain (`de_AT` → `de` → `en`). |
| Key missing in selected language but present in `en` | Use the `en` value. |
| Key missing everywhere | Return the key (`"BT-99"`) so the gap is visible in output. Log once at WARN. |
| Code missing in the code list | The code itself is returned, with a WARN in the log. |

## Date and number formatting

Locale also drives:

- `DateTimeFormatter.ofLocalizedDate (FormatStyle.MEDIUM).withLocale (locale)` for all dates.
- `NumberFormat.getCurrencyInstance (locale)` for amounts, **but** the actual currency comes from `BT-5` (not from the locale), so the formatter is configured per-call with `setCurrency(...)`.
- `NumberFormat.getPercentInstance (locale)` for percentages.

These are the only locale-sensitive operations the writers perform.

## Adding a new language

1. Translate `phlox-labels_en.properties` to `phlox-labels_<lang>.properties`.
2. Drop the file onto the classpath — no other change is necessary. Code list names have their own translation mechanism in `en16931-basics` and `ph-codelists`.
3. Pass `new RenderContext().setLocale(new Locale("<lang>"))` to the writer.

Adding a language inside the project (so it ships in the JAR) is a documentation-only PR — the build picks up the new files automatically.
