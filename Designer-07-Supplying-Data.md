# Supplying Data to the Design Surface

**What this chapter covers** — connecting the designer to your own data so that the design surface
and the preview show real rows.

---

## Designing without any data at all

A report can be designed with nothing connected. The surface shows placeholders, and the preview
shows the structure. What the designer needs is not rows but **column names**, and those live in the
report itself:

<!-- nocompile: a single expression shown for reference, not a statement to copy -->
```csharp
report.DataSource.Columns   // name, type, length, decimals
```

So the first useful thing your data-source dialog can do is fill that list in. Everything else —
dragging fields onto the page, writing expressions, setting groups — works from it.

This matters more than it sounds. It means a user can lay out a report on a laptop with no access to
the production database, and it means your designer is useful before you have written any data
access at all.

---

## Fetching rows

The designer holds the report being edited as a `BluePrintDocument` — the same object you use to
print and export (`Designer.ReportDocument`). Fetching rows means **putting rows into that
document**, and you do it with the document's own calls:

```csharp
Designer.RetrieveReportFactory = async (doc, args) =>
{
    await doc.RetrieveAsync(_database.Connection, args);   // main query + every lookup + the argument values
    return true;
};
```

`RetrieveAsync` runs the report's own queries on your connection — it translates the portable SQL
functions and binds `@Name` for the database it finds, so do not run `report.DataSource.Sql` yourself.
Your application needs a reference to `BluePrint.DataSources` for this call; the designer itself does not.

| The factory | Means |
|---|---|
| returns `true` | Rows are in `doc`. The preview renders them |
| returns `false` | Cancelled, or you already told the user what went wrong. Nothing is rendered |
| throws | The designer shows `Retrieve failed` with the message |

Before calling you, the designer has already checked the query placeholders and asked for the
argument values (below). `doc` is a **fresh, empty document** for the same report: when you return
`true` it replaces `Designer.ReportDocument`; when you return `false` or throw, the rows of the
previous fetch stay on screen — so a user who cancels your own file or connection dialog loses
nothing.

Rows that do not come from the report's query — a file the user picked, a list your application
already holds — go in with `SetData`:

```csharp
Designer.RetrieveReportFactory = (doc, args) =>
{
    doc.SetData(new ReportDataSet { Primary = dataTable, ArgumentValues = args });
    return Task.FromResult(true);
};
```

A query that runs and finds nothing gives an empty report, and the report's own no-data handling
applies. Returning `false` gives placeholders, as if nothing had been fetched.

The `args` dictionary carries the values for the query's arguments — from
`RetrievalValuePromptFactory`, or straight from your own code.

## Starting a fetch

```csharp
Designer.Retrieve();                        // prompt for values if any are needed
Designer.Retrieve(fromDate, toDate);        // positional
Designer.Retrieve(new Dictionary<string, object?>
{
    ["From"] = new DateTime(2026, 1, 1),
    ["To"]   = new DateTime(2026, 12, 31),
});
```

The first asks the user through `RetrievalValuePromptFactory`. The other two do not, which is what
you want when your own application already knows the values.

**The arguments are the report's, not the main query's.** `report.DataSource.Arguments` is the one
list for the whole report; lookup queries use the same names and receive the same values. So:

- **Positional values** follow the order of that list — including arguments only a lookup query uses.
- **Before anything is fetched**, every query is checked. A placeholder that is not one of the
  report's arguments stops the Retrieve with an error naming the dataset and the placeholder — your
  factory is not called.
- **The values are checked too.** A value that cannot be turned into the argument's type (`"abc"`
  for a **Number**, say) stops the Retrieve with `Retrieval argument @Name cannot be converted to …`
  before your factory is called.
- **Expressions see the same values.** `RetrieveAsync` keeps the values in the document with the
  rows, so `@Name` in the report works in the preview and in every export. When you use `SetData`,
  pass them as `ArgumentValues` as in the example above.
- **Editing the arguments later does not break the preview.** If the user removes an argument or
  changes its type after a fetch, the rows stay; a value that no longer fits is dropped and `@Name`
  shows up in Expression Errors until the next Retrieve.

<!-- nocompile: a single expression shown for reference, not a statement to copy -->
```csharp
Designer.IsRetrieving      // bind this to a progress indicator
```

## Prompting for values

```csharp
Designer.RetrievalValuePromptFactory = arguments =>
{
    var dlg = new MyArgumentsDialog(arguments) { Owner = this };
    return dlg.ShowDialog() == true ? dlg.Values : null;   // null cancels the fetch
};
```

`arguments` tells you what the query needs — the name and the type of each. Build the dialog from
it rather than hard-coding a form, and it keeps working when somebody edits the query.

---

## Lookup datasets

A lookup dataset is a second query, keyed off the current row. There is **no separate callback**:
`doc.RetrieveAsync` runs every lookup query of the report together with the main one, with the same
argument values.

Lookups whose rows come from somewhere else go in by name, next to the main rows:

```csharp
Designer.RetrieveReportFactory = (doc, args) =>
{
    doc.SetData(new ReportDataSet
    {
        Primary        = orders,
        Lookups        = new Dictionary<string, DataTable> { ["Customers"] = customers },
        ArgumentValues = args,
    });
    return Task.FromResult(true);
};
```

`SetData` replaces only what you pass — a later `RetrieveAsync` on the same document keeps an imported
main table and fills in the lookups and arguments.

If your users manage the list themselves, supply the dialog too:

```csharp
Designer.LookupDatasetsDialogAction = report =>
{
    var dlg = new MyLookupDatasetsDialog(report) { Owner = this };
    return dlg.ShowDialog() == true;      // true = something changed
};
```

---

## Slots

Some forms need two streams of rows side by side — a payslip with earnings on the left and
deductions on the right, taken from the same query and shown on the same line. That is what **slots**
are for: each slot has a condition, and each element says which slot it reads from.

The designer has a built-in editor for it, opened with `OpenSlotData()`. Nothing to wire.

---

## Choosing and editing the data source

```csharp
Designer.DataSourceDialogAction = report =>
{
    var dlg = new MyDataSourceDialog(report) { Owner = this };
    if (dlg.ShowDialog() != true) return false;

    report.DataSource = dlg.Result;
    return true;                         // the designer refreshes on true
};
```

What your dialog does is up to you, but a useful one lets the user:

- write or pick a query
- **fill in the column list** — the single most important part
- declare the arguments the query needs
- test the connection before accepting

> ⚠ **Changing the columns can break the report.** Elements are bound to column names, so removing
> or renaming a column leaves elements pointing at nothing. Warn the user before letting them
> confirm, and after the change call `VerifyReport()` so any problems are visible immediately rather
> than at print time.

---

## Connections stay yours

The designer never opens a connection. Your callback hands one to `doc.RetrieveAsync` — the same
connection your application already uses, open or closed (a closed one is opened and closed again;
an open one is left open). Connection strings, profiles, credentials, pooling, retries — all of that is
outside the control by design.

If your application also manages connection profiles or database drivers, wire those two dialogs as
well and they appear on the designer's menus:

```csharp
Designer.DatabaseProfileDialogAction    = () => new MyProfilesDialog { Owner = this }.ShowDialog();
Designer.DataProviderLibraryDialogAction = () => new MyDriversDialog  { Owner = this }.ShowDialog();
```

---

## A complete example

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Threading.Tasks;
using System.Windows;
using BluePrint.Render;

namespace Demo;

public partial class MainWindow : Window
{
    private readonly MyDatabase _database = new();

    public MainWindow()
    {
        InitializeComponent();

        Designer.RetrieveReportFactory = async (doc, args) =>
        {
            try
            {
                await doc.RetrieveAsync(_database.Connection, args);   // main query + lookups + arguments
                return true;
            }
            catch (Exception ex)
            {
                MessageBox.Show(this, ex.Message, "Could not fetch data",
                                MessageBoxButton.OK, MessageBoxImage.Warning);
                return false;                 // placeholders rather than a broken surface
            }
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
            Designer.VerifyReport();          // show at once if the change broke anything
            return true;
        };

        Designer.NewReport(ReportType.Canvas);
    }

    private void Retrieve_Click(object sender, RoutedEventArgs e) => Designer.Retrieve();
}
```

---

**See also** — [Events and Host Callbacks](Designer-04-Events-And-Callbacks) ·
[Preview Inside Your Application](Designer-09-Preview-In-Your-Host) ·
[Supplying Data: Overview](Render-03-Supplying-Data-Overview)
