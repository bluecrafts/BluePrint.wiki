# The Studio Window

**What this chapter covers** — every part of the Studio window, what it is for, and how to show or
hide the parts that can be moved out of the way.

---

![The Studio window with a report open](images/studio-01-window.png)

---

## The layout

```
+----------------------------------------------------------------------+
|  menu bar                                                            |
+----------------------------------------------------------------------+
|  main toolbar                                                        |
+----------------------------------------------------------------------+
|  align toolbar                                                       |
+-----+----------------------------------------------------------------+
|  t  |  report tabs                                                   |
|  o  +---------------------------------------+------------------------+
|  o  |  design surface                       |  property panel        |
|  l  |                                       |                        |
|  b  |    bands, and the elements            |    settings for        |
|  o  |    you place in them                  |    what you have       |
|  x  |                                       |    selected            |
|     +---------------------------------------+------------------------+
|     |  preview                              |  element list          |
|     |    the report with real rows          |    every element,      |
|     |                                       |    by name             |
+-----+---------------------------------------+------------------------+
|  status bar                                                          |
+----------------------------------------------------------------------+
```

Everything except the menu bar and the status bar can be turned off while you work.

---

## The menu bar

Five menus, grouped by what you are doing rather than by which part of the window is in front.

| Menu | Holds |
|---|---|
| **File** | New, Open, Save, Save As, Recent, Close |
| **Design** | Data Source, Lookup Datasets, CrossTab, Chart Settings, Languages, Verify Report, the **Rows** submenu, Zoom, the **Layout** submenu, Property Panel, Element List, Translations, Column List, **Theme**, Options |
| **Preview** | Zoom and scaling, margin guide, Print, Quick Print, Printer Setup, **Export**, scrolling, Refresh, Auto Refresh |
| **Data** | Retrieve |
| **Database** | Database Profile |

| | | |
|:--:|:--:|:--:|
| ![The File menu](images/studio-01-menu-file.png) | ![The Design menu](images/studio-01-menu-design.png) | ![The Preview menu](images/studio-01-menu-preview.png) |
| **File** | **Design** | **Preview** |
| ![The Data menu](images/studio-01-menu-data.png) | ![The Database menu](images/studio-01-menu-database.png) | |
| **Data** | **Database** | |

**Design ▸ Rows** is where everything about the rows themselves lives — Sort, Filter, Create Group,
Delete Group, and Slot Data. It is a submenu rather than a menu of its own because these settings
belong to the report, not to the session.

Items that do not apply are greyed out rather than hidden, so the menu is the same shape every time
you open it. *CrossTab…* and *Chart Settings…* above are grey because the open report is a Canvas
report with no chart in it.

---

## The main toolbar

The commands used most often, in the order a report is usually built.

| | |
|---|---|
| **New · Open · Save** | The same as the File menu |
| **Print** | A split button. The button itself prints straight away; the arrow beside it offers **Quick Print** and **Print…**, which lets you choose which pages |
| **Printer Setup** | Choose the printer and its settings |
| **Export** | A drop-down: PDF, Image, HTML, Excel, CSV |
| **Data Source · Retrieve** | Define where rows come from, then fetch them |
| **Designer/Preview · Designer · Preview** | Three layout buttons — choose what fills the report tab (see [The preview](#the-preview)) |
| **Properties Window · Element List · Translations** | Three toggles — show or hide those panes |
| **Refresh** | Re-run the preview against the rows already fetched |

The buttons stay pressed to show the current state. Exactly one of the three layout buttons is
pressed at any time; the pane toggles are pressed while their pane is showing.

---

## The align toolbar

Fifteen commands for tidying up a selection. They all need **two or more elements selected**, except
*Align to Grid* and *Size to Grid*, and they are greyed out until then.

| Group | Commands |
|---|---|
| **Edges** | Align Lefts · Centers · Rights · Tops · Middles · Bottoms |
| **Size** | Make Same Width · Height · Size |
| **Grid** | Align to Grid · Size to grid |
| **Spacing** | Make Horizontal Spacing Equal · Make Vertical Spacing Equal |
| **Order** | Bring To Front · Send To Back |

Most of them work from the selection as a whole — *Align Lefts* uses the leftmost edge in the group,
whichever element that is. **Make Same Width, Height, and Size are the exception: they copy from the
element you selected first.** See [Placing and Arranging
Elements](Studio-11-Placing-And-Arranging-Elements).

---

## The toolbox

Down the left edge. **Pointer** at the top, then one button per element type:

**Label · Field · Computed Field · Image · Line · Shape · Barcode · Chart · Sub Band**

Click one and it stays pressed; click on a band and an element of that type is placed there. The
tool then releases and you are back to **Pointer**, so the usual rhythm is *pick a tool, click,
adjust*.

Press **Pointer**, or press Escape, to leave a tool without placing anything.

---

## The report tabs

![Studio with no report open](images/studio-01-window-empty.png)

With nothing open, the window shows only the menu bar, the toolbars, and the toolbox. Almost every
command is greyed out, because almost every command needs a report.

Each open report gets a tab. Several can be open at once, and each keeps its own selection, zoom,
and fetched rows.

A report with unsaved changes shows a **dot** where its tab's close button would be. Point at the
dot and it turns back into the close button, so the tab tells you the state without taking anything
away.

---

## The design surface

Where the report is laid out. It shows the page from the left margin to the right margin, divided
into **bands** — horizontal strips whose names run down the left-hand side.

A band is not a container you drop things into so much as a rule about *when* its contents print:
what sits in Detail prints once per row, what sits in Page Header prints once per page. [Bands and
the Design Canvas](Studio-10-Bands-And-The-Design-Canvas) covers this properly.

An element with something wrong — a field pointing at a column that is not in the data, for instance
— is marked on the surface where it sits, rather than only in a list somewhere else.

---

## The preview

Below the design surface, showing the report as it will print, with whatever rows have been fetched.

Choose how the report tab is shared between the two from **Design ▸ Layout**, or from the three
layout buttons on the toolbar:

| Layout | Shows |
|---|---|
| **Designer/Preview** | The design surface above, the preview below. Drag the bar between them to change how much room each gets |
| **Designer** | The design surface only |
| **Preview** | The preview only, using the whole tab |

The layout belongs to the tab, so each open report keeps its own. Switching away from
**Designer/Preview** and back restores the split where you left it.

With **Auto Refresh** on the preview follows your edits; with it off, press **Refresh** when you want
to look.

On a large report, turn Auto Refresh off. Every edit otherwise re-runs the layout for the whole
report.

---

## The property panel

On the right, showing the settings for whatever is selected — an element, a band, or, with nothing
selected, the report itself. It is grouped, and the groups you see depend on what is selected: a
barcode has settings a label has no use for.

Toggle it from the toolbar or from **Design ▸ Property Panel**. [The Property
Panel](Studio-13-The-Property-Panel) goes through it group by group.

---

## The element list

Below the property panel, sharing the same column: every element in the report, one per row.

| Column | Shows |
|---|---|
| **Name** | The element's name. An element with no name yet reads *(unnamed)* |
| **Type** | Label, Field, Computed, Image, Line, Shape, Barcode, Chart, Sub Band |
| **Band** | Which band it prints in. For an element inside a sub band, the band name is followed by the name of the sub band it sits in |

Click a row and that element is selected on the design surface; select it on the surface and its row
lights up here. It is one selection seen two ways, not two selections kept in step.

**Click a column heading to sort by it**, and click again to reverse. Sorting by **Type** brings
every line, or every barcode, together in one block no matter which band it is in - which is the
point of the list, because the design surface can only ever group things by position.

The list is there for the elements the surface makes hard to reach: one sitting exactly on top of
another, one only a pixel tall, one pushed off to the right of a wide tabular report, one left
behind in a band whose height is zero. None of those can be clicked; all of them have a row.

Toggle it from the toolbar or from **Design ▸ Element List**. It starts hidden. [Placing and
Arranging Elements](Studio-11-Placing-And-Arranging-Elements) covers what you can do from it.

---

## The translations pane

The third pane in the right-hand column, below the element list. It lists every text of a
multilingual report that can be translated, one row each, with a column per language: the labels,
the computed elements that hold nothing but a piece of text, and the named texts that expressions
show with `Tr`. Type in a cell to translate; clear a cell to remove that translation. **Undo** takes
back every change. **Export CSV...** and **Import CSV...** send the texts to a translator and bring
the translations back.

**Show** at the top picks the language the design surface and the preview display. A label with no
translation in that language shows its source text, faded. **Missing only** narrows the list to the
texts that still need work.

Toggle it from the toolbar or from **Design ▸ Translations**. It starts hidden. [Multilingual
Reports](Render-16-Multilingual-Reports#in-the-designer) explains the rest.

---

## The status bar

Along the bottom. It shows what Studio is doing — fetching rows, laying out a preview — and reports
what happened when a command finishes.

---

## Light and dark

**Design ▸ Theme** offers **Light**, **Dark**, and **System**. *System* follows the Windows setting
and changes with it. The choice is remembered.

> **The theme changes the Studio interface only.** Reports, previews, and exported files look
> exactly the same either way. A report with a white page background has a white page background in
> dark mode too, because that is a property of the report and not of the program.

This manual is illustrated in **Light**.

---

**See also** — [Creating and Opening Reports](Studio-02-Creating-And-Opening-Reports) ·
[Options and Preferences](Studio-03-Options-And-Preferences) ·
[Bands and the Design Canvas](Studio-10-Bands-And-The-Design-Canvas)
