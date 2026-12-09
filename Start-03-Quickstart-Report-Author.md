# Quickstart: Report Author

**What this chapter covers** — building your first report in Studio, from a blank page to an
exported PDF, in about ten steps.

Two runs through, in order. The first needs nothing but the download and takes five minutes. The
second builds a report from scratch against a real database, and still needs no server.

---

## Before you start

Studio installed and running — see [Install and
Requirements](Start-02-Install-And-Requirements). The `SampleReport` folder from the download
should be somewhere you can find it.

---

## Run one — see a finished report, five minutes

The point of this run is to see the whole path working before you build anything.

**1.** **File ▸ Open…** and open `SampleReport/Basic/sales-summary.bpt`.

You are looking at the design surface. The horizontal strips are **bands**: the boxes in
*Page Header* print once at the top of every page, and the row in *Detail* prints once per record.

**2.** **Data ▸ Retrieve**.

A *Retrieve External Data* window opens, because this report gets its rows from a file rather than
a query.

**3.** Leave the format on **CSV**, press **Browse…**, and pick `SampleReport/Basic/data/sales-summary.csv`.

The preview at the bottom fills with the first five rows. If it is empty or the columns look
shifted, the format or the delimiter is wrong — change it and watch the preview.

**4.** Press **Retrieve**.

**5.** **Preview ▸ Preview**.

The report appears with 56 real rows, grouped by region, with a subtotal under each group and a
grand total at the end.

**6.** **Preview ▸ Export ▸ PDF…**, choose a file name, and save.

Open the PDF. It matches the preview page for page — the same layout engine produces both.

> Try `SampleReport/Basic/invoice.bpt`, `SampleReport/Basic/product-labels.bpt`, and
> `SampleReport/Basic/sales-by-region.bpt` the same way. They are a document, a sheet of labels, and
> a crosstab, and each has its own data file in `SampleReport/Basic/data/`.

---

## Run two — build one from nothing, against a database

Now the same path in the other direction. This one uses the Northwind sample database, which is a
single file — no server, no account, nothing running in the background.

### Set the database up, once

**1.** Copy the `SQLite` folder out of `DataProvider\` in the download into the `DataProvider\`
folder beside `BluePrint.Studio.exe`, then restart Studio.

**2.** **Database ▸ Database Profile…** and check that **SQLite** shows its driver name beside it
(`SQLite - Microsoft.Data.Sqlite …`).

> If SQLite says *unavailable*, Studio has not found the folder. It must be `DataProvider\SQLite\`
> **next to the executable**, not inside it, and Studio reads it at startup.

**3.** Select the **SQLite** entry and click **New Profile**.

> *New Profile* is greyed out on any database whose driver is not installed.

**4.** Name the profile `Northwind`, then use the **…** button beside *Data Source* to pick
`NorthwindDB/SQLite/northwind.db`. Press **OK**.

**5.** With the new profile selected, click **Connect** — a tick appears beside it. Then click **OK**.

Studio now has a database to run queries against. This is a one-off — the profile is remembered.

### Build the report

**6.** **File ▸ New**.

Step 1 of the wizard asks for a **report type**. Choose **Canvas — Tabular Layout**: column
headings across the top, one row of fields repeating down the page. Press **Next >**.

**7.** Step 2 asks where the rows come from. Choose **SQL**, which lets you write the query
yourself, and press **Next >**.

**8.** In the *Data Source* window, type:

```sql
SELECT c.CategoryName,
       p.ProductName,
       CAST(p.UnitPrice AS REAL) AS UnitPrice,
       p.UnitsInStock,
       p.ReorderLevel
FROM   Products   p
JOIN   Categories c ON c.CategoryID = p.CategoryID
ORDER  BY c.CategoryName, p.ProductName
```

Press **OK**. The column list fills in from the query itself.

The columns are listed as `Categories_CategoryName`, `Products_ProductName`, `UnitPrice`,
`Products_UnitsInStock` and `Products_ReorderLevel` — the names the rest of this chapter uses.

> **Why `CAST(... AS REAL)`?** SQLite decides a value's type row by row rather than column by
> column, so a price of exactly `18` comes back as a whole number while `18.50` comes back as a
> decimal — from the same column. The cast settles it in the query, which is where the column list
> is read from. Other databases declare their types properly and need no cast.

**9.** Choose the columns to lay out and finish the wizard. Studio puts a heading for each in *Page
Header* and a field for each in *Detail*, aligned into columns.

**10.** **Data ▸ Retrieve**, then **Preview ▸ Preview**.

You have a working report over 77 products. **File ▸ Save** it wherever you keep your own work.

![The finished report on the design surface, with the property panel on the right](images/start-03-designer.png)

---

## Make it look like a report

Three changes worth making now, because each one teaches where a different kind of setting lives.

### Group by category

**Design ▸ Rows ▸ Create Group…**, group on `Categories_CategoryName`.

A *Group Header* band appears. Move the category name into it and the report breaks into sections
with a heading on each.

### Total the stock per category

Add a **Computed** element to the *Group Footer* band and give it the expression:

```
Sum(Products_UnitsInStock for group 1)
```

The words after `for` are the **scope**, and they are what decides the answer — not the band the
element happens to sit in. `for group 1` means the outermost group, which is the one you just
created. Put `Sum(Products_UnitsInStock for all)` in *Report Footer* and you have the grand total.

> Leaving the scope out — plain `Sum(Products_UnitsInStock)` — means **`for all`**, so a group footer would
> quietly show the report total on every group. Always write the scope.

### Flag anything low on stock

Select the `Products_UnitsInStock` field. In the property panel, most settings have an **`[fx]`** button
beside them: it replaces the fixed value with an expression that is worked out for every row.

Press the one next to **Text colour** and enter:

```
Iif(Products_UnitsInStock <= Products_ReorderLevel, "#B00000", "#000000")
```

Do the same on **Fill colour**, with `"#FFE0E0"` and `"Transparent"`.

Retrieve again. The rows that need attention stand out, and every other row is untouched.

> A colour expression must produce a colour — `#RRGGBB`, or `Transparent`. If it produces anything
> else the field keeps its fixed colour and the problem is listed in Verify rather than passing
> unnoticed.

---

## What to look at next

`NorthwindBpt/` holds forty-four finished reports on the same database, each built around one
feature. Open the ones nearest to what you have to build:

| You want | Open |
|---|---|
| Nested groups with subtotals at each level | `nw-04-employee-sales-by-country.bpt` |
| A value typed in when the report runs | `nw-05-invoice.bpt` — it asks for an order number |
| A date range typed in when the report runs | `nw-17-monthly-sales-by-employee.bpt` |
| Each row printing its own child rows underneath | `nw-10-orders-with-lines.bpt` |
| A matrix with totals down and across | `nw-08-sales-by-year.bpt` |
| A matrix with two numbers in every cell | `nw-28-sales-and-orders-crosstab.bpt` |
| Charts | `nw-12-sales-dashboard.bpt` · `nw-25-chart-gallery.bpt` |
| A picture stored in the database | `nw-02-catalog.bpt` · `nw-13-employee-directory.bpt` |
| A running total, or a cumulative percentage | `nw-16-summary-of-sales-by-year.bpt` · `nw-20-product-sales-abc.bpt` |
| One page per customer | `nw-19-customer-statement.bpt` |
| A QR code or another 2D barcode | `nw-22-reorder-list-by-supplier.bpt` · `nw-26-barcode-symbologies.bpt` |
| Two lists printed side by side, line beside line | `nw-29-order-settlement-slip.bpt` |
| One report that runs on every database without changes | `nw-13-employee-directory.bpt` |
| A report wider than the paper, printed as three sheets side by side | `nw-31-wide-order-register.bpt` |
| Page numbers that start again for each group, and a summary on its own page | `nw-35-wide-report-options.bpt` |
| A table whose column lines and cell borders stay unbroken when long text wraps | `nw-44-stretch-to-band.bpt` |

The README in that folder says what each one demonstrates.

---

**See also** — [Core Concepts](Start-06-Core-Concepts) ·
[Creating and Opening Reports](Studio-02-Creating-And-Opening-Reports) ·
[Connecting to a Database](Studio-05-Connecting-To-A-Database) ·
[Exporting](Studio-18-Exporting)
