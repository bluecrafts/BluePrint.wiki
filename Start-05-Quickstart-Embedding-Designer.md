# Quickstart: Embedding the Designer

**What this chapter covers** — putting the report designer inside your own window, and what you have
to connect before it works.

In three steps: get it on screen, load a real template into it, then give it the one thing it cannot
do by itself — fetch rows.

---

## Before you start

The `lib` folder from the download, and a WPF project on .NET 10. The designer is Windows desktop
software; there is no other kind of host for it.

---

## Step 1 — on screen

### The project

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <Reference Include="BluePrint.Core">      <HintPath>lib\BluePrint.Core.dll</HintPath>      </Reference>
    <Reference Include="BluePrint.Expression"><HintPath>lib\BluePrint.Expression.dll</HintPath></Reference>
    <Reference Include="BluePrint.Render">    <HintPath>lib\BluePrint.Render.dll</HintPath>    </Reference>
    <Reference Include="BluePrint.Render.WPF"><HintPath>lib\BluePrint.Render.WPF.dll</HintPath></Reference>
    <Reference Include="BluePrint.UI">        <HintPath>lib\BluePrint.UI.dll</HintPath>        </Reference>
    <Reference Include="BluePrint.Designer">  <HintPath>lib\BluePrint.Designer.dll</HintPath>  </Reference>
  </ItemGroup>

</Project>
```

`BluePrint.Barcode` and `BluePrint.Barcode.Render` must sit beside the executable too, because a
report may contain a barcode.

### The window

```xml
<Window x:Class="Demo.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:bpd="clr-namespace:BluePrint.Designer.Controls;assembly=BluePrint.Designer"
        Title="Report Designer" Height="900" Width="1400">

    <bpd:BluePrintDesignerControl x:Name="Designer"
                                  Unit="Cm"
                                  ShowPropertyPanel="True"
                                  ShowPreview="False" />
</Window>
```

```csharp
using System.Windows;
using BluePrint.Render;

namespace Demo;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
        Designer.NewReport(ReportType.Canvas);
    }
}
```

Run it. You have a working designer: bands, elements, the property panel, the expression editor, and
the layout preview all work with nothing else connected.

New elements come from the toolbar down the left edge of the control — Pointer, Label, Field,
Computed Field, Image, Line, Shape and Barcode. Set `ShowChartTool` and `ShowSubBandTool` to `True`
on the control for the Chart and Sub Band buttons, or `ShowElementToolBar` to `False` if your window
has a toolbox of its own ([Control Properties](Designer-03-Control-Properties#the-element-toolbar)).

---

## Step 2 — a real template

Swap the last line for one of the samples:

```csharp
Designer.LoadReport(@"NorthwindBpt\nw-01-alphabetical-list-of-products.bpt");
```

Everything on the design surface is now editable, and **File ▸ Save** writes the template back.

Try `SampleReport\Basic\invoice.bpt` as well — it has a barcode, a subtotal, and a signature block, so it
exercises rather more of the surface than a plain list.

---

## Step 3 — the part that is yours to write

What the control cannot do on its own is **fetch rows**. It does not know where your data lives, and
it does not decide that for you. Until you supply the callback, **Data ▸ Retrieve** does nothing at
all — no error, no message.

```csharp
Designer.RetrieveReportFactory = async (doc, argValues) =>
{
    // your connection - the report's own queries (and its lookups) run on it
    await doc.RetrieveAsync(connection, argValues);
    return true;
};
```

`doc` is a `BluePrintDocument` for the report on the design surface — the same kind of object you
would print or export. The rows you put into it are what the preview shows. Rows from somewhere other than the report's
query go in with `doc.SetData(table)` instead.

Return `false` if you decided not to fetch anything — a cancelled dialog, for instance. The designer
treats that as "nothing came back", not as an error.

For a template with a query in it, the argument values the user was asked for arrive in `argValues`,
keyed by argument name.

### The other three you will notice quickly

| The user picks | Nothing happens until you set |
|---|---|
| **Design ▸ Data Source…** | `DataSourceDialogAction` |
| **File ▸ New** | `NewTabRequested` |
| **File ▸ Open…** | `OpenFileRequested` |

The last two are events rather than callbacks, and the control deliberately does not act on them:
whether a report opens in a tab, in a new window, or in place of this one is your application's
decision.

> **A menu item that does nothing, with no error, is almost always an unset callback.** That is the
> first thing to check.

---

## What you get without writing any of it

| Works immediately | Needs you |
|---|---|
| Placing and arranging elements, from the built-in element toolbar | Fetching rows |
| The property panel, including colours set by an expression | Choosing a data source |
| The expression editor and function picker | Connection profiles and database drivers |
| Grouping, sorting, and filtering settings | New, Open, and Close |
| Page setup, and the layout preview | — |
| Saving and loading templates | — |

---

## What to look at next

| You want to | Read |
|---|---|
| Decide whether embedding is the right choice at all | [When to Embed](Designer-01-When-To-Embed) |
| See every property on the control | [Control Properties](Designer-03-Control-Properties) |
| See every event and callback | [Events and Host Callbacks](Designer-04-Events-And-Callbacks) |
| Choose which menu items your users get | [Commands, Menus and Toolbars](Designer-05-Commands-Menus-And-Toolbars) |
| Replace one of the built-in dialogs with your own | [The Dialog Contract](Designer-06-The-Dialog-Contract) |
| Show a live preview beside the design surface | [Preview in Your Host](Designer-09-Preview-In-Your-Host) |

---

**See also** — [Core Concepts](Start-06-Core-Concepts) ·
[Hosting the Designer Control](Designer-02-Hosting-The-Control) ·
[Supplying Data to the Designer](Designer-07-Supplying-Data)
