# Troubleshooting

**What this chapter covers** — symptoms you may run into, what causes them, and how to fix them.

Grouped by what you see, not by what is wrong, because you know the first and not the second.

---

## Nothing prints, or nothing is produced

| What you see | Likely cause | Fix |
|---|---|---|
| An empty page with a message | The query returned no rows | Expected. Set the message, or turn on printing the structure — see [Layout Behavior](Render-12-Layout-Behavior) |
| No file written at all | Something cancelled the run when there were no rows | Check whether your code cancels on no data |
| A file with the layout but no data in it | No provider was passed to the export | Pass one. Without it you get the structure and placeholders |
| An error about no provider being registered | No database driver at startup | Register one — see [Connecting to a Database](Render-04-Connecting-To-A-Database) |

---

## Cannot connect to the database

| What you see | Cause | Fix |
|---|---|---|
| No provider registered for that database | `Register` was never called, or not for that system | Register at startup, before the first report |
| A version below the minimum | The driver package is too old | Upgrade the package |
| Unable to load `e_sqlite3` | The SQLite native package is missing | Add `SQLitePCLRaw.bundle_e_sqlite3`, version 3.0.5 or later |
| A warning that a driver was not verified | You registered a driver we have not tested | Usually fine. Check your results |
| Login, network, or timeout errors | These come from the driver, not from BluePrint | The driver's own documentation |

**Check at startup, not when somebody presses Print.** The provider readiness list tells you what
registered and what did not, and belongs in a health check.

---

## A query works on one database but not on another

| What you see | Cause | Fix |
|---|---|---|
| A syntax error from the database, on text such as `\|\|`, `TOP`, `LIMIT` or `EXTRACT` | The query uses one database's way of writing it | Write it as a portable function — [Portable SQL Functions](Reference-13-Portable-SQL-Functions) |
| `'…' is not supported on Oracle` (or SQLite) | That function is refused on purpose on that database, because it would give a different answer there | Do the calculation in a report expression instead |
| `the SQL contains invalid {bp:...} escapes` | A mistake inside `{bp:…}` | **Design ▸ Verify Report** shows each one with its line and column |
| A syntax error mentioning `{bp:` | An older version of BluePrint is running the report, and does not know portable functions | Upgrade the machine that runs it |

**Preview SQL…** in the Data Source dialog shows what each database receives, without running
anything.

---

## Text is cut off, or overflows its box

Work through these **in order**. The last one is the one everybody tries first, and it is almost
never the cause.

| # | Check | How |
|:--:|---|---|
| 1 | **Padding** | Padding is taken from inside the box. A few tenths of a unit on each side is enough to clip a line that used to fit |
| 2 | **The box really is too small** | Compare against a box you know fits the same text |
| 3 | **Wrap and grow** | Wrap on with grow off means text wraps and anything past the bottom is cut. That is a valid setting, and sometimes not the one you wanted |
| 4 | **The font** | Only now. A substituted font has different widths |

Going straight to step 4 has cost real time more than once — three rounds of changing the font when
the answer was two padding values.

| Related symptom | Cause |
|---|---|
| A Thai or Chinese word broken in the middle | You truncated with `Len` or `Left`. Use `GLen`, `GLeft`, `GRight`, `GMid` — they never split a letter from its vowel or tone mark |
| Text wraps at different places on two machines | Different fonts. See below |

---

## The wrong font, or wrong line breaks, on a server

| What you see | Cause | Fix |
|---|---|---|
| A font nothing asked for | The named font is not installed and a substitute was used | Ship the fonts and point BluePrint at the folder |
| Thai, Lao, Khmer, Chinese or Japanese breaking mid-word | The operating system packages for line breaking are missing | Install them — see below |
| A startup failure mentioning text segmentation | Same cause, caught deliberately at startup | Install the package. Do not work around it |
| Dates or numbers formatted differently from your machine | No culture was set, so it fell back to the machine's | Set the culture on the report explicitly |

| Container | Install |
|---|---|
| Debian or Ubuntu | `libicu` for your base image |
| Alpine | `icu-libs` **and `icu-data-full`** |

> ⚠ **On Alpine, the cut-down data package is the trap.** It installs, everything appears to work,
> and the word lists for Thai and its neighbours are missing — so text renders and breaks in the
> wrong places. `icu-data-full` is not optional.

Also set `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false`.

Failing loudly at startup is deliberate. A crash at deployment time is far cheaper than a customer
noticing that Thai paragraphs look wrong.

---

## A value is blank when it should not be

| What you see | Meaning |
|---|---|
| **A blank cell** | A value it depends on was missing, and a missing value spreads through a calculation |
| **The expression in square brackets** | The expression itself failed — a typo, a type mismatch, or a division by zero on that row |

For the first, write what you want instead: `Freight ?? 0`, or `Coalesce(a, b, "-")`.

For the second, render and read the diagnostics. Each problem names the element it belongs to. See
[Diagnostics and Error Handling](Render-14-Diagnostics-And-Errors).

| Related | |
|---|---|
| An average line is blank while the total shows 0 | Correct. A total of nothing is nothing; an average of nothing is unknown. Write `Coalesce(Avg(x for all), 0)` if you want a zero |
| A group total is blank in the group header | Totals are final only once the group finishes. Put it in the group footer |
| `IsNull("")` is true but `Upper("")` is not blank | Empty text and no value are different things. `IsNull` treats both as empty; the text functions do not |

---

## The report has the wrong number of pages

| What you see | Cause |
|---|---|
| The page count changed when the printer changed | The paper size or orientation is `Default`, meaning "ask the printer". Name the size explicitly |
| More pages than expected, and the report is wide | It is being split horizontally as well. Use `HPage()` and `TotalHPages()` in the footer so readers can follow |
| A group heading alone at the foot of a page | Turn on keeping the heading with its first row |
| A footer floating up the last page | Turn on printing at the bottom, and padding the last page |

---

## Nothing happens when I click

| Where | Cause | Fix |
|---|---|---|
| A menu item in your own designer | The command was never wired | See [Commands, Menus and Toolbars](Designer-05-Commands-Menus-And-Toolbars) |
| New, Open, or Close in the designer | Those raise an event and stop by design, because the decision is your application's | Handle the event — see [Events and Host Callbacks](Designer-04-Events-And-Callbacks) |
| Retrieve | No fetch callback was supplied | Supply it |
| Choosing a data source | No data source dialog was supplied | Supply it |
| A dialog you replaced | Your replacement returned a value on cancel, or was never registered | Return nothing on cancel; register before the first designer is created |

## A button is missing from the designer's toolbar

| What is missing | Cause | Fix |
|---|---|---|
| Chart or Sub Band | They are hidden unless the host turns them on | Set `ShowChartTool` or `ShowSubBandTool` to `True` on the control — see [Control Properties](Designer-03-Control-Properties#the-element-toolbar) |
| The whole toolbar | `ShowElementToolBar` is off | Turn it on, or give your window a toolbox of its own — see [Commands, Menus and Toolbars](Designer-05-Commands-Menus-And-Toolbars#an-element-toolbox-of-your-own) |
| A button shows a letter instead of an icon | Your own toolbox asks for an icon that does not exist | Take the name and assembly from `ElementToolCatalog` rather than writing them yourself |

The Escape key releases a tool only while focus is on the design surface or on the built-in toolbar.
A toolbox of your own has to handle Escape itself.

---

## Print problems

| What you see | Cause | Fix |
|---|---|---|
| An error about a printer that is not there | The printer was renamed, removed, or its server is down | Fall back to the default printer and log it, or ask the user |
| An error mentioning threading | Printing was attempted off a suitable thread | Print from the UI thread, or a single-threaded apartment thread you create |
| Copies came out unsorted | Collating is off, or the driver did it its own way | Turn collating on |
| An error saying the page range selects nothing | The range is entirely past the last page | Check the page count first |
| The page background did not print | Printers do not paint paper | Use a shape sized to the page |

---

## Export problems

| What you see | Cause | Fix |
|---|---|---|
| An error when passing a page range to Excel or CSV | Tabular Excel and CSV have no pages, so it is rejected rather than ignored | Use Display layout mode, or drop the range |
| Excel numbers arrive as text | You used Display layout mode, which reproduces the page | Use Tabular mode if the reader needs to calculate |
| Excel is missing the headings and totals | Tabular mode exports **column data**, not the page layout | Use Display layout mode if you need the page |
| An image export overwrote a previous one | It cannot — page numbers are kept in the file names. Check you exported to the same folder twice | |
| HTML looks wrong in a browser | The font is not available to the browser | Embed the images and the styles, and use a font the reader will have |
| No file appeared and no error | You wrote to a stream and did not flush or dispose it. **You own the stream** | Dispose it |

---

## Slow

Read the stage timings before changing anything — they say whether it was the data or the layout.

| Stage | Usual cause | Fix |
|---|---|---|
| Filtering is slow | Filtering in the report what the query should filter | Move it into the query. This is usually the largest win, because every later stage then handles fewer rows |
| Sorting is slow | Same, for sorting | Move it into the query |
| Layout is slow | Many pages, or many boxes that grow to fit | Reduce the page count, or fix heights where you can |
| Everything is fast but the whole thing is slow | Time went on fetching data, outside BluePrint | Look at the query |

| Other cause | |
|---|---|
| The first report in a process is slow | Fonts are read and caches fill. Render a small one at startup if the first real request must be fast |
| Every report is slow under load | Rendering is CPU-bound. Limit how many run at once, and **reuse one text measurer** — the single most effective change |
| A preview stutters on every edit | Auto refresh is re-rendering constantly. Turn it off for large reports and give the user a refresh button |

> ⚠ **Measure a release build with no debugger attached.** Running under a debugger changes the
> numbers enough to send you looking in the wrong place entirely.

---

## Barcodes

| What you see | Cause |
|---|---|
| A marker instead of a barcode | The data does not suit the type — a disallowed character, the wrong number of digits, a check digit that disagrees, or more data than the type holds |
| A barcode smaller than the box | The clear margin comes out of the box you drew. Make the box bigger rather than reducing resolution |
| A barcode does not line up with the text above and below it | Set its HAlign to the same side as the text. To put the first bar on the edge of the box, also set Clear margin to `0` — see [Position in the box](Reference-06-Barcodes#position-in-the-box) |
| Bars moved to the side after an update | HAlign now moves the bars as well as the text. Set it to Center for the previous look |
| Module width has no visible effect | It is in the report's unit, and moves in steps of about 0.26 mm. In a centimetre report `0.025` is 0.25 mm; `0.25` is 2.5 mm and too wide for most boxes |
| No Quiet Zone setting for EAN or UPC | Those types always use their standard clear margin, because some printed digits sit inside it |
| Scanners struggle | Too much data in too little space. Shorten the data — narrower bars need a better scanner |
| Thai text scans as nonsense | DataMatrix has nowhere to declare the character set. Use QR Code or PDF417 |

Verify a report before printing a run of labels rather than after.

---

## Two machines produce different output

Check these **in order**:

| # | Check |
|:--:|---|
| 1 | Are both using your shipped fonts, or is one falling back to something installed? |
| 2 | Are the line-breaking packages installed on both? |
| 3 | Is the culture set explicitly on both? |
| 4 | Are both actually running the same build? |

Those four account for nearly every case. Only after all four is it worth considering the one
accepted difference: glyph widths can vary in the last fraction of a pixel between platform builds,
which can change where an ellipsis falls in a long chart label by a character. Nothing else about
the layout changes. See [Known Limitations](Appendix-04-Known-Limitations).

---

## Still stuck

The three things that make a report problem quick to answer:

| | |
|---|---|
| **The template** | Or a cut-down version that still shows the problem |
| **The data** | A few rows that reproduce it. Hand-typed rows saved in the template are ideal |
| **What you expected, and what you got** | A screenshot of each, or the two files |

The second is what is missing most often, and without it a report problem is usually not
reproducible at all.

---

**See also** — [Frequently Asked Questions](Appendix-03-FAQ) ·
[Known Limitations](Appendix-04-Known-Limitations) ·
[Diagnostics and Error Handling](Render-14-Diagnostics-And-Errors)
