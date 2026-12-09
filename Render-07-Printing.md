# Printing

**What this chapter covers** — sending a report to a printer from code, choosing pages and copies,
overriding the paper, and the threading rules you have to follow.

**You need** — a reference to `BluePrint.Render.WPF`. Printing requires Windows.

---

## The simplest print

```csharp
using BluePrint.Render.WPF;

report.Print(printerName: null);
```

`printerName` of `null` means the default printer. Nothing is shown to the user — this is a quiet
print, which is what you want in a service or behind a toolbar button. The report prints the rows it
holds — from `RetrieveAsync`, `SetData` or `report.Data` (BluePrint is BluePrintDocument-centric).

> ⚠ **Receipts with a continuous page height, and label rolls printed one row per page, are not
> printed through a driver.** Every print call throws an `InvalidOperationException` for them. Turn
> them into ESC/POS, TSPL or ZPL and send that instead — see [Thermal and Label
> Printers](Render-15-Thermal-And-Label-Printers).

---

## Choosing pages and copies

```csharp
using BluePrint.Render.Printing;

report.Print(printerName, job: new BluePrintJobSettings
{
    Range   = BluePrintPageRange.Parse("1,3,7-9"),
    Copies  = 3,
    Collate = true,
    JobName = $"Invoice {invoiceNo}",
});
```

| Setting | Default | Meaning |
|---|---|---|
| `Range` | all pages | Which pages to print. See [Page Range Syntax](Reference-12-Page-Range-Syntax) |
| `Copies` | 1 | How many, up to 999 |
| `Collate` | on | Whole sets in order, rather than all the page ones then all the page twos |
| `CopyHandling` | automatic | Whether the printer makes the copies or BluePrint repeats the pages |
| `JobName` | report name | What appears in the print queue |
| `CurrentPage` | 1 | The page that `Current page` means, if the range asks for it |

`CopyHandling` is worth leaving alone. On automatic, the copy count is handed to the printer where
the driver supports it — which is much faster and lets the printer's own sorting hardware do the
work — and falls back to repeating the pages where it does not.

Settings are validated when you print, so an impossible combination fails immediately with a message
rather than producing surprising paper.

---

## Overriding the paper without changing the template

This one needs `BluePrintPrinter` directly, handing it the report and the rows the report holds:

```csharp
using BluePrint.Render.WPF.Printing;

var printer = new BluePrintPrinter();
printer.Print(report.Definition, printerName, report.DataProvider,
    outputScale: 0.85,
    pageOverride: new PageSettings
    {
        PaperSize   = PaperSize.A3,
        Orientation = PageOrientation.Landscape,
        Margins     = new PageMargins { Top = 1.5, Bottom = 1.5, Left = 1.5, Right = 1.5 },
    });
```

This changes the run, not the file. Use it for "print this one on A3" without maintaining a second
template.

Margins are in the **report's own unit** — centimetres unless the template says otherwise. They are
not printer hundredths of an inch.

---

## Printing something you already rendered

When your application has already laid the report out — because it is showing a preview, for
instance — do not render it twice:

```csharp
RenderedDocument rendered = report.Render()!;

BluePrintPrinter.PrintRendered(rendered, printerName, showDialog: false, job);
```

## Feeding your own printing pipeline

```csharp
using System.Windows.Documents;

DocumentPaginator paginator = BluePrintPrinter.BuildPaginator(rendered, job);
// hand it to your own writer
```

The page range and the copies are already applied. This one always makes copies by repeating pages,
because at that point there is no printer in the picture, so there is no way to know whether the
driver could do it.

It throws if the range selects no pages at all — better than sending an empty job to the queue.

---

## Choose the printer first, then print

> **This is the most important rule in this chapter.**

When a template leaves paper size or orientation as *Default*, the real values come from the
selected printer. Change the printer and the paper can change, the layout changes with it, and
**the number of pages changes**.

So the order must be:

```
1. the user picks a printer
2. the report is laid out for that printer
3. the user picks pages, knowing the real page count
4. print
```

Not:

```
1. lay out the report
2. show a dialog where the printer can still be changed     ← the page numbers now mean nothing
```

For that reason `Print` takes the printer name as an argument rather than asking. If your
application lets the user choose, ask first, then call `Print`.

`PrintRendered` does have a `showDialog` argument, and it opens the dialog **after** the report has
been laid out — by definition, since you are handing it something already rendered. It is fine when
the template names its paper explicitly. Avoid it when the template uses *Default*.

---

## Threading

Printing uses WPF, so it must run on a **single-threaded apartment** thread. In a desktop
application that is the UI thread and you get it for free. In a service or a console application you
have to make one:

```csharp
static void PrintOnStaThread(Action work)
{
    var thread = new Thread(() => work());
    thread.SetApartmentState(ApartmentState.STA);
    thread.Start();
    thread.Join();
}

PrintOnStaThread(() => report.Print(printerName));
```

Do not print from a thread-pool thread. Do not print from several threads at once.

---

## When the printer is not there

A printer named in configuration may have been removed, renamed, or be on a server that is down.
Decide up front what should happen, because the sensible answer differs:

| Situation | Reasonable choice |
|---|---|
| Interactive | Tell the user and let them pick another |
| Unattended batch | Fall back to the default printer, and log loudly |
| Nothing at all is installed | Layout falls back to A4 portrait, so an export still works |

---

## A complete example

```csharp
using System;
using System.IO;
using System.Threading;
using BluePrint.Render;
using BluePrint.Render.Printing;
using BluePrint.Render.WPF;

class Program
{
    [STAThread]
    static void Main()
    {
        var report = new BluePrintDocument();
        report.LoadBpt(File.ReadAllText(@"reports\Invoice.bpt"));
        report.SetData(LoadInvoiceTable());

        var job = new BluePrintJobSettings
        {
            Range   = BluePrintPageRange.All,
            Copies  = 2,
            Collate = true,
            JobName = "Invoice 10042",
        };

        report.Print(printerName: "HP LaserJet on FLOOR2", job: job);

        Console.WriteLine("sent to the printer");
    }

    static System.Data.DataTable LoadInvoiceTable() => /* your query */ new();
}
```

---

**See also** — [The Preview Control](Render-08-Preview-Control) ·
[Page Range Syntax](Reference-12-Page-Range-Syntax) ·
[Exporting](Render-06-Exporting)
