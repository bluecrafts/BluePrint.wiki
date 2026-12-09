# Expressions at Run Time

**What this chapter covers** — when the expressions in a report are evaluated, what happens when a
value is missing, and how a broken expression shows up so that you can act on it.

---

## Where expressions appear

A template can hold an expression in more than a dozen places. All of them are evaluated while the
report is being laid out, and all of them use the same language:

| Where | Evaluated |
|---|---|
| Computed elements | Once per row of the band they sit in |
| The row filter | Once per row, before anything is laid out |
| Visibility rules | Once per element, per row |
| Colour rules | Once per element, per row |
| Barcode contents · image sources | Once per row |
| Chart bindings | Once per point |
| Aggregates | Once the scope they cover is complete |

The order that matters to you: **rows arrive, then the filter runs, then sorting and grouping, then
layout**. A row removed by the filter is not counted by any aggregate, and it does not affect the
page count.

---

## Missing values

The rule is short: **if part of a calculation has no value, the result has no value**, and a result
with no value prints as a blank.

```
Quantity + 1       blank, when Quantity is empty
Upper(Region)      blank, when Region is empty
Left(Region, n)    blank when EITHER Region or n is empty
```

The exceptions are the functions whose job is to deal with missing values — `IsNull`, `Coalesce`,
`If`, `TextJoin`, the aggregates, and a few more. The complete rule, with the full list, is in
[Data Types and Missing Values](Reference-03-Data-Types-And-Null-Behavior).

Two consequences worth planning for:

- **A blank cell is not necessarily a bug.** It usually means a value was missing somewhere
  upstream. If you want a placeholder, write one: `Freight ?? 0`.
- **`Sum` over nothing is 0, but `Avg` over nothing is blank.** A total line and an average line
  behave differently on an empty group, and that is deliberate.

---

## Types

Values keep their type through a calculation, and money keeps its precision. The one thing to watch
is mixing an exact decimal with an approximate number, which gives an approximate result:

```
Freight * 0.07       exact, because 0.07 is written as an exact decimal
Freight * 0.07e0     approximate, because of the scientific form
```

If a total has to be right to the cent, keep every part of it exact.

---

## When an expression fails

A broken expression **does not stop the report**. The element that could not be worked out prints
a placeholder — the expression text in square brackets, like `[=Freight * ]` — and everything else
carries on.

This is on purpose. A hundred-page report should not be lost because one cell on page 60 had a typo,
and a visible placeholder is far easier to find than a silently blank cell.

Failures fall into three groups:

| Kind | Example | When it is noticed |
|---|---|---|
| **Written wrongly** | An unbalanced bracket, an unknown function | When the report is prepared |
| **Types do not fit** | Comparing text to a date | When the report is prepared |
| **Fails on some rows** | Dividing by a quantity that is zero on one row | On the row it happens |

The first two can be found before anything is printed. The third cannot — it depends on the data.

## Finding out what went wrong

Every problem is collected while the report is laid out, and comes back with the rendered report:

```csharp
var rendered = report.Render();

var errors = rendered?.Diagnostics?.ExpressionErrors ?? [];

foreach (var e in errors)
    logger.LogWarning("{Error}", e);          // ToString() gives a readable one-liner
```

Each entry tells you:

| | |
|---|---|
| `Scope` | Which kind of expression it was — a computed value, the filter, a colour rule, and so on |
| `ElementName` | The element it belongs to. Empty for report-wide expressions such as the filter |
| `Expression` | The text that failed |
| `Message` | What was wrong, always in English |
| `Severity` · `IsError` · `IsWarning` | Whether it must be fixed, or is only worth noting |
| `Code` | What kind of problem it is, such as `BP1101` — fixed for good, so safe to match on. See [Diagnostic Codes](Reference-14-Diagnostic-Codes) |

`ElementName` is what you need to take a user straight to the right place in an editor, or to write
a log line somebody can act on.

## Checking before you deliver the file

The single-call exports render and write in one step, which is what you want most of the time. When
you must not deliver a file containing placeholders, do it in two steps instead: render, inspect,
then write.

```csharp
var rendered = report.Render(measurer: measurer, ct: ct)
               ?? throw new InvalidOperationException("nothing to render");

var hardErrors = rendered.Diagnostics?.ExpressionErrors
                         .Where(e => e.IsError).ToList() ?? [];

if (hardErrors.Count > 0)
    throw new InvalidOperationException(
        $"{hardErrors.Count} expression error(s): {string.Join("; ", hardErrors)}");

BluePrintPdfRenderer.Export(rendered, path, options);
```

For an unattended job this is the difference between "the run failed, here is why" and "the customer
received an invoice with `[=Total]` printed on it".

Whether a warning should stop the job is your decision, and it usually differs between an interactive
preview and a nightly batch. Make it a setting rather than a rule buried in code.

---

## Adding your own functions

Expressions can call functions you write. See [Custom Functions](Render-10-Custom-Functions).

Register them before rendering:

```csharp
report.RegisterFunctions(myRegistry);
```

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
        var report   = BluePrintDocument.Load(@"reports\Invoice.bpt");
        report.SetData(LoadInvoiceTable());

        report.SetFilters("Freight > 0");

        var rendered = report.Render();
        if (rendered is null)
        {
            Console.Error.WriteLine("Nothing to render.");
            return 1;
        }

        var errors = rendered.Diagnostics?.ExpressionErrors ?? [];

        // each line starts with its code and severity: "BP4410 Warning [Chart] ..."
        foreach (var e in errors.Where(e => e.IsWarning))
            Console.WriteLine(e);

        var hard = errors.Where(e => e.IsError).ToList();
        if (hard.Count > 0)
        {
            foreach (var e in hard)
                Console.Error.WriteLine(e);

            Console.Error.WriteLine("Not writing the file - fix the template first.");
            return 1;
        }

        BluePrintPdfRenderer.Export(rendered, @"out\Invoice.pdf");
        Console.WriteLine($"written, {rendered.TotalPages} page(s)");
        return 0;
    }

    static System.Data.DataTable LoadInvoiceTable() => new();
}
```

---

**See also** — [Expression Language](Reference-02-Expression-Language) ·
[Data Types and Missing Values](Reference-03-Data-Types-And-Null-Behavior) ·
[Custom Functions](Render-10-Custom-Functions) ·
[Diagnostics and Error Handling](Render-14-Diagnostics-And-Errors)
