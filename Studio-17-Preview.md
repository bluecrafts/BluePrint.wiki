# Preview

**What this chapter covers** — looking at the report as it will print, the two ways of scrolling
through it, and the difference between zoom and scaling.

---

## Showing it

**Preview ▸ Preview**, or the **Preview** toggle on the toolbar. It opens below the design surface,
and the toggle stays pressed while it is showing.

Drag the divider between the two to give either more room. On a wide screen, a tall preview and a
short design surface is a reasonable way to work on the last few adjustments.

Whether the preview opens with a report is a preference — **Show Preview on Open/New File** in
[Options and Preferences](Studio-03-Options-And-Preferences).

---

![The Zoom dialog](images/studio-17-zoom.png) ![The Scaling dialog](images/studio-17-scaling.png)

## Refresh and Auto Refresh

| | |
|---|---|
| **Preview ▸ Refresh** | Lay out the report again, from the rows already fetched |
| **Preview ▸ Auto Refresh** | Do that automatically after every edit |

**Auto Refresh is convenient on a small report and painful on a large one**, because every edit
re-runs the layout for the whole thing. Turn it off and press Refresh when you want to look.

Neither goes back to the database. That is **Data ▸ Retrieve** — see [Retrieving
Data](Studio-07-Retrieving-Data).

---

## Moving through the pages

The navigation bar has first, previous, next, and last, and the current page number.

**Preview ▸ Enable Scrolling** switches between two ways of reading:

| | |
|---|---|
| **Off** | One page at a time. The page you asked for, on its own |
| **On** | Continuous — scroll from the bottom of one page into the top of the next |

Single-page is better for checking one page carefully. Continuous is better for seeing where a band
falls relative to a page break, which is the thing hardest to judge from the design surface.

---

## Zoom and Scaling are different

This catches people out, so it is worth being clear:

| | Changes | Affects the output |
|---|---|---|
| **Preview ▸ Zoom…** | How big the page looks **on screen** | ❌ No |
| **Preview ▸ Scaling…** | How big the report is printed **on the paper** | ✅ Yes |

**Zoom** offers 200%, 150%, 100%, 75%, 50%, and a custom value. It is a magnifying glass.

**Scaling** offers 100%, 75%, 50%, and a custom value, and it is a report setting that goes into
print and export. Use it to fit a report that is slightly too wide onto the paper, rather than
redesigning it.

> A report reduced to 75% has its text reduced too. Below about 70% most reports stop being
> comfortable to read on paper; if a report needs less than that, the answer is usually landscape
> or a bigger sheet.

---

## Margin Guide

**Preview ▸ Margin Guide** draws the page margins as lines on the preview.

They are guides on screen and are never printed. Turn them on when you want to see how close
something is to the edge — most printers cannot print to the very edge of a sheet, and the guides
show where yours stops.

---

## While it is working

A waiting indicator appears while a report is laid out, and the status bar says what is happening.
On a large report this is the honest answer to "is it doing anything?".

---

## When there are no rows

A report with no rows is a normal outcome, not an error. What you see depends on the report:

| | |
|---|---|
| A **no-data message** is set | That message, on an otherwise empty page |
| No message, and structure is on | The bands and elements with no values in them |
| No message, and structure is off | An empty page |

**Showing the structure is on by default**, and it is what you want while designing: you can see
that the layout is right before there is anything to put in it.

---

## What the preview shows exactly

The preview and the exported file come from the same layout, so what you see is what prints —
pagination, band placement, wrapping, and where each page breaks.

Two things are worth checking in the preview rather than on the design surface, because the design
surface cannot show them:

- **Where the page breaks fall.** A group that fits on the surface may still be split across two
  pages.
- **How far text actually wraps.** The surface shows the box; the preview shows the lines.

---

**See also** — [Retrieving Data](Studio-07-Retrieving-Data) ·
[Page Setup and Printing](Studio-16-Page-Setup-And-Printing) ·
[Exporting](Studio-18-Exporting)
