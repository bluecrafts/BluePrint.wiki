# What You Get and How to Reference It

**What this chapter covers** — the assemblies in the release, which of them your project actually
needs, and how to deploy them.

---

## The assemblies

| Assembly | Target | You need it when |
|---|---|---|
| **BluePrint.Core** | .NET 10 | Always — it holds the report model |
| **BluePrint.Expression** | .NET 10 | Always. Also the only assembly your own custom functions reference |
| **BluePrint.Render** | .NET 10 | Always — loading, layout, and all export formats |
| **BluePrint.Barcode** · **BluePrint.Barcode.Render** | .NET 10 | Always, if any report may contain a barcode |
| **BluePrint.Render.WPF** | .NET 10 for Windows | Printing, and the on-screen preview control |
| **BluePrint.DataSources** | .NET 10 | Running queries against a database |

`BluePrint.Render` also brings in **SkiaSharp** and **HarfBuzzSharp**, which it uses to measure and
draw text.

### Which set do I need?

| What you are building | Reference |
|---|---|
| A service that turns a template into a PDF | Core, Expression, Render, Barcode |
| The same, but reading from a database | add DataSources |
| A desktop application that prints | add Render.WPF |
| A desktop application with a preview on screen | add Render.WPF |

**Only `BluePrint.Render.WPF` requires Windows.** Everything else runs anywhere .NET 10 runs, so a
service that only exports files can run in a Linux container — see
[Server-Side and Headless Rendering](Render-13-Server-Side-Rendering).

---

## Adding them to a project

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net10.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
  </PropertyGroup>

  <ItemGroup>
    <Reference Include="BluePrint.Core">
      <HintPath>lib\BluePrint.Core.dll</HintPath>
    </Reference>
    <Reference Include="BluePrint.Expression">
      <HintPath>lib\BluePrint.Expression.dll</HintPath>
    </Reference>
    <Reference Include="BluePrint.Render">
      <HintPath>lib\BluePrint.Render.dll</HintPath>
    </Reference>
    <Reference Include="BluePrint.Render.WPF">
      <HintPath>lib\BluePrint.Render.WPF.dll</HintPath>
    </Reference>
  </ItemGroup>

</Project>
```

For a service with no user interface, drop `UseWPF`, target plain `net10.0`, and leave out
`BluePrint.Render.WPF`.

---

## No database driver is included

**BluePrint ships without any database driver.** You add the one your application needs as a NuGet
package and register it at startup. This is deliberate: it means you choose the driver version, and
you are never forced to ship a driver whose licence does not suit you.

[Connecting to a Database](Render-04-Connecting-To-A-Database) lists the package for each
supported system and shows the one line of startup code.

---

## Deployment

Copy the files. There is no installer, no registration step, and nothing written to the machine
outside your own folder.

```
YourApp\
  YourApp.exe
  BluePrint.Core.dll
  BluePrint.Expression.dll
  BluePrint.Render.dll
  BluePrint.Barcode.dll
  BluePrint.Barcode.Render.dll
  BluePrint.Render.WPF.dll          only if you print or show a preview
  BluePrint.DataSources.dll         only if you query a database
  SkiaSharp.dll  HarfBuzzSharp.dll  and their native files
  runtimes\...                      native files, laid out by platform
  assets\fonts\                     fonts you want reports to use everywhere
  reports\*.bpt                     your templates
```

Two folders are worth planning for up front:

- **`runtimes\`** holds the native parts of the drawing libraries. Publishing a self-contained or
  runtime-specific build lays these out for you.
- **`assets\fonts\`** is where you put fonts you want available on every machine, including servers
  that have almost no fonts installed. See [Fonts, Text and
  Culture](Render-11-Fonts-Text-And-Culture).

---

## The smallest thing that works

```csharp
using BluePrint.Render;

var report = BluePrintDocument.Load(@"reports\SalesSummary.bpt");
report.ExportToPdf(@"out\SalesSummary.pdf");
```

That produces a PDF with the report structure and no rows. The next chapters add data, other
formats, and printing.

---

**See also** — [Loading a Report](Render-02-Loading-A-Report) ·
[Supplying Data: Overview](Render-03-Supplying-Data-Overview)
