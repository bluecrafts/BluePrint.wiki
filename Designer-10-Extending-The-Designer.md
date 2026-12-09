# Extending the Designer

**What this chapter covers** — adding functions of your own, offering an appearance setting, and
keeping your styles and the control's styles from interfering with each other.

---

## Your own functions in the expression editor

Functions you write appear in the function picker alongside the built-in ones, so users find them
while looking for something rather than having to know the name in advance.

Write them exactly as described in [Custom
Functions](Render-10-Custom-Functions) — one interface, referencing one assembly —
then register them for the whole application at startup:

```csharp
using BluePrint.Expression.Functions;

ExternalFunctions.Default = new ExternalFunctionRegistry()
    .Register(new CustomerGradeFunction())
    .Register(new CheckDigitFunction());
```

Do this **before the first designer is created**. A function registered afterwards is not offered by
an editor that is already open.

Give each function a name a user would guess, and keep the argument count small. A function in a
picker is discovered by reading, not by documentation.

---

## The appearance setting

The designer follows the light or dark setting of the application hosting it.

```csharp
using BluePrint.UI;

BpTheme.SetMode(BpThemeMode.System);      // System, Light, or Dark
```

| Mode | |
|---|---|
| `System` | Follows the Windows setting, and changes with it |
| `Light` · `Dark` | Always that, whatever Windows says |

### The control does not remember the choice

**Saving it is your job.** The designer does not write to disk — where your preferences live is your
decision, and the control has no business guessing. Listen and store:

```csharp
BpTheme.ModeChanged += mode => settings.ThemeMode = mode.ToString();
```

And put it back at startup:

```csharp
if (Enum.TryParse<BpThemeMode>(settings.ThemeMode, out var mode))
    BpTheme.SetMode(mode);
```

Miss this and the user picks dark, closes the application, and finds it light again — which reads as
a bug even though nothing failed.

`BpTheme.Mode` is what was chosen; `BpTheme.EffectiveMode` is what it actually resolves to, which
differs when the choice is `System`. Use `EffectiveMode` when you are matching your own colours to
the control's, and `Mode` when you are showing which menu item is ticked.

### The report is never themed

> **The appearance setting affects the application interface only. The report on the design surface
> and in the preview is unaffected.**

A report is black text on white paper in dark mode exactly as it is in light mode, because what the
designer shows must match what comes out of the printer. If a user asks why dark mode did not darken
the page, this is the answer — and the report's own background colour is a report setting they can
change.

---

## Keeping your styles out of the control

The control brings its own appearance and does not leak into your window. The reverse needs one
piece of care from you.

> ⚠ **Do not declare an application-wide style with no key for a control type that appears
> everywhere** — `TextBlock`, `Control`, `Border`. A style with no key applies to every matching
> element in the application, including everything inside the designer.

The one that causes real damage is a font:

```xml
<!-- this reaches the design surface and the preview -->
<Style TargetType="TextBlock">
    <Setter Property="FontFamily" Value="Comic Sans MS" />
    <Setter Property="FontSize"   Value="16" />
</Style>
```

The report on screen is then drawn in a font the report never asked for, so **what the user sees is
not what gets printed** — the worst possible failure in a design tool, and it looks like a rendering
bug rather than a style mistake.

Give such styles a key and apply them where you mean to:

```xml
<Style x:Key="AppText" TargetType="TextBlock">
    <Setter Property="FontFamily" Value="Comic Sans MS" />
</Style>
```

---

## Language

The designer's own interface is in English and is not translated. Everything a user types — report
names, labels, data — is in whatever language they choose, and reports render text in any language,
including scripts that need proper word breaking.

If your application is translated, your menus, your dialogs, and your messages are in the user's
language while the designer's built-in dialogs are in English. Two ways to handle it:

| | |
|---|---|
| Leave it | Usually acceptable. The built-in dialogs are mostly for report content, and the vocabulary is short |
| Replace the dialogs the user opens most | The expression editor and the field picker, through [The Dialog Contract](Designer-06-The-Dialog-Contract) |

---

## Defaults for new reports

There is no setting for "what a new report starts with". Build it yourself in the callback that
creates one, which also gives you control over paper size, margins, fonts, and any standard header
your organisation puts on every report:

```csharp
Designer.NewReportDialogFactory = () =>
{
    var dlg = new MyNewReportDialog { Owner = this };
    if (dlg.ShowDialog() != true) return null;

    return (dlg.ReportType, dlg.DataSource);
};
```

For a full house template, load a starter file and treat it as new:

```csharp
Designer.LoadReport(@"templates\house-style.bpt");
Designer.SaveAs(null);       // ask where it belongs, so the starter is never overwritten
```

---

## A complete example

```csharp
using System;
using System.Windows;
using BluePrint.Expression.Functions;
using BluePrint.Render;
using BluePrint.UI;

namespace Demo;

public partial class App : Application
{
    protected override void OnStartup(StartupEventArgs e)
    {
        base.OnStartup(e);

        // 1. our own functions, before any designer exists
        ExternalFunctions.Default = new ExternalFunctionRegistry()
            .Register(new CustomerGradeFunction())
            .Register(new CheckDigitFunction());

        // 2. appearance - restore what the user chose last time
        if (Enum.TryParse<BpThemeMode>(Settings.Default.ThemeMode, out var mode))
            BpTheme.SetMode(mode);

        // 3. and remember it when they change it
        BpTheme.ModeChanged += m =>
        {
            Settings.Default.ThemeMode = m.ToString();
            Settings.Default.Save();
        };
    }
}
```

---

**See also** — [Custom Functions](Render-10-Custom-Functions) ·
[The Dialog Contract](Designer-06-The-Dialog-Contract) ·
[Hosting the Designer Control](Designer-02-Hosting-The-Control)
