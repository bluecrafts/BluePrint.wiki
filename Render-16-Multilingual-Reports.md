# Multilingual Reports

**What this chapter covers** — how one report template prints in several languages: where the
translations live, how you choose the language when you render, what can be translated, and how
numbers and dates follow the language.

---

## One file, several languages

A multilingual report is still **one template**. You write it in one language — its **source
language** — and the template carries the translations next to it, in a `localization` block. When
you render, you say which language you want; the engine swaps in the translations and leaves
everything else alone.

| Rendered in | What the reader sees |
|---|---|
| The source language | The texts exactly as written in the elements |
| A language with translations | The translated texts, and the source text wherever a translation is missing |
| A language with no translations at all | The source texts. Nothing fails |

A missing translation never leaves a gap: the reader gets the original text instead. Values from
the database — product names, customer names — are data, not report text, and are never translated.

The sample report `nw-41-multilingual-products.bpt` in the Northwind samples is written in English
and translated into German and French.

---

## Choosing the language

Set the language when you render. Use a language tag such as `en`, `de`, `fr` or `en-GB`;
upper and lower case do not matter.

```csharp
var report = BluePrintDocument.Load("Products.bpt");
report.Language = "de";
report.ExportToPdf("Products.de.pdf");
```

The language is decided once per render, in this order:

| | Where it comes from |
|---|---|
| 1 | The `Language` property of the document, or of a `LayoutEngine` you create yourself |
| 2 | `BpLocalization.DefaultLanguage`, set once at startup for the whole application |
| 3 | The report's source language |

The engine never guesses the language from the machine. A desktop application that wants to follow
the user's Windows language passes it in itself:

```csharp
using System.Globalization;
using BluePrint.Render.Localization;

BpLocalization.DefaultLanguage = CultureInfo.CurrentUICulture.Name;
```

A tag that does not exist, such as `xx`, stops the render with an `ArgumentException` before any
page is laid out. `BpLocalization.TryNormalize(tag, out var normalized)` checks a tag the same way,
so you can reject bad input first. The `Language` property of the rendered document tells you which
language a render actually used.

On the print server, send `"language": "de"` with the request, or set
`PrintServer:Render:DefaultLanguage`. The response carries the language it used in the
`X-BluePrint-Language` header.

---

## What can be translated

| Where the text is | How it is translated |
|---|---|
| The text of a **label** | A translation for that label |
| A **computed value whose expression is a single text in quotes**, such as `"Grand Total"` | A translation for that value, the same as a label |
| **Text inside any other expression** | `Tr("key")` — see below |

Translations of elements are matched by the element's **name**, so give every element that needs
one a clear, unique name. Renaming an element in a text editor without renaming its translations
leaves them unused; Verify Report warns about that (`BP3405`).

A name that is written the same in every language — your company, a product, a code — does not need
a translation. Set `"translate": false` on the element (in the designer, clear **Translate**): it
then prints as written in every language, even if a translation exists, and Verify Report, the
Translations pane and the CSV for translators leave it out. Add `"keepFont": true` as well if it must
also keep its font.

### Text inside an expression — `Tr` and `TrIn`

Only whole texts are translated automatically. A text inside a bigger expression might be a value
the expression compares against, so translating it could change what the report does. Name the
text instead and look it up with `Tr`:

```
Tr("product_count", Count([ProductName] for group 1))
Tr("page_of", Page(), TotalPages())
```

| Function | Gives |
|---|---|
| `Tr(key, arg0, …)` | The named text in the language of the render. `{0}`, `{1}` … are replaced by the extra arguments |
| `TrIn(key, language, arg0, …)` | The same, in the language you pass, for example a language stored with each row |
| `Language()` | The language of this render, such as `"de"` |

`{0}` and `{1}` mark where the values go, so each language can put them in its own order —
`"Page {0} of {1}"` in English, `"{1} pages, this is page {0}"` if a language needs it. Build whole
sentences this way. Joining pieces with `+` cannot be translated, because the word order is fixed
by the `+`.

When there is no translation for the language, `Tr` gives the source-language text; when the key is
not there at all, it gives the key itself. Format numbers and dates before passing them in, with
`String(value, mask)`.

`TrIn` covers a report where each row needs its own language, such as one invoice per customer in a
batch. Labels and the page header still follow the language of the render, so for a batch that
mixes languages it is usually simpler to render each language separately.

---

## Numbers and dates follow the language

The language decides the words; the **culture** decides how numbers and dates are written. A
report can tie a culture to each language, so a German copy prints `3.018` where the English one
prints `3,018`.

The culture of a render is chosen in this order:

| | Where it comes from |
|---|---|
| 1 | `report.SetCulture(...)` from your code, or `culture` in a print server request |
| 2 | The culture the report ties to the language |
| 3 | The report's own culture |
| 4 | `DisplayFormat.DefaultCulture`, set at startup |

So a culture you set in code always wins, and a report without any culture settings formats the way
it always did. See [Fonts, Text and Culture](Render-11-Fonts-Text-And-Culture).

---

## Fonts for each language

One font rarely covers every script. `Leelawadee UI`, for example, has Latin, Thai and Lao, but no
Japanese or Korean. Instead of a second style on every element, the report says once which font
each language uses:

```json
"localization": {
  "fonts": {
    "ja": [ { "from": "Leelawadee UI", "to": "Yu Gothic UI" } ],
    "ko": [ { "from": "Leelawadee UI", "to": "Malgun Gothic" } ],
    "th": [ { "from": "Segoe UI", "to": "TH SarabunPSK", "sizeScale": 1.4 } ]
  }
}
```

When the report is printed in Japanese, every text whose font is `Leelawadee UI` is printed in
`Yu Gothic UI` instead. The rules are read in order and the first one that names the font wins.
`"from": "*"` means every font not named by an earlier rule. A language tag with a region
(`ja-JP`) uses the rules of its language (`ja`).

- **Only the font name and size change.** Bold, italic, colours and layout stay as they are.
- **`sizeScale`** enlarges or reduces the text, from 0.5 to 2.0. Use it for a font whose letters
  are smaller than usual at the same size, such as the older Thai fonts (Angsana, Cordia,
  TH SarabunPSK). The font pairs Microsoft made to match Segoe UI (`Leelawadee UI`, `Yu Gothic UI`,
  `Malgun Gothic`) need no scale.
- **Not changed:** symbol fonts such as Wingdings, the digits under a barcode, and any element
  with `"keepFont": true`. Set `keepFont` on an element that must keep its font in every language,
  such as a company name drawn as a logo.
- An element with its own font, such as product codes in `Consolas`, keeps it as long as no rule
  names that font. Write one rule per font rather than `"*"` when a report uses several fonts.
- The rules apply to the language of the whole render. Rows printed in their own language with
  `TrIn` use the fonts of the render language.

### How each element gets its font

For every text, the font goes through these steps in order. Steps 2 and 3 stop it where it is:

1. **Conditional format** — the font of the element's style, replaced by the font of the first
   conditional format that is true. This is the font the report asks for; the steps below may still
   change it.
2. **Keep Font** — an element with `"keepFont": true` keeps that font, and so do the digits under a
   barcode. No rule below applies to it.
3. **Symbol fonts** — Wingdings, Webdings and Symbol are never replaced: another font would print
   letters instead of the symbols.
4. **The first rule whose `from` matches** — your application's rules for the language
   (`report.Fonts`, below) first, then the template's. `"*"` matches any font. The rule gives the
   new font name and, with `sizeScale`, the size. When no rule matches, the font stays.
5. **The platform's font mapping** — the resulting name is matched to a font the computer that prints
   has. On Linux, for example, a Windows font name is replaced by the bundled font that stands for it,
   when that font is there.

Because the conditional format comes first, a font it sets is still changed by the language rules. To
give one element its own font in one language only, combine a conditional format on
`Language() = "ja"` with `"keepFont": true`; without `keepFont`, a `"*"` rule replaces it.

In the designer, the font rules of a language are under **Fonts** in **Design ▸ Languages…**, and
**Keep Font** is in the **Font & Style** group of the property panel — see
[In the designer](#in-the-designer) below.

---

## Where the translations live

### In the template

The `localization` block of the template holds the source language, the languages the report
supports, the culture for each language, the translations of elements, and the named texts used by
`Tr`:

```json
"localization": {
  "sourceLanguage": "en",
  "languages": ["en", "de", "fr"],
  "cultures": { "en": "en-US", "de": "de-DE", "fr": "fr-FR" },
  "items": {
    "Title.text":            { "de": "Produkte nach Kategorie", "fr": "Produits par categorie" },
    "TotalLabel.expression": { "de": "Lagerbestand gesamt",     "fr": "Stock total" }
  },
  "strings": {
    "page_of": { "en": "Page {0} of {1}", "de": "Seite {0} von {1}", "fr": "Page {0} sur {1}" }
  }
}
```

- `items` — keyed by the element's name and the property: `.text` for a label, `.expression` for a
  computed value. Do **not** repeat the source language here; the original text is in the element.
- `strings` — the named texts for `Tr`. Each one **must** have its source-language text, because
  there is no element to fall back on.
- `sourceLanguage` — when it is left out, the report is taken to be in English. A report written in
  another language must say so, or English renders will never look for a translation.

The full list of keys is in the [Report Template File Format](Reference-01-BPT-File-Format#localization).

### In the designer

**Design ▸ Languages…** — or the **…** button next to **Languages** in the report's properties — sets
the source language, the languages the report can be printed in, and the culture of each. The first
time you open it on a report, it suggests a source language from the text of the labels: Thai when
most of them are in Thai, English otherwise. Check it before you press **OK**.

Select a language in the list to set its **Fonts**: fill in **Font in the report** (or `*` for
every other font), **Print with** and, if needed, **Size**, then press **Add**. A rule
for a font that already has one replaces it, and `*` always stays last. The list of languages shows
how many font rules each one has.

To keep an element in its own font in every language, tick **Keep Font** in the **Font & Style**
group of the property panel. It is there for labels, fields, computed elements, charts and sub
bands, works on several selected elements at once, and **Undo** takes it back. **Translate** is in
the **Content** group, right below **Text** (or **Expression** for a computed element). It is ticked
for every label and computed element; clear it for a name that stays the same in every language.

While another language is chosen in **Show** in the Translations pane (below), the design surface
draws every text in the font of that language, so what you see is what that copy prints. Showing
the source language, it uses the rules of the source language, if it has any.

Removing a language from the list does not delete its translations; they stay in the template.
Renaming, deleting, copying and pasting an element takes its translations along, and **Undo** brings
them back.

**Design ▸ Translations** opens a pane with every translatable text in one table — a row per label,
per computed element that holds only text, and per named text — and a column per language:

- Type in a cell to translate it. Clear the cell to remove the translation; the report then falls
  back to the source text.
- The source text of a label or computed element is changed on the element itself, in the property
  panel. Its cell in the table is read-only.
- **Add Text** creates a named text for `Tr`. Fill in its source text and translations in the table.
  **Delete Text** removes the selected one.
- **Missing only** keeps just the rows that are not translated into every language.

**Show**, at the top of the pane, picks the language the design surface and the preview display. A
label without a translation in that language is drawn with its source text, faded, so the gaps stand
out. The choice is part of the view, not the report: it is not saved in the template.

While another language is showing, the **Text** box of a selected label edits that language: its
caption reads, for example, **Text (de)**, and clearing it removes the translation. With several
elements selected, or a label that has no name, the box edits the source text and reads
**Text (source)**.

**Export CSV...** saves every translatable text to a file a translator can open in a spreadsheet:
one row per text, a column for the source language and one per translation. **Import CSV...** reads
the translations back. An empty cell keeps the current translation; rows for texts the report does
not have, and columns for languages it does not list, are skipped and reported. One **Undo** takes
back the whole import.

In a multilingual report the expression editor has an **Extract Text** button. Put the cursor inside
a text in quotes, press it, and give the text a name: the text becomes a named text of the report and
the expression shows it with `Tr("name")`, ready to translate in the pane. A text that already has a
name is offered that name, so the same words are translated once.

### From your application

You can add translations at run time — for example from a database, or a file shared by many
reports. They take priority over the ones in the template:

```csharp
report.Translations.AddJson(File.ReadAllText("glossary.de.json"));
report.Translations.Add(new MyTranslationTable(connection));   // your own IReportStringSource
```

A file passed to `AddJson` holds one language:

```json
{ "language": "de", "items": { "Title.text": "Produkte" }, "strings": { "page_of": "Seite {0} von {1}" } }
```

Sources are asked in the order you added them, and the first one that has the text wins. A more
specific language still beats a more general one: `de-AT` in the template is used before `de` from
your application. The engine reads every element translation once, at the start of the render, so
your source must give the same answer for as long as one report is being produced.

Font rules can be added the same way, for example when a computer has no copy of the font the
report names, or your company prints every language in its own font:

```csharp
report.Fonts.Add("ja", "Leelawadee UI", "Meiryo");
report.Fonts.Add("th", "*", "TH SarabunPSK", sizeScale: 1.4);
```

Your rules for a language are checked before the template's rules for that language, so a font you
do not name still follows the template. A `"*"` rule of yours therefore takes every font before any
rule in the template. `Fonts.Add` refuses a language tag that does not exist, an empty font name and
a size scale outside 0.5 to 2.0; **Verify Report** does not see these rules, because they are not in
the template. `report.Fonts.Clear()` removes your rules and keeps the template's.

#### Where a text comes from

When the translations come from several places, your users may want to know which one a text came
from. Ask the report instead of working it out yourself:

```csharp
foreach (TextSource t in report.TraceTexts("ja"))
    Console.WriteLine($"{t.Key}: {t.Kind} {t.TranslationIndex} {t.Text}");
// lblTitle.text: Translations 1 ...     the second source you added to report.Translations
// page_of: Report -1 ...                embedded in the template (a named text keeps its {0})
// cPaid.expression: SourceText -1 PAID  no source translates it
```

`TraceTexts` follows exactly the order the render follows - the languages of the fallback chain, and
for each language your sources in the order you added them, then the template - so what it says is
what the page shows. It lists every translatable text of the template, every named text, and every
key written as a literal in `Tr("...")` or `TrIn("...")`. `Replaces` tells that the winning source
covers a text a lower one has too. Nothing is rendered and no data is needed; `TrIn` answers in the
language you ask for, because the language of each row is only known while rendering.

---

## Checking a multilingual report

**Verify Report** checks the `localization` block. The errors (`BP3401` to `BP3404`, and `BP3412`
for a font rule) are mistakes in the block itself — a language tag or culture that does not exist,
a translation in the source language, a named text with no source text, a font rule with no font
or a size scale out of range. The warnings (`BP3405` to `BP3411`) point at things
that print, but probably not the way you meant: a translation nobody uses, a `Tr` key that is not
in the template, a language that is only partly translated, placeholders that differ from the
source, a report whose source language does not match its text, a translation that is too long
for its element (`BP3410`), or one with characters the element's font does not have (`BP3411`). See [Diagnostic Codes](Reference-14-Diagnostic-Codes).

Then **look at every language**. Translations are often longer than the original, and a heading
that fits in English can be cut off or run into the next column in German. `BP3410` catches a label
or a computed text whose translation no longer fits its box, but not text built by `Tr`, whose length
depends on the values it is given.

Check also that your fonts have the characters every language needs. A report prints each element
in one font, with no substitute for a missing character, so a Japanese translation in a font that
only covers Latin and Thai prints as empty boxes. `BP3411` lists the characters an element's font
lacks for each language, using the font each language actually prints with after its font rules.
`BP3413` warns about a font rule that names a font the report does not use, which is usually a
spelling mistake.

### Translations kept outside the template

Verify Report on its own sees only the translations in the template. If your application keeps them
elsewhere, pass them in, so `BP3407` counts what will really print:

```csharp
report.Translations.AddJson(File.ReadAllText("Invoice.de.json"));
var issues = report.Verify();   // counts the template and every source added to report.Translations
```

A text counts as translated when the template has it in that language, or one of your sources has it
in the same chain of languages the render follows (`de-CH`, then `de`).

**BluePrint Studio** reads translation files next to the report. Opening `Invoice.bpt` that lists
`de` and `ja` loads `Invoice.de.json` and `Invoice.ja.json` from the same folder, in the format of
`AddJson` above, before it verifies the report. The design surface, the preview, **Verify Report**
and **File ▸ Export** then use them; an export prints the language chosen in **Show**, the same as the
preview. A missing file is fine. A file that cannot be read, or whose `language` does not match its
name, is skipped and listed in a message. Studio does not write these files; the Translations pane
still edits the template only.

> **Note:** Studio reads the translation files once, when it opens the report. It does not watch
> them, so after you change, add or delete a file, close the report and open it again to see the
> change.

An application with its own designer passes its translations in the same way:

```csharp
using BluePrint.Render.Localization;

Designer.HostTranslations = new ReportTranslations().AddJson(File.ReadAllText("Invoice.de.json"));

// or let the designer ask each time it opens a file, before it verifies the report
Designer.HostTranslationsForFile = (path, definition) =>
    new ReportTranslations().AddJson(File.ReadAllText(Path.ChangeExtension(path, ".de.json")));
```

The designer does not write back to your translations.

---

## In exported files

| Format | Language information |
|---|---|
| PDF | The document language (`/Lang`), used by screen readers and search |
| HTML | `<html lang="…">` |
| Excel, CSV | None — the format has no place for it |

Both are written only for a report that has a `localization` block. A report without one does not
say which language its text is in, so nothing is claimed for it.
