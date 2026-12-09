# Hosting the Designer Control

**What this chapter covers** — the smallest application that shows the designer, what to reference,
and how the control behaves in a window.

---

## The project

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <Reference Include="BluePrint.Core">        <HintPath>lib\BluePrint.Core.dll</HintPath>        </Reference>
    <Reference Include="BluePrint.Expression">  <HintPath>lib\BluePrint.Expression.dll</HintPath>  </Reference>
    <Reference Include="BluePrint.Render">      <HintPath>lib\BluePrint.Render.dll</HintPath>      </Reference>
    <Reference Include="BluePrint.Render.WPF">  <HintPath>lib\BluePrint.Render.WPF.dll</HintPath>  </Reference>
    <Reference Include="BluePrint.UI">          <HintPath>lib\BluePrint.UI.dll</HintPath>          </Reference>
    <Reference Include="BluePrint.Designer">    <HintPath>lib\BluePrint.Designer.dll</HintPath>    </Reference>
  </ItemGroup>

</Project>
```

`BluePrint.Barcode` and `BluePrint.Barcode.Render` must be beside the executable as well, because a
report may contain a barcode.

---

## The window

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

That runs. You can place elements, set properties, write expressions, and preview the layout. What
it cannot do yet is fetch rows or open a data source — those need the callbacks in [Events and Host
Callbacks](Designer-04-Events-And-Callbacks).

Elements are placed from the toolbar the control draws down its own left edge, so the window needs
no toolbar code to be usable. The Chart and Sub Band buttons are off until you set them on, and a
window with a toolbox of its own turns the built-in one off:

```xml
<!-- the built-in toolbar, with every button -->
<bpd:BluePrintDesignerControl x:Name="Designer" ShowChartTool="True" ShowSubBandTool="True" />

<!-- or no built-in toolbar: your own toolbox drives ActiveTool -->
<bpd:BluePrintDesignerControl x:Name="Designer" ShowElementToolBar="False" />
```

See [Control Properties](Designer-03-Control-Properties#the-element-toolbar) for what each one does.

---

## Sizing

The control fills whatever you give it, and it expects to be given a lot. It contains a design
surface, a property panel, and optionally a preview, all side by side.

- Put it in a `Grid` cell or as the content of a window, not inside a `StackPanel` or anything else
  that grows to fit its children.
- Give the window a sensible minimum. Below roughly 1000 by 700 the panels are cramped.
- Do not put it in a `ScrollViewer`. It scrolls its own surface, and nesting the two fights.

## Lifetime

The control holds the report currently being edited and its undo history. Keep one per document.

For an application with tabs, create one control per tab and keep it alive while the tab is open —
recreating it loses the undo history and the current selection. A designer that forgets what the
user just did every time they switch tabs feels broken even though nothing failed.

There is nothing to dispose. Let the window close and normal cleanup does the rest.

---

## Appearance

The control uses the same appearance system as the rest of BluePrint, which follows the light or
dark setting of the application hosting it.

Set the mode once at startup:

```csharp
using BluePrint.UI;

BpTheme.SetMode(BpThemeMode.System);     // Light, Dark, or System
```

> **The appearance setting affects the application interface only.** The report on the design
> surface and in the preview is unaffected — a report is black on white in dark mode exactly as it
> is in light mode, because what the designer shows has to match what comes out of the printer.

**The control does not save the setting anywhere.** That is your job — see [Extending the
Designer](Designer-10-Extending-The-Designer).

One thing to avoid: do not declare a font family or size as an application-wide style with no key.
That kind of style flows into everything, including the design surface, and makes what is on screen
differ from what is printed.

---

## A complete example

```csharp
// MainWindow.xaml.cs
using System.Windows;
using BluePrint.Render;
using BluePrint.UI;

namespace Demo;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();

        BpTheme.SetMode(BpThemeMode.System);

        Designer.Unit              = MeasureUnit.Cm;
        Designer.ShowPropertyPanel = true;
        Designer.AutoRefresh       = true;

        Designer.TitleChanged      += UpdateTitle;
        Designer.IsModifiedChanged += _ => UpdateTitle();

        Designer.NewReport(ReportType.Canvas);
        UpdateTitle();
    }

    private void UpdateTitle() =>
        Title = $"Report Designer - {Designer.Title}";
}
```

`Title` already includes a marker when there are unsaved changes, so the title bar tells the user
where they stand without any work on your part.

---

**See also** — [Control Properties](Designer-03-Control-Properties) ·
[Events and Host Callbacks](Designer-04-Events-And-Callbacks) ·
[File Handling](Designer-08-File-Handling)
