# Chart Reference

**What this chapter covers** — the chart types available, what each part of a chart is bound to, and
the limits.

Charts are drawn by BluePrint itself, so the same chart appears in the preview, in PDF, in an image,
and on paper.

---

## The types

| Type | Shows |
|---|---|
| **Column** | Vertical bars. The default |
| **Bar** | Horizontal bars — better when the category names are long |
| **Stacked column** · **Stacked bar** | Series piled on top of each other, so the whole bar is the total |
| **100% stacked column** · **100% stacked bar** | The same, scaled so every bar is full height. Read these as **proportions**, not amounts |
| **Line** | A line per series. For change over time |
| **Area** | A line with the space beneath it filled |
| **Stacked area** | Areas piled up, so the top edge is the total |
| **Scatter** | Points, with the category giving the horizontal position |
| **Bubble** | Scatter, with a second value giving the size of each point |
| **Pie** · **Doughnut** | Shares of one whole |

### Choosing one

| You want to show | Use |
|---|---|
| Compare amounts across a few categories | Column, or Bar if the names are long |
| A total broken into parts | Stacked column |
| How the mix changes, not the size | 100% stacked column |
| Change over time | Line, or Area for one series |
| A relationship between two numbers | Scatter |
| Shares of a whole, up to about six slices | Pie |

Pie charts stop being readable past about six slices. If you have more, a bar chart says the same
thing better.

---

## What a chart is made of

| Part | Holds | Meaning |
|---|---|---|
| **Category** | One or more expressions | What the horizontal axis is divided by. Several make a nested axis |
| **Series group** | One or more expressions | Splits the data into a separate series per distinct value |
| **Values** | One or more expressions | What is measured. Each becomes a series |
| **Dataset** · **Link** | A dataset name and a matching rule | Where the chart's data comes from, if not the report's own rows |

A chart bound to the report's rows needs only a category and a value. That is the common case:

```
Category   ShipCountry
Values     Sum of Freight
```

Adding a series group turns one series into several — sales by region, split by product line.

### Each value

| Setting | Default | Meaning |
|---|---|---|
| **Expression** | — | What is measured |
| **Aggregate** | Sum | `Sum`, `Count`, `Avg`, `Min`, `Max`, or `None` |
| **Name** | the expression | The label in the legend |
| **Colour** | from the palette | A fixed colour for this series |
| **Format** | | How the numbers are written. See [Display Format Reference](Reference-05-Display-Formats) |
| **Axis** | primary | Which value axis it is measured against |
| **Type** | the chart's own | Lets one series be drawn differently — a line over columns |

`Aggregate` of `None` means the rows are already at the level you want and should not be combined —
take the first value in each group as it is.

Two of these solve real problems:

- **A second axis** lets revenue in millions and a percentage share share one chart without the
  percentage becoming an invisible line along the bottom.
- **A per-series type** gives you the common "columns for the amounts, a line for the target"
  chart.

### Each category

| Setting | Meaning |
|---|---|
| **Expression** | What to group by |
| **Format** | How the label is written |
| **Caption** | Overrides the label text |

---

## Axes

| Setting | Default | Meaning |
|---|---|---|
| **Title** | none | Text beside the axis |
| **Scale type** | automatic | `Category`, `Numeric`, `DateTime`, or `Logarithmic` |
| **Format** | | How the tick labels are written |
| **Visible** | on | Whether the axis is drawn at all |
| **Grid lines** | on | Whether lines cross the plot area |
| **Minimum** · **Maximum** | automatic | Fix the range instead of fitting it to the data |
| **Label interval** | automatic | Show every label, or every second, third, and so on |
| **Label angle** | 0 | Rotate the labels, for long category names |

Automatic scale guesses from the data: dates get a time axis, numbers a numeric one, text a category
axis. Set it explicitly when the guess is wrong — most often when a numeric code such as a year
should be treated as a label rather than a quantity.

> ⚠ **Fixing the minimum at something other than zero exaggerates differences.** Sometimes that is
> what you want; often it misleads. Decide deliberately rather than because the chart looked flat.

## Legend

| Setting | Default |
|---|---|
| **Visible** | on |
| **Position** | right — also `Bottom`, `Left`, `Top` |

Turn the legend off for a chart with one series; it says nothing the axis title does not.

---

## Colour

| Palette | |
|---|---|
| **Office** | The default. Safe and familiar |
| **Pastel** · **Modern** · **Vivid** | Alternative ready-made sets |
| **Mono** | Single colour, with series distinguished by **hatch patterns rather than shades** — for reports printed in black and white |
| **Custom** | Colours you list on this chart |
| **Named** | A palette defined once for the whole report and referred to by name |

**Mono is worth knowing about.** Many reports are printed on mono printers, where a colour palette
becomes several indistinguishable greys. Hatch patterns survive that.

### Pinning a colour to a value

A palette assigns colours **in order**, so the third slice gets the third colour. Sort the data
differently, or drop a category, and everything shifts — the same region is blue on one page and
orange on the next.

To stop that, set a colour **per category label**. Then a category keeps its colour whatever the
order, and two charts in one report agree with each other.

A report-level named palette does the same job across every chart at once, which is the better
choice when you have several.

---

## Too many categories

A chart of five thousand categories is a grey smear. Three settings decide what happens:

| Setting | Default | Meaning |
|---|---|---|
| **Maximum categories** | by chart type | The most to draw |
| **On exceeding** | warn | What to do past that limit |
| **Others label** | | The name for the combined remainder |
| **Sort** | by category, ascending | The order categories appear in |
| **Hard limit** | 5000 | An absolute cap, always applied first, to stop a runaway query |

Past the maximum, the smaller categories can be combined into a single "others" entry — which is
the right answer for a bar or pie chart, where the leftovers genuinely are a remainder.

### Lines are different

For **line, area, and stacked area** there is a separate option: reduce the number of points while
keeping the **shape** of the line.

| Setting | Default | Meaning |
|---|---|---|
| **Downsample** | off | Thin the points instead of grouping them |
| **Target points** | 500 | How many to keep |

Use it for any series with more points than the chart has pixels. Combining the tail of a time
series into "others" makes no sense — the five-thousandth point of a line is not a remainder, it is a
particular moment. Downsampling keeps the peaks, the troughs, and the trend.

---

## Charts driven by a lookup

A chart can read a **lookup dataset** rather than the report's own rows, matched against the current
row:

| Setting | Meaning |
|---|---|
| **Dataset** | Which lookup dataset to read |
| **Master expression** | The value taken from the current row |
| **Lookup column** | The column it is matched against |

That gives you one chart per detail row — a sales history chart beside each customer.

**Matching on more than one column.** Press **Add Key** under the first pair to add another
master expression and column — sales per customer **and** region, for example. Every pair must
match, and a missing value in any of them means the chart has no data for that row. **Remove**
takes a pair away.

![The Data tab of the chart editor, linked on item and branch](images/reference-07-chart-link-keys.png)

---

## Limits

| | |
|---|---|
| Interactive charts | ❌ No. A report is a printed page; there is nothing to hover over or click |
| Trend lines, error bars, annotations | ❌ Not in this version |
| Combining more than two value axes | ❌ Two at most |
| 3D charts | ❌ No, deliberately. They make values harder to read, not easier |
| Kanji-style vertical axis text | ❌ No |

---

## Worked examples

| Report | Charts |
|---|---|
| `NorthwindBpt/nw-12-sales-dashboard.bpt` | Column, line and pie over one set of rows |
| `NorthwindBpt/nw-17-monthly-sales-by-employee.bpt` | Stacked column, under the figures it summarises |
| `NorthwindBpt/nw-25-chart-gallery.bpt` | Area, scatter, stacked bar and 100 per cent stacked |

A scatter chart takes its **X value from the category**, not from a second value field, so the
category has to be a number and its axis has to be a value axis. In report 25 the category is the
unit price and the value is the units sold.

---

**See also** — [Element Reference](Studio-12-Element-Reference) ·
[Display Format Reference](Reference-05-Display-Formats) ·
[Property Reference](Reference-09-Property-Reference)
