# The Property Panel

**What this chapter covers** — the settings available for whatever you have selected, including
formatting, borders, and settings driven by an expression.

---

## Three contexts

What the panel shows depends on what is selected:

| Selected | The panel shows |
|---|---|
| **An element** | Identity, Position & Size, Content, Font & Style, Background, Appearance, Border, Padding, and any group belonging to that element type |
| **A band** | Band, and — for a group band — Group Setting and Pagination |
| **Nothing** | The report: Metadata, General, Page, Layout |

Select several elements and the panel edits what they have in common. Settings that only make sense
for one element are hidden while more than one is selected.

This is what pairs with **Select All 'Line'** in the element list: gather every element of one type
across every band there, then change their colour or thickness here, once. See [Placing and
Arranging Elements](Studio-11-Placing-And-Arranging-Elements).

**Groups you do not need are not shown.** A label has no Barcode group; a line has no Font group.
If a setting you are looking for is missing, the usual reason is that the selected element has no
use for it.

---

![The property panel with a Field selected](images/studio-13-property-panel.png)

## Element groups

### Identity

| | |
|---|---|
| **Type** | Read-only |
| **Name** | What expressions refer to. Must be unique in the report |
| **ZIndex** | Drawing order. Higher is drawn later, so on top |
| **Visible** | On or off. Beside it, an `[fx]` button for *visible only when…* |
| **Layer** | Whether the element is confined to its band or drawn over the page. Ordinary elements stay in their band |

### Position & Size

**X · Y · W · H**, in the report's unit, measured from the top-left of the band.

A **Line** shows **X1 · Y1 · X2 · Y2** instead — two ends rather than a box.

#### Stretch to band

Under the position, Label, Field, Computed, Line and Shape elements have a **Stretch to band** box.
When a row in a band set to **Grow to fit** comes out taller than designed, an element with the box
ticked grows by the same amount:

| Element | What grows |
|---|---|
| Line | The second end (**Y2**) moves down, so a column line reaches the bottom of every row |
| Shape · Label · Field · Computed | The box gets taller, so its border and background are as tall as the row |

![A column line in the detail band with Stretch to band ticked under Position & Size](images/studio-13-stretch-to-band.png)

- The element grows by **how much the band grew**, not to the bottom of the band. The gap you left
  below it stays the same.
- Text in a stretched box keeps its line breaks and follows **VAlign** inside the taller box.
- A stretched element never makes the band taller. Turn on **AutoHeight** as well when its own text
  should push the row down.
- A **horizontal** line neither stretches nor moves. For a line under each row, give the cells a
  bottom border instead.
- The design surface shows the designed height. The effect appears in the preview and every export.

**Design ▸ Verify Report** warns when the box has no effect — the band is not set to grow, the line
is horizontal, drawn upwards or slanted, or the element sits in a label or crosstab report, in a sub
band, or on the **Background** or **Foreground** layer (`BP4701` – `BP4704`).

### Content

Depends on the element:

| Element | |
|---|---|
| Label | **Text** |
| Field | **Column** |
| Computed · Barcode | **Expression** |
| Field · Computed | **Format** — see [Display Formats](Reference-05-Display-Formats) |
| Text elements | **Wrap Text** · **AutoHeight** |
| Barcode | **Barcode Format** · **Show Barcode Text** · **Rotation** · **Resolution (DPI)** · **Quiet Zone** (not shown for EAN and UPC) · **Module Width** · the settings for the chosen type — see [Barcodes](Reference-06-Barcodes) |
| Image | **Image File** · **Embedded** · **Size Mode** · **Image DPI** · **Max W / H** · **Transparent** |
| Any | **Slot No** — see [External Data and Slot Data](Studio-06-External-Data-And-Slot-Data) |

Under **Expression**, a line shows the result of checking it as you type — the same check that
**Design ▸ Verify Report** makes, so the two always agree:

```
Type: String                                              the expression is fine
⚠ BP1002 · Unknown function: fr_cnv_textdate_to_text()    something is wrong
```

A problem shows its code in red, or in yellow for a warning. Point at the line for the full message.
The codes are listed in [Diagnostic Codes](Reference-14-Diagnostic-Codes).

#### Wrap Text and AutoHeight are different settings

| | Controls |
|---|---|
| **Wrap Text** | Whether long text moves to a **new line** instead of being cut off |
| **AutoHeight** | Whether the element **grows taller** to fit its content |

Wrap Text decides the number of lines; AutoHeight decides whether the element is tall enough to show
them.

| Wrap | AutoHeight | Result |
|:--:|:--:|---|
| off | off | One line, cut off at the edge of the box |
| **on** | off | Several lines, but only as many as the fixed height shows |
| off | on | One line. Nothing to grow for |
| **on** | **on** | Wraps, and grows to fit — what a description column usually wants |

**For the band to grow too, the band needs Grow to fit as well.** Three settings sound like two too
many until you have a row where one column wraps and the row must stay the height you set.

### Font & Style

**Family · Size · Style (B · I · U · S) · ForeColor · HAlign · VAlign · Text angle.**

The **Style** row has four buttons — bold, italic, underline and strikethrough. A button that is
pressed in is on. Each one is followed closely by its own **`[fx]`** button, so the style
can change from row to row — see [Settings driven by an expression](#settings-driven-by-an-expression).
When several elements are selected and they differ, the button is shaded but its icon is grey; press it
to set them all the same.

![The Style row with bold, italic, underline and strikethrough buttons; the strikethrough button has an expression, Discontinued = 1](images/studio-13-font-style.png)

In the picture the product name is struck through on every row where `Discontinued = 1`: its
strikethrough **`[fx]`** button is blue because an expression is set, and the strikethrough button
beside it is dimmed because the expression decides, not the button.

Colour fields have a swatch, a box you can type into, and a **…** button that opens a colour picker.

#### Text angle

Label, Field and Computed elements can print their text at an angle, for example column headings that
read from bottom to top above narrow columns. Pick a value from the list or type a whole number from
-90 to 90. Positive angles turn the text counter-clockwise, so **90** reads from bottom to top and
**-90** reads from top to bottom.

![Month headings at 90 degrees above narrow columns, with Text angle in the property panel](images/studio-13-text-angle.png)

Only the text turns. The box, its border and its background stay upright, so rotated headings still
line up as a table, and you select and resize the element the same way as before. The canvas shows the
text turned, exactly as the preview and every export do.

HAlign and VAlign place the turned text inside the box. For a column heading at 90, **Center** and
**Bottom** put the start of every heading on the same line at the bottom of the box.

On a **barcode**, HAlign places the whole barcode, bars and text together, and the tooltip of each
button says what it does. The buttons are disabled when the barcode is turned 90° or 270°, because
the alignment then has no effect. See [Position in the box](Reference-06-Barcodes#position-in-the-box).

| Angle | Wrap Text | AutoHeight |
|---|---|---|
| 0 | Works as described above | Works as described above |
| 90 or -90 | Wraps at the **height** of the box, because that is the direction the text runs | Has no effect; the box keeps the height you drew |
| Any other angle | Has no effect; only line breaks you typed start a new line | Has no effect |

If text at an angle may be longer than its box, use **Center** and **Middle**: the middle of the text
then stays in view. **Verify Report** lists any setting that has no effect, with codes `BP4601` to
`BP4604` (see [Diagnostic Codes](Reference-14-Diagnostic-Codes)).

### Background · Appearance

**BackColor**, and **Opacity**.

### Border

**Uniform** on gives one **Style · Width (px) · Color** for all four sides. Turn it off and each
side is set separately — **Top**, **Right**, **Bottom**, **Left** — each with its own style, width,
and colour.

A side whose style is *none* is not drawn.

> **Border widths are in pixels at 96 to the inch, whatever unit the report uses.** A hairline is a
> hairline; it does not become thicker because the report is measured in centimetres.

### Padding

The space between the element's frame and its content, set separately for **Top**, **Bottom**,
**Left**, and **Right**. The group heading shows the report's unit, for example **Padding (cm)**. It
appears for Label, Field, Computed, and Image elements.

| | |
|---|---|
| **New elements** | Start with the **Default Padding** from **Design ▸ Options…** — Left `0.1` cm and Right `0.05` cm unless you change it. See [Options and Preferences](Studio-03-Options-And-Preferences#default-padding) |
| **What it changes** | The content area shrinks by the padding on each side. Text wraps and is cut at the inner edge; an image is fitted inside it |
| **Values are snapped** | A value you type is rounded to the nearest screen pixel, the same as position and size, so `0.1` cm becomes `0.106` |
| **Not accepted** | A negative value, or Left + Right (Top + Bottom) that would leave no room for the content. The box flashes and the old value stays |

If text that fits in the preview is cut on the design surface or in the output, check the padding
before you make the element wider.

### Pen / Shape

For lines and shapes: **Shape** kind, **Round** for the corner radius, and the pen's **Style ·
Width (px) · Color**. A line also has **Line cap**, which decides how its ends are drawn — see [Corners
without a gap](Studio-12-Element-Reference#corners-without-a-gap).

### Sub Band · Chart

The settings for those elements, with a button opening their editor. See [Element
Reference](Studio-12-Element-Reference).

---

## Settings driven by an expression

Beside many settings is an **`[fx]`** button. Pressing it replaces the fixed value with an
expression worked out for every row.

| Setting | The expression must produce |
|---|---|
| **Visible** | `true` or `false` |
| **ForeColor** · **BackColor** · border colour | A colour — `#RRGGBB`, `#RRGGBBAA`, or `Transparent` |
| **B** (bold) · **I** (italic) · **U** (underline) · **S** (strikethrough) | `true` or `false` — a number counts as `true` unless it is `0` |

```
Iif(UnitsInStock < ReorderLevel, "#B00000", "#000000")
Freight > 500
Discontinued = 1
```

An expression that cannot be worked out, or that produces the wrong kind of value, leaves the
setting at its fixed value and reports the problem in Verify — it never guesses.

Bold, italic, underline and strikethrough expressions work on labels, fields and computed fields, and
cannot use the page number (`Page()`, `TotalPages()`, ...). Verify warns with `BP1104` when one is set
where it has no effect. Bold and italic text is wider, so with **Wrap Text** and **AutoHeight** a row
that turns bold may wrap onto more lines and grow taller than its neighbours.

**Colours and B · I · U · S are the only appearance you can drive this way.** There is no expression
for the font, the size, or alignment. Where a row must look different in some other way, put two
elements in the band and switch between them with *visible only when…*.

---

## Band groups

### Band

**Type** (read-only) · **Height** · **AutoHeight** · **BackColor** · **AltBackColor** ·
**KeepTogether** · **NewPageBefore** · **RepeatOnNewPage** · **PrintAtBottom**.

**AltBackColor** applies to every other row of a Detail band — the banded-table look, with nothing
to set per row.

### Group Setting · Pagination

For group bands: **Group By**, **Sort Order**, and the page-handling settings. See [Sorting,
Filtering and Grouping](Studio-08-Sorting-Filtering-And-Grouping).

---

## Report groups

With nothing selected:

| Group | |
|---|---|
| **Metadata** | **Name · Author · Description** |
| **General** | **Type** (read-only) · **Unit** |
| **Page** | **Size · Height · Orientation · Margin** (T / B / L / R) · **Background Color** |
| **Layout** | **PaddingFullPage · NoDataMessage · NoDataShowStructure · Culture · Text sort · Languages** |
| **Label** | Label reports only — the settings that shape the label sheet |

**Culture** sets how dates, numbers, and currency are written — see
[Display Formats](Reference-05-Display-Formats#culture). Pick a culture from the
list, or type any other culture name, such as `pt-BR`. A name that does not exist is refused. A name
typed in different capitals is stored in its standard form, so `th-th` becomes `th-TH`. **none** and an
empty box mean the same thing: the report does not set a culture.

**Text sort** decides whether hyphens and apostrophes count when text is sorted — see
[Sorting, Filtering and Grouping](Studio-08-Sorting-Filtering-And-Grouping#text-is-sorted-for-reading-not-by-character-code).
The first item, **(host default: …)**, leaves the choice to the program that prints the report and
names the order that program uses.

---

## How edits are applied

Typing in a box applies the value when you leave the box or press Enter. Checkboxes and drop-downs
apply immediately.

A value the setting cannot accept is refused and the box goes back to what it was, rather than
storing something that would fail later.

---

**See also** — [Element Reference](Studio-12-Element-Reference) ·
[Expressions in the Designer](Studio-14-Expressions-In-The-Designer) ·
[Property Reference](Reference-09-Property-Reference)
