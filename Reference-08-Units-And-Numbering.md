# Units and Numbering

**What this chapter covers** — the measurement units a report can use, how switching between them
behaves, and which numbers in BluePrint start at one and which start at zero.

---

## Units

A report is measured in one unit throughout, chosen when it is created and changeable at any time:

| Unit | |
|---|---|
| **Centimetres** | The default |
| **Inches** | |
| **Pixels** | At 96 to the inch |

Every position and size in the report — element bounds, band heights, page margins, padding, label
layout — is written in that unit.

```
1 inch = 2.54 cm = 96 pixels
```

## Switching unit

Changing the unit changes **how measurements are displayed**, not the report itself. An element
1 cm wide is 0.394 inches wide; it does not move, and printed output is identical.

Two things follow from that:

- **Switching back and forth is safe.** The values you see are worked out from the real position
  each time, not converted from the last thing you looked at, so they do not drift.
- **Rounded numbers do not survive the trip.** An element you set to exactly 1.5 cm shows as
  0.591 inches; switch back and it is 1.5 cm again, but if you *type* 0.591 while in inches you get
  1.501 cm. Set a measurement in the unit you think in.

Choose pixels when a report is only ever viewed on screen or exported as an image, and centimetres or
inches whenever it is printed.

---

## What does not follow the unit

Two things are always in **pixels at 96 to the inch**, whatever the report's unit:

| | |
|---|---|
| Border widths | On every side of every element |
| Line widths | Including the guides drawn around labels |

A one-pixel rule is a one-pixel rule in a report measured in centimetres. This is deliberate: hairline
borders are specified by how thin they look, not by a physical measurement, and 0.026 cm is nobody's
idea of a useful number.

---

## Positions start at zero

An element's position is measured from the **top-left corner of the band it sits in**:

```
x: 0, y: 0        the top-left corner of the band
x: 0, y: 0.5      half a unit down from the top of the band
```

Not from the top-left of the page. Moving a band does not move the elements inside it, and inserting
a band above changes nothing below.

---

## Which numbers start at one

This trips people up, so here it is in one table:

| | Starts at | Why |
|---|:--:|---|
| Element position, `x` and `y` | **0** | Positions are offsets, and an offset of nothing is zero |
| Page numbers | **1** | The first page is page 1 |
| `Row()` | **1** | The first detail row is row 1 |
| `GroupNumber()` | **1** | The outermost group is group 1 |
| Character positions in `Mid`, `Left`, `Right`, `Pos` | **1** | The first character is character 1 |
| Group levels in `for group N` | **1** | Same as `GroupNumber()` |
| Arguments in a custom function | **0** | It is an ordinary list in your own code |

```
Mid("Hello", 1, 3)      "Hel"      position 1 is the first character
Row()                   1          on the first detail row
GroupNumber()           1          for the outermost group
Sum(x for group 1)      the outermost group's total
args[0]                 the first argument, in a function you wrote
```

The rule behind it: **anything a person reads or counts starts at one; anything only code sees
starts at zero.** A user counting characters in a name starts at one, and a page number of zero
would be absurd. The argument list of a function you write is not something a report author ever
sees, so it follows the conventions of the language you write it in.

---

## Page sizes

Paper is chosen by name rather than by measurement — `A4`, `A3`, `Letter`, and the rest — or left as
**Default**, which means "take it from the selected printer".

| The setting is | The size comes from |
|---|---|
| A named size | That size, on every machine |
| `Default` | The selected printer. With no printer installed at all, A4 portrait |

`Default` is convenient and has one consequence worth remembering: **changing the printer can change
the paper, the layout, and the number of pages.** Name the size explicitly whenever a report must
paginate identically everywhere.

---

## Rounding

Positions are snapped to whole device pixels before anything is drawn. That is why lines look crisp
rather than blurred, and why two elements placed at the same coordinate line up exactly.

The consequence: an element positioned at a fraction of a millimetre may be drawn a fraction from
where the number says. **If two things must align, give them the same coordinate** — not
coordinates that are nearly the same.

---

## Precision in the file

Measurements are stored to three decimal places in the report's own unit — enough for a
thousandth of a centimetre, which is finer than any printer can resolve.

The report keeps its own exact internal position, so precision is not lost by saving, loading, or
switching units. What you see in the property panel is that position expressed in the unit you chose.

---

**See also** — [Report Template File Format](Reference-01-BPT-File-Format) ·
[Built-In Function Reference](Reference-04-Built-In-Functions) ·
[Layout Behavior You Can Rely On](Render-12-Layout-Behavior)
