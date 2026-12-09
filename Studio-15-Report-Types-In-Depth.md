# Report Types in Depth

**What this chapter covers** — what each of the three report types lays out, the settings that belong
to each, and how to decide between them.

The type is chosen when a report is created and **cannot be changed afterwards**, so it is worth a
minute up front.

---

## Canvas

Bands down the page: the type most reports are. Everything in [Bands and the Design
Canvas](Studio-10-Bands-And-The-Design-Canvas) applies to it.

The wizard offers two starting layouts. They produce the **same report type** and differ only in how
the first elements are arranged.

### Tabular

Column headings in Page Header, one row of fields in Detail. What most lists and statements look
like.

```
Page Header    Product          Category        In stock
Detail         [ProductName]    [CategoryName]  [UnitsInStock]
```

The columns are given a width each from the space available. Widen one and the rest do not move —
laying out the row is yours to do, and the align toolbar is what makes it quick.

### Form

Label and field in pairs, stacked down the Detail band. Record cards, one-per-page documents.

```
Detail         Product:   [ProductName]
               Category:  [CategoryName]
               In stock:  [UnitsInStock]
```

A form layout usually wants a taller Detail band and often **Start a new page first**, so each record
begins on a page of its own.

**Either can be turned into the other by hand.** The choice only decides what you start from.

---

## Label

One block repeated across and down a sheet — address labels, barcode stickers, badges.

There is one Detail band, and it is **one label**, not one page. Lay out a single label and the
engine repeats it.

![A label report on the design surface](images/studio-15-label.png)

### The settings

With nothing selected, the property panel's **Layout** group holds:

| Setting | Default | |
|---|---|---|
| **Labels across the sheet** | `3` | How many in a row |
| **Label size** | `6.35` × `3.81` cm | One label |
| **Gaps** | `0.3` across, `0` down | Between labels |
| **Fill direction** | Across | **Across** fills left to right then moves down; **Down** fills top to bottom then moves right |
| **Guides** | off | Draw a border round each label, with a colour and width |
| **Pages** | Sheet | **Sheet** fills a sheet of paper. **One row per page (roll)** makes each row of labels its own page, for label printers that print from a roll — see [Receipts and Label Rolls](Studio-19-Receipts-And-Label-Rolls#designing-a-label-roll) |

**Fill direction matters when the sheet is fed into a printer that has already been through once.**
For a fresh sheet, across is what people expect.

The guides are for setting up. Turn them on to see where the labels fall against the paper, then off
before printing — a real label sheet is already cut.

### Making it fit the paper

The arithmetic is worth doing before printing on a real sheet:

```
labels across × label width  +  (labels across - 1) × gap   <=   printable width
```

Printable width is the paper width less the left and right margins. Exceed it and the last column
falls off the page — which the design surface marks, and which is easy to miss on a portrait A4
sheet with three wide labels.

`SampleReport/Basic/product-labels.bpt` and `NorthwindBpt/nw-03-customer-labels.bpt` are worked examples.

---

## Crosstab

A matrix: one thing down the side, another across the top, and a value at each intersection.

```
                 Q1        Q2        Q3        Q4      Total
   North      12,400    15,900    11,200    18,300    57,800
   South       9,100    10,400     9,800    12,700    42,000
   Total      21,500    26,300    21,000    31,000    99,800
```

![A crosstab report on the design surface](images/studio-15-crosstab.png)

### Defining it

**Design ▸ CrossTab…** opens **CrossTab Definition** with the report's fields on the left and three
zones to drag them into:

| Zone | |
|---|---|
| **Column Groups** | The headings across the top. They **expand with the data** — a new region in the data becomes a new column |
| **Row Groups** | The headings down the side, outermost first |
| **Detail Values** | What is measured at each intersection, with an aggregate |

Each zone has **Add**, **Remove**, **Move Up**, and **Move Down**; double-clicking a field adds it to
Rows. Every entry can be sorted **Asc** or **Desc** and given a display format.

More than one field in a zone nests them, and more than one Detail Value gives each intersection
several numbers.

### The columns are built from the data

This is what makes a crosstab different from a table you lay out yourself: **you do not know how many
columns there will be.** Four quarters today, and a new one every three months.

Two things follow:

- **The layout is generated.** Studio creates the header, subtotal, and grand-total bands and fills
  in the cells. You style them; you do not place them one by one.
- **A limit on generated columns protects the page.** A column group over something with thousands of
  distinct values would produce thousands of columns. The report says so rather than producing an
  unusable page.

`SampleReport/Basic/sales-by-region.bpt` and `NorthwindBpt/nw-08-sales-by-year.bpt` are worked
examples, and `nw-24-sales-by-country-crosstab.bpt` is a plainer one to start from.

**More than one number per cell.** A crosstab can carry several values, and each cell then holds one
figure per value with its own heading above the columns.
`NorthwindBpt/nw-28-sales-and-orders-crosstab.bpt` shows sales and the number of orders together.

> Counting distinct things per cell does not add up the way money does. In that report an order
> containing several categories is counted in each of them, so the order counts across a row total
> more than the number of orders. The report says so on the page rather than leaving it to be found.

---

## Choosing

| | Type |
|---|---|
| A list, a statement, an invoice, a form | **Canvas** |
| A sheet of the same block repeated | **Label** |
| Totals by two things at once, with the columns coming from the data | **Crosstab** |

> **When a crosstab's columns are fixed and few** — twelve months, four quarters — a Canvas report
> with twelve computed columns is often easier to control, and it is the only way to make each column
> look different. Use a crosstab when the columns genuinely come from the data.

---

**See also** — [Creating and Opening Reports](Studio-02-Creating-And-Opening-Reports) ·
[Bands and the Design Canvas](Studio-10-Bands-And-The-Design-Canvas) ·
[Page Setup and Printing](Studio-16-Page-Setup-And-Printing)
