# Placing and Arranging Elements

**What this chapter covers** — putting elements on the surface, selecting them, moving and resizing
them with the mouse and the keyboard, and the fifteen commands on the align toolbar.

---

## Placing

Click a tool in the toolbox, then click on a band. An element of that type is placed there and the
tool releases, so the rhythm is *pick a tool, click, adjust*.

**Pointer**, or Escape, leaves a tool without placing anything.

---

![Several elements selected in the Detail band](images/studio-11-selection.png)

## Selecting

| | |
|---|---|
| **Click** | Select one element, replacing whatever was selected |
| **Ctrl+Click** | Add to the selection, or remove from it if it was already in |
| **Drag on empty space** | A rubber band; everything it encloses is selected |
| **Ctrl + drag** | The same, added to what is already selected |
| **Ctrl+A** | Everything |
| **Click empty space** | Nothing |

A rubber band with Ctrl held **never removes** anything, so you can sweep an area twice without
undoing your own work.

### Elements on top of each other

Clicking picks the topmost. **Click again on the same spot** and you get the one below it, then the
one below that — so an element buried under others is reachable without moving anything.

### Selecting by direction

**Ctrl** with an arrow key adds the neighbouring elements in that direction to the selection —
everything to the right that overlaps the current element's height, everything above that overlaps
its width. Left and right stay within the band; up and down cross bands.

It is the quickest way to select a whole row or a whole column of a tabular layout.

### Selecting from the element list

Everything above needs the element to be *visible and clickable*. The element list does not.

Open it with **Design ▸ Element List**. Every element in the report has a row there, whatever its
size, wherever it sits, whichever band it is in.

| | |
|---|---|
| **Click a row** | Select that element |
| **Ctrl+Click** · **Shift+Click** | Add one, or a run of them — across bands |
| **Double-click** | Select it and scroll the design surface to it |
| **Ctrl+A** | Every row in the list — only the matching ones while a filter is on |
| **Delete** | Delete the selected elements |
| **F2** | Rename the element — **Enter** saves, **Esc** cancels |

Right-click a row for **Select All 'Line'** — every element of that same type, in every band, in one
click. Point it at a line and you have every rule in the report selected; the property panel then
edits colour and thickness for all of them at once.

> The same job done on the surface means Ctrl+Click on each one, hunting across bands, and no way to
> tell whether you missed one. That is what this is for.

Names follow the same rules as the **Name** box in the property panel: letters, digits and `_`, not
starting with a digit, and no two elements in a report alike. A name that breaks them is not saved,
and the list says why. Expressions that refer to the old name are not updated.

The right-click menu also carries **Bring to Front**, **Send to Back**, **Delete**, and **Scroll into
View**, so an element you can only reach from the list can still be ordered, removed, or found.

**Click a column heading to sort.** Sorting by **Type** is what makes the "all of one kind" job a
single range selection: they arrive next to each other, and Shift+Click takes the lot.

**Type in the Filter box to shorten the list.** It matches any part of the name, the type, or the
band, in upper or lower case — `line`, `total` and `page header` all work. Clear the box, or press
**Esc** in it, to see every row again.

Filtering only changes what the list shows. An element that was selected stays selected on the design
surface even when its row is hidden, and **Ctrl+Click** adds to it. **Select All 'Line'** still means
every line in the report, not just the rows that match.

---

## Moving and resizing

| | |
|---|---|
| **Drag** | Move. Elements can be dragged **across bands**, including several bands at once |
| **Drag a handle** | Resize |
| **Arrow key** | Move by one pixel |
| **Shift + arrow** | Resize by one pixel |
| **Ctrl + arrow** | Extends the selection instead — see above |

An element dropped over a different band belongs to that band from then on, and starts printing at
that band's frequency. That is the fastest way to move a total from Detail to a group footer, and
the easiest thing to do by accident.

### What stops a move

**An element cannot be moved past the left edge.** With several selected, if the move would take
*any* of them past it, **none of them moves horizontally** — the group keeps its shape rather than
collapsing against the edge.

Horizontal and vertical are decided separately, so a move that is blocked sideways still works
vertically.

---

## Snapping

With **Snap to Alignment Grid** on, moving and resizing land on grid positions. The grid spacing is
in pixels and is set in [Options and Preferences](Studio-03-Options-And-Preferences).

Showing the grid and snapping to it are separate settings — you can have either without the other.

---

## The align toolbar

Fifteen commands. Each says how many elements it needs.

### Edges — two or more

| | Lines everything up on the primary element's |
|---|---|
| **Align Lefts** | Left edge |
| **Align Rights** | Right edge |
| **Align Centers** | Horizontal centre |
| **Align Tops** | Top edge |
| **Align Bottoms** | Bottom edge |
| **Align Middles** | Vertical centre |

> **These work from the element you picked first** — the primary element, the one with the small
> bar above it. The primary stays where it is and the others move to line up with it, the same as
> Visual Studio. To align on a different element, select that one first. Sizes do not change; use
> *Make Same Height* or *Make Same Size* for that.

**The three vertical commands work band by band.** Tops, Middles, and Bottoms are worked out inside
each band separately, and a band with fewer than two selected elements is left alone — aligning the
tops of things in different bands would be meaningless. In the band that holds the primary element,
everything lines up on the primary; in any other band, it lines up on whichever element in that band
you picked first. The three horizontal commands work across
every band at once, because horizontal position means the same thing everywhere.

### Size — two or more

| | |
|---|---|
| **Make Same Width** · **Make Same Height** · **Make Same Size** | Copy from the **element you selected first** |

> ⚠ **These are the ones where selection order matters.** The first element you click is the
> template and the rest are changed to match it. Select the one you want to copy *from* first.

### Grid — one or more

| | |
|---|---|
| **Align to Grid** | Move each element to the nearest grid position |
| **Size to grid** | Round each element's size to whole grid steps |

### Spacing — three or more

| | |
|---|---|
| **Make Horizontal Spacing Equal** | Even gaps across, over the whole selection |
| **Make Vertical Spacing Equal** | Even gaps down, **within each band**, keeping the topmost element where it is |

### Order — one or more

| | |
|---|---|
| **Bring To Front** · **Send To Back** | Which element is drawn over which |

This is drawing order in the output, not just on the design surface. A shape used as a background
belongs at the back; a label meant to read over it belongs at the front.

---

## Marks on the surface

An element with a problem is marked where it sits — a field bound to a column that is not in the
data, an element placed beyond the printable width, an expression that cannot be read.

Point at the mark for the reason. **Design ▸ Verify Report** collects every one of them in a list.

---

**See also** — [Bands and the Design Canvas](Studio-10-Bands-And-The-Design-Canvas) ·
[Element Reference](Studio-12-Element-Reference) ·
[The Property Panel](Studio-13-The-Property-Panel)
