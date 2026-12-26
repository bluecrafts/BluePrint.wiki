# Report Template File Format

**What this chapter covers** — the structure of a `.bpt` report template, key by key, so that you
can read one, generate one, or store one somewhere other than a file.

---

## The file

A `.bpt` file is a **JSON document, encoded as UTF-8**. It describes a report completely — layout,
data query, formatting — but holds **no data rows**.

- All measurements use the unit named in `report.layoutUnit`.
- Element positions start at **0**: the top-left corner of a band is `x: 0, y: 0`.
- **Keys the reader does not recognise are ignored.** A file written by a newer version still opens
  in an older one; anything it does not understand is skipped rather than rejected.
- Optional keys may be left out entirely. What you get then is listed as the default below.

There is also a binary form with the extension `.bptb`. It holds exactly the same structure in a
more compact encoding and is interchangeable with the JSON form.

---

## Top level

| Key | Type | Meaning |
|---|---|---|
| `version` | text | Format version of this file |
| `metadata` | object | Name, description, author |
| `report` | object | Report type, unit, page setup |
| `dataSource` | object | Where the rows come from |
| `lookupDataSources` | array | Extra queries used by lookups and subbands |
| `sortColumns` | array | Sort order applied after the rows arrive |
| `filters` | text | Expression that decides which rows are kept |
| `sections` | array | The bands, and the elements inside them |
| `culture` | text | Culture used to format numbers and dates |
| `textSort` | text | How text is sorted: `standard` or `windowsWordSort` (hyphens and apostrophes skipped). Left out = the default of the program that prints the report — see [Sort order](Render-11-Fonts-Text-And-Culture#sort-order) |
| `localization` | object | Source language, supported languages and translations — see [localization](#localization) |
| `slotData` | array | Conditions that split a band's rows into side-by-side slots |
| `noDataShowStructure` | true/false | Print the empty layout when the query returns nothing |
| `paddingFullPage` | true/false | Pad the last page so its footer sits at the bottom |
| `chartPalettes` | object | Named colour sets that charts can use |

> Older files may contain a `parameters` key. It is ignored. Values are passed into a report
> through its query arguments or by supplying rows directly.

### metadata

| Key | Meaning |
|---|---|
| `name` | Report name — this is what `ReportName()` returns |
| `description` | Free text |
| `author` | Free text |

---

## report

| Key | Values | Meaning |
|---|---|---|
| `type` | `canvas` · `label` · `crosstab` | Fixed when the report is created |
| `layoutUnit` | `cm` · `inch` · `pixel` | The unit every measurement in the file is written in |
| `page` | object | See below |
| `labelLayout` | object | Present only when `type` is `label` |
| `crosstabDefinition` | object | Present only when `type` is `crosstab` |

### report.page

| Key | Values | Meaning |
|---|---|---|
| `paperSize` | an object — see below | The paper |
| `orientation` | `portrait` · `landscape` · `default` | `default` means "take it from the selected printer" |
| `heightMode` | `fixed` · `continuous` | Omitted means `fixed`. `continuous` makes one page as long as the content, for receipt printers; the paper height is then only the design height, and `orientation` is ignored. Canvas reports only |
| `margins` | `{ top, bottom, left, right }` | In `layoutUnit` |
| `backgroundColor` | `#RRGGBB` | Painted behind the whole page |

**`paperSize` is a named size with its measurements**, not just a name:

```json
"paperSize": { "name": "A4", "widthMm": 210, "heightMm": 297 }
```

That is what lets a report keep a size a particular machine has never heard of, and it is how a paper
size of your own is expressed — a name and two numbers.

When `paperSize` or `orientation` says to take it from the printer, the value is resolved when the
report is laid out: from the selected printer if there is one, otherwise A4 portrait. Changing the
printer therefore changes the page count.

> **Enumerated values are written in camel case** — `portrait`, `canvas`, `left`, `solid`,
> `reportHeader`. A reader is not fussy about case, but this is what gets written.

### report.labelLayout — label reports only

| Key | Meaning |
|---|---|
| `labelsPerRow` | Labels across the sheet |
| `labelWidth` · `labelHeight` | Size of one label |
| `columnGap` · `rowGap` | Space between labels |
| `fillDirection` | Whether labels fill across then down, or down then across |
| `showCellBorder` · `cellBorderColor` · `cellBorderWidth` | Guides drawn around each label |
| `pageMode` | `sheet` (omitted) fills a sheet of paper · `rowPerPage` makes each row of labels one page, for label printers fed from a roll. The page is sized from the labels; `paperSize` is not used |

### report.crosstabDefinition — crosstab reports only

| Key | Meaning |
|---|---|
| `rows` | Fields that form the row headings |
| `columns` | Fields that form the column headings |
| `values` | Fields that fill the cells, with the calculation for each |
| `totals` | Which totals and subtotals to add |
| `emptyCell` | What to print in a cell that has no value |
| `columnGuard` | Upper limit on generated columns, so one bad field cannot produce thousands |

---

## dataSource

| Key | Meaning |
|---|---|
| `dataSourceType` | `DBSQL`, a stored procedure, or external data supplied by the application |
| `sql` | The query text, when the type is a query |
| `arguments` | Values the query needs — each has a name and a type |
| `columns` | The columns the report may bind to |

Each entry in `columns`:

| Key | Meaning |
|---|---|
| `name` | Column name used by elements and expressions |
| `dbType` | Data type of the column |
| `length` | Maximum length, for text |
| `decimals` | Decimal places, for numbers |

`columns` is what the designer offers you when you drag a field onto the page. A report can be
designed against `columns` alone, with no database connected at all.

`lookupDataSources` holds extra datasets in the same shape, each with a `name`. They are addressed
by that name from the lookup functions and from subband elements.

**A lookup dataset has no `arguments`.** `dataSource.arguments` is the list for the whole report, and
a lookup query uses those names. A file from an earlier version that has `arguments` under a lookup
dataset still opens: the names are appended to `dataSource.arguments` (a name already there is kept
as it is) and the key is dropped on the next save. If the file has no `dataSource`, the lookup's list
is left where it is so nothing is lost — but a report without a data source has no arguments, so such
a lookup query cannot run until one is created.

> ⚠ **A lookup dataset of type `external` can only be filled from code.** Studio creates lookup
> datasets as queries and has no way to import rows into one interactively, so an `external` lookup
> opened in Studio shows an entry with no query and stays **empty** — the subband or lookup that
> reads it renders blank rather than failing.
>
> Fill one with `SetLookupData(name, table)` or `LookupData(name)`. See [Supplying Data
> Programmatically](Render-05-Supplying-Data-Programmatically).

---

## sortColumns and filters

```json
"sortColumns": [
  {
    "rules": [
      { "field": "Country",       "direction": "asc"  },
      { "field": "ExtendedPrice", "direction": "desc" }
    ]
  }
],
"filters": "[Country] = 'Germany' && ExtendedPrice > 0"
```

`sortColumns` is an **array of rule groups**. One group holding several rules is the ordinary case:
sort by the first field, then by the second within it.

`filters` is a **single expression**, not a list of rules. It is evaluated once per row after the
rows arrive; rows for which it is not true are dropped before layout. Sorting is applied first.

---

## localization

Present only in a report that prints in more than one language. See [Multilingual
Reports](Render-16-Multilingual-Reports).

```json
"localization": {
  "sourceLanguage": "en",
  "languages": ["en", "de"],
  "cultures": { "en": "en-US", "de": "de-DE" },
  "items":   { "Title.text": { "de": "Produkte" } },
  "strings": { "page_of": { "en": "Page {0} of {1}", "de": "Seite {0} von {1}" } }
}
```

| Key | Type | Meaning |
|---|---|---|
| `sourceLanguage` | text | Language the texts in the elements are written in. Left out = `en` |
| `languages` | array | Languages the report is meant to support. Verify Report checks that each one is fully translated. Rendering in a language that is not listed still works and shows the source texts |
| `cultures` | object | Culture for each language, used to format numbers and dates when that language is rendered |
| `items` | object | Translations of elements. The key is the element's name and the property — `.text` for a label, `.expression` for a computed value that is a single text in quotes — and the value maps each language to its text. Never holds the source language |
| `strings` | object | Named texts used by `Tr` and `TrIn`. Each one maps languages to texts and must include the source language |

An empty text (`""`) is a translation that is meant to be empty. To leave a text untranslated, leave
its language out.

---

## sections

Each entry in `sections` is one band.

| Key | Default | Meaning |
|---|---|---|
| `type` | — | `reportHeader` · `pageHeader` · `groupHeader` · `detail` · `groupFooter` · `pageFooter` · `reportFooter` |
| `height` | — | Band height in `layoutUnit` |
| `elements` | `[]` | What is printed in the band |
| `autoHeight` | `false` | Let the band grow to fit its contents |
| `keepTogether` | `false` | Do not split this band across a page break |
| `newPageBefore` | `false` | Start a new page before printing this band |
| `repeatOnNewPage` | `false` | Reprint this band at the top of each page |
| `backColor` | none | Fill colour for the band |
| `groupLevel` | — | Group bands only: 1 is the outermost group |
| `groupSortDirection` | — | Group bands only: the order groups are printed in |
| `keepHeaderWithFirstDetailRow` | `false` | Never leave a group heading alone at the foot of a page |
| `resetPageNumberOnNewGroup` | `false` | Restart page numbering at each group |
| `printOnFirstPage` | `true` | `pageHeader` only: `false` leaves the page header off the first page (its space is not kept: the content moves up) |
| `printOnLastPage` | `true` | `pageFooter` only: `false` leaves the page footer off the last page (its space is kept) |

---

## Elements

Every element shares these keys:

| Key | Default | Meaning |
|---|---|---|
| `name` | — | Unique within the report |
| `type` | — | `label` · `field` · `computed` · `image` · `line` · `shape` · `barcode` · `chart` · `subBand` |
| `bounds` | — | `{ x, y, w, h }` in `layoutUnit`, measured from the top-left of the band |
| `style` | defaults | Font, colours, alignment, padding, border — see below |
| `zIndex` | `0` | Drawing order; higher numbers are drawn later |
| `visibleExpression` | none | Expression deciding whether the element prints on this row |

And then, by type:

| Type | Extra keys |
|---|---|
| `label` | `text`, `autoHeight`, `wrapText`, `stretchToBand`, `visible` |
| `field` | `source` (the column name), `expression`, `format`, `text`, `autoHeight`, `wrapText`, `stretchToBand`, `slotNo` |
| `computed` | `expression`, `format`, `autoHeight`, `wrapText`, `stretchToBand` |
| `image` | `expression`, `imagePath`, `imageData`, `imageDpi`, `sizeMode`, `maxWidth`, `grayscale`, `transparentColor`, `showErrorImage` |
| `line` | `x1`, `y1`, `x2`, `y2`, `penColor`, `penStyle`, `penWidth`, `lineCap`, `stretchToBand` |
| `shape` | `geometric`, `roundCorner`, `penColor`, `penStyle`, `penWidth`, `stretchToBand` |
| `barcode` | `expression`, `barcode` (object, see below) |
| `chart` | `chart` (object), `conditionalFormats` |
| `subBand` | `subBand` (object, see below) |

A `field` element names its column in `source`. To read a computed value instead, write
`"source": "computeField:<name>"`.

**Line elements use `x1, y1, x2, y2` rather than `bounds`.** Those four are in `layoutUnit`, but
`penWidth` — like every border width in the file — is always in pixels at 96 dpi, whatever
`layoutUnit` says.

`lineCap` is `flat` (the default), `square`, or `round`. It applies to solid lines only. `penStyle` is
`solid`, `dashed`, or `dotted`; a shape also accepts `none` for no outline.

### element.barcode

| Key | Meaning |
|---|---|
| `symbology` | Which barcode type to print |
| `showText` | Print the human-readable text under the bars |
| `includeChecksum` | Add a check digit where the symbology allows one |
| `rotation` | Rotation in degrees |
| `dpi` | Resolution the bars are generated at |
| `encoding` · `narrowToWideRatio` | Type-specific settings for linear barcodes |
| `qrEcLevel` · `aztecEcPercent` · `dataMatrixRectangular` | Type-specific settings for 2D barcodes |
| `quietZone` | Clear margin in modules, on both sides. Leave it out for the standard margin. Has no effect on EAN, UPC or Swiss QR |
| `moduleWidth` | Width of the narrowest bar, in `layoutUnit`. Leave it out to fit the box |

There is no alignment key in `barcode`. The element's `style.hAlign` places the barcode in its box.

### element.subBand

| Key | Meaning |
|---|---|
| `dataset` | Which lookup query supplies the child rows |
| `linkKey` · `linkColumn` | The value from the current row, and the column it is matched against |
| `additionalLinks` | Further pairs when one column is not enough — a list of `{ "key": "...", "column": "..." }`. Every pair, including the first, must match. Left out when there is only one pair |
| `elements` | The elements repeated for each child row |
| `rowHeight` · `autoRowHeight` | Height of one child row |
| `rowSeparator` | true or false — draw a line between child rows |

> **Elements nest.** Anything inside `subBand.elements` is an element in its own right, with the
> same keys as any other. Code that walks a template has to descend into it.

> ⚠ **Not every element type may go inside a subband.** Allowed: **computed, label, line, shape,
> image, barcode**. Not allowed: **field, chart, or another subband**.
>
> The reason is which data the element reads. A `field` names a column of the **report's own**
> dataset, but a subband's children read the **lookup dataset** — a different set of columns
> entirely. So a child that shows a value is a `computed` element whose expression names the lookup
> column:
>
> ```json
> { "name": "LineProduct", "type": "computed", "expression": "ProductName",
>   "bounds": { "x": 0.6, "y": 0, "w": 8, "h": 0.55 } }
> ```
>
> Those expressions see the lookup dataset's columns only, and may not use aggregates.
>
> A file with a `field` inside a subband **loads without complaint and then fails when the report is
> checked or rendered**, naming the offending element.

---

## style

| Key | Default | Meaning |
|---|---|---|
| `fontFamily` | `Tahoma` | Font name |
| `fontSize` | `10` | Points |
| `bold` · `italic` · `underline` · `strikethrough` | `false` | |
| `foreColor` | `#000000` | Text colour |
| `backColor` | `Transparent` | Fill colour |
| `foreColorExpression` · `backColorExpression` · `borderColorExpression` | none | Expressions that decide the colour per row |
| `hAlign` | `Left` | `Left` · `Center` · `Right` · on a barcode, moves the whole barcode — bars and text — in its box ([R.6](Reference-06-Barcodes#position-in-the-box)) |
| `vAlign` | `Top` | `Top` · `Middle` · `Bottom` |
| `paddingTop` · `paddingBottom` · `paddingLeft` · `paddingRight` | `0` | Inset in `layoutUnit` |
| `border` | none | See below |

### style.border

A border is either the same on all four sides, or set per side:

```json
"border": {
  "uniform": true,
  "all": { "style": "Solid", "color": "#000000", "width": 1 }
}
```

```json
"border": {
  "uniform": false,
  "bottom": { "style": "Solid", "color": "#808080", "width": 1 }
}
```

`width` is in pixels at 96 dpi. `style` is `None`, `Solid`, `Dash`, `Dot`, or a dash-dot
combination.

---

## A complete example

```json
{
  "version": "1.0",

  "metadata": {
    "name": "Sales Summary",
    "description": "Sales by region, one row per order",
    "author": "reporting team"
  },

  "report": {
    "type": "canvas",
    "layoutUnit": "cm",
    "page": {
      "paperSize": { "name": "A4", "widthMm": 210, "heightMm": 297 },
      "orientation": "portrait",
      "margins": { "top": 1.5, "bottom": 1.5, "left": 1.5, "right": 1.5 },
      "backgroundColor": "#FFFFFF"
    }
  },

  "dataSource": {
    "dataSourceType": "DBSQL",
    "sql": "SELECT Country, CustomerName, ExtendedPrice FROM Invoices WHERE OrderDate >= @From",
    "arguments": [
      { "name": "From", "dbType": "DateTime" }
    ],
    "columns": [
      { "name": "Country",       "dbType": "String",  "length": 15 },
      { "name": "CustomerName",  "dbType": "String",  "length": 40 },
      { "name": "ExtendedPrice", "dbType": "Decimal", "decimals": 2 }
    ]
  },

  "sortColumns": [
    { "rules": [ { "field": "Country", "direction": "asc" } ] }
  ],

  "filters": "ExtendedPrice > 0",

  "sections": [
    {
      "type": "pageHeader",
      "height": 2.0,
      "elements": [
        {
          "name": "Title",
          "type": "label",
          "text": "Sales Summary",
          "bounds": { "x": 0, "y": 0, "w": 18, "h": 1 },
          "style": { "fontSize": 14, "bold": true }
        },
        {
          "name": "Rule",
          "type": "line",
          "x1": 0, "y1": 1.4, "x2": 18, "y2": 1.4,
          "penColor": "#000000", "penStyle": "Solid", "penWidth": 1
        }
      ]
    },
    {
      "type": "groupHeader",
      "groupLevel": 1,
      "height": 0.8,
      "keepHeaderWithFirstDetailRow": true,
      "elements": [
        {
          "name": "CountryHeading",
          "type": "field",
          "source": "Country",
          "bounds": { "x": 0, "y": 0, "w": 8, "h": 0.7 },
          "style": { "bold": true }
        }
      ]
    },
    {
      "type": "detail",
      "height": 0.7,
      "elements": [
        {
          "name": "Customer",
          "type": "field",
          "source": "CustomerName",
          "bounds": { "x": 0.5, "y": 0, "w": 10, "h": 0.7 }
        },
        {
          "name": "PriceCell",
          "type": "field",
          "source": "ExtendedPrice",
          "format": "#,##0.00",
          "bounds": { "x": 12, "y": 0, "w": 4, "h": 0.7 },
          "style": { "hAlign": "Right" }
        }
      ]
    },
    {
      "type": "groupFooter",
      "groupLevel": 1,
      "height": 0.8,
      "elements": [
        {
          "name": "CountryTotal",
          "type": "computed",
          "expression": "Sum(ExtendedPrice for group 1)",
          "format": "#,##0.00",
          "bounds": { "x": 12, "y": 0, "w": 4, "h": 0.7 },
          "style": { "hAlign": "Right", "bold": true,
                     "border": { "uniform": false,
                                 "top": { "style": "Solid", "color": "#000000", "width": 1 } } }
        }
      ]
    },
    {
      "type": "pageFooter",
      "height": 1.0,
      "elements": [
        {
          "name": "PageInfo",
          "type": "computed",
          "expression": "\"Page \" + Page() + \" of \" + TotalPages()",
          "bounds": { "x": 14, "y": 0, "w": 4, "h": 0.7 },
          "style": { "hAlign": "Right" }
        }
      ]
    }
  ]
}
```

---

## Editing a template by hand

It is a plain text file, so you can. A few things to watch:

| | |
|---|---|
| **Save as UTF-8** | Templates often contain text in more than one language |
| **Keep `name` unique** | Two elements with the same name in one report is not valid |
| **Measurements follow `layoutUnit`** | Changing `layoutUnit` by hand does **not** convert the numbers already in the file |
| **Widths of lines and borders are pixels** | They do not follow `layoutUnit` |
| **Descend into `subBand.elements`** | A tool that only walks `sections[].elements[]` will silently miss everything nested inside a subband |

---

**See also** — [Expression Language](Reference-02-Expression-Language) ·
[Units and Numbering](Reference-08-Units-And-Numbering) ·
[Property Reference](Reference-09-Property-Reference)
