# File Handling

**What this chapter covers** — opening and saving templates, tracking unsaved changes, working with
several documents at once, and holding templates somewhere other than a file.

---

## Opening and saving

| Call | Does |
|---|---|
| `Open()` | Shows a file dialog, then loads what the user picked |
| `LoadReport(path)` | Loads that file, no dialog |
| `LoadReportObject(report)` | Takes a report you already hold in memory |
| `Save()` | Saves to where it came from. Falls back to Save As for a report that has never been saved |
| `SaveAs(path)` | Saves to that path. Passing `null` shows a file dialog |
| `NewReport(type, dataSource)` | Starts a new report of that type |
| `ShowNewDialog()` | Asks first, through `NewReportDialogFactory`, then starts one |
| `Close()` | Raises `CloseRequested`. **It does not close anything itself** |

```csharp
Designer.LoadReport(@"reports\SalesSummary.bpt");
Designer.Save();
Designer.SaveAs(@"reports\SalesSummary v2.bpt");
```

---

## Unsaved changes

| Member | |
|---|---|
| `IsModified` | Whether there are unsaved changes |
| `IsModifiedChanged` | `Action<bool>`, raised when that flips |
| `CurrentFilePath` | Where it came from. Empty for a report never saved |
| `Title` | A display title that **already includes the marker** for unsaved changes |
| `FileSaved` | `Action<string>`, raised after a successful save, with the path |

```csharp
Designer.IsModifiedChanged += modified => SaveButton.IsEnabled = modified;
Designer.TitleChanged      += () => Title = $"Designer - {Designer.Title}";
Designer.FileSaved         += path => _recentFiles.Add(path);
```

Use `Title` rather than assembling the same string yourself, so the marker looks the same
everywhere.

### Asking before losing work

The control never asks. It reports state and leaves the decision to you, because whether to prompt,
auto-save, or keep a draft is your application's policy:

<!-- nocompile: an override that only makes sense inside your own Window subclass -->
```csharp
protected override void OnClosing(CancelEventArgs e)
{
    if (!Designer.IsModified) return;

    var answer = MessageBox.Show(this,
        "Save changes before closing?", "Report Designer",
        MessageBoxButton.YesNoCancel, MessageBoxImage.Question);

    switch (answer)
    {
        case MessageBoxResult.Yes:    Designer.Save(); break;
        case MessageBoxResult.Cancel: e.Cancel = true; break;
    }
}
```

Do the same in `CloseRequested`, and when a tab is closed.

---

## Several documents at once

One control per document. To open a second report, create a second control:

```csharp
private void OpenInNewTab(string path)
{
    var designer = new BluePrintDesignerControl();
    WireDesigner(designer);              // the same wiring as every other one
    designer.LoadReport(path);

    var tab = new TabItem { Content = designer };
    designer.TitleChanged += () => tab.Header = designer.Title;
    tab.Header = designer.Title;

    Tabs.Items.Add(tab);
    Tabs.SelectedItem = tab;
}
```

Two things to get right:

- **Wire every new control**, not only the first. A control created later with nothing attached
  edits reports but cannot fetch a row.
- **Menus act on the active control.** Find it from the selected tab rather than holding a
  field that was set once.

```csharp
private BluePrintDesignerControl? Active =>
    (Tabs.SelectedItem as TabItem)?.Content as BluePrintDesignerControl;
```

Reuse the tab that already has a file open rather than opening it twice — two editors on one file is
a way to lose work.

---

## Templates that are not files

Reports can live in a database, arrive over HTTP, or be embedded in your application. Load them
through the report model rather than through a path:

```csharp
var document = BluePrintDocument.Parse(json, baseDirectory: @"C:\ReportAssets");
Designer.LoadReportObject(document.Definition);
```

Saving back is the mirror image: serialise the report and write it wherever it belongs. Because the
control has no file path in this case, `Save()` would ask for one — so handle saving yourself and do
not offer the built-in Save command:

```csharp
using BluePrint.Core.Serialization;

private async Task SaveToDatabaseAsync()
{
    string json = BptSerializer.Serialize(Designer.Report!);
    await _repository.SaveAsync(_templateId, json);
}
```

`BptSerializer` also has `Deserialize`, and `Load` / `Save` for the file cases, so you can go either
way without involving the designer at all.

`baseDirectory` matters when the template refers to images by a relative path. Without it those
images cannot be found — the report still opens, but the pictures are missing.

---

## What is written to the file

Saving writes what the report is, not everything the model can hold. Settings left at their defaults
are left out, so a simple report stays a small, readable file. Two consequences:

- **A saved file is diff-friendly.** Two versions of a report differ only where they actually
  differ, which makes them reviewable in version control.
- **Do not expect every key to be present.** Code that reads a template must treat a missing key as
  "the default", not as an error. See [Report Template File
  Format](Reference-01-BPT-File-Format).

---

## A complete example

```csharp
using System.ComponentModel;
using System.Windows;
using System.Windows.Controls;
using BluePrint.Designer.Controls;
using BluePrint.Render;

namespace Demo;

public partial class MainWindow : Window
{
    private BluePrintDesignerControl? Active =>
        (Tabs.SelectedItem as TabItem)?.Content as BluePrintDesignerControl;

    private void New_Click (object s, RoutedEventArgs e) => OpenInNewTab(null);
    private void Save_Click(object s, RoutedEventArgs e) => Active?.Save();

    private void OpenInNewTab(string? path)
    {
        var designer = new BluePrintDesignerControl();
        WireDesigner(designer);

        if (path is null) designer.NewReport(ReportType.Canvas);
        else              designer.LoadReport(path);

        var tab = new TabItem { Content = designer, Header = designer.Title };

        designer.TitleChanged      += () => tab.Header = designer.Title;
        designer.CloseRequested    += () => CloseTab(tab);
        designer.OpenFileRequested += OpenInNewTab;

        Tabs.Items.Add(tab);
        Tabs.SelectedItem = tab;
    }

    private void CloseTab(TabItem tab)
    {
        if (tab.Content is BluePrintDesignerControl d && d.IsModified)
        {
            var answer = MessageBox.Show(this,
                $"Save changes to {d.Title}?", "Report Designer",
                MessageBoxButton.YesNoCancel, MessageBoxImage.Question);

            if (answer == MessageBoxResult.Cancel) return;
            if (answer == MessageBoxResult.Yes)    d.Save();
        }

        Tabs.Items.Remove(tab);
    }

    protected override void OnClosing(CancelEventArgs e)
    {
        foreach (TabItem tab in Tabs.Items)
            if (tab.Content is BluePrintDesignerControl d && d.IsModified)
            {
                var answer = MessageBox.Show(this,
                    "Some reports have unsaved changes. Close anyway?", "Report Designer",
                    MessageBoxButton.YesNo, MessageBoxImage.Warning);

                if (answer == MessageBoxResult.No) e.Cancel = true;
                return;
            }
    }
}
```

---

**See also** — [Events and Host Callbacks](Designer-04-Events-And-Callbacks) ·
[Report Template File Format](Reference-01-BPT-File-Format) ·
[Loading a Report](Render-02-Loading-A-Report)
