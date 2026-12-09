# Preview Inside Your Application

**What this chapter covers** — showing a preview beside the design surface, what keeping it up to
date costs, and when to host the preview yourself instead.

---

## The preview is already there

`BluePrintDesignerControl` contains a preview. You do not add a second control for it:

```csharp
Designer.ShowPreview       = true;
Designer.ShowPreviewOnLoad = true;
Designer.AutoRefresh       = true;
```

| Property | Meaning |
|---|---|
| `ShowPreview` | Whether the preview panel is visible |
| `Layout` | `DesignerAndPreview` · `Designer` · `Preview` — design surface and preview together, or either one alone |
| `ShowPreviewOnLoad` | Whether it opens by itself when a report is loaded |
| `AutoRefresh` | Whether it re-renders as the report is edited |
| `PreviewZoom` | Zoom inside the preview |
| `OutputScale` | Scales the report itself. Changing it re-lays the report out |
| `PreviewScrollMode` | One page at a time, or continuous scrolling |
| `PreviewMarginGuide` | Whether page margins are shown as guides |
| `PreviewWaitingTheme` | Appearance of the busy indicator |
| `ShowPreviewRenderTime` | Shows how long each render took |
| `IsRefreshing` | Whether a render is running now |

```csharp
Designer.RefreshPreview();               // re-render now
Designer.RefreshPreview(resetDocument: true);   // and go back to the first page
```

Pass `resetDocument: true` after something that changes the report wholesale — a new data source, a
different report loaded. Otherwise the preview tries to stay on the page the user was reading, which
is what you want after an ordinary edit.

---

## What auto refresh costs

Every edit re-renders the report. For a small one that is instant. For a hundred-page report it is
not, and the user feels it on every keystroke in the property panel.

| Report | Sensible setting |
|---|---|
| Small, few rows | `AutoRefresh = true` |
| Large, or a slow query | `AutoRefresh = false`, with a visible Refresh button |
| Unknown | Start it off. A user who wants it on will find the setting; a user whose designer stutters will just think it is slow |

Make it something the user can change, and remember their choice.

```csharp
Designer.AutoRefresh = settings.AutoRefreshPreview;
```

`IsRefreshing` is how you show that something is happening:

```csharp
Designer.DesignChanged += () => BusyText.Text = Designer.IsRefreshing ? "Rendering..." : "";
```

---

## Printing from the designer

The preview brings printing with it:

```csharp
Designer.Print();          // through the print dialog
Designer.QuickPrint();     // straight to the selected printer
Designer.PrinterSetup();   // page setup
Designer.ExportAs("pdf");  // also "excel", "html", "csv", "image"
```

```csharp
string? printer = Designer.PrinterName;
Designer.PrinterNameChanged += (s, e) => statusBar.Text = Designer.PrinterName ?? "Default printer";
```

The selected printer matters more than it looks. When a report leaves paper size or orientation as
*Default*, those come from the printer — so changing it re-lays the report out and **the page count
can change**. That is why the preview updates when the printer changes rather than waiting until
something is printed.

---

## Hosting the preview yourself

For a separate preview window, a print-preview dialog, or a viewer that has no design surface at
all, use the preview control directly rather than a hidden designer:

```xml
<bp:BluePrintPreviewControl x:Name="Preview"
                            ShowNavigationBar="True"
                            ShowPrintToolbar="True" />
```

```csharp
Preview.Report       = Designer.Report;
Preview.DataProvider = provider;
```

It is fully described in [The Preview Control](Render-08-Preview-Control).

| Use | |
|---|---|
| A preview next to the design surface | The designer's own — turn `ShowPreview` on |
| A separate preview window | The preview control |
| A viewer with no designer in it | The preview control, and do not reference the designer at all |

A viewer application that never edits reports should not carry the designer with it.

---

## Verifying before previewing

An expression that cannot be worked out shows a marker on the page rather than stopping the report.
`VerifyReport()` collects those problems and shows them in the designer's own panel:

```csharp
Designer.VerifyReport();
```

Worth calling after anything that could invalidate expressions — a changed data source, a renamed
column — so the user sees the problem next to what they just did, instead of discovering it in a
printout later.

Each entry shows its severity, a code such as `BP1002`, and a message. When nothing is found the
user sees a success message, `BP0000 — Verify passed: no issues found.` To build your own list
instead, call `ReportVerifier.Verify(report)` from `BluePrint.Render.Engine`: an empty result means
the report passed. The codes are listed in [Diagnostic Codes](Reference-14-Diagnostic-Codes).

---

## A complete example

```csharp
using System.Windows;
using BluePrint.Render;

namespace Demo;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();

        Designer.ShowPreview        = true;
        Designer.ShowPreviewOnLoad  = true;
        Designer.AutoRefresh        = false;      // large reports - refresh on demand
        Designer.PreviewMarginGuide = true;

        Designer.DesignChanged      += UpdateStatus;
        Designer.PrinterNameChanged += (s, e) => UpdateStatus();

        Designer.NewReport(ReportType.Canvas);
        UpdateStatus();
    }

    private void Refresh_Click(object s, RoutedEventArgs e) => Designer.RefreshPreview();
    private void Print_Click  (object s, RoutedEventArgs e) => Designer.Print();
    private void Pdf_Click    (object s, RoutedEventArgs e) => Designer.ExportAs("pdf");

    private void OnDataSourceChanged()
    {
        Designer.VerifyReport();
        Designer.RefreshPreview(resetDocument: true);
    }

    private void UpdateStatus()
    {
        PrinterText.Text = Designer.PrinterName ?? "Default printer";
        BusyText.Text    = Designer.IsRefreshing ? "Rendering..."
                         : Designer.IsRetrieving ? "Retrieving..."
                         : string.Empty;
    }
}
```

---

**See also** — [The Preview Control](Render-08-Preview-Control) ·
[Control Properties](Designer-03-Control-Properties) ·
[Printing](Render-07-Printing)
