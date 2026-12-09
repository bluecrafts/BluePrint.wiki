# Options and Preferences

**What this chapter covers** — the settings that belong to Studio rather than to a report, where
they are kept, and which settings are *not* here because they belong to the report instead.

---

## Two kinds of setting

This is the distinction that decides where to look for anything:

| | Kept in | Travels with the report |
|---|---|---|
| **Preferences** — grid, snapping, theme | Studio, on this machine | ❌ No |
| **Report settings** — unit, paper size, margins | The `.bpt` file | ✅ Yes |

The measurement unit is the one people expect to find here and do not. It is a property of the
report, because a report designed in centimetres has to stay in centimetres wherever it is opened —
see [Bands and the Design Canvas](Studio-10-Bands-And-The-Design-Canvas).

---

## Design Options

**Design ▸ Options…**

![The Design Options dialog](images/studio-03-options.png)

### Alignment Grid

| Setting | Default | |
|---|---|---|
| **X Value** · **Y Value** | `8` px each | The spacing of the grid, between **2 and 32 pixels** |
| **Snap to Alignment Grid** | off | Elements you move or resize land on grid positions |
| **Show Alignment Grid** | off | Draw the grid on the design surface |
| **Style** | Lines | **Lines** or **Dots** |

Showing the grid and snapping to it are separate settings. Snapping without showing is a reasonable
way to work once you trust it; showing without snapping is useful while you judge a layout by eye.

> **The grid is in pixels, whatever unit the report uses.** A grid tied to the report's unit would
> change size when you switched between centimetres and inches, which is not what a grid is for.

### Default Padding

The padding that new elements start with, in centimetres, for **Top · Bottom · Left · Right**.
Padding is the space between an element's frame and its text — see [The Property
Panel](Studio-13-The-Property-Panel#padding). The default is Left `0.1` and Right `0.05`.

One setting is used in two places:

| | |
|---|---|
| **The new-report wizard** | The labels and fields it lays out for a **Tabular** or **Form** report. Column widths include this padding, so the text still fits |
| **Placing an element** | A Label, Field, or Computed element you place on the design surface |

Each side takes `0` to `1` cm; an empty box means `0`. Like the other options for new reports, this
does not change reports or elements that already exist.

> **New elements copy the format of the last text element you selected**, padding included. This
> setting is where a fresh tab starts; once you have selected a text element, the next one you place
> takes its padding from that element instead.

### General

| Setting | Default | |
|---|---|---|
| **Show Preview on Open/New File** | on | Whether the preview pane opens with the report |
| **New reports: prefix column names with the table name when the query joins tables** | on | Where the same option in the *Data Source* window starts for every new report — see [Choosing a Data Source](Studio-04-Choosing-A-Data-Source#prefixing-column-names-with-the-table-name) |
| **New reports: text sort** | (not set) | The **Text sort** written into every new report — see [Sorting, Filtering and Grouping](Studio-08-Sorting-Filtering-And-Grouping#text-is-sorted-for-reading-not-by-character-code) |

Turn **Show Preview** off if you routinely open large reports. Laying out a preview costs time you
have not asked for yet, and the pane is one toolbar button away when you want it.

The column-name option only sets the **starting value for new reports**. A report that already
exists keeps its own setting, and changing this does not rename anything in a report you have open.

The text sort option works the same way: it is **written into each new report**, so the report sorts
the same way in every program that prints it. It is not a setting of Studio itself, and it does not
change reports that already exist. **(not set)** leaves the choice out of the report.

---

## Theme

**Design ▸ Theme ▸ Light · Dark · System**

**System** follows Windows — *Settings ▸ Personalization ▸ Colors ▸ App mode* — and changes with it
while Studio is running. Light and Dark ignore Windows and stay where you put them.

> **Theme affects the application interface only. Reports, previews, and exported output are
> unaffected.**
>
> This is worth being sure of, because it is a reasonable thing to expect otherwise. A report has
> its own page background, its own text colours, and its own borders; those are properties of the
> report and are the same in either theme. Dark mode does not produce dark PDFs.

**System is what you get before you choose anything.** What is remembered is the choice — *System* —
not the Light or Dark it resolved to that day, so a machine set to System keeps following Windows
rather than freezing on whichever mode you first saw.

This manual is illustrated in **Light**.

---

## Where preferences are kept

```
%AppData%\BluePrint\settings.json
```

A small text file, per Windows user. Deleting it puts every preference back to its default; nothing
else is affected, because reports are files of their own.

Writing it is best-effort: if it cannot be written — a locked profile, a full disk — Studio carries
on and simply does not remember the change. It will never interrupt your editing to tell you about a
preference.

---

## What is deliberately not a preference

**The database drivers.** There is no setting for where they live or which ones to load. Studio
reads the `DataProvider` folder beside the program every time it starts: a folder that is there is
used, and one you delete is gone at the next start.

The reason is that a hidden setting is what makes a program work on one machine and not on another,
with nothing on screen to explain the difference. A folder you can see is easier to reason about
than a preference you have to remember setting. See [Connecting to a
Database](Studio-05-Connecting-To-A-Database).

---

**See also** — [The Studio Window](Studio-01-The-Studio-Window) ·
[Bands and the Design Canvas](Studio-10-Bands-And-The-Design-Canvas) ·
[Units and Numbering](Reference-08-Units-And-Numbering)
