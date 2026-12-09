# Quickstart: Printing From Your Application

**What this chapter covers** — adding BluePrint to your own application and printing an existing
template, in one page of code.

Two runs through. The first exports a PDF from a template that carries no query — it needs no
database at all. The second runs a real query and prints to a printer.

---

## Before you start

The `lib` folder from the download, and a .NET 10 project to put it beside.

---

## Run one — a PDF, no database

### The project

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <Reference Include="BluePrint.Core">          <HintPath>lib\BluePrint.Core.dll</HintPath>          </Reference>
    <Reference Include="BluePrint.Expression">    <HintPath>lib\BluePrint.Expression.dll</HintPath>    </Reference>
    <Reference Include="BluePrint.Render">        <HintPath>lib\BluePrint.Render.dll</HintPath>        </Reference>
    <Reference Include="BluePrint.Barcode">       <HintPath>lib\BluePrint.Barcode.dll</HintPath>       </Reference>
    <Reference Include="BluePrint.Barcode.Render"><HintPath>lib\BluePrint.Barcode.Render.dll</HintPath></Reference>
  </ItemGroup>

</Project>
```

No `UseWPF`, and plain `net10.0` rather than `net10.0-windows`. Writing files needs neither.

### The whole program

```csharp
using System.IO;
using BluePrint.Render;

var report = new BluePrintDocument();
report.LoadBpt(File.ReadAllText(@"SampleReport\Basic\sales-summary.bpt"));

var row = report.Data.AppendRow();
row["Region"]       = "North";
row["CustomerName"] = "Acme Engineering";
row["OrderDate"]    = new DateTime(2026, 3, 4);
row["Amount"]       = 1250.00m;

row = report.Data.AppendRow();
row["Region"]       = "North";
row["CustomerName"] = "Bell Fabrication";
row["OrderDate"]    = new DateTime(2026, 3, 11);
row["Amount"]       = 890.50m;

report.ExportToPdf(@"out\sales-summary.pdf");
```

Run it and open the PDF. Two rows, a group heading, a subtotal, and a grand total — laid out by the
same engine that drew the preview in Studio.

**BluePrint is BluePrintDocument-centric:** one `BluePrintDocument` holds the template, the rows, and
the argument values, and every export, print or preview reads from it. Create it, load a template into
it, put the rows in, export. `LoadBpt` takes the *content* of the `.bpt`, so a template stored in a
database or sent over HTTP loads the same way; `new BluePrintDocument(bpt)` does both steps at once.

**`SampleReport/Basic/sales-summary.bpt` carries the column list but no query.** That is what *external data*
means: the template says what the columns are called and what type they are, and your code supplies
the rows. The column names here match the ones the template declares.

### Handing over a whole table

One row at a time is fine for a handful. For rows you already have:

```csharp
report.SetData(orders);          // a List<T> - properties matched to the template's columns by name
report.SetExternalData(table);   // or a DataTable
```

`SetData` matches each property to the column of the same name, ignoring case. For a `DataTable`
passed to `SetExternalData`: when the table has **as many columns as the template declares**, they are matched **by position** — the
first column of the table feeds the template's first column, whatever it is called. With a different
number of columns they are matched by name instead. Keep the columns in the template's order and both
rules agree.

Either way you can leave the data out entirely — the export then produces the report's structure
with no rows in it, which is a quick way to check a layout.

---

## Run two — a real query, sent to a printer

### What changes in the project

```xml
<PropertyGroup>
  <TargetFramework>net10.0-windows</TargetFramework>
  <UseWPF>true</UseWPF>
</PropertyGroup>

<ItemGroup>
  <Reference Include="BluePrint.Render.WPF"> <HintPath>lib\BluePrint.Render.WPF.dll</HintPath> </Reference>
  <Reference Include="BluePrint.DataSources"><HintPath>lib\BluePrint.DataSources.dll</HintPath></Reference>
</ItemGroup>

<ItemGroup>
  <PackageReference Include="Microsoft.Data.Sqlite" Version="10.0.10" />
  <PackageReference Include="SQLitePCLRaw.bundle_e_sqlite3" Version="3.0.5" />
</ItemGroup>
```

Three things to notice:

- **Printing needs Windows**, so the target framework changes and `UseWPF` goes on. Exporting to a
  file still does not.
- **The database driver is a package you choose**, not something BluePrint brings with it.
- **SQLite needs a second package, pinned yourself** — without it an older version with a known
  vulnerability can be pulled in without you noticing.

### The whole program

```csharp
using System.IO;
using BluePrint.DataSources;
using BluePrint.Render;
using BluePrint.Render.WPF;

// 1. hand BluePrint the driver, once at startup
BpStandardDrivers.Register(sqlite: Microsoft.Data.Sqlite.SqliteFactory.Instance);

// 2. say where the database is
var profile = new ConnectionProfile
{
    Name         = "Northwind",
    ProviderType = DatabaseProviderType.SQLite,
    DataSource   = @"NorthwindDB\SQLite\northwind.db",
};

// 3. create the report and load the template
var report = new BluePrintDocument();
report.LoadBpt(File.ReadAllText(@"NorthwindBpt\nw-05-invoice.bpt"));

// 4. run its queries, with the value it asks for - the rows stay in the report
await report.RetrieveAsync(profile, new Dictionary<string, object?> { ["OrderId"] = 10250 });

// 5a. to a file
report.ExportToPdf(@"out\invoice-10250.pdf");

// 5b. or to the default printer
report.Print();
```

The template already holds the query and says it needs an `OrderId`; you supply the connection and
the value. `RetrieveAsync` runs **every** query the template has — the main one and any lookup
datasets — with that value, and keeps the rows and the value in the report, so expressions that print
`@OrderId` see it too. From there the report behaves exactly like the one in run one: every export
and print uses the rows it holds.

`Print()` with no printer name uses the default printer, and nothing is shown to the user — which is
what you want behind a toolbar button or in a service.

> **Loading a template does not run its query.** `BluePrintDocument` never opens a database connection
> until you call `RetrieveAsync`. Export before that and you get the structure with no data.

> **Already holding a connection?** Pass it instead of a profile —
> `await report.RetrieveAsync(connection, args)`. The report then reads through your connection pool,
> your session, and your open transaction; a closed connection is opened for the retrieve and closed
> again. See
> [Connecting to a Database](Render-04-Connecting-To-A-Database#using-a-connection-you-already-have).

> **Do not run the template's query with your own `DbCommand`.** The query may contain portable
> `{bp:…}` functions and `@Name` placeholders that have to be rewritten for your database first;
> `RetrieveAsync` does that. `SetData` and `SetExternalData` are for rows that do **not** come from the
> template's query — data you already have, or a query you wrote yourself.

### Choosing pages and copies

```csharp
using BluePrint.Render.Printing;

report.Print(job: new BluePrintJobSettings
{
    Range   = BluePrintPageRange.Parse("1,3,7-9"),
    Copies  = 3,
    JobName = "Invoice 10250",
});
```

---

## What usually goes wrong first

| What you see | What it means |
|---|---|
| A message about `e_sqlite3` failing to load | The second SQLite package is missing. BluePrint recognises this one and names the package |
| "No driver registered for …" | `BpStandardDrivers.Register` was not called, or not for that database |
| The report exports but has no rows | No data was supplied, or the query returned none. Both are legal, so neither throws |
| `[=expr]` in a cell | An expression could not be worked out for that row. `Diagnostics.ExpressionErrors` says which one and why |
| Text in the wrong font on a server | The machine does not have the font. Ship the fonts with the application |

The last two have chapters of their own: [Diagnostics and
Errors](Render-14-Diagnostics-And-Errors) and [Fonts, Text and
Culture](Render-11-Fonts-Text-And-Culture).

---

## What to look at next

| You want to | Read |
|---|---|
| Know which assemblies you actually need | [What You Get and How to Reference It](Render-01-What-You-Get) |
| Load templates from a database rather than a file | [Loading a Report](Render-02-Loading-A-Report) |
| Use a database other than SQLite | [Connecting to a Database](Render-04-Connecting-To-A-Database) |
| Export Excel, HTML, CSV, or images | [Exporting](Render-06-Exporting) |
| Show a preview on screen instead | [The Preview Control](Render-08-Preview-Control) |
| Run this in a container | [Server-Side and Headless Rendering](Render-13-Server-Side-Rendering) |

---

**See also** — [Core Concepts](Start-06-Core-Concepts) ·
[Supplying Data: Overview](Render-03-Supplying-Data-Overview) ·
[Printing](Render-07-Printing)
