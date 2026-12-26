# Property Reference

**What this chapter covers** — an index of every setting on a report, a band, and an element, with
its default and the key it is written under in the template file.

This is a lookup table, not a tutorial. For what a setting is *for*, follow the chapter link.

**How to read it** — measurements marked *unit* are in the report's own unit; measurements marked
*px* are always pixels at 96 to the inch. A setting whose default is *none* is left out of the file
altogether when unset.

---

## Report

| Setting | Key | Default | Covered in |
|---|---|---|---|
| Format version | `version` | current | [R.1](Reference-01-BPT-File-Format) |
| Name | `metadata.name` | empty | [1.2](Studio-02-Creating-And-Opening-Reports) |
| Description | `metadata.description` | empty | [1.2](Studio-02-Creating-And-Opening-Reports) |
| Author | `metadata.author` | empty | [1.2](Studio-02-Creating-And-Opening-Reports) |
| Report type | `report.type` | `canvas` | [1.15](Studio-15-Report-Types-In-Depth) |
| Unit | `report.layoutUnit` | `cm` | [R.8](Reference-08-Units-And-Numbering) |
| Culture | `culture` | none | [R.5](Reference-05-Display-Formats) |
| Row filter | `filters` | none | [1.8](Studio-08-Sorting-Filtering-And-Grouping) |
| Sort rules | `sortColumns.rules` | none | [1.8](Studio-08-Sorting-Filtering-And-Grouping) |
| Data source | `dataSource` | none | [1.4](Studio-04-Choosing-A-Data-Source) |
| Lookup datasets | `lookupDataSources` | none | [1.9](Studio-09-Lookup-Datasets-And-Subbands) |
| Bands | `sections` | empty | [1.10](Studio-10-Bands-And-The-Design-Canvas) |
| Slot conditions | `slotData` | empty | [1.6](Studio-06-External-Data-And-Slot-Data) |
| Chart palettes | `chartPalettes` | none | [R.7](Reference-07-Charts) |
| Message when there are no rows | `noDataMessage` | none | [2.12](Render-12-Layout-Behavior) |
| Print the structure when there are no rows | `noDataShowStructure` | **on** | [2.12](Render-12-Layout-Behavior) |
| Pad the last page | `paddingFullPage` | off | [2.12](Render-12-Layout-Behavior) |

## Page

| Setting | Key | Default | Covered in |
|---|---|---|---|
| Paper size | `report.page.paperSize` | `A4` | [1.16](Studio-16-Page-Setup-And-Printing) |
| Height | `report.page.heightMode` | `Fixed` | [1.19](Studio-19-Receipts-And-Label-Rolls) |
| Orientation | `report.page.orientation` | `Portrait` | [1.16](Studio-16-Page-Setup-And-Printing) |
| Margins | `report.page.margins` | per report | [1.16](Studio-16-Page-Setup-And-Printing) |
| Background colour | `report.page.backgroundColor` | white | [1.16](Studio-16-Page-Setup-And-Printing) |

Paper size and orientation also accept `Default`, meaning "take it from the selected printer".

## Label reports

| Setting | Key | Covered in |
|---|---|---|
| Labels across the sheet | `report.labelLayout.labelsPerRow` | [1.15](Studio-15-Report-Types-In-Depth) |
| Label size | `report.labelLayout.labelWidth` · `labelHeight` | [1.15](Studio-15-Report-Types-In-Depth) |
| Gaps | `report.labelLayout.columnGap` · `rowGap` | [1.15](Studio-15-Report-Types-In-Depth) |
| Fill direction | `report.labelLayout.fillDirection` | [1.15](Studio-15-Report-Types-In-Depth) |
| Guides | `report.labelLayout.showCellBorder` · `cellBorderColor` · `cellBorderWidth` *(px)* | [1.15](Studio-15-Report-Types-In-Depth) |
| Pages | `report.labelLayout.pageMode` | [1.19](Studio-19-Receipts-And-Label-Rolls) |

## Crosstab reports

| Setting | Key | Covered in |
|---|---|---|
| Row headings | `report.crosstabDefinition.rows` | [1.15](Studio-15-Report-Types-In-Depth) |
| Column headings | `report.crosstabDefinition.columns` | [1.15](Studio-15-Report-Types-In-Depth) |
| Cell values | `report.crosstabDefinition.values` | [1.15](Studio-15-Report-Types-In-Depth) |
| Totals | `report.crosstabDefinition.totals` | [1.15](Studio-15-Report-Types-In-Depth) |
| Text for an empty cell | `report.crosstabDefinition.emptyCell` | [1.15](Studio-15-Report-Types-In-Depth) |
| Limit on generated columns | `report.crosstabDefinition.columnGuard` | [1.15](Studio-15-Report-Types-In-Depth) |

---

## Band

| Setting | Key | Default | Covered in |
|---|---|---|---|
| Band type | `type` | `detail` | [1.10](Studio-10-Bands-And-The-Design-Canvas) |
| Height *(unit)* | `height` | `0.8` | [1.10](Studio-10-Bands-And-The-Design-Canvas) |
| Grow to fit | `autoHeight` | off | [2.12](Render-12-Layout-Behavior) |
| Keep together | `keepTogether` | off | [2.12](Render-12-Layout-Behavior) |
| Start a new page first | `newPageBefore` | off | [2.12](Render-12-Layout-Behavior) |
| Reprint at the top of each page | `repeatOnNewPage` | **on** | [2.12](Render-12-Layout-Behavior) |
| Push to the bottom of the page | `printAtBottom` | per band type | [2.12](Render-12-Layout-Behavior) |
| Background colour | `backColor` | transparent | [1.10](Studio-10-Bands-And-The-Design-Canvas) |
| Alternating background colour | `alternateBackColor` | none | [1.10](Studio-10-Bands-And-The-Design-Canvas) |
| Elements | `elements` | empty | [1.11](Studio-11-Placing-And-Arranging-Elements) |

### Group bands only

| Setting | Key | Default | Covered in |
|---|---|---|---|
| Group level, 1 is outermost | `groupLevel` | `0` | [1.8](Studio-08-Sorting-Filtering-And-Grouping) |
| Columns the group breaks on | `groupByColumns` | none | [1.8](Studio-08-Sorting-Filtering-And-Grouping) |
| Sort within the group | `sortColumns` | none | [1.8](Studio-08-Sorting-Filtering-And-Grouping) |

> **The order the groups themselves print in** comes from **Design ▸ Rows ▸ Sort**, not from a
> setting on the band. Groups are formed by walking the sorted rows, so whatever that sort puts
> first prints first.
>
> *(Files written by older versions may still carry a `groupSortDirection` key on the band. It is
> read but ignored, and is no longer written.)*
| Never leave the heading alone at the foot of a page | `keepHeaderWithFirstDetailRow` | off | [2.12](Render-12-Layout-Behavior) |
| Restart page numbers at each group | `resetPageNumberOnNewGroup` | off | [1.8](Studio-08-Sorting-Filtering-And-Grouping) |

---

## Element — every type

| Setting | Key | Default | Covered in |
|---|---|---|---|
| Name | `name` | empty | [1.11](Studio-11-Placing-And-Arranging-Elements) |
| Type | `type` | `label` | [1.12](Studio-12-Element-Reference) |
| Position and size *(unit)* | `bounds.x` · `y` · `w` · `h` | — | [R.8](Reference-08-Units-And-Numbering) |
| Drawing order | `zIndex` | `0` | [1.11](Studio-11-Placing-And-Arranging-Elements) |
| Visible | `visible` | **on** | [1.13](Studio-13-The-Property-Panel) |
| Visible only when… | `visibleExpression` | none | [1.13](Studio-13-The-Property-Panel) |
| Transparency | `opacity` | fully opaque | [1.13](Studio-13-The-Property-Panel) |
| Style | `style` | see below | [1.13](Studio-13-The-Property-Panel) |

## Element — style

| Setting | Key | Default | Covered in |
|---|---|---|---|
| Font | `style.fontFamily` | `Tahoma` | [2.11](Render-11-Fonts-Text-And-Culture) |
| Size, in points | `style.fontSize` | `10` | [1.13](Studio-13-The-Property-Panel) |
| Bold · Italic · Underline · Strikethrough | `style.bold` · `italic` · `underline` · `strikethrough` | off | [1.13](Studio-13-The-Property-Panel) |
| Text colour | `style.foreColor` | black | [1.13](Studio-13-The-Property-Panel) |
| Fill colour | `style.backColor` | transparent | [1.13](Studio-13-The-Property-Panel) |
| Text colour from an expression | `style.foreColorExpression` | none | [Which style wins](#which-style-wins) |
| Fill colour from an expression | `style.backColorExpression` | none | [Which style wins](#which-style-wins) |
| Border colour from an expression | `style.borderColorExpression` | none | [Which style wins](#which-style-wins) |
| Bold · italic · underline · strikethrough from an expression | `style.boldExpression` · `italicExpression` · `underlineExpression` · `strikethroughExpression` | none | [1.13](Studio-13-The-Property-Panel#settings-driven-by-an-expression) |
| Horizontal alignment | `style.hAlign` | `Left` | [1.13](Studio-13-The-Property-Panel) |
| Vertical alignment | `style.vAlign` | `Top` | [1.13](Studio-13-The-Property-Panel) |
| Padding *(unit)* | `style.paddingTop` · `paddingBottom` · `paddingLeft` · `paddingRight` | `0` | [2.12](Render-12-Layout-Behavior) |
| Border | `style.border` | none | below |

### Border

| Setting | Key | Default |
|---|---|---|
| Same on all sides | `style.border.uniform` | **on** |
| All sides | `style.border.all` | none |
| Per side | `style.border.top` · `right` · `bottom` · `left` | none |
| Line style, per side | `.style` | `None` |
| Colour, per side | `.color` | black |
| Width, per side *(px)* | `.width` | `1` |

---

## Which style wins

One element can carry several instructions for the same colour at once. They are applied in this
order, each overriding the ones above it:

| | Where the colour comes from | What it can change |
|---|---|---|
| 1 | The element's own style | everything |
| 2 | A colour tag in the display format, such as `[RED]` — see [R.5](Reference-05-Display-Formats) | text colour only |
| 3 | `style.foreColorExpression` · `backColorExpression` · `borderColorExpression` | that one colour |

Three consequences are worth knowing, because none of them produces an error message:

- **A colour expression wins over the display format's colour tag.** If you want the accountant's
  red negatives on rows your expression does not colour, return the same red from the expression.
- **A colour expression must produce a colour** — `#RRGGBB`, `#RRGGBBAA`, or `Transparent`.
  Anything else, and the element keeps its fixed colour.
- **`borderColorExpression` is one expression for all four sides.** It replaces the colour of every
  side that is drawn; sides set to no line stay undrawn. If it cannot be worked out, each side keeps
  its own fixed colour.

An expression that is empty, cannot be read, or fails while the report runs leaves the element with
the style it would otherwise have had, and the problem is listed in Verify rather than passing
unnoticed.

### What it costs to draw

Anything past line 1 in the table above makes that element more expensive. The engine can no longer
reuse a prepared copy of it and rebuilds it for every row, which roughly halves the speed of the
element concerned. Two habits keep the cost small:

- **Put colour expressions only on the elements that need them.** The cost is counted per element,
  not per band. One flagged column in a row of six costs a few percent — flagging all six costs the
  full amount.
- **Keep the expression itself cheap.** It is worked out once per element per row, so on a
  hundred-thousand-row report a lookup inside it is paid a hundred thousand times over.

There is no way to change the font, the size or the alignment by expression — only a colour, and
bold · italic · underline · strikethrough (`style.boldExpression` · `italicExpression` · `underlineExpression` ·
`strikethroughExpression`). Where a row needs to look different in some other way, put two elements in the band and
switch between them with **Visible only when…**.

---

## Element — by type

### Label

| Setting | Key | Default |
|---|---|---|
| Text | `text` | none |
| Wrap text | `wrapText` | off |
| Grow to fit | `autoHeight` | off |
| Stretch with the band | `stretchToBand` | off |

### Field

| Setting | Key | Default |
|---|---|---|
| Column it reads | `source` | none |
| Expression, instead of a column | `expression` | none |
| Display format | `format` | none |
| Which slot it reads | `slotNo` | none |
| Wrap text · Grow to fit | `wrapText` · `autoHeight` | off |
| Stretch with the band | `stretchToBand` | off |

### Computed

| Setting | Key | Default |
|---|---|---|
| Expression | `expression` | none |
| Display format | `format` | none |
| Wrap text · Grow to fit | `wrapText` · `autoHeight` | off |
| Stretch with the band | `stretchToBand` | off |

### Image

| Setting | Key | Default |
|---|---|---|
| Expression giving the image | `expression` | none |
| File path | `imagePath` | none |
| Image stored in the report | `imageData` | none |
| How it fits its box | `sizeMode` | `Zoom` |
| Resolution | `imageDpi` | `96` |
| Largest size *(unit)* | `maxWidth` · `maxHeight` | none |
| Colour treated as transparent | `transparentColor` | none |
| Print in grey | `grayscale` | off |
| Show a marker when it cannot be loaded | `showErrorImage` | **on** |

### Line

| Setting | Key | Default |
|---|---|---|
| End points *(unit)* | `x1` · `y1` · `x2` · `y2` | `0,0` to `5,0` |
| Width *(px)* | `penWidth` | `1` |
| Colour | `penColor` | black |
| Colour from an expression | `penColorExpression` | none |
| Style | `penStyle` | `Solid` |
| Ends — `Flat`, `Square` or `Round` | `lineCap` | `Flat` |
| Stretch with the band — the second end moves down | `stretchToBand` | off |

Line elements use their end points rather than `bounds`.

### Shape

| Setting | Key | Default |
|---|---|---|
| Shape | `geometric` | `Rectangle` |
| Corner rounding | `roundCorner` | `0` |
| Outline width *(px)* · colour · style | `penWidth` · `penColor` · `penStyle` | `1` · black · `Solid` |
| Stretch with the band | `stretchToBand` | off |

### Barcode

| Setting | Key | Default |
|---|---|---|
| Expression giving the data | `expression` | none |
| Type | `barcode.symbology` | `QRCode` |
| Print the readable text | `barcode.showText` | **on** |
| Rotation | `barcode.rotation` | none |
| Resolution | `barcode.dpi` | `300` |
| Character encoding | `barcode.encoding` | automatic |
| Narrow-to-wide ratio | `barcode.narrowToWideRatio` | `2.0` |
| Include a check character | `barcode.includeChecksum` | off |
| QR error correction | `barcode.qrEcLevel` | `M` |
| Aztec error correction | `barcode.aztecEcPercent` | `23` |
| Rectangular DataMatrix | `barcode.dataMatrixRectangular` | off |
| Clear margin, in modules | `barcode.quietZone` | the standard for the type · not EAN, UPC or Swiss QR |
| Width of the narrowest bar, in the report's unit | `barcode.moduleWidth` | worked out from the box |
| Position of the whole barcode in its box | `style.hAlign` | `Left` (a new barcode in the designer starts at `Center`) |

Details in [R.6](Reference-06-Barcodes).

### Chart

| Setting | Key | Default |
|---|---|---|
| The whole chart | `chart` | none |
| Type | `chart.chartType` | `Column` |
| Title | `chart.title` | none |
| Category · Series group · Values | `chart.category` · `seriesGroup` · `values` | empty |
| Axes | `chart.categoryAxis` · `valueAxis` · `secondaryValueAxis` | defaults |
| Legend | `chart.legend` | shown, on the right |
| Colours | `chart.style` | `Office` palette |
| Category limits | `chart.reduction` | warn past the type's limit |
| Dataset and matching rule | `chart.dataSet` · `chart.link` | none |

Details in [R.7](Reference-07-Charts).

### Subband

| Setting | Key | Default |
|---|---|---|
| Lookup dataset it reads | `subBand.dataset` | none |
| Value from the current row | `subBand.linkKey` | none |
| Column it is matched against | `subBand.linkColumn` | none |
| Further value–column pairs to match | `subBand.additionalLinks` | none |
| Elements repeated per child row | `subBand.elements` | empty |
| Row height *(unit)* | `subBand.rowHeight` | — |
| Grow rows to fit | `subBand.autoRowHeight` | off |
| Line between rows | `subBand.rowSeparator` | off |

> ⚠ **Children may be computed, label, line, shape, image, or barcode only** — not field, not
> chart, not another subband. A child that shows a value is a **computed** element whose expression
> names a column of the lookup dataset. See [R.1](Reference-01-BPT-File-Format).

---

**See also** — [Report Template File Format](Reference-01-BPT-File-Format) ·
[The Property Panel](Studio-13-The-Property-Panel) ·
[Units and Numbering](Reference-08-Units-And-Numbering)
