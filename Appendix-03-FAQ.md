# Frequently Asked Questions

**What this chapter covers** — short answers to the questions asked most often, with a link to the
chapter that goes into detail.

---

## Getting started

**Can I use BluePrint without a database?**
Yes. A report needs a **column list** to be designed against, not a live connection. You can supply
rows from your own code, type them by hand, or import them from a file. See [Supplying Data:
Overview](Render-03-Supplying-Data-Overview).

**Which database systems are supported?**
SQL Server, PostgreSQL, Firebird, SQLite, Oracle, and MySQL. BluePrint ships no driver — you add the
package for the one you need. See [Connecting to a
Database](Render-04-Connecting-To-A-Database).

**Why is no database driver included?**
So that you choose the version and the licence. Drivers ship security fixes on their own schedule
and you should not have to wait for a BluePrint release to take one. The cost is one line of startup
code.

**Does it run on Linux?**
Producing files does. Printing and the on-screen preview need Windows. A service that exports PDF,
Excel, HTML, CSV, or images runs in a plain Linux container. See [Server-Side and Headless
Rendering](Render-13-Server-Side-Rendering).

**Can I ship it inside my own commercial application?**
Yes. Deployment is copying files — no installer, no registration. See [License and
Notices](Start-07-License-And-Notices) for the terms.

---

## Designing reports

**Are there report parameters?**
No, not as a separate concept. Pass values into the query with a placeholder, or filter the rows
after they arrive with an expression. Older templates may contain a `parameters` block; it is
ignored. See [Supplying Data:
Overview](Render-03-Supplying-Data-Overview).

**Can I nest sub-reports?**
Not arbitrarily. A **subband** element prints the rows of a lookup dataset under each row of the main
one, which covers the common case of a child table. A subband inside a subband is not supported in
this version. See [Lookup Datasets and
Subbands](Studio-09-Lookup-Datasets-And-Subbands).

**Can I change a report's type after creating it?**
No. Canvas, label, and crosstab are laid out in fundamentally different ways. Create a new report of
the type you want.

**How do I number the rows within each group?**
`CumulativeSum(1 for group 1)`. The one that looks similar and does something else is
`Count(1 for group 1)`, which gives the **size** of the group — the same value on every row. See
[Built-In Function Reference](Reference-04-Built-In-Functions).

**Why is my group total blank in the group header?**
A total is only final once the group has finished, so it belongs in the group **footer**. A header
prints before the rows it introduces.

**Why is this cell blank?**
Usually because a value it depends on was missing, and a missing value spreads through a
calculation. Write `value ?? 0` if you want a placeholder. If you see the expression in square
brackets instead of a blank, the expression itself failed. See [Data Types and Missing
Values](Reference-03-Data-Types-And-Null-Behavior).

**How do I add a function of my own?**
Implement one interface in your own assembly, referencing only `BluePrint.Expression`, and register
it at startup. It then appears in the function picker like any built-in one. See [Custom
Functions](Render-10-Custom-Functions).

---

## Printing and exporting

**Why can't I set a copy count when exporting?**
A file containing the same content three times is not three copies, it is a longer file. Make three
files. Copy counts apply to printing, where they mean sheets of paper. See [Page Range
Syntax](Reference-12-Page-Range-Syntax).

**Why did the page count change when I chose a different printer?**
Because the report leaves paper size or orientation as *Default*, which means "take it from the
selected printer". A different printer can mean different paper, a different layout, and a different
number of pages. Name the paper size explicitly if a report must paginate identically everywhere.
See [Page Setup and Printing](Studio-16-Page-Setup-And-Printing).

**Which Excel mode should I use?**
**Tabular** if the reader will sort, filter, or do arithmetic — it produces real numbers and dates.
**Display layout** only if they want to look at the printed page inside a spreadsheet. Display layout looks right and
cannot be used for calculation, which is why it gets chosen wrongly. See [Export Capability
Matrix](Reference-10-Export-Capability-Matrix).

**My export looks different from the preview.**
Check the capability matrix first — not every feature survives every format. Excel Tabular and CSV
have no layout at all, so they will always look different. See [Export Capability
Matrix](Reference-10-Export-Capability-Matrix).

**Can I export part of a report?**
Yes, by page, for PDF, HTML, images, and Excel in Display layout mode. Excel in Tabular mode and CSV have no
pages, so a page range is rejected rather than ignored.

---

## Appearance

**Does dark mode change my reports?**
No. The appearance setting affects the application interface only. A report is black on white in dark
mode exactly as it is in light mode, because what you see has to match what comes out of the printer.
The report's own background colour is a separate, report-level setting you can change.

**Can I use my own fonts?**
Yes. Put them in a folder and point BluePrint at it. On a server this is not optional — a server has
almost no fonts installed. See [Fonts, Text and
Culture](Render-11-Fonts-Text-And-Culture).

**Why do Thai or Chinese lines break in the wrong place on my server?**
The language rules for breaking text into lines come from operating system packages that a minimal
container image does not include. On Alpine specifically, the cut-down data package leaves out the
word lists. See [Server-Side and Headless
Rendering](Render-13-Server-Side-Rendering).

---

## Building on BluePrint

**Should I ship Studio, or embed the designer?**
Ship Studio if reports are maintained by a few people who can be given a tool — it costs you nothing.
Embed the designer if editing reports belongs inside the flow of your application. See [When to
Embed the Designer](Designer-01-When-To-Embed).

**Can I keep templates in a database instead of files?**
Yes. Load them from text and save them back as text. See [File
Handling](Designer-08-File-Handling).

**Can I share one report object across concurrent requests?**
No. A report holds the state of one job. Load one per request; loading is cheap. What you *should*
share is the text measurer. See [Server-Side and Headless
Rendering](Render-13-Server-Side-Rendering).

**My designer's New or Close menu item does nothing.**
Those raise an event and stop, because whether a report opens in a tab, a window, or in place is your
application's decision. Handle the event. See [Events and Host
Callbacks](Designer-04-Events-And-Callbacks).

**How do I stop an unattended job delivering a report full of markers?**
Render first, look at the diagnostics, and only write the file if there are no errors. See
[Diagnostics and Error Handling](Render-14-Diagnostics-And-Errors).

---

## Things BluePrint does not do

| | |
|---|---|
| A browser-based designer | No. Studio and the designer are Windows desktop software |
| Scheduling or emailing reports | No. That belongs to your application or your scheduler |
| Reading OLAP cubes | No |
| Interactive charts | No. A report is a printed page |
| Collecting data entry | No. BluePrint shows data, it does not gather it |

The full list, with the reasoning, is in [Known Limitations](Appendix-04-Known-Limitations).

---

**See also** — [Glossary](Appendix-01-Glossary) ·
[Troubleshooting](Appendix-02-Troubleshooting) ·
[Known Limitations](Appendix-04-Known-Limitations)
