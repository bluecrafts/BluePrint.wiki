# The Dialog Contract

**What this chapter covers** — which dialogs come built in, which ones you have to provide, and how
to replace one with your own.

---

## One question decides everything

> **Does the dialog need to know about your application, or only about the report?**

| | **Report content** | **Your application** |
|---|---|---|
| It edits | Something saved in the template | Connections, credentials, files, preferences |
| Built in | ✅ Yes, and it works out of the box | ❌ No — you supply it |
| Can you replace it | ✅ Yes | It is yours already |
| Examples | Expression editor, field picker, chart editor, group columns, sort columns, subband editor, slot data, crosstab, report languages, zoom, scaling | Data source, connection profiles, driver library, new report, preferences |

The line is not a matter of taste. The designer **does not reference the database layer at all**, so
a dialog that needs a live connection could not live inside it even if we wanted it to.

---

## Dialogs that already work

Nothing to wire. Every one of these opens and does its job the moment you host the control:

| Dialog | Edits |
|---|---|
| Expression editor | An expression, with the function picker |
| Field picker | Which column an element reads |
| Chart editor | A chart's series, axes, and appearance |
| Subband editor | A subband and its child elements |
| Group columns | Which columns a group breaks on |
| Sort columns | The sort order |
| Slot data | The conditions that split rows into side-by-side slots |
| Crosstab definition | The rows, columns, and values of a crosstab |
| Report languages | The source language, the languages the report can be printed in, and the culture of each |
| Zoom · Preview zoom · Scaling | Those settings |

---

## Dialogs you supply

Listed in [Events and Host Callbacks](Designer-04-Events-And-Callbacks). In short: the data
source, lookup datasets, connection profiles, the driver library, what a new report starts from, the
values a query needs, and your preferences.

Until you set one, the matching menu item does nothing.

---

## Replacing a built-in dialog

Three places are consulted, most specific first:

```
1. the property on this control instance
2. DesignerDialogs.Default
3. the built-in dialog                    ← always there, never null
```

### For one control

```csharp
Designer.ExpressionDialogFactory =
    (expression, columns, types, dataSource, lookups) =>
    {
        var dlg = new MyExpressionEditor(expression, columns, types) { Owner = this };
        return dlg.ShowDialog() == true ? dlg.Expression : null;   // null = cancelled
    };
```

### For the whole application

```csharp
using BluePrint.Designer.Dialogs;

// once, at startup
DesignerDialogs.Default.ExpressionDialogFactory = MyDialogs.ShowExpressionEditor;
DesignerDialogs.Default.FieldPickerDialogFactory = MyDialogs.ShowFieldPicker;
```

Every control created afterwards uses them, and a control that sets its own property still wins.

### What can be replaced

| Slot on `DesignerDialogs.Default` |
|---|
| `ExpressionDialogFactory` · `FieldPickerDialogFactory` · `ChartEditorDialogFactory` · `SubBandEditorDialogFactory` |
| `CreateGroupDialogFactory` · `GroupByColumnsDialogFactory` · `SortColumnsDialogFactory` |
| `SlotDataDialogAction` · `CrosstabDialogAction` · `ColumnListDialogAction` · `ReportLanguagesDialogFactory` |
| `ZoomDialogFactory` · `PreviewZoomDialogFactory` · `ScalingDialogFactory` |

Every one is optional. Leaving it unset uses the built-in dialog.

---

## Two rules for replacements

### Return `null` for cancel

```csharp
return dlg.ShowDialog() == true ? dlg.Result : null;
```

`null` means the user changed nothing, and the designer leaves the report alone. Returning a value
on cancel silently applies an edit the user did not ask for — which looks like data loss and is very
hard to trace.

The actions that return `bool` follow the same idea: `true` means something changed, `false` means
nothing did.

### Pass child dialogs through, do not construct them

Some dialogs open others — the chart editor and the subband editor both open the expression editor.
If your replacement builds one directly, **the replacement the application registered is skipped**,
and the user gets two different expression editors depending on how they got there.

<!-- nocompile: contrasting pair - the two lines are alternatives, not sequential code -->
```csharp
// ❌ the application's own editor is bypassed
var dlg = new MyChartEditor(chart);

// ✅ hand the child editor in
var dlg = new MyChartEditor(chart, expressionEditor: Designer.ExpressionDialogFactory);
```

This is the one mistake in this chapter that produces a bug rather than an error.

---

## Deciding how far to go

| You want | Replace |
|---|---|
| A working designer | Nothing |
| Your own house style throughout | The ones your users open most: the expression editor and the field picker |
| Something specialised — your own formula language help, your own column browser | Just that one |

Replacing every dialog is rarely worth it. The built-in ones already follow the same appearance
settings as the rest of the control, so they do not look out of place.

---

## A complete example

```csharp
using System.Windows;
using BluePrint.Designer.Dialogs;
using BluePrint.Render;

namespace Demo;

public partial class App : Application
{
    protected override void OnStartup(StartupEventArgs e)
    {
        base.OnStartup(e);

        // our own expression editor, everywhere in this application
        DesignerDialogs.Default.ExpressionDialogFactory =
            (expression, columns, types, dataSource, lookups) =>
            {
                var dlg = new MyExpressionEditor(expression, columns, types)
                {
                    Owner = Current.MainWindow,
                };
                return dlg.ShowDialog() == true ? dlg.Expression : null;
            };

        // the built-in zoom dialog is fine - leave it alone
    }
}

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();

        // this one control gets a specialised field picker as well
        Designer.FieldPickerDialogFactory = report =>
        {
            var dlg = new MyColumnBrowser(report) { Owner = this };
            return dlg.ShowDialog() == true ? dlg.SelectedColumn : null;
        };

        Designer.NewReport(ReportType.Canvas);
    }
}
```

---

**See also** — [Events and Host Callbacks](Designer-04-Events-And-Callbacks) ·
[Extending the Designer](Designer-10-Extending-The-Designer)
