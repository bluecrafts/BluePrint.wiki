# Supplying Data: Overview

**What this chapter covers** — every way rows can reach a report, which one wins when more than one
is set, and what to use in place of report parameters.

---

## There are no report parameters

BluePrint has no separate notion of a report parameter. A value your report needs is supplied in
one of three ways:

| You want to | Do this |
|---|---|
| Filter in the database | Put a placeholder in the query and pass its value with `SetSql` |
| Filter after the rows arrive | `SetFilters` with an expression |
| Print a value on the page | Supply it as a column, or as a lookup |

Templates written for older versions may still contain a `parameters` block. It is ignored.

---

## The four ways rows arrive

BluePrint is **BluePrintDocument-centric**: whichever way the rows arrive, they are kept in the
`BluePrintDocument`, and every export, print and preview reads them from there.

### 1. The query in the template

The template holds a query and the arguments it needs. **Loading the template does not run it** —
`RetrieveAsync` runs the main query and every lookup query, on a connection profile or on a
connection your application already holds, and keeps the rows in the report:

```csharp
var profile = new ConnectionProfile
{
    ProviderType             = DatabaseProviderType.PostgreSQL,
    ConnectionStringOverride = connectionString,
};
var args = new Dictionary<string, object?> { ["StartDate"] = new DateTime(2026, 9, 1) };

await report.RetrieveAsync(profile, args);   // or pass your own DbConnection
report.ExportToPdf(@"out\report.pdf");
```

Details, including transactions on your own connection, are in
[Connecting to a Database](Render-04-Connecting-To-A-Database#running-a-reports-queries).

### 2. The query, replaced at run time

```csharp
report.SetSql(
    "SELECT Country, CustomerName, ExtendedPrice FROM Invoices WHERE OrderDate >= @From",
    new RetrievalArgument("From", RetrievalArgumentType.DateTime));
```

Then load the data as in way 1 — `SetSql` changes what the template asks for; it does not run anything.

> ⚠ **`SetSql` does not rebuild the column list**, on purpose: the elements in the report are bound
> to the columns the template already declares. Your replacement query must return the same columns,
> in the same order, with the same types. It throws if the query uses a placeholder the template has
> no argument for.
>
> The arguments you pass **replace the report's whole list**, and lookup queries use that list too.
> So `SetSql` also checks every lookup dataset: dropping an argument a lookup query still needs
> throws, names the dataset, and **changes nothing**. Placeholders inside quoted text or comments are
> not counted.

### 3. Rows you already have

```csharp
report.SetData(orders);                   // a List<T>, matched to the template's columns by name
report.SetExternalData(dataTable);        // or a DataTable
```

This is for rows that did **not** come from the template's query — objects in memory, another
service, or a query you wrote yourself. To run the template's own query, use way 1: its SQL may
contain portable `{bp:…}` functions and `@Name` placeholders that only `RetrieveAsync` rewrites
for your database.

or build them row by row:

```csharp
var row = report.Data.AppendRow();
row["Country"]       = "Germany";
row["CustomerName"]  = "Alfreds Futterkiste";
row["ExtendedPrice"] = 1250.00m;
```

Both are covered in [Supplying Data
Programmatically](Render-05-Supplying-Data-Programmatically).

### 4. A provider you write

```csharp
public sealed class MyProvider : IDataProvider
{
    public IReadOnlyList<IReadOnlyDictionary<string, object?>>? GetRows(string dataSourceName) =>
        _rows;
}
```

```csharp
report.ExportToPdf(@"out\report.pdf", new MyProvider());
```

One method, and you decide where the rows come from. You only need this when the rows are not in a
table or a list — for a `DataTable`, `report.SetData(dataTable)` already reads it without copying.

#### Argument values for expressions

If the report's expressions read retrieval arguments (`@StartDate` — see
[Expression Language](Reference-02-Expression-Language#referring-to-a-retrieval-argument))
and the rows did not come from `RetrieveAsync`, give the report the same values you gave the query:

```csharp
// the same values your data layer bound to the query that produced dataTable
var args = new Dictionary<string, object?> { ["StartDate"] = new DateTime(2026, 9, 1) };

report.SetData(dataTable);
report.SetArgumentValues(args);
report.ExportToPdf(@"out\report.pdf");
```

`SetArgumentValues` checks the whole set before keeping it: a name that is not one of the report's
arguments throws `ArgumentException`, and a value that cannot be turned into the argument's type
throws `ReportArgumentException`. A provider you write yourself can offer the values by also
implementing `IRetrievalArgumentProvider`; if it does not, expressions that read `@Name` show a
placeholder and the render reports `Retrieval argument values are not available`.

> A provider that **wraps** another provider must pass `IRetrievalArgumentProvider` (and
> `ILookupDataProvider`) through as well — otherwise the values are lost without any error.

---

## Which one wins

When more than one source is set, this is the order:

```
1. rows you changed in report.Data      highest - also SetExternalData
2. the IDataProvider you passed in      e.g. report.ExportToPdf(path, new MyProvider())
3. rows the report keeps                from RetrieveAsync or SetData
4. nothing                              the structure is drawn with no rows
```

Step 1 replaces only the main rows. Lookup rows and argument values still come from the step below
it, so editing rows after a retrieve keeps `@StartDate` and every `Lookup()` working.

`report.Data` **starts from the rows the report keeps**: after a retrieve of 25 rows, `AppendRow()`
gives 26, as it would in a buffer you retrieved into. A new retrieve, or `SetData`, replaces the main
rows again and drops what you changed.

A retrieve, or `SetData`, replaces **only what it brings**. On a report whose main data source is a
query, a retrieve brings everything. On one whose main data source is external, it brings the lookup
rows and the argument values and leaves the main rows you set with `SetData` in place — so the two
can be called in either order.

---

## Passing no provider at all

Every export and render method takes the provider as an optional argument. Leave it out on a report
that holds no rows and you get the report's structure with placeholder values instead of data:

```csharp
report.ExportToPdf(@"out\layout-check.pdf");
```

This is useful for checking a layout, and it is fast because no query runs.

---

## Shaping the rows after they arrive

These apply after the rows are in, whatever their source:

```csharp
report.SetFilters("ExtendedPrice > 0 && Country = 'Germany'");

report.SetSortColumns(
    new SortRule { Field = "Country",       Direction = SortDirection.Ascending },
    new SortRule { Field = "ExtendedPrice", Direction = SortDirection.Descending });

report.SetCulture("th-TH");
```

Filtering and sorting mark the data as needing recalculation, which happens when the report is next
rendered — so you can set them in any order without paying for the work twice. Setting the culture
affects formatting only, and does not trigger recalculation.

---

## A complete example

```csharp
using System;
using System.Data;
using System.IO;
using BluePrint.Render;
using BluePrint.Render.Data;

class Program
{
    static void Main()
    {
        var table = new DataTable();
        table.Columns.Add("Country",       typeof(string));
        table.Columns.Add("CustomerName",  typeof(string));
        table.Columns.Add("ExtendedPrice", typeof(decimal));

        table.Rows.Add("Germany", "Alfreds Futterkiste",     1250.00m);
        table.Rows.Add("Germany", "Blauer See Delikatessen",  980.50m);
        table.Rows.Add("France",  "Bon app'",                2310.75m);

        var report = new BluePrintDocument();
        report.LoadBpt(File.ReadAllText(@"reports\SalesSummary.bpt"));
        report.SetExternalData(table);

        report.SetFilters("ExtendedPrice > 1000");
        report.SetSortColumns(new SortRule { Field = "ExtendedPrice", Direction = SortDirection.Descending });

        report.ExportToPdf(@"out\SalesSummary.pdf");
        Console.WriteLine("written");
    }
}
```

---

**See also** — [Connecting to a Database](Render-04-Connecting-To-A-Database) ·
[Supplying Data Programmatically](Render-05-Supplying-Data-Programmatically) ·
[Exporting](Render-06-Exporting)
