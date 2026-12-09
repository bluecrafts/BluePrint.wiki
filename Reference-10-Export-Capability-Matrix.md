# Export Capability Matrix

**What this chapter covers** — one table showing which report features survive each output format,
so you can tell before exporting what will and will not come out.

---

## How to read this

| | |
|---|---|
| ✅ | Comes out as it appears on the page |
| ⚠ | Comes out, with the limitation noted |
| ❌ | Not present in the output |

**Excel has two modes and they behave completely differently**, so they get separate columns:

| Mode | |
|---|---|
| **Excel Tabular** (the default) | A plain data table with real numbers and dates. There are no pages, no bands, and no layout |
| **Excel Display layout** | The report as it appears on the page, sheet by sheet |

---

## The matrix

| Feature | Print | PDF | Image | HTML | Excel Display layout | Excel Tabular | CSV |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **Page layout** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Page size and orientation | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Margins | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Page background colour | ❌ | ✅ | ✅ | ✅ | ⚠ | ❌ | ❌ |
| Bands and their order | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Page breaks | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Repeating headers | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| **Text** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠ | ⚠ |
| Fonts | ✅ | ✅ | ✅ | ⚠ | ✅ | ❌ | ❌ |
| Bold, italic, underline | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Text and fill colours | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Alignment | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Wrapping and growing to fit | ✅ | ✅ | ✅ | ✅ | ⚠ | ❌ | ❌ |
| Display formats | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠ | ⚠ |
| **Borders** | ✅ | ✅ | ✅ | ✅ | ⚠ | ❌ | ❌ |
| Border per side | ✅ | ✅ | ✅ | ✅ | ⚠ | ❌ | ❌ |
| Dashed and dotted styles | ✅ | ✅ | ✅ | ✅ | ⚠ | ❌ | ❌ |
| **Lines and shapes** | ✅ | ✅ | ✅ | ✅ | ⚠ | ❌ | ❌ |
| Rounded corners | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Images** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Transparency | ⚠ | ✅ | ✅ | ✅ | ⚠ | ❌ | ❌ |
| **Barcodes** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| **Charts** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| **Subbands** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Colours set by an expression | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| **Group totals** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Page numbers | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| **Real numbers and dates for sorting** | ❌ | ❌ | ❌ | ❌ | ⚠ | ✅ | ⚠ |
| **Page range** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| **Copy count** | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Output scale** | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Password protection** | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ |
| **Protect against editing** | ❌ | ⚠ | ❌ | ❌ | ✅ | ✅ | ❌ |
| **Write to a stream** | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ |
| **Several files out** | ❌ | ❌ | ✅ | ⚠ | ❌ | ❌ | ❌ |

---

## The notes behind the warnings

| Feature | Format | What actually happens |
|---|---|---|
| Page background colour | Print | Printers do not fill the paper. Use a shape if you need a background on paper |
| Page background colour | Excel Display layout | Applied per cell, so it can look slightly different at the edges |
| Protect against editing | PDF | Permissions (no printing, no copying …) are honoured by PDF viewers, but a tool that knows the user password can remove them |
| Password protection | Excel | Needs Excel 2007 SP3 or later. **Excel for the web cannot open encrypted files** |
| Protect against editing | Excel | Protect sheet / workbook stops accidental changes only — anyone can remove it by editing the file |
| Fonts | HTML | The reader's browser needs the font, or it substitutes one. Line breaks can then differ |
| Growing to fit | Excel Display layout | Row heights are approximated. A cell that grew a long way may not match exactly |
| Borders | Excel Display layout | Only the styles a spreadsheet has. Widths are approximated |
| Dashed and dotted | Excel Display layout | Mapped to the nearest spreadsheet equivalent |
| Lines and shapes | Excel Display layout | Drawn as cell borders and fills where possible. Diagonal lines are not |
| Transparency | Print | Depends on the printer driver. Some flatten it, some ignore it |
| Transparency | Excel Display layout | Flattened against the fill behind it |
| Display formats | Excel Tabular | The value is written as a real number or date. **Your format is not applied** unless the value mode says to |
| Display formats | CSV | Either the formatted text or the raw value, depending on the value mode |
| Real values for sorting | Excel Display layout | Cells hold text laid out to look like the page, so sorting and pivoting are limited |
| Real values for sorting | CSV | Raw values only if the value mode asks for them |
| Text | Excel Tabular · CSV | Column values only. Labels, headings, and totals that are part of the layout are not included |
| Several files out | HTML | One file by default; several when you set a page limit per file |

---

## Choosing a format

| The reader wants to | Use |
|---|---|
| Read it exactly as designed, on any machine | **PDF** |
| Hold it on paper | **Print** |
| Sort, filter, or pivot the numbers | **Excel Tabular** |
| See the printed page in a spreadsheet | **Excel Display layout** |
| Read it in a browser | **HTML** |
| Load it into another system | **CSV** |
| Put a page into a document or a message | **Image** |
| Print a receipt or a label roll on a thermal printer | **Monochrome (1-bit)** — below |

The one that gets chosen wrongly most often is Excel. **If the reader will do arithmetic with the
numbers, they want Tabular** — Layout gives them a picture of a report made of cells, which looks
right and cannot be used.

### Monochrome (1-bit)

The output for receipt and label printers: the **Image** column above, with three differences.

| | Monochrome (1-bit) |
|---|---|
| Colour | **Black or nothing.** Text, lines and barcodes go through a threshold; pictures are dithered. Pale colours can vanish — Verify Report warns (`BP3205`) |
| Size | Set in **printer dots** (576 for 80 mm paper), not by resolution and output scale |
| Direction | Can be **turned** (`Landscape` prints a long label across a narrow print head), **mirrored** or printed **negative** — on the way to the printer, not in the design |
| Out | 1-bit PNG or BMP, **ESC/POS · TSPL · ZPL · EPL2 · EZPL** printer commands in one file, or the **raw image bits** with a `.json` manifest |

Receipts with a continuous height and label rolls go out **only** this way — the **Print** column does
not apply to them. See [Thermal and Label Printers](Render-15-Thermal-And-Label-Printers).

---

## Two things no format does

| | |
|---|---|
| **A copy count on an export** | A file containing the same content three times is not three copies, it is a longer file. Make three files |
| **Editable output** | Every format is a finished document. Nothing round-trips back into a template |

---

**See also** — [Exporting](Studio-18-Exporting) ·
[Exporting from code](Render-06-Exporting) ·
[Page Range Syntax](Reference-12-Page-Range-Syntax)
