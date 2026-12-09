# Loading a Report

**What this chapter covers** — the three ways to get a template into memory, what the base
directory is for, and what you can read off a loaded report.

---

## From a file

```csharp
using BluePrint.Render;

var report = BluePrintDocument.Load(@"reports\SalesSummary.bpt");
```

```csharp
var report = await BluePrintDocument.LoadAsync(@"reports\SalesSummary.bpt", ct);
```

The folder the file came from becomes the report's **base directory**, so images stored beside the
template resolve without any extra setup.

## From text

Use this when templates live in a database, arrive over HTTP, or are embedded in your assembly.

```csharp
string json = await db.QuerySingleAsync<string>(
    "SELECT Body FROM ReportTemplate WHERE Code = @code", new { code });

var report = BluePrintDocument.Parse(json, baseDirectory: @"C:\ReportAssets");
```

`baseDirectory` is optional. Pass it when the template refers to images by a relative path;
without it those images cannot be found. Templates that embed their images, or that reference them
by absolute path, do not need it.

## From a report you built in code

```csharp
var definition = new ReportDefinition { /* ... */ };
var report = BluePrintDocument.FromDefinition(definition, baseDirectory: null);
```

All three routes go through exactly the same preparation, so a report built in memory behaves the
same as one loaded from disk.

---

## Reading the loaded report

`Definition` gives you the report as it will be rendered — its name, the arguments its query
expects, the lookup datasets it uses, and its type. This is what you need to build a screen that
asks the user for values before running the report.

```csharp
var report = BluePrintDocument.Load(path);

Console.WriteLine(report.Definition.Metadata.Name);
Console.WriteLine(report.Definition.Report.Type);

foreach (var arg in report.Definition.DataSource.Arguments)
    Console.WriteLine($"{arg.Name} : {arg.ArgType}");
```

> ⚠ **`Definition` is the live report, not a copy.** Changing it changes what gets rendered. For
> anything the API already has a method for — the connection string, the query, the filter, the
> sort order — use the method. It keeps related state consistent, which assigning to the definition
> does not.

> ⚠ **One document per request.** A `BluePrintDocument` holds the state of one rendering job.
> Do not share a single instance between requests running at the same time. Loading is cheap;
> load one per job. See [Server-Side and Headless
> Rendering](Render-13-Server-Side-Rendering).

---

## When there are no rows

Two settings decide what a report with no data looks like, and you can act on it in code:

```csharp
report.NoDataMessage = "No transactions in the selected period.";

report.OnNoData += (s, e) =>
{
    logger.LogInformation("Report produced no rows");
    e.Cancel = true;          // stop here - Render() returns null and nothing is exported
};
```

| | |
|---|---|
| `NoDataMessage` | Text shown in the middle of the page. `null` uses whatever the template says; empty text turns the message off |
| `OnNoData` | Raised after the query has run and returned nothing, before layout starts |

Setting `e.Cancel` is how you avoid producing an empty PDF for a scheduled job that had nothing to
report.

---

## Errors you can get

| Situation | What happens |
|---|---|
| File does not exist | The usual file-not-found exception |
| The text is not valid template JSON | An exception naming the position that failed |
| The template uses keys this version does not know | **Nothing** — unknown keys are skipped, so newer templates still open |
| The template refers to an image that cannot be found | The report still renders; the image element shows an error marker unless you turn that off |

---

## A complete example

```csharp
using System;
using BluePrint.Render;

class Program
{
    static void Main()
    {
        var report = BluePrintDocument.Load(@"reports\SalesSummary.bpt");

        Console.WriteLine($"Loaded '{report.Definition.Metadata.Name}'");
        Console.WriteLine($"Type   {report.Definition.Report.Type}");

        report.NoDataMessage = "Nothing to show.";
        report.OnNoData += (s, e) => Console.WriteLine("no rows");

        report.ExportToPdf(@"out\SalesSummary.pdf");
        Console.WriteLine("written");
    }
}
```

---

**See also** — [Supplying Data: Overview](Render-03-Supplying-Data-Overview) ·
[Report Template File Format](Reference-01-BPT-File-Format)
