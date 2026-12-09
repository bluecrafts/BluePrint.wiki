# Layout Behavior You Can Rely On

**What this chapter covers** — the layout rules that will not change under you: how pages break, how
boxes grow to fit their text, what happens at the bottom of a page, and what a report with no rows
looks like.

These are the same rules whether the output is a preview, a printed page, a PDF, an image, or HTML.
One layout is worked out and every format is produced from it, which is why a PDF matches what the
preview showed.

---

## How a page fills

Bands print in a fixed order, and the page fills from the top:

```
ReportHeader        once, at the very start
PageHeader          at the top of every page
  GroupHeader 1     when the value of group 1 changes
    GroupHeader 2   ... and so on, innermost last
      Detail        once per row
    GroupFooter 2
  GroupFooter 1
PageFooter          at the bottom of every page
ReportFooter        once, at the very end
```

When what remains on the page is not enough for the next band, a new page starts. Headers marked to
repeat are printed again at the top of it.

The page header can be left off the first page (`"printOnFirstPage": false`) and the page footer off
the last page (`"printOnLastPage": false`), so that the report header and report footer stand alone
there. On page 1 the content moves up into the page header's space; on the last page the page
footer's space is still kept, so page breaks do not move. See
[Bands and the Design Canvas](Studio-10-Bands-And-The-Design-Canvas).

---

## Boxes that grow

An element set to grow with its text is measured against its own width, and its height becomes
whatever the text needs. The band grows with it, and so can the page count.

Two settings that are often confused:

| Setting | Does |
|---|---|
| **Wrap text** | Text moves to the next line rather than being cut at the right edge |
| **Grow to fit** | The box gets taller to hold what wrapped |

They are separate on purpose:

- Wrap **on**, grow **off** — the text wraps but the box stays put, so anything past the bottom is
  cut off. Useful for a fixed-height address block on a pre-printed form.
- Wrap **off**, grow **on** — nothing wraps, so nothing makes it taller. Effectively no growth.
- Both **on** — the usual arrangement for a description column of unpredictable length.

When several elements in a band grow, the band takes the height of the tallest.

**Text that uses a page number does not grow.** `Page()`, `TotalPages()` and the other page
functions are only known once the pages are laid out, so the text is filled in afterwards and the box
keeps its designed height. Wrapping still works inside that height. Verify Report warns when **Grow to
fit** is on for such text (`BP1103`).

### Lines and borders that follow the row

When one cell grows, the others in the row keep their designed height, so column lines break off and
cell borders end at different heights. Tick **Stretch to band** (`"stretchToBand": true`) on those
lines, shapes and text elements:

1. The band is measured as usual. Stretched elements are not counted, so they never make it taller.
2. The amount the row grew beyond its designed height is added to each stretched element — to the
   second end of a line, to the height of a box.

So an element that ended 2 mm above the bottom of the band still ends 2 mm above it, however tall
the row gets. A horizontal line is left where it is. It only works in a band set to **Grow to fit**.
The sample report `nw-44-stretch-to-band.bpt` shows a full table built this way. See
[The Property Panel](Studio-13-The-Property-Panel) for the details.

---

## Keeping things together

| Setting | Effect |
|---|---|
| **Keep together** | The band is never split across a page break. If it does not fit, it starts on the next page |
| **New page before** | This band always starts a page. On the report footer it puts the grand totals on a page of their own. If the band is already at the top of a page, no blank page is added |
| **Keep header with the first row** | A group heading is never left alone at the foot of a page |

The last one is worth turning on for any grouped report. Without it, a group heading that happens to
land in the last centimetre of a page appears with its rows overleaf, which reads as an error.

---

## The bottom of the page

By default a footer prints straight after the content above it. Two settings change that:

| Setting | Effect |
|---|---|
| **Print at bottom** | The footer is pushed to the bottom of the page, wherever the content ended |
| **Pad the last page** | The last page is padded so its footer sits in the same place as on every other page |

Turn both on for anything that is signed or torn off — an invoice with a signature block, a form
with a tear-off slip. Without them the last page's footer floats up to meet short content, and the
pile of paper does not line up.

The padding rows are empty lines with the detail band's layout: its lines, borders, and fixed labels.
An element with a **Visible only when…** condition is left out of them, because there is no row to
test the condition against. A label like *DISCONTINUED* appears only on rows where it applies, never on
the padding rows.

---

## Wide reports

When a report is wider than the paper, it is split horizontally as well as down the page. Each
strip is a page in its own right, and page numbering covers all of them.

The number of strips is the report width divided by the printable width of the paper, rounded up. A
report exactly three printable widths wide prints exactly three strips. On A4 portrait with 1.5 cm
margins that is 54 cm.

`HPage()`, `TotalHPages()`, `VPage()` and `TotalVPages()` let you print something meaningful in the
footer, such as *sheet 2 of 3, part 1 of 2*.

Three things to know when you design one:

| | |
|---|---|
| **Headers and footers are not repeated on each strip** | Every element prints once, at its own position. A title or page number you want on every strip has to be placed once per strip, at 0, 18, and 36 cm for the layout above |
| **`Page()` counts every strip** | The strips of the first row of pages are 1, 2, 3, the next row 4, 5, 6. Use `VPage()` and `TotalVPages()` for *page 2 of 5* counted down the report |
| **`for page` is the same on every strip** | `Sum(Freight for page)` totals the rows of that row of pages, so all three strips show the same figure |

`NorthwindBpt/nw-31` to `nw-35` are three strips wide. They are worked examples of all of this.

---

## When there are no rows

| Setting | Result |
|---|---|
| Off (the default) | A single page carrying a message |
| On | The full report structure, with headers, footers, and totals, and no detail rows |

The second is what you want for a form that must be produced whether or not there was any activity —
a bank statement with no transactions is still a statement.

You can set the message, and you can stop before anything is produced at all:

```csharp
report.NoDataMessage = "No transactions in the selected period.";

report.OnNoData += (s, e) => e.Cancel = true;     // Render() returns null, nothing is written
```

---

## Padding and borders

Padding insets the content from the edge of its box. It is measured in the report's own unit.

Borders and line widths are the exception: **they are always in pixels at 96 dpi**, whatever unit
the report uses. A one-pixel line is one pixel whether the report is in centimetres or inches.

---

## Rounding

Positions are snapped to whole device pixels before anything is drawn. This is why lines look crisp
rather than blurred, and why two elements you placed at the same coordinate line up exactly rather
than being half a pixel apart.

The consequence to know about: an element positioned at a fraction of a millimetre may be drawn a
fraction away from where the number says. If two things must align, give them the same coordinate
rather than coordinates that are nearly the same.

---

## What is worked out, and when

```
rows arrive
  → the filter runs                     rows that fail it are gone from here on
  → sorting
  → grouping
  → layout, page by page                elements measured, bands grown, pages broken
  → expressions evaluated per row       computed values, colours, visibility
  → aggregates settled                  once each scope is complete
  → page numbers filled in              expressions that use Page(), TotalPages() … run again, page by page
```

Two consequences worth remembering:

- **A filtered-out row does not exist** as far as totals, counts, and page numbers are concerned.
- **Aggregates over a group are only final once the group is finished**, which is why a group total
  belongs in a group footer rather than a header. A total in a header can only show a value the
  engine already knew.

---

## A complete example

```csharp
using System;
using BluePrint.Render;
using BluePrint.Render.Data;

class Program
{
    static void Main()
    {
        var report = BluePrintDocument.Load(@"reports\Statement.bpt");

        report.NoDataMessage = "No transactions in the selected period.";

        // a statement is produced whether or not there was activity, so do NOT cancel
        report.OnNoData += (s, e) =>
        {
            Console.WriteLine("no transactions - printing the empty statement");
            e.Cancel = false;
        };

        report.SetData(LoadTransactions());
        report.ExportToPdf(@"out\Statement.pdf");

        Console.WriteLine("written");
    }

    static System.Data.DataTable LoadTransactions() => new();
}
```

---

**See also** — [Fonts, Text and Culture](Render-11-Fonts-Text-And-Culture) ·
[Units and Numbering](Reference-08-Units-And-Numbering) ·
[Report Template File Format](Reference-01-BPT-File-Format)
