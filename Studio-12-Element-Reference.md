# Element Reference

**What this chapter covers** — one section per element type: what it shows, what it binds to, and
the settings that belong to it alone.

Settings every element has — position, size, visibility, font, colours, borders, padding — are in
[The Property Panel](Studio-13-The-Property-Panel).

---

## At a glance

| Element | Shows | Bound to |
|---|---|---|
| **Label** | Text you type | Nothing |
| **Field** | A value from the current row | A column |
| **Computed** | The result of an expression | An expression |
| **Image** | A picture | A file, or a column |
| **Line** | A rule | Nothing |
| **Shape** | A box or an ellipse | Nothing |
| **Barcode** | A barcode or QR code | An expression |
| **Chart** | A chart over the rows in scope | Columns and an aggregate |
| **Subband** | A block of child rows | A lookup dataset |

---

![An invoice using labels, fields, computed values, a barcode, and lines](images/studio-12-elements.png)

## Label

Fixed text. Column headings, captions, the report title, anything that does not change with the
data.

| Setting | |
|---|---|
| **Text** | What it says. It may contain line breaks |

A label is the right choice whenever the text is fixed. Where it needs to vary, use a Computed
element — a label whose text you change per row is not a label.

---

## Field

One value from the current row.

| Setting | |
|---|---|
| **Source** | The column, by name |
| **Format** | How the value is displayed — see [Display Formats](Reference-05-Display-Formats) |

A field bound to a column that is not in the data is marked on the surface, and named in Verify.

> **Fields read the report's main dataset.** Inside a subband that is the wrong dataset, which is
> why Field is not allowed there — use Computed. See [Lookup Datasets and
> Subbands](Studio-09-Lookup-Datasets-And-Subbands).

---

## Computed

The result of an expression, worked out for every row.

| Setting | |
|---|---|
| **Expression** | What to work out |
| **Format** | How to display the result |

This is where totals, calculations, conditional text, and lookups live:

```
UnitPrice * Quantity
Sum(Freight for group 1)
If(UnitsInStock <= ReorderLevel, "REORDER", "")
Lookup("Customers", CustomerId, "CustomerId", "CompanyName")
```

**Giving it a name makes it reusable.** Anything else in the report can then refer to that name
rather than repeating the expression — one place to change it, and one place for it to be wrong.

---

## Image

A picture, from a file beside the report or from a column holding image data.

| Setting | |
|---|---|
| **Source** | A file path, or the column holding the image |
| **Size mode** | How the picture fits the box — see below |

| Size mode | |
|---|---|
| **Zoom** | Fit inside the box, keeping the proportions. **The default, and usually right** |
| **Squeeze** | The same, but never enlarge a picture that is already smaller |
| **Stretch** | Fill the box exactly, ignoring the proportions |
| **Normal** | Actual size, cut off at the edges of the box |
| **AutoSize** | The box grows or shrinks to the picture |

A path that is relative resolves against the folder the report file is in, so a report and its logo
move together.

`NorthwindBpt/nw-02-catalog.bpt` shows a picture stored in the database.

---

## Line

A single rule. Underlines, separators, the frame of a form.

| Setting | |
|---|---|
| **Start and end** | The two ends. A line is not a box, so it has ends rather than a width and height |
| **Colour · Width · Style** | Solid, dashed, dotted |
| **Line cap** | How the ends are drawn: **Flat**, **Square**, or **Round** |

Dragging either end moves that end only. A line that is very nearly horizontal is worth checking:
the difference is invisible on screen at low zoom and obvious in print.

### Corners without a gap

A line is as long as its two ends say, and its width is added on both sides. Where a thick horizontal
line meets a thick vertical one, that leaves a small square missing from the outer corner. **Line
cap** closes it:

![Three frames drawn with thick lines: Flat leaves a notch at each corner, Square fills it, Round fills it with a rounded corner](images/studio-12-line-cap.png)

| Line cap | Each end | Two lines meeting |
|---|---|---|
| **Flat** | Stops exactly at the end point | A notch at the outer corner |
| **Square** | Runs on by half the line width | A full, square corner |
| **Round** | Runs on by half the line width, as a half circle | A full corner, rounded on the outside |

- **Set it on both lines.** Then the corner is full whichever of the two is wider.
- **Solid lines only.** Dashed and dotted lines are always drawn flat; the box is greyed out but keeps
  its value.
- **The end points do not change**, so nothing on the page moves.
- **A line that must not run past another element** — an underline, a separator — should stay **Flat**.
- **Excel output ignores it** for horizontal and vertical lines: they become cell borders, and Excel
  joins those itself.

---

## Shape

A filled or outlined box.

| Setting | |
|---|---|
| **Kind** | **Rectangle**, **Rounded rectangle**, or **Ellipse** |
| **Fill · Outline** | Colours, and the outline's width and style |

Used as a background, a shape belongs at the back: select it and press **Send To Back**, or nothing
drawn earlier will be visible through it.

---

## Barcode

A barcode or QR code from an expression.

| Setting | |
|---|---|
| **Expression** | What to encode |
| **Symbology** | Which kind |
| **Show text** | Print the value underneath |

| Kind | |
|---|---|
| **1D** | Code 128 · GS1-128 · Code 39 · EAN-13 · EAN-8 · UPC-A · UPC-E · ITF · Codabar |
| **2D** | QR Code · DataMatrix · GS1 DataMatrix · PDF417 · Aztec |

QR codes and DataMatrix have an **error correction level** — `L`, `M`, `Q`, `H` — deciding how much
damage the code survives. **`M` is the default**, and the right choice for ordinary documents. Move
up to `Q` or `H` for till receipts, anything folded, or codes with a logo printed over them; `L` only
where space is very tight and the code will be read from a screen.

Each symbology accepts particular content — EAN-13 needs thirteen digits, and so on. A value the
symbology cannot encode is reported rather than printed as an unreadable code.

**HAlign** places the whole barcode in its box — the bars and the text under them. With **Left** the
text starts under the first bar; with **Right** it ends under the last one. A new barcode starts out
centered. The canvas shows the barcode's expression in braces, such as `{[OrderNo]}`, rather than
bars; the preview shows the bars where they will print.

Details are in [Barcodes](Reference-06-Barcodes).

---

## Chart

A chart drawn over the rows in scope.

| Setting | |
|---|---|
| **Type** | See below |
| **Category** | What goes along the axis, or what each slice is |
| **Values** | What is measured, with an aggregate — Sum, Count, Average, Min, Max |

| | Types |
|---|---|
| **Bars** | Column · Bar · Stacked Column · Stacked Bar · 100% Stacked Column · 100% Stacked Bar |
| **Lines and areas** | Line · Area · Stacked Area |
| **Points** | Scatter · Bubble |
| **Round** | Pie · Doughnut |

**A chart is drawn over the rows in scope where it sits.** In a group footer it charts that group;
in the report footer it charts everything. Moving a chart between bands changes what it shows.

> ⚠ **A chart limits how many categories it draws, and a pie's limit is lower than the rest.**
> Anything past the limit is merged into a single leftover category, and the report says so in
> Verify: *showing N of M categories*. Either raise the limit or accept the merge and give the
> leftover a meaningful name.

`NorthwindBpt/nw-12-sales-dashboard.bpt` has three charts over one set of rows. Full detail is
in [Charts](Reference-07-Charts).

---

## Subband

A block of child rows from a lookup dataset, printed underneath the current row.

| Setting | |
|---|---|
| **Dataset** | Which lookup dataset |
| **Link Keys** | Pairs of an expression giving the value to match and the column to match it against — add more than one pair when one column is not enough; every pair must match |
| **Row Height** · **Auto Row Height** | How tall each child row is |
| **Row Separator** | A line between child rows |

**Children must be Computed, Label, Line, Shape, Image, or Barcode — not Field.** [Lookup Datasets
and Subbands](Studio-09-Lookup-Datasets-And-Subbands) explains why, and works through an example.

---

**See also** — [The Property Panel](Studio-13-The-Property-Panel) ·
[Placing and Arranging Elements](Studio-11-Placing-And-Arranging-Elements) ·
[Property Reference](Reference-09-Property-Reference)
