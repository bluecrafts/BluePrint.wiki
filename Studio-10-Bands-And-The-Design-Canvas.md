# Bands and the Design Canvas

**What this chapter covers** — what each band does, how to resize one, and the settings that control
where a band lands on the page.

---

## The design surface

The surface shows the page from the left margin to the right margin, divided into **bands** —
horizontal strips, each with a grey **band bar** across the top carrying its name.

The width you see is the printable width. Anything placed beyond it will not print, and Studio marks
it rather than letting you find out from the output.

---

![The design surface, showing the band bars down the left](images/studio-10-bands.png)

## What each band is for

**Where an element sits decides how often it prints.** That is the whole idea, and most layout
surprises come back to it.

| Band | Prints |
|---|---|
| **Report Header** | Once, at the very start |
| **Page Header** | At the top of every page, unless **PrintOnFirstPage** is cleared |
| **Group Header** | Before the first row of each group. One per group level |
| **Detail** | **Once per row** |
| **Group Footer** | After the last row of each group |
| **Report Footer** | Once, at the end, before the last page footer (if the last page has one) |
| **Page Footer** | At the bottom of every page, unless **PrintOnLastPage** is cleared. Always last on the page |

Two more sit outside that order and print on **every page**:

| | |
|---|---|
| **Background** | Drawn underneath everything — watermarks, a pre-printed form |
| **Foreground** | Drawn over everything — a "COPY" or "DRAFT" stamp |

Their contents are positioned against the printable page rather than against a band, so they stay
put while the report flows past them.

---

## Selecting and resizing

**Click a band bar** to select the band. The property panel switches to its settings.

**Drag the top edge of a band bar** to resize the band **above** it. The cursor changes as you come
into range.

> This is why the handle is on the *next* band rather than at the bottom of the band being resized:
> a band you shrink to nothing still has the band below it, so its handle is still there and you can
> always drag it back. A handle that belonged to the band itself would disappear along with it.

The last band on the surface has a visible handle along its bottom edge.

**A band can be zero high.** Its bar stays; its contents stop printing. That is a reasonable way to
switch a section off without deleting the work in it.

---

## Band settings

Select a band and the property panel offers:

| Setting | |
|---|---|
| **Height** | In the report's unit |
| **Grow to fit** | Let the band grow when its content needs more room. See below |
| **Keep together** | Do not split this band across a page break; move the whole thing to the next page |
| **Start a new page first** | Begin a page before printing this band |
| **Reprint at the top of each page** | For a band that continues across pages |
| **Push to the bottom of the page** | Print the band at the foot of the page rather than directly after what precedes it |
| **PrintOnFirstPage** | Page Header only. Clear it to leave the header off the first page. See below |
| **PrintOnLastPage** | Page Footer only. Clear it to leave the footer off the last page. See below |
| **Background colour** | Behind the whole band |
| **Alternating background colour** | Applied to every other row of a Detail band — the banded-table look |

### PrintOnFirstPage and PrintOnLastPage

Many forms want a cover page and a closing page that look different from the pages in between: the
first page opens with the Report Header, the last page ends with the totals and signatures in the
Report Footer, and the running page header and footer belong only to the pages in between.

| | |
|---|---|
| **PrintOnFirstPage** (Page Header) | Cleared: the page header does not print on page 1 |
| **PrintOnLastPage** (Page Footer) | Cleared: the page footer does not print on the last page |
| **Ticked** (the default) | The band prints on every page, as it always has |

- **The two settings treat the band's space differently:**
  - **PrintOnFirstPage** cleared: the space is not kept. On page 1 the report content starts right
    under the Report Header, so page 1 can hold more rows.
  - **PrintOnLastPage** cleared: the space is still kept. Page breaks and the position of everything
    else do not change — only the band's contents are left off the last page.
- "First" and "last" mean the first and last page of the whole report, even when a group restarts
  the page numbers. When a wide report is split into several sheets across, the setting covers every sheet of that page.
- This replaces the older approach of giving every element in the band a visibility expression such
  as `Page() = TotalPages()`, which breaks as soon as one element is missed.

The Northwind sample `nw-45-print-on-first-last-page.bpt` shows both settings together.

### Grow to fit

Off, a band is exactly its Height and anything taller is cut off at the band's edge.

On, the band grows to fit the elements in it. **The element must also be set to grow** — the band
follows its contents, and an element that is not allowed to grow does not ask it to. Both settings
are needed; that separation is what lets one column wrap while the row stays the height you set.

### Push to the bottom of the page

For a report footer that belongs at the foot of the page rather than immediately after the last row
— totals on an invoice, a signature block.

It only makes sense on a band that prints once per page or once per report, and its default already
matches what each band type usually wants, so leave it alone unless the output tells you otherwise.

---

## Units, rulers, and the grid

**The unit belongs to the report**, not to Studio: centimetres, inches, or pixels, and it is saved
with the file. Changing it changes only how measurements are displayed — nothing moves and the
output is identical.

> **Set a measurement in the unit you think in.** Values are worked out from the real position each
> time, so switching back and forth is safe; but typing `0.591` in inches gives you `1.501 cm`, not
> the `1.5` you had. See [Units and Numbering](Reference-08-Units-And-Numbering).

The **alignment grid** is separate and belongs to Studio: its spacing is in pixels, it can be shown
or hidden, and snapping to it is a setting of its own. Both are in
[Options and Preferences](Studio-03-Options-And-Preferences).

**Design ▸ Zoom…** changes the magnification of the surface. It affects what you see, nothing else.

---

## Page setup

Paper size, orientation, margins, and page background are report settings, reached with nothing
selected on the surface. They are covered in [Page Setup and
Printing](Studio-16-Page-Setup-And-Printing).

---

## Marks on the surface

An element with a problem — bound to a column that is not in the data, placed outside the printable
width, given an expression that cannot be read — is marked where it sits, rather than only in a list
somewhere else.

**Design ▸ Verify Report** collects them all in one place. Use it before you deliver a report and
after any change to the query.

Studio also verifies a report as soon as you open it. A report with no problems opens as usual; one
with problems opens with the list already showing under the preview. When you have fixed them,
**Verify Report** again: the list closes and Studio tells you the report passed.

---

**See also** — [Placing and Arranging Elements](Studio-11-Placing-And-Arranging-Elements) ·
[Sorting, Filtering and Grouping](Studio-08-Sorting-Filtering-And-Grouping) ·
[Page Setup and Printing](Studio-16-Page-Setup-And-Printing)
