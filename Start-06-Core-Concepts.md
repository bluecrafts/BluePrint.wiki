# Core Concepts

**What this chapter covers** — the words used throughout this manual: report types, bands, elements,
datasets, expressions, and units, and the order in which a report is produced.

Read it once and the rest of the manual reads faster. Every idea here has a sample you can open.

---

## Template and report

A **template** is the design — bands, elements, a query, formatting. It is a file with the extension
`.bpt`, and it holds no data.

A **report** is what comes out when a template meets rows: pages you can look at, print, or export.

The same template produces a different report every time the data changes, and one template runs
unchanged in Studio, in your own application, and in a service.

---

## Report type

Chosen when a report is created, and **fixed for its lifetime** — the three types lay out pages in
fundamentally different ways.

| Type | The page is | Open |
|---|---|---|
| **Canvas** | Bands stacked down the page. Lists, documents, invoices, forms — most reports | `SampleReport/Basic/sales-summary.bpt` |
| **Label** | One template block repeated across and down a sheet | `SampleReport/Basic/product-labels.bpt` |
| **Crosstab** | A matrix: one field down the side, another across the top, values in the cells | `SampleReport/Basic/sales-by-region.bpt` |

---

## Bands

A Canvas report is built from horizontal strips called **bands**. What a band does is decided by
which one it is, not by what you put in it:

| Band | Prints |
|---|---|
| **Report Header** | Once, at the very start |
| **Page Header** | At the top of every page (optionally not the first) |
| **Group Header** | Each time the grouping value changes. You can have several levels |
| **Detail** | Once per row — this is the repeating part |
| **Group Footer** | At the end of each group. Where subtotals go |
| **Report Footer** | Once, at the end. Where grand totals go |
| **Page Footer** | At the bottom of every page (optionally not the last). Always last on the page |

Two more sit outside that order and print on every page: **Background**, drawn underneath everything
— watermarks — and **Foreground**, drawn over everything, for a "COPY" stamp.

**Where an element sits decides how often it prints.** The same field in Detail prints once per row
and in Page Header prints once per page. That is the whole idea, and most layout surprises come back
to it.

---

## Elements

The things you place inside a band.

| Element | Shows |
|---|---|
| **Label** | Fixed text you type |
| **Field** | A value from the current row |
| **Computed** | The result of an expression |
| **Image** | A picture, from a file or from the data |
| **Line** · **Shape** | Rules, boxes, and backgrounds |
| **Barcode** | A barcode or QR code |
| **Chart** | A chart over the rows in scope |
| **Subband** | A block of child rows, printed underneath the current row |

Every element has a **style** — font, colours, alignment, borders, padding. Any of them can also be
made to change per row, either with a rule or with an expression; [Which style
wins](Reference-09-Property-Reference#which-style-wins) sets out which one is
applied when several apply at once.

---

## Where rows come from

A report has **one dataset**: the rows it prints, one Detail band per row.

There are two kinds, and the difference is who runs the query:

| | The template holds | You supply |
|---|---|---|
| **A query** | The SQL and the values it needs | The connection |
| **External data** | The column list only | The rows |

External data is how a report runs with no database at all — your code, a CSV file, or a spreadsheet
supplies the rows. The five templates in `SampleReport/Basic/` all work this way, which is why they
need no setup.

> **There are no report parameters.** A value the report needs is either a placeholder in its query,
> a filter expression, or a column in the data. [Supplying Data:
> Overview](Render-03-Supplying-Data-Overview) has all three.

### Lookup datasets

Beyond the one dataset, a report can have any number of **lookup datasets** — extra queries you
reach into by key rather than print row by row.

Two things use them:

- **`Lookup`, `LookupSet` and `Join`** in an expression, to pull a value from another query.
- A **Subband**, to print a block of child rows under each row — order lines under each order.

`NorthwindBpt/nw-10-orders-with-lines.bpt` and `nw-11-lookup-functions.bpt` show each.

---

## Expressions

Anywhere a value can come from data, it can come from an expression instead: the text of an element,
whether it is visible, its colours, a filter, a grouping key.

```
UnitPrice * Quantity
Upper(Left(CustomerName, 20))
If(UnitsInStock <= ReorderLevel, "REORDER", "")
Sum(Freight for group 1)
```

Two things to know early:

- **Expressions are case-insensitive.** `sum(freight)` and `Sum(Freight)` are the same.
- **Aggregates take a scope**, written after `for`: `for all`, `for group 1`, `for page`. **The
  scope decides the answer, not the band the element sits in** — a total in a group footer written
  without a scope quietly totals the whole report.

Give an expression a name by putting it in a **Computed** element, and everything else in the report
can refer to it by that name.

The full language is in [Expression Language](Reference-02-Expression-Language),
and every function in [Built-in Functions](Reference-04-Built-In-Functions).

---

## Units

A report is measured in centimetres, inches, or pixels, chosen per report and changeable at any
time. Switching changes only how measurements are shown — nothing moves, and the printed result is
identical.

Two kinds of numbering are worth knowing before they surprise you:

| Starts at 0 | Starts at 1 |
|---|---|
| Element positions | `Row()`, `GroupNumber()` |
| | String positions — `Mid`, `Left`, `Right` |

Both are in [Units and Numbering](Reference-08-Units-And-Numbering).

---

## The order a report is produced in

Not the inner workings — just the order you can see the effects of, because it explains results that
otherwise look wrong.

**1. The rows arrive.** From the query, from a file, or from your code.

**2. The filter is applied.** Rows that fail it are gone, and nothing later can see them.

**3. The rows are sorted, then split into groups.** Groups are formed by walking the sorted rows and
breaking whenever the grouping value changes.

**4. Bands are laid out down the page,** and expressions are worked out as each element is drawn.

Three consequences follow, and they cover most "why is this number wrong?" questions:

- **A filter changes every total.** Totals count what is left, not what the query returned.
- **Sorting decides grouping.** If the sort does not put equal values next to each other, a group
  breaks apart into several — sorting is not decoration, it is what makes grouping work.
- **Page-based values are only settled during layout.** `PageNumber()` and `TotalPages()` cannot be
  known earlier, which is why they cannot be used to filter or group. Anywhere on the page they are
  ordinary numbers — `If(PageNumber() = TotalPages(), …)` prints something on the last page only.

---

## Where to go next

| You are | Read |
|---|---|
| Designing reports | [Quickstart: Report Author](Start-03-Quickstart-Report-Author) |
| Printing from your own application | [Quickstart: Printing](Start-04-Quickstart-Printing) |
| Embedding the designer | [Quickstart: Embedding the Designer](Start-05-Quickstart-Embedding-Designer) |
| Looking up a word | [Glossary](Appendix-01-Glossary) |

---

**See also** — [Expression Language](Reference-02-Expression-Language) ·
[Units and Numbering](Reference-08-Units-And-Numbering) ·
[Property Reference](Reference-09-Property-Reference)
