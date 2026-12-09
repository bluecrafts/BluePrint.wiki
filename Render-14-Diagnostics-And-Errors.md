# Diagnostics and Error Handling

**What this chapter covers** — what BluePrint reports back about a render, which failures stop a
report and which do not, and what to expect in terms of speed and memory.

---

## Two kinds of failure

BluePrint draws a firm line between them, and the line is worth knowing:

| | Stops the report | Example |
|---|:--:|---|
| **The report cannot be produced** | ✅ | The template file is missing, no database driver is registered, the connection failed |
| **One value could not be worked out** | ❌ | An expression divided by zero on row 40, an image file was not found |

The second kind prints a marker in place of the value and carries on. A hundred-page report should
not be lost because one cell had a problem, and a visible marker is far easier to find than a
silently blank cell.

The consequence: **a report that finishes is not necessarily a report that is correct.** If that
matters to you — and for anything unattended it does — look at the diagnostics before you deliver
the file.

---

## What comes back from a render

```csharp
var rendered = report.Render(measurer: measurer, ct: ct);

var d = rendered?.Diagnostics;
if (d is not null)
{
    logger.LogInformation(
        "{Rows} rows to {Pages} pages in {Total:F0} ms " +
        "(filter {Filter:F0}, sort {Sort:F0}, layout {Layout:F0}) " +
        "{Errors} error(s), {Warnings} warning(s)",
        d.RowCount, d.PageCount, d.TotalMs,
        d.FilterMs, d.SortMs, d.LayoutMs,
        d.ErrorCount, d.WarningCount);
}
```

| | |
|---|---|
| `RowCount` · `PageCount` | How much came in, and how much came out |
| `TotalMs` | The whole render |
| `FilterMs` · `SortMs` · `GroupIndexMs` · `MaterializeKeysMs` · `LayoutMs` | Time in each stage. A stage that did no work reads 0 |
| `ExpressionErrors` | Every problem found, each naming its element and carrying a code |
| `ErrorCount` · `WarningCount` | The counts, already split |

An empty `ExpressionErrors` means nothing went wrong. A success is never added to it, so the list and
both counts only ever describe problems.

The stage timings answer the question that always comes up when a report is slow: **was it the
data or the layout?** A large `FilterMs` or `SortMs` points at the data and the query behind it. A
large `LayoutMs` points at the report — usually many pages, or many boxes that grow to fit.

The individual stages do not add up to `TotalMs`, because `TotalMs` covers the whole render
including work that is not broken out separately.

---

## Every problem has a code

Each entry in `ExpressionErrors` carries three things you can act on, and the place it happened:

| | |
|---|---|
| `Severity` | `Error` or `Warning`. `IsError` and `IsWarning` say the same thing as a flag |
| `Code` | `BP` and four digits, for example `BP1101`. The meaning of a code never changes and a code is never reused |
| `Message` | What happened, in English |
| `Scope` · `ElementName` · `Expression` | Where: the kind of expression, the element, and the text |

The code says **what** happened; `Scope` and `ElementName` say **where**. A syntax mistake is
`BP1001` whether it is in the filter or in a colour rule. Because the meaning is fixed, a code is the
thing to match on — not the wording of the message, which may be improved from one version to the
next.

```csharp
var errors = rendered?.Diagnostics?.ExpressionErrors ?? [];

// A missing image is acceptable on a draft, not on an invoice
bool missingImage = errors.Any(e => e.Code == "BP4101");
```

The full list, with what to do about each one: [Diagnostic Codes](Reference-14-Diagnostic-Codes).

---

## Deciding whether to deliver the file

```csharp
var errors = rendered?.Diagnostics?.ExpressionErrors ?? [];

foreach (var e in errors)
    logger.LogWarning("{Error}", e);

if (strict && errors.Any(e => e.IsError))
    throw new InvalidOperationException(
        $"{errors.Count(e => e.IsError)} expression error(s) in the report");
```

Make "strict" a setting rather than a rule buried in code. An interactive preview should show the
report and mark the problems; a nightly batch should refuse to send a document with markers on it.
The same code serves both.

### A filter that fails stops the export

A report filter that fails while it runs is different from every other problem: rather than print
unfiltered data, BluePrint shows **no rows**. A person looking at the preview sees a red notice on
the page; a program exporting a file would not, so every `ExportTo…` and `Render()` throws
`ReportFilterException` instead, **before anything is written**.

```csharp
try
{
    report.ExportToPdf(path);
}
catch (ReportFilterException ex)
{
    // ex.Code is always "BP2001"
    logger.LogError("{Code} {Error} <{Filter}>", ex.Code, ex.FilterError, ex.FilterExpression);
}
```

`ex.Diagnostics` holds everything else found up to that point. A filter that cannot even be read is
not treated this way: it is ignored, every row is shown, and Verify reports it as `BP1001`.

---

## Exceptions you can expect

| When | Roughly |
|---|---|
| The template file is missing or unreadable | The usual file exceptions |
| The template text is not valid | A parse error naming the position |
| No driver registered for that database | An invalid-operation error naming the database |
| A driver older than the supported minimum | Thrown at registration, naming the version found and the minimum |
| `SetSql` with a placeholder the template has no argument for | An argument error naming the placeholder |
| `SetSql` whose arguments no longer cover a lookup query | An argument error naming the lookup dataset and the placeholder — nothing is changed |
| `SetSql` on a report that has no query | An invalid-operation error |
| A lookup dataset name that does not exist | An argument error naming it |
| `SetArgumentValues` with a name the report does not declare | An argument error naming it — nothing is changed |
| An argument value that does not fit the argument's type — from `SetArgumentValues`, or a provider of your own at render time | `ReportArgumentException` with `ArgumentName` and `ArgumentType`. The message never contains the value itself. Check first with `RetrievalArgumentValidator.Validate(scope, values)` |
| A page range that selects no pages | An invalid-operation error at print or export |
| A page range passed to Excel Tabular or CSV | An invalid-operation error — those outputs have no pages |
| Cancellation | `OperationCanceledException` |
| A query with an invalid `{bp:…}` escape, or a portable function the connected database cannot run | `BpDataProviderException`, **before the connection is opened**, listing each problem with its line and column. **Design ▸ Verify Report** lists the same problems in advance, each starting with `DataSource SQL:` or `Lookup dataset '…' SQL:` ([Portable SQL Functions](Reference-13-Portable-SQL-Functions#messages)) |
| Connection, login, timeout | These come from the database driver, unchanged |

The pattern: **a mistake in how you called the API throws immediately and says what was wrong.** It
is not absorbed, because a configuration mistake that renders a plausible-looking wrong report is
far more expensive than one that stops.

---

## Logging that is worth having

Log these per render, and most questions answer themselves later:

```
template   which one, and its version
rows       in, and after filtering
pages      out
timing     total, and the stage breakdown
errors     count, and the first few in full
culture    what was set
```

`ExpressionError.ToString()` gives a readable one-line form, so it goes straight into a log line:

```
BP1102 Warning [ForeColor] Freight: Expression result 'hello' is not a valid color; using static color  <[ShipCountry]>
```

Code, severity, scope, element, message, and — between angle brackets — the expression. Log the code
as its own field too, and a search for one kind of problem across every report becomes a single
query.

---

## Speed

| | |
|---|---|
| Target | Ten thousand rows to PDF in under five seconds |
| First render in a process | Slower — fonts are read and caches fill |
| Reusing the measurer | The largest single win. See [Server-Side and Headless Rendering](Render-13-Server-Side-Rendering) |
| Memory | Roughly proportional to **pages**, not rows |

If a report is slower than you expect, read the stage timings before changing anything. The cause is
usually one of:

| Stage | Usual cause |
|---|---|
| `FilterMs` high | Filtering in the report what the query should have filtered in the database |
| `SortMs` high | Sorting in the report what the query could have sorted |
| `LayoutMs` high | Many pages, or many boxes that grow to fit text |
| `TotalMs` high, stages all low | Time went on fetching data, which is outside BluePrint |

Moving a filter into the query is usually the largest available improvement, because it also cuts
the number of rows every later stage handles.

> **Measure a release build, without a debugger attached.** Running under a debugger changes the
> numbers enough to send you looking in the wrong place.

---

## A complete example

```csharp
using System;
using System.Linq;
using BluePrint.Render;
using BluePrint.Render.Data;
using BluePrint.Render.Export.Pdf;

class Program
{
    static int Main()
    {
        const bool strict = true;

        var report   = BluePrintDocument.Load(@"reports\Invoice.bpt");
        report.SetData(LoadInvoiceTable());

        var rendered = report.Render();
        if (rendered is null)
        {
            Console.Error.WriteLine("Nothing to render.");
            return 1;
        }

        var d = rendered.Diagnostics;
        if (d is not null)
            Console.WriteLine(
                $"{d.RowCount} rows to {d.PageCount} pages in {d.TotalMs:F0} ms " +
                $"(filter {d.FilterMs:F0}, sort {d.SortMs:F0}, layout {d.LayoutMs:F0})");

        var errors = d?.ExpressionErrors ?? [];
        foreach (var e in errors)
            Console.WriteLine(e);                // "BP1101 Error [ComputeField] Total: ..."

        if (strict && errors.Any(e => e.IsError))
        {
            Console.Error.WriteLine("Refusing to write a file containing markers.");
            return 1;
        }

        BluePrintPdfRenderer.Export(rendered, @"out\Invoice.pdf");
        Console.WriteLine("written");
        return 0;
    }

    static System.Data.DataTable LoadInvoiceTable() => new();
}
```

---

**See also** — [Diagnostic Codes](Reference-14-Diagnostic-Codes) ·
[Expressions at Run Time](Render-09-Expressions-At-Runtime) ·
[Server-Side and Headless Rendering](Render-13-Server-Side-Rendering) ·
[Troubleshooting](Appendix-02-Troubleshooting)
