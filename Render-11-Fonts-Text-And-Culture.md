# Fonts, Text and Culture

**What this chapter covers** — which fonts a report can use, how to ship your own, how text is
broken into lines, how to make numbers and dates format the same everywhere, and how text is sorted.

---

## Why this chapter exists

A report that looks right on the machine it was designed on can look wrong on a server. Almost
always the cause is one of three things the report picked up from its surroundings rather than from
the template: **a font that is not there**, **line breaking that works differently**, or **a
culture nobody set**.

All three are avoidable, and all three are settings you make once at startup.

---

## Fonts

### On Windows

By default a report uses the font it names, if that font is installed. That is what you want on a
desktop: the report looks the way the designer saw it.

### On a server

A server typically has almost no fonts installed. Ship the fonts your reports need with your
application and point BluePrint at them:

```csharp
using BluePrint.Render.Text;

BpFonts.UseBundledFonts(@"assets\fonts");
```

Do this **once, at startup, before the first report is rendered**. Do not change it while a report
is being produced.

```csharp
BpFonts.UseBundledFonts(@"assets\fonts", fallbackFamily: "Sarabun");
```

The fallback is used when a report asks for a font that is not in the folder — better a readable
substitute than nothing at all.

There is also a version that finds the folder for you, for the common layout where the fonts sit
beside the application:

```csharp
string? found = BpFonts.UseBundledFontsAuto();
```

### Choosing between installed and bundled

```csharp
BpFontPolicy.PreferInstalledFonts = false;    // always use the bundled folder
```

| Setting | Effect |
|---|---|
| `true` (the default on Windows) | Use an installed font when there is one, otherwise the bundled folder |
| `false` (the default elsewhere) | Always use the bundled folder |

Set it to `false` on Windows too when it matters that every machine produces byte-identical output —
a shared installed font can differ in version between machines.

### Fonts in exported files

Fonts are embedded in exported PDF, so the file looks the same on a machine that does not have them.
Only the parts of the font actually used are embedded, which keeps files small and avoids
redistributing a whole font file.

> ⚠ **Check that the fonts you ship may be redistributed.** Embedding a font in a PDF, and
> shipping a font file with your application, are two different permissions and not every licence
> grants both.

---

## Line breaking

Text is broken into lines using proper language rules, not by looking for spaces. That matters for
Thai, Lao, Khmer, Chinese, and Japanese, which do not put spaces between words: without those rules
a paragraph either runs off the edge or breaks in the middle of a word.

**On Windows this needs no setup.** On Linux the rules come from operating system packages that a
minimal container image does not include:

| Distribution | Install |
|---|---|
| Debian or Ubuntu | `libicu` (the version your base image carries) |
| Alpine | `icu-libs` **and `icu-data-full`** |

> ⚠ **On Alpine, `icu-data-full` is not optional.** The cut-down data package leaves out the word
> lists for Thai and its neighbours. Text still renders, but it breaks in the wrong places.

Also set:

```
DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false
```

If the language rules are unavailable, BluePrint **fails at startup with a clear message** rather
than quietly breaking lines in the wrong place. That is deliberate: a loud failure at deployment
time is much cheaper than a subtle one discovered by a customer.

### Counting characters the reader sees

When you truncate text yourself, remember that the number of characters stored and the number the
reader sees are not the same in every script. Use `GLen`, `GLeft`, `GRight`, and `GMid` in
expressions when the text may not be English — they never split a letter from its vowel or tone
mark. See [Built-In Function Reference](Reference-04-Built-In-Functions).

---

## Culture

Set the culture explicitly. Do not let it fall through to whatever the machine happens to be
configured with:

```csharp
report.SetCulture("th-TH");
```

A container with no locale configured behaves like a neutral culture, which formats dates and
numbers differently from a developer machine. That is how "it worked on my laptop" becomes "the
dates are wrong in production".

The culture affects **formatting only** — how a date or a number is written out. It does not change
which rows there are, and it does not change the order rows are sorted in, so setting it does not
cause the data to be recalculated. Sorting has its own setting — see [Sort order](#sort-order).

A report that prints in several languages can tie a culture to each language, so the number format
changes with the language. A culture you set with `SetCulture` still wins. See [Multilingual
Reports](Render-16-Multilingual-Reports).

---

## Sort order

Text is sorted by language rules, so words come out in the order a reader of that language expects
rather than by character code. The order is the **same on every machine**: it does not depend on the
Windows region setting, the culture, or the operating system.

There are two orders. They differ only for text that contains hyphens or apostrophes:

| Text sort | Hyphens and apostrophes |
|---|---|
| **Standard** (default) | Treated as symbols, which sort before letters |
| **Windows word sort** | Skipped, and the next letter decides — the order Windows itself uses for words. Choose it when a report must match the order of an existing Windows application |

```
Standard          : -abc | 'b | abc | b | can't | cane | cant | co-op | con | coop
Windows word sort : abc | -abc | b | 'b | cane | cant | can't | con | coop | co-op
```

Both orders ignore upper and lower case. Values that the rules count as equal, such as the same
digit written in two different scripts, are put in a fixed order, so the result never depends on the
order the rows arrived in.

### Where the order is set

The order belongs to the **report**, so a template sorts the same way in the designer, in your
application and on a server. Your application only supplies a default for reports that do not set
one.

| Order of precedence | Where |
|:--:|---|
| 1 | The report — `"textSort"` in the template (`"standard"` or `"windowsWordSort"`), or **Text sort** in the report's property panel |
| 2 | Your application's default, for reports that leave it out |
| 3 | **Standard** |

```csharp
using BluePrint.Render.Text;

// Once at startup, before the first report is rendered.
// Applies only to reports whose template does not set its own text sort.
BpCollationPolicy.Mode = BpCollationMode.WindowsWordSort;
```

The setting applies wherever text is put in order: report and group sorting, crosstab row and
column headings, chart categories, and `Min` and `Max` over text. It does **not** change grouping:
`co-op` and `coop` sort next to each other but are still two separate groups.

### Other sort settings

| Setting | Use |
|---|---|
| `BpCollationPolicy.Locale = "th"` | Thai text sorts **before** Latin text. The default (`"root"`) puts Latin text first. Set it before the first report is sorted; it cannot be changed afterwards |
| `BpCollationPolicy.Enabled = false` | Sort by plain character code instead of language rules, for every report. Only for an environment where the language rules cannot be installed — Thai and most other non-English text will be out of order |

Sorting uses the same operating-system package as line breaking (see
[Line breaking](#line-breaking)). On Linux, an image that has it installed needs nothing more.

---

## How closely output matches between machines

With bundled fonts, the language rules installed, and the culture set, the same template and the
same rows produce the same pages on Windows and on Linux — same page count, same line breaks, same
positions.

One difference is accepted and will not be fixed: **glyph widths can differ in the last fraction of
a pixel** between platform builds of the drawing library. The visible effect is confined to text
that is shortened with an ellipsis, such as a long chart label, which may lose one character more or
one fewer. Nothing about pagination or layout changes.

If output does differ between two machines, check these in order before suspecting the engine:

1. Are both using the same bundled fonts, or is one falling back to an installed one?
2. Are the language-rule packages installed on both?
3. Is the culture set explicitly in both?
4. Are both actually running the same build?

That order is worth following, because the first three account for nearly every case.

---

## A complete example

```csharp
using System;
using BluePrint.Render;
using BluePrint.Render.Data;
using BluePrint.Render.Text;
using BluePrintPdf;

class Program
{
    static void Main()
    {
        // once, at startup, before any report is rendered
        BpFonts.UseBundledFonts(@"assets\fonts", fallbackFamily: "Sarabun");
        BpFontPolicy.PreferInstalledFonts = false;

        var measurer = new SkiaTextMeasurer();      // create once, reuse for every report

        var report = BluePrintDocument.Load(@"reports\SalesSummary.bpt");
        report.SetCulture("th-TH");

        report.SetData(LoadSales());
        report.ExportToPdf(@"out\SalesSummary.pdf", measurer: measurer);

        Console.WriteLine("written");
    }

    static System.Data.DataTable LoadSales() => new();
}
```

---

**See also** — [Server-Side and Headless Rendering](Render-13-Server-Side-Rendering) ·
[Layout Behavior You Can Rely On](Render-12-Layout-Behavior)
