# Events and Host Callbacks

**What this chapter covers** — what the designer tells you about, and what you have to supply back to
it before everything works.

This is the chapter that decides whether your designer is usable. A control with nothing wired up
edits reports but cannot fetch a row or open a data source.

---

## Events — what the designer tells you

Every one of these is a plain delegate, not the usual sender-and-arguments pair.

| Event | Signature | Raised when |
|---|---|---|
| `DesignChanged` | `Action` | Anything about the report changed |
| `SelectionChanged` | `Action` | The selected elements changed — read `SelectedElements`. For a property panel of your own: see [Control Properties](Designer-03-Control-Properties#a-property-panel-of-your-own) |
| `TitleChanged` | `Action` | The display title changed |
| `IsModifiedChanged` | `Action<bool>` | The unsaved-changes state changed |
| `FileSaved` | `Action<string>` | A report was saved, with the path |
| `NewTabRequested` | `Action<ReportType, DataSourceDefinition>` | The user asked for a new report |
| `OpenFileRequested` | `Action<string>` | The user asked to open a file, with the path |
| `ImportSrdRequested` | `Action` | The user asked to import from another format |
| `CloseRequested` | `Action` | The user asked to close the report |
| `PrinterNameChanged` | `EventHandler` | The user picked a different printer |

```csharp
Designer.IsModifiedChanged += modified => SaveButton.IsEnabled = modified;
Designer.TitleChanged      += UpdateTitle;
Designer.FileSaved         += path => recentFiles.Add(path);
```

### The three that expect you to do the work

`NewTabRequested`, `OpenFileRequested`, and `CloseRequested` do **not** act on their own. The control
raises them and stops. That is deliberate: whether a new report opens in a tab, a window, or
replaces the current one is your application's decision, not the control's.

```csharp
Designer.NewTabRequested   += (type, ds) => OpenInNewTab(type, ds);
Designer.OpenFileRequested += path => OpenInNewTab(path);
Designer.CloseRequested    += () => CloseCurrentTab();
```

If nothing happens when a user picks New or Close, this is why.

---

## Callbacks you must supply

These have no built-in behaviour. Until you set them, the matching action does nothing.

| Callback | Type | Called to |
|---|---|---|
| `RetrieveReportFactory` | `Func<BluePrintDocument, IReadOnlyDictionary<string, object?>?, Task<bool>>?` | Put the rows into the report being designed — main query, lookups and argument values |
| `DataSourceDialogAction` | `Func<ReportDefinition, bool>?` | Let the user choose or edit the data source. Return true if something changed |
| `LookupDatasetsDialogAction` | `Func<ReportDefinition, bool>?` | Manage lookup datasets |
| `DatabaseProfileDialogAction` | `Action?` | Manage connection profiles |
| `DataProviderLibraryDialogAction` | `Action?` | Manage database drivers |
| `NewReportDialogFactory` | `Func<(ReportType, DataSourceDefinition)?>?` | Ask what a new report should be |
| `RetrievalValuePromptFactory` | `Func<IReadOnlyList<RetrievalArgument>, IReadOnlyDictionary<string, object?>?>?` | Ask the user for the values the query needs |
| `OptionsRequested` | `Action?` | Show your own preferences dialog |

**All of these involve your world** — real connections, real credentials, real files, or preferences
you store. The control cannot guess at any of them, and it does not reference the database layer at
all, so it could not do them even if it wanted to.

### The one that matters most

```csharp
Designer.RetrieveReportFactory = async (doc, args) =>
{
    await doc.RetrieveAsync(_database.Connection, args);   // main query + every lookup + the argument values
    return true;
};
```

`doc` is a fresh, empty document for the report being designed. Return `true` when the rows are in
— it becomes `Designer.ReportDocument` — and `false` when the user cancelled or you already reported
the problem; the previous rows then stay as they were. An exception is shown as `Retrieve failed`.
Rows that do not come from the report's query go in with `doc.SetData(...)` instead — see
[Supplying Data to the Design Surface](Designer-07-Supplying-Data).

`args` carries the values for the query's arguments, gathered by `RetrievalValuePromptFactory` or
passed straight to `Retrieve(...)` by your own code.

### Prompting for query values

```csharp
Designer.RetrievalValuePromptFactory = arguments =>
{
    var dlg = new MyArgumentsDialog(arguments) { Owner = this };
    return dlg.ShowDialog() == true ? dlg.Values : null;   // null = the user cancelled
};
```

Returning `null` cancels the fetch. Nothing else happens, which is the correct outcome.

### Choosing a data source

```csharp
Designer.DataSourceDialogAction = report =>
{
    var dlg = new MyDataSourceDialog(report) { Owner = this };
    if (dlg.ShowDialog() != true) return false;

    report.DataSource = dlg.Result;
    return true;                       // true = something changed, the designer refreshes
};
```

Return `false` when the user cancelled. Returning `true` when nothing changed only causes needless
work.

---

## Dialogs that already work

Everything that edits **report content** has a built-in dialog: the expression editor, the field
picker, group columns, sort columns, the chart editor, the subband editor, slot data, the crosstab
definition, zoom and scaling. You do not have to supply any of them, and they are all replaceable if
you want to.

See [The Dialog Contract](Designer-06-The-Dialog-Contract).

---

## A wiring checklist

For a designer your users will actually work in:

| | |
|---|---|
| ✅ | `RetrieveReportFactory` |
| ✅ | `RetrievalValuePromptFactory` if any report takes query arguments |
| ✅ | `DataSourceDialogAction` |
| ✅ | `NewTabRequested` · `OpenFileRequested` · `CloseRequested` |
| ✅ | `NewReportDialogFactory` |
| — | `LookupDatasetsDialogAction` if your users manage lookups |
| — | `DatabaseProfileDialogAction` · `DataProviderLibraryDialogAction` if your users manage connections |
| — | `OptionsRequested` if you have preferences to show |

---

## A complete example

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Threading.Tasks;
using System.Windows;
using BluePrint.Core.Models;
using BluePrint.Render;

namespace Demo;

public partial class MainWindow : Window
{
    private readonly MyDatabase _database = new();

    public MainWindow()
    {
        InitializeComponent();
        WireDesigner();
        Designer.NewReport(ReportType.Canvas);
    }

    private void WireDesigner()
    {
        // --- what the designer tells us -------------------------------------
        Designer.TitleChanged      += () => Title = $"Designer - {Designer.Title}";
        Designer.IsModifiedChanged += m  => SaveButton.IsEnabled = m;
        Designer.FileSaved         += p  => _recent.Add(p);

        Designer.NewTabRequested   += (type, ds) => OpenInNewTab(type, ds);
        Designer.OpenFileRequested += path => OpenInNewTab(path);
        Designer.CloseRequested    += CloseCurrentTab;

        // --- what we must supply --------------------------------------------
        Designer.RetrieveReportFactory = async (doc, args) =>
        {
            await doc.RetrieveAsync(_database.Connection, args);
            return true;
        };

        Designer.RetrievalValuePromptFactory = arguments =>
        {
            var dlg = new MyArgumentsDialog(arguments) { Owner = this };
            return dlg.ShowDialog() == true ? dlg.Values : null;
        };

        Designer.DataSourceDialogAction = report =>
        {
            var dlg = new MyDataSourceDialog(report) { Owner = this };
            if (dlg.ShowDialog() != true) return false;
            report.DataSource = dlg.Result;
            return true;
        };

        Designer.NewReportDialogFactory = () =>
        {
            var dlg = new MyNewReportDialog { Owner = this };
            return dlg.ShowDialog() == true
                 ? (dlg.ReportType, dlg.DataSource)
                 : null;
        };

        Designer.OptionsRequested = () => new MyOptionsDialog { Owner = this }.ShowDialog();
    }
}
```

---

**See also** — [The Dialog Contract](Designer-06-The-Dialog-Contract) ·
[Supplying Data to the Design Surface](Designer-07-Supplying-Data) ·
[File Handling](Designer-08-File-Handling)
