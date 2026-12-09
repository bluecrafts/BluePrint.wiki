# Control Properties

**What this chapter covers** — the settings you can read and write on `BluePrintDesignerControl`.

Everything here is a dependency property unless the table says otherwise, so it can be bound as well
as assigned.

---

## The report being edited

| Property | Type | Meaning |
|---|---|---|
| `Report` | `ReportDefinition?` | The report on the surface. Setting it replaces what is being edited |
| `CurrentFilePath` | `string?` | Where it came from. Read-only. Empty for a report that has never been saved |
| `IsModified` | `bool` | Whether there are unsaved changes |
| `Title` | `string` | A display title, already including a marker for unsaved changes. Read-only |

`Title` is meant for your window caption or tab header. Use it rather than building the same string
yourself, so the marker for unsaved changes is consistent.

## The design surface

| Property | Type | Default | Meaning |
|---|---|---|---|
| `Unit` | `MeasureUnit` | `Cm` | The unit shown in the rulers and the property panel: `Cm`, `Inch`, or `Pixel` |
| `Zoom` | `double` | 1.0 | How large the surface is drawn |
| `ShowPropertyPanel` | `bool` | on | Whether the property panel is visible |
| `ShowElementList` | `bool` | **off** | Whether the element list is visible |
| `ShowElementToolBar` | `bool` | on | Whether the element toolbar down the left edge is visible |
| `ShowChartTool` | `bool` | **off** | Whether the toolbar has a Chart button |
| `ShowSubBandTool` | `bool` | **off** | Whether the toolbar has a Sub Band button |
| `ActiveTool` | `string` | arrow | Which toolbox tool is armed |

Changing `Unit` converts what is displayed. It does not change the report — the same report in
centimetres and in inches is the same report.

The property panel and the element list share the right-hand column and are independent: either can
be on without the other, and the column disappears only when both are off. The element list is off
by default, so a host written before it existed looks exactly as it did.

## The element toolbar

The control places new elements from a vertical toolbar down its left edge — the same buttons and
icons as the toolbox in BluePrint Studio. Out of the box it shows **Pointer, Label, Field, Computed
Field, Image, Line, Shape and Barcode**. Chart and Sub Band are hidden until you turn them on, so a
host offers them only when its users need them:

```xml
<bp:BluePrintDesignerControl x:Name="Designer"
                              ShowChartTool="True"
                              ShowSubBandTool="True" />
```

Hiding a button removes only the button. The command behind it stays in `Designer.Commands`, so a
menu of your own can still place a chart. If the hidden tool happens to be armed, the control drops
back to Pointer.

Pick a tool, click on a band, and the element is placed; the tool then releases. Pressing **Pointer**,
or Escape, leaves a tool without placing anything.

A host with a toolbox of its own sets `ShowElementToolBar` to `False` and drives the control through
`ActiveTool`: set it to the element the user picked, and the next click on the surface places one.
[Commands, Menus and Toolbars](Designer-05-Commands-Menus-And-Toolbars#an-element-toolbox-of-your-own)
shows how to build that toolbox from the same list the built-in one uses.

## A property panel of your own

The built-in property panel shows every property of every element. A host that wants fewer fields,
its own layout, or words its users know sets `ShowPropertyPanel` to `False` and builds its own panel
from four members:

| Member | Type | What it is for |
|---|---|---|
| `SelectionChanged` | `event Action` | The selection changed: a click on an element or on empty space, Undo or Redo, or another report was loaded |
| `SelectedElements` | `IReadOnlyList<ElementDefinition>` | What is selected now. The first one is the primary element. Empty means nothing is selected, so show the report's own settings |
| `ApplyElementChange(elements, change)` | method | Changes elements the way the built-in panel does |
| `ApplyReportChange(change)` | method | Changes report-level settings — page margins, the label size, the layout unit |

```xml
<bp:BluePrintDesignerControl x:Name="Designer" ShowPropertyPanel="False" />
```

```csharp
using System.Globalization;
using System.Windows;

// Call once, after InitializeComponent().
private void HookUpPropertyPanel()
{
    Designer.SelectionChanged += ShowSelection;
    Designer.DesignChanged    += ShowSelection;   // keeps the panel right after a drag, an undo or a dialog
}

private void ShowSelection()
{
    var selected = Designer.SelectedElements;
    if (selected.Count == 0) { ShowReportSettings(); return; }

    ElementTextBox.Text = selected[0].Text ?? "";
    // ... the other fields of selected[0]
}

private void ShowReportSettings()
{
    var width = Designer.Report?.Report.LabelLayout?.LabelWidth;
    LabelWidthBox.Text = width?.ToString(CultureInfo.InvariantCulture) ?? "";
    // ... the other report-level fields
}

private void ElementTextBox_LostFocus(object sender, RoutedEventArgs e)
{
    var text = ElementTextBox.Text;
    Designer.ApplyElementChange(Designer.SelectedElements, el => el.Text = text);
}

private void LabelWidthBox_LostFocus(object sender, RoutedEventArgs e)
{
    var width = double.Parse(LabelWidthBox.Text, CultureInfo.InvariantCulture);
    Designer.ApplyReportChange(r => r.Report.LabelLayout!.LabelWidth = width);
}
```

**Always change the report through these two methods**, never by setting a property on the
`ElementDefinition` yourself. They do what the built-in panel does after every edit: record an Undo
step, keep the stored values right for every unit (set a size directly and it can turn into 0 the
next time the unit changes), redraw the surface, mark the report as changed and raise
`DesignChanged`, so `AutoRefresh` follows. A change that leaves every value as it was does nothing
at all — no empty Undo step, no redraw.

Three more things to know:

- **Values are in the report's unit** (`Unit`) — a width of 5 is 5 cm in a report laid out in
  centimetres. Changing `LayoutUnit` inside `ApplyReportChange` converts the whole report to the new
  unit, as the built-in panel does.
- **Read `SelectedElements` again on every `SelectionChanged`.** Undo and Redo rebuild the elements
  as new objects, so a reference kept from before no longer belongs to the report.
  `ApplyElementChange` throws `ArgumentException` when it is given one.
- **Report-level changes cannot be undone** — Undo covers the bands and the elements, exactly as it
  does for the built-in panel.

`ApplyElementChange` does not raise `SelectionChanged`: the selection stays the same, only its
values changed.

## The preview

| Property | Type | Default | Meaning |
|---|---|---|---|
| `ShowPreview` | `bool` | off | Whether the preview panel is visible |
| `Layout` | `DesignerLayout` | `DesignerAndPreview` | What fills the control: `DesignerAndPreview`, `Designer`, or `Preview` |
| `ShowPreviewOnLoad` | `bool` | | Whether it opens automatically when a report is loaded |
| `AutoRefresh` | `bool` | | Whether the preview refreshes as the report is edited |
| `PreviewZoom` | `double` | 1.0 | Zoom in the preview |
| `OutputScale` | `double` | 1.0 | Scales the report itself. Changing it re-lays the report out |
| `PreviewScrollMode` | `PreviewMode` | | One page at a time, or continuous scrolling |
| `PreviewMarginGuide` | `bool` | | Whether page margins are shown as guides |
| `PreviewWaitingTheme` | `WaitingIndicatorTheme` | | Appearance of the busy indicator |
| `ShowPreviewRenderTime` | `bool` | off | Shows how long each render took. Useful while developing |

`Layout` and `ShowPreview` describe the same state from two sides. Setting `Layout` to `Designer`
is the same as turning `ShowPreview` off; `Preview` shows the preview alone, with no design surface.
Turning `ShowPreview` back on returns to whichever of the other two layouts was last in use. With
the preview hidden the design surface is always shown — there is no layout that shows neither.

`PreviewZoom` and `OutputScale` are easy to confuse. Zoom is a magnifying glass and changes nothing.
Output scale changes how large the content is drawn on the paper, so the layout is redone and the
page count can change.

`AutoRefresh` is a genuine trade-off. On, the preview always matches; every edit costs a render. Off,
the user presses refresh. For big reports, off with a visible refresh button is usually kinder.

## Status

| Property | Type | Meaning |
|---|---|---|
| `IsRetrieving` | `bool` | A data fetch is running |
| `IsRefreshing` | `bool` | The preview is being re-rendered |
| `PrinterName` | `string?` | The selected printer. Read-only here; the control raises `PrinterNameChanged` when the user changes it |

Bind `IsRetrieving` and `IsRefreshing` to your own status bar or to the enabled state of a button.
They are the only reliable way to know the control is busy.

## Groups

| Member | Meaning |
|---|---|
| `HasGroups` | Whether the report has any groups |
| `IsGroupSelected` | Whether the current selection is a group band |
| `GetGroupLevels()` | The group levels that exist, outermost first |

Use these to enable or disable your own group menu items rather than letting the user press
something that cannot work.

## Commands

| Member | Meaning |
|---|---|
| `Commands` | The command registry — every action the designer can perform, addressed by name |

See [Commands, Menus and Toolbars](Designer-05-Commands-Menus-And-Toolbars).

---

## Reading the report itself

`Report` is the live report, not a copy. You can read anything from it — the name, the data source,
the arguments the query expects, the bands and their elements:

```csharp
var report = Designer.Report;
if (report is not null)
{
    Console.WriteLine(report.Metadata.Name);

    foreach (var arg in report.DataSource?.Arguments ?? [])
        Console.WriteLine($"{arg.Name} : {arg.ArgType}");
}
```

> ⚠ **Changing it directly does not tell the designer anything.** The surface will not redraw, the
> undo history will not know, and the modified marker will not appear. If you must, call
> `RebuildCanvas()` afterwards — but prefer going through the control's own methods, which keep all
> of that consistent.

---

## A complete example

```csharp
using System.Windows;
using BluePrint.Core.Models;
using BluePrint.Render;

namespace Demo;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();

        Designer.Unit               = MeasureUnit.Cm;
        Designer.Zoom               = 1.0;
        Designer.ShowPropertyPanel  = true;
        Designer.ShowElementList    = false;     // on for template-heavy editing
        Designer.ShowChartTool      = true;      // Chart and Sub Band are hidden by default
        Designer.ShowSubBandTool    = true;

        Designer.ShowPreview        = true;
        Designer.ShowPreviewOnLoad  = true;
        Designer.AutoRefresh        = false;      // big reports - refresh on demand
        Designer.PreviewMarginGuide = true;

        Designer.NewReport(ReportType.Canvas);

        // keep our own status bar in step
        Designer.IsModifiedChanged += _ => UpdateStatus();
        Designer.DesignChanged     += UpdateStatus;

        UpdateStatus();
    }

    private void UpdateStatus()
    {
        Title            = $"Report Designer - {Designer.Title}";
        SaveButton.IsEnabled = Designer.IsModified;
        GroupMenu.IsEnabled  = Designer.HasGroups;
        BusyText.Text        = Designer.IsRetrieving ? "Retrieving..."
                             : Designer.IsRefreshing ? "Rendering..."
                             : string.Empty;
    }
}
```

---

**See also** — [Events and Host Callbacks](Designer-04-Events-And-Callbacks) ·
[Preview Inside Your Application](Designer-09-Preview-In-Your-Host)
