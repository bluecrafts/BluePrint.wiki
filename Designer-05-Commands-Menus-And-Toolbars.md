# Commands, Menus and Toolbars

**What this chapter covers** — driving the designer from menus and toolbars of your own, and keeping
their state correct as the user works.

---

## Two ways to do it

| | Call the methods | Use the command registry |
|---|---|---|
| Effort | Least | A little more |
| Enabled state | You work it out | Comes with the command |
| Checkmarks | You work them out | Comes with the command |
| Text and icon | Yours | Comes with the command, and stays consistent |
| Best for | A handful of buttons | A full menu bar |

Start with methods. Move to commands when you find yourself writing the third piece of code that
works out whether a button should be enabled.

---

## Calling the methods

Every action the designer can perform is a public method:

| Area | Methods |
|---|---|
| File | `Open()` · `LoadReport(path)` · `Save()` · `SaveAs(path)` · `Close()` · `ShowNewDialog()` · `NewReport(type, dataSource)` · `ImportSrd()` |
| Data | `Retrieve()` · `Retrieve(values)` · `OpenDataSource()` · `OpenLookupDatasets()` |
| Rows | `OpenSort()` · `OpenFilter()` · `CreateGroup()` · `DeleteGroup()` · `DeleteGroup(level)` · `OpenSlotData()` |
| Design | `OpenZoomDialog()` · `OpenOptions()` · `OpenChartEditor()` · `OpenCrosstab()` · `VerifyReport()` · `RebuildCanvas()` · `ApplyAlignmentGrid(...)` |
| Preview | `RefreshPreview(resetDocument)` · `OpenPreviewZoomDialog()` · `OpenScalingDialog()` |
| Output | `Print()` · `QuickPrint()` · `PrinterSetup()` · `ExportAs(format)` |
| Connections | `OpenDatabaseProfile()` · `OpenDataProviderLibrary()` |

```xml
<Menu>
  <MenuItem Header="_File">
    <MenuItem Header="_New"  Click="New_Click"  />
    <MenuItem Header="_Open" Click="Open_Click" />
    <MenuItem Header="_Save" Click="Save_Click" />
  </MenuItem>
</Menu>
```

```csharp
private void New_Click (object s, RoutedEventArgs e) => Designer.ShowNewDialog();
private void Open_Click(object s, RoutedEventArgs e) => Designer.Open();
private void Save_Click(object s, RoutedEventArgs e) => Designer.Save();
```

`ExportAs` takes the format as text: `"pdf"`, `"excel"`, `"html"`, `"csv"`, `"image"`.

---

## Using the command registry

`Designer.Commands` holds every action, addressed by name. Each one carries what a menu item needs:

| Member | What it gives you |
|---|---|
| `Id` | The name it is addressed by |
| `Header` | The text to show |
| `Description` | Longer text, for a tooltip or status bar |
| `IconKey` | Which icon it wants |
| `IsChecked` | Whether it should show a checkmark |
| `CanExecute` · `Execute` | It is a WPF command, so it binds like one |

```csharp
var save = Designer.Commands.Get("file.save");

var item = new MenuItem
{
    Header  = save.Header,
    ToolTip = save.Description,
    Command = save,
};
```

Because it is a WPF command, the menu item **enables and disables itself**. You do not write code
to work out whether saving is possible.

```csharp
if (Designer.Commands.TryGet(id, out var command))
    menu.Items.Add(BuildItem(command));
```

Use `TryGet` when building from a list of names, so a name you got wrong is visible rather than
throwing at start-up.

### Building a whole menu

```csharp
foreach (var (id, command) in Designer.Commands.All)
    Console.WriteLine($"{id,-28} {command.Header}");
```

Run that once and you have the list of everything available, which is the fastest way to decide what
your menu should contain.

### Keeping state correct

Commands raise the usual notification when their state changes, so bound menu items follow along on
their own. After doing something that changes a lot at once — loading a report, switching tabs — nudge
them all:

```csharp
Designer.Commands.RaiseAllCanExecuteChanged();
```

---

## Checkable items

Some commands are on-or-off rather than actions: showing the property panel, auto refresh, the
margin guide, the appearance mode. `IsChecked` tells you which way it currently is.

```csharp
var item = new MenuItem
{
    Header      = command.Header,
    Command     = command,
    IsCheckable = true,
    IsChecked   = command.IsChecked,
};

command.CanExecuteChanged += (s, e) => item.IsChecked = command.IsChecked;
```

> ⚠ **Update the checkmark on every related command, not only the one that was clicked.** For a
> group of mutually exclusive items — light, dark, and follow-the-system — clicking one must clear
> the mark on the other two. A checkmark stuck on the old choice reads as "it did not work" even
> though it did.

---

## An element toolbox of your own

The control has an element toolbar of its own down its left edge. If your window needs the toolbox
somewhere else — a ribbon, a floating panel — turn the built-in one off with
`ShowElementToolBar` set to `False` and build yours from `ElementToolCatalog`. It is the list the built-in
toolbar and BluePrint Studio are both made from, so your toolbox gets the same order, the same
labels and the same icons without copying any of them:

```csharp
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using BluePrint.Designer.Commands;
using BluePrint.UI.Controls;

var toolbox = new ToolBar();

foreach (var item in ElementToolCatalog.Items)
{
    if (item.IsSeparator) { toolbox.Items.Add(new Separator()); continue; }

    var command = Designer.Commands.Get(item.CommandId!);

    ButtonBase button = item.IsToggle ? new ToggleButton() : new Button();
    button.Command = command;
    button.ToolTip = item.Label;
    button.Content = BpIconGlyph.Create(px =>
        BpMultiSizeIcon.Load(ElementToolCatalog.IconAssembly, item.IconName, px));

    toolbox.Items.Add(button);
}
```

| Entry | What it gives you |
|---|---|
| `CommandId` | The tool's command — `null` marks a separator |
| `Label` | The text for the tooltip. Pointer's label is "Pointer", not the command's `Header` |
| `IconName` · `IconAssembly` | Where the icon lives. `BpIconGlyph` draws it in the text colour, so it follows light and dark mode |
| `IsToggle` | Pointer is a plain button; every other tool stays pressed while it is armed |

Two things the built-in toolbar does that yours has to do too:

- **Keep the pressed state right.** A toggle button does not follow `IsChecked` on its own — listen to
  `CanExecuteChanged` as in [Checkable items](#checkable-items). Ignore a click that would release
  the armed tool: only Pointer, Escape, or placing the element releases it.
- **Let Escape release the tool.** Clicking a button moves keyboard focus to it, so Escape no longer
  reaches the design surface. Handle it on your toolbox: set `Designer.ActiveTool` to
  `ElementToolCatalog.PointerCommandId`.

The catalog lists Chart and Sub Band as well; leave them out of your toolbox if your users should not
have them.

---

## Several documents at once

With tabs, each tab has its own control, and your menus have to act on **the active one**:

```csharp
private BluePrintDesignerControl? Active =>
    (Tabs.SelectedItem as TabItem)?.Content as BluePrintDesignerControl;

private void Save_Click(object s, RoutedEventArgs e) => Active?.Save();
```

When the tab changes, rebuild or rebind the menu — a command object belongs to one control, so a
menu built from one tab's commands will keep acting on that tab even after the user has switched
away.

---

## A complete example

```csharp
using System.Windows;
using System.Windows.Controls;
using BluePrint.Designer.Commands;
using BluePrint.Designer.Controls;

namespace Demo;

public partial class MainWindow : Window
{
    private static readonly string[] FileMenu =
    [
        "file.new", "file.open", "-", "file.save", "file.save-as", "-", "file.close",
    ];

    private void BuildFileMenu()
    {
        FileMenuItem.Items.Clear();

        foreach (var id in FileMenu)
        {
            if (id == "-")
            {
                FileMenuItem.Items.Add(new Separator());
                continue;
            }

            if (!Designer.Commands.TryGet(id, out IShellCommand command))
            {
                // a name we got wrong - make it visible rather than silently missing
                System.Diagnostics.Debug.WriteLine($"unknown command id: {id}");
                continue;
            }

            var item = new MenuItem
            {
                Header      = command.Header,
                ToolTip     = command.Description,
                Command     = command,
                IsCheckable = command.IsChecked,
                IsChecked   = command.IsChecked,
            };

            command.CanExecuteChanged += (s, e) => item.IsChecked = command.IsChecked;

            FileMenuItem.Items.Add(item);
        }
    }

    private void OnReportLoaded() => Designer.Commands.RaiseAllCanExecuteChanged();
}
```

---

**See also** — [Control Properties](Designer-03-Control-Properties) ·
[The Dialog Contract](Designer-06-The-Dialog-Contract)
