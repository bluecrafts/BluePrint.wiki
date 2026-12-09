# Supplying Data Programmatically

**What this chapter covers** — handing rows to a report from your own code, editing them afterwards,
and changing filtering, sorting, and grouping at run time.

---

## Why you might

Not every report is driven by a query. A picking slip may be built from objects you already have in
memory; a preview inside a wizard may need three made-up rows; a test needs data that never changes.
`report.Data` covers all of these, and it works whether or not the template has a query.

To run the template's **own** query, do not execute its SQL yourself and hand the rows over here —
use `report.RetrieveAsync(...)` (see [Connecting to a Database](Render-04-Connecting-To-A-Database#running-a-reports-queries)),
which rewrites the query's portable functions and placeholders for your database, also on a
connection you already hold.

---

## Replacing everything at once

```csharp
report.SetExternalData(dataTable);
```

How the table's columns are matched to the ones the template declares:

| The table has | Matched |
|---|---|
| **The same number** of columns as the template | **By position** — the names in the table are ignored |
| A **different** number of columns | By name, ignoring case; a declared column the table lacks is empty |

Keep the columns in the template's order and both rules give the same result.

The table is **copied**, so you can go on editing it through `report.Data` without touching yours. For
a large result set, use `report.SetData(table)` instead — it reads your table in place, and is only
copied if you later start editing rows through `report.Data`.

## Building rows one at a time

```csharp
var row = report.Data.AppendRow();
row["Country"]       = "Germany";
row["CustomerName"]  = "Alfreds Futterkiste";
row["ExtendedPrice"] = 1250.00m;
```

Values can be set by name or by position:

```csharp
row[0] = "Germany";
row[1] = "Alfreds Futterkiste";
row[2] = 1250.00m;
```

Or in one call, in column order:

```csharp
report.Data.AppendRow("Germany", "Alfreds Futterkiste", 1250.00m);
```

## Editing what is there

| Call | Does |
|---|---|
| `report.Data.AddRow()` · `AppendRow()` | Adds a row at the end and gives you a handle to it |
| `report.Data.InsertRow(index)` | Adds a row at a position |
| `report.Data.DeleteRow(index)` · `DeleteRow(row)` | Removes a row |
| `report.Data.GetRow(index)` | A handle to an existing row |
| `report.Data.Clear()` | Removes every row |
| `report.Data.RowCount` | How many rows there are |
| `report.Data.HasData` | Whether anything has been put in at all |

```csharp
for (int i = report.Data.RowCount - 1; i >= 0; i--)
    if ((decimal)report.Data.GetRow(i)["ExtendedPrice"]! < 0)
        report.Data.DeleteRow(i);
```

---

## When values are worked out

Computed values, group totals, and running totals are **not** recalculated on every edit. Editing
marks the data as out of date, and the work happens once, the next time the report is rendered.

That means you can add ten thousand rows in a loop without paying for ten thousand recalculations.
It also means that if you want the calculated values **before** rendering, you have to ask:

```csharp
report.Data.Regenerate();

Console.WriteLine(report.Data.PreparedRowCount);
Console.WriteLine(report.Data.GetPreparedValue(0, "LineTotal"));
```

`PreparedRowCount` is the count after filtering, which is not the same as `RowCount`.

---

## Once you touch it, it wins

**Anything in `report.Data` overrides the provider you pass to an export.** This is what makes
supplying rows from code dependable, but it has a sharp edge: a stray `AppendRow` somewhere in your
code silently replaces live database data with those rows.

```csharp
report.Data.Clear();     // go back to using the provider
```

---

## Changing the shape of the data at run time

```csharp
report.SetFilters("ExtendedPrice > 1000 && Country = 'Germany'");
report.SetFilters(null);                      // no filter

report.SetSortColumns(
    new SortRule { Field = "Country",       Direction = SortDirection.Ascending },
    new SortRule { Field = "ExtendedPrice", Direction = SortDirection.Descending });

report.SetCulture("th-TH");
```

Filtering and sorting mark the data as out of date, so setting several of them in a row costs no
more than setting one. The filter is a single expression, written the same way as any other — see
[Expression Language](Reference-02-Expression-Language).

Setting the culture affects how values are formatted, not which rows there are, so it does not
trigger recalculation. If you sort on text and the culture change matters to the ordering, call
`report.Data.Regenerate()` yourself.

---

## Lookup datasets

Lookup datasets take rows the same way, addressed by name. One difference: a lookup table's columns
are **always matched by name**, whatever their order or count.

```csharp
report.SetLookupData("OrderLines", linesTable);

var line = report.LookupData("OrderLines").AppendRow();
line["OrderId"]     = 1001;
line["ProductName"] = "Widget";
line["LineTotal"]   = 49.50m;
```

Both throw straight away if the report has no lookup dataset by that name, rather than quietly doing
nothing.

> **For a lookup dataset that is not a query, this is the only way to fill it.** Studio creates
> lookup datasets as queries and cannot import rows into one, so a template whose lookup is
> external-data will stay empty until your code supplies the rows. The report still renders — the
> subband or lookup that reads it simply comes out blank.

---

## Argument values

Rows you supply from code did not come through the template's query, so nothing has told the report
what its retrieval arguments were. If its expressions read them (`@StartDate`), set them yourself:

```csharp
report.SetExternalData(table);
report.SetArgumentValues(new Dictionary<string, object?>
{
    ["StartDate"] = new DateTime(2026, 9, 1),
    ["Branch"]    = "BKK",
});
report.ExportToPdf(@"out\report.pdf");
```

| | |
|---|---|
| **Nothing is queried** | This only sets what expressions see |
| **Checked as a whole** | A name that is not one of the report's arguments throws `ArgumentException`; a value that does not fit the argument's type throws `ReportArgumentException`. Either way, the previous values stay |
| **Values may be text** | `"2026-09-01"` for a **Date**, `"42"` for a **Number** — read the same way on every machine, whatever its culture |
| **It wins over the provider** | The whole set replaces any values the provider passed in. `SetArgumentValues(null)` goes back to the provider's |
| **Leaving one out** | Gives no value for that argument, as an empty query argument would |
| **Filters and sort use them too** | Including `report.Data.Regenerate()` and `PreparedRowCount` |

Without a provider at all (a structure-only export), argument values are not used.

---

## A complete example

```csharp
using System;
using BluePrint.Render;

class Program
{
    record Sale(string Country, string Customer, decimal ExtendedPrice);

    static void Main()
    {
        var sales = new[]
        {
            new Sale("Germany", "Alfreds Futterkiste",     1250.00m),
            new Sale("Germany", "Blauer See Delikatessen",  980.50m),
            new Sale("France",  "Bon app'",                2310.75m),
        };

        var report = BluePrintDocument.Load(@"reports\SalesSummary.bpt");

        foreach (var s in sales)
        {
            var row = report.Data.AppendRow();
            row["Country"]       = s.Country;
            row["CustomerName"]  = s.Customer;
            row["ExtendedPrice"] = s.ExtendedPrice;
        }

        report.SetFilters("ExtendedPrice > 1000");
        report.SetSortColumns(new SortRule { Field = "ExtendedPrice", Direction = SortDirection.Descending });

        report.Data.Regenerate();
        Console.WriteLine($"{report.Data.RowCount} rows in, " +
                          $"{report.Data.PreparedRowCount} after filtering");

        report.ExportToPdf(@"out\SalesSummary.pdf");
        Console.WriteLine("written");
    }
}
```

---

**See also** — [Supplying Data: Overview](Render-03-Supplying-Data-Overview) ·
[Expressions at Run Time](Render-09-Expressions-At-Runtime) ·
[Exporting](Render-06-Exporting)
