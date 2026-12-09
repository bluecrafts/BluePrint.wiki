# The Preview Control

**What this chapter covers** — putting a report preview on screen in your own WPF application, the
two ways the control can be used, and the settings that matter.

**You need** — a reference to `BluePrint.Render.WPF`.

---

## Two ways to use it

| | **Smart mode** | **Document mode** |
|---|---|---|
| You set | `ReportDocument` (or `Report` and `DataProvider`) | `Document` |
| Who renders | The control | You do |
| Best for | A viewer window, a print preview, most applications | When you already hold a rendered report, or you need control over exactly when rendering happens |

`IsSmartControlMode` tells you which one you are in — it is true when `Report` has been set (`ReportDocument` sets it).

### Smart mode

```xml
<Window xmlns:bp="clr-namespace:BluePrint.Render.WPF.Controls;assembly=BluePrint.Render.WPF">
    <bp:BluePrintPreviewControl x:Name="Preview"
                                ShowNavigationBar="True"
                                ShowStatusBar="True"
                                ShowPrintToolbar="True" />
</Window>
```

```csharp
var report = new BluePrintDocument();
report.LoadBpt(File.ReadAllText(@"reports\SalesSummary.bpt"));
report.SetData(table);                  // or: await report.RetrieveAsync(connection, args)

Preview.ReportDocument = report;        // the report and the rows it holds, in one step
```

Setting it starts a render. After a new retrieve, new rows or a new filter, call `Preview.Refresh()` —
every render reads the report and its rows from `ReportDocument` again, so the preview shows what
the report holds now. Setting `Preview.ReportDocument = report` again does the same; setting the
same report twice is not skipped.

Setting `Report` or `DataProvider` yourself afterwards takes over from the report:
`ReportDocument` becomes `null`, and later renders use the values you set.

### Document mode

```csharp
RenderedDocument rendered = report.Render()!;
Preview.Document = rendered;
```

Nothing happens until you say so. Use this when you want to render on a background thread of your
own, or reuse one rendered report for both the preview and printing.

---

## What the user sees

| Property | Default | Shows |
|---|---|---|
| `ShowNavigationBar` | on | First, previous, next, last, and the page number |
| `ShowStatusBar` | on | Page count and status |
| `ShowPrintToolbar` | | Print, printer selection, and page setup |
| `ShowMarginLines` | | The page margins, as guides |
| `ShowCoordinate` | | The cursor position on the page |
| `ShowRenderTime` | | How long the report took, as `mm:ss:ms` - after a retrieve it shows two numbers, `retrieve \| render`. Useful while developing |
| `IsPanelOpen` | | The side panel |

## Position, zoom, and scale

| Property | Meaning |
|---|---|
| `Zoom` | How large the page appears. Changing it does not re-render |
| `OutputScale` | Scales the report itself. Changing it **does** re-render |
| `PreviewMode` | One page at a time, or continuous scrolling |
| `CurrentPage` · `TotalPages` | Where you are, and how many pages there are |
| `TotalVPages` · `TotalHPages` · `HasHPages` | For wide reports split across the page horizontally |

`Zoom` and `OutputScale` are easy to confuse. Zoom is a magnifying glass: it changes nothing about
the report. Output scale changes how big the content is drawn on the paper, so the layout is
redone and the page count can change.

The `ZoomChanged` event fires whenever zoom changes, including when the user holds Ctrl and turns
the mouse wheel, so your own zoom box can stay in step.

## The busy indicator

Rendering happens off the UI thread, so the window stays responsive. While it runs:

| Property | Default | Meaning |
|---|---|---|
| `IsBusy` | read-only | Whether a render is running |
| `ShowWaitingIndicator` | on | Show the indicator at all |
| `BusyMessage` | | The text shown |
| `BusyShowDelay` | | Wait this long before showing it, so quick renders do not flash |
| `WaitingIndicatorTheme` | | Its appearance |

`BusyShowDelay` is what stops a fast report from flashing a spinner for 80 ms, which reads as a
glitch rather than as progress.

For your own long operations, borrow the same indicator:

```csharp
using (Preview.BeginBusy("Loading data..."))
{
    var table = await LoadAsync();
    report.SetData(table);
    Preview.ReportDocument = report;
}
```

---

## Page setup and printing from the control

```csharp
Preview.SetPaper(PaperSize.A4);
Preview.SetOrientation(PageOrientation.Landscape);
Preview.SetMargin(top: 1.5, bottom: 1.5, left: 2.0, right: 1.5);
Preview.ResetPageSetup();

Preview.Print();
Preview.Print("HP LaserJet on FLOOR2");
Preview.Print(BluePrintPageRange.Parse("1,3,7-9"), copies: 2);
Preview.Print(job, printerName, showDialog: false);
```

For a receipt with a continuous height, or a label roll printed one row per page, the **Page Setup**
button greys out paper size and orientation — they are part of the design — and leaves only the
margins. The calls above still work from code, but a continuous page ignores the orientation, and a
label roll ignores the paper size. See [Thermal and Label Printers](Render-15-Thermal-And-Label-Printers).

Setting the printer matters more than it looks:

```csharp
Preview.PrinterName = "HP LaserJet on FLOOR2";
```

When the template leaves paper size or orientation as *Default*, they are taken from the selected
printer — so changing the printer **re-renders the preview** so that what is on screen matches the
paper that will come out. That is deliberate. Use `SetPrinterName` instead when you want the
`PrinterNameChanged` event raised as well.

## Forcing a re-render

```csharp
Preview.Refresh();
```

Needed only when something outside the control changed and the control could not know — for
example after `report.RetrieveAsync(...)`, `report.SetData(...)` or `report.SetFilters(...)` on the
report shown through `ReportDocument`. The report does not tell the control when its rows change.

## Reporting expression problems

```csharp
Preview.ShowVerifyResults(issues);

Preview.ExpressionErrorActivated += (s, err) =>
{
    // the user double-clicked a problem - take them to the element it belongs to
    SelectElement(err.ElementName);
};
```

---

## Appearance

The control follows the light or dark appearance of the application that hosts it.

> **This affects the application interface only. The rendered page is unaffected** — a report is
> black text on white paper in dark mode exactly as it is in light mode, because what you see has
> to match what comes out of the printer.

Your application's own styles and the control's styles are kept apart, so neither leaks into the
other. There is one thing to avoid: do not set a font family or size as an unnamed application-wide
style. That kind of style flows into everything, including the preview, and makes the report on
screen differ from the report on paper.

### Your own toolbar icons

The buttons on the preview's toolbar come with icons. To give some of them icons of your own, set
`IconResolver`. It is asked for each button, with that button's key from `PreviewIconKeys` and the
size in pixels the screen needs — 16 at first, then again at the size that fits the screen's DPI.
Return an image to replace the icon, or `null` to keep the built-in one:

```csharp
using BluePrint.Render.WPF.Controls;
using BluePrint.UI.Controls;

Preview.IconResolver = (key, px) => key == PreviewIconKeys.PageSetup
    ? BpMultiSizeIcon.Load("MyApp", "page-setup", px)   // MyApp/Resources/Icons/{16,20,24,32}/page-setup.png
    : null;                                              // every other button keeps its own icon
```

| Key | Button |
|---|---|
| `PanelToggle` | The page thumbnail panel |
| `PageFirst` · `PagePrev` · `PageNext` · `PageLast` | Page navigation |
| `PageSetup` · `Printer` · `Print` | Page setup, printer selection, print |
| `Export` · `ExportPdf` · `ExportImage` · `ExportHtml` · `ExportExcel` · `ExportCsv` | The export button and its menu |
| `Zoom` | The zoom indicator in the status bar |

Compare against the `PreviewIconKeys` constants rather than writing the text yourself. Their values
are fixed between releases, so a resolver written today keeps working after an update. The control
uses the image you return as a shape and fills it with its own text colour, so a single-colour icon
follows light and dark mode like the built-in ones. A multi-colour image comes out as a single-colour
silhouette.

---

## A complete example

```csharp
// MainWindow.xaml
// <Window x:Class="Demo.MainWindow"
//         xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
//         xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
//         xmlns:bp="clr-namespace:BluePrint.Render.WPF.Controls;assembly=BluePrint.Render.WPF"
//         Title="Report Viewer" Height="900" Width="1200">
//     <bp:BluePrintPreviewControl x:Name="Preview"
//                                 ShowNavigationBar="True"
//                                 ShowStatusBar="True"
//                                 ShowPrintToolbar="True" />
// </Window>

using System.IO;
using System.Windows;
using BluePrint.Render;

namespace Demo;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
        Loaded += OnLoaded;
    }

    private async void OnLoaded(object sender, RoutedEventArgs e)
    {
        var report = new BluePrintDocument();
        report.LoadBpt(File.ReadAllText(@"reports\SalesSummary.bpt"));

        using (Preview.BeginBusy("Loading data..."))
        {
            report.SetData(await LoadSalesAsync());

            Preview.PrinterName    = null;                     // default printer
            Preview.ReportDocument = report;
        }

        Preview.ZoomChanged += (s, _) => Title = $"Report Viewer - {Preview.Zoom:P0}";
    }

    private static Task<System.Data.DataTable> LoadSalesAsync() =>
        Task.FromResult(new System.Data.DataTable());
}
```

---

**See also** — [Printing](Render-07-Printing) ·
[Layout Behavior You Can Rely On](Render-12-Layout-Behavior)
