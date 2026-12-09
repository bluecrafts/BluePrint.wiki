# Receipts and Label Rolls

**What this chapter covers** — designing for thermal printers that print on a roll: receipts whose
length follows the items, and rolls of labels printed one row at a time. Also how these reports reach
the printer, because it is not through the Print button.

**You need** — a canvas report for a receipt, or a label report for a label roll.

---

## Two kinds of roll

| Printer | Paper | Report type | Setting |
|---|---|---|---|
| **Receipt printer** — point of sale, kitchen, queue tickets | A continuous roll, 80 mm or 58 mm wide. The receipt is cut wherever it ends | Canvas | **Height ▸ Continuous (roll paper)** |
| **Label printer** | A roll of labels with a gap between rows, one or more labels across | Label | **Pages ▸ One row per page (roll)** |

Both print in black and nothing else, a dot at a time. That is why they are handled differently from
an office printer — see [Getting it to the printer](#getting-it-to-the-printer).

---

## Designing a receipt

Open the **Report** settings in the property panel.

1. **Size** — choose **Roll 80 mm (72 mm printable)** or **Roll 58 mm (48 mm printable)**.
   - The width is the **printable** width, not the width of the paper. An 80 mm printer has a print head
     72 mm wide, and the image starts at its left edge.
   - Choosing a roll sets the left and right margins to 0 for you. A margin here would only push the
     content off the print head.
2. **Height** — choose **Continuous (roll paper)**.
   - **Orientation** switches to Portrait and is locked. A roll has one direction; Landscape would turn
     the 200 mm design height into the width.
   - The paper height now means only *how tall the design area is*. The size line under **Size** reads
     `7.2 cm wide, design height 20 cm`, and on custom paper the height box is labelled **Design H:**.

![A receipt in the designer, with the Continues… marker under the last band](images/studio-19-receipt-designer.png)

A dashed line marked **Continues…** sits under the last band. It is there to say that this is *not*
the bottom of the paper: the printed receipt ends where the content ends.

### What changes when the page is continuous

| | Fixed page | Continuous page |
|---|---|---|
| Pages | As many as the data needs | **Always one**, as long as the content |
| Page footer | At the bottom of every page | Straight after the content. Not printed if **PrintOnLastPage** is cleared, because the only page is also the last |
| Content wider than the paper | Continues on a second page across | **Cut off** — there is only one page across |
| New Page Before · Print At Bottom · Reset Page Number · Padding Full Page | Work as usual | **No effect** — there is no page bottom to reach |

Design to the width, keep the font at 7 pt or larger, and use dark colours only (see
[Checks](#checks)).

---

## Designing a label roll

Make a label report as usual — label size, labels per row, gaps — then in the **Label** settings set
**Pages** to **One row per page (roll)**.

- Each page is **one row of labels**, sized from the label size, the gaps and the margins. **Size** and
  **Orientation** are greyed out because the paper size is not used.
- The last row keeps its empty labels blank, because the roll still moves a whole row.
- The gap between rows is not part of the page. The printer finds it with its gap sensor.

The preview shows one page per row, so you can check every label before printing.

---

## Getting it to the printer

> ⚠ **Receipts and label rolls cannot be printed through a Windows printer driver.** **Print** shows
> *Cannot Print Continuous Page* (or *Cannot Print Roll Labels*) instead of sending anything.

A driver prints onto the paper size it knows, and every driver handles a long page differently —
shifted, cut short, or wrapped. Printers like these are driven with their own command languages
instead, and that is what BluePrint produces.

**Preview ▸ Export ▸ Image**, then **Color ▸ Monochrome (1-bit)**. For a receipt or a label roll the
dialog opens on Monochrome already.

![The image export options with Monochrome (1-bit) selected](images/studio-18-export-mono.png)

| Save as | For | File |
|---|---|---|
| **PNG (1-bit)** · **BMP (1-bit)** | Checking the result, or a program that prints images | One file per page |
| **ESC/POS commands** | Receipt printers — almost every 58 mm and 80 mm model | One `.bin` file: the image, a short paper feed, and a cut at the end |
| **TSPL commands** | Label printers that speak TSPL | One `.prn` file, one label row after another |
| **ZPL commands** | Label printers that speak ZPL | One `.zpl` text file, one label row after another |
| **EPL2 commands** | Label printers that speak EPL2, or a printer set to EPL mode | One `.prn` file, one label row after another |
| **EZPL commands** | Godex label printers | One `.prn` file, one label row after another |
| **Raw 1-bit image** | A program that adds its own printer commands | The image bits only (`.raw`) plus a `.json` file that describes every page. Four more settings appear: **Bit 1 means**, **Bit order**, **Row alignment** and **Files** |

**Width (dots)** must match the printer:

| Paper | Printer resolution | Width (dots) |
|---|---|---:|
| 80 mm | 203 DPI (most models) | **576** |
| 80 mm | 180 DPI | 512 |
| 58 mm | 203 DPI | 384 |
| Labels | 203 DPI | leave **blank** — the width follows the label row |

**Threshold** decides what turns black: anything darker than the value prints. The default, **176**,
keeps light grey text. Raise it if pale text disappears, lower it if shading fills in.

![The receipt as a 1-bit image, 576 dots wide](images/studio-19-receipt-output.png)

### Sending the file

The command files go to the printer **unchanged**, as raw data:

```
copy /b receipt.bin \\SHOP-PC\ReceiptPrinter
```

That copies to a printer shared from another computer. A network printer usually also accepts the
file on TCP port 9100. Your own application can do the same from code — see [Thermal and Label
Printers](Render-15-Thermal-And-Label-Printers).

### When you need the Windows driver after all

Design the report as an ordinary **Fixed** page on the paper size the driver offers — for example an
80 mm driver's long custom paper. The driver then prints only as far as the content reaches and cuts
according to its own settings, like any other printer.

---

## Checks

**Design ▸ Verify Report** looks for the mistakes that are easy to make here:

| Code | Means |
|---|---|
| `BP3201` ⚠ | An option that has no effect on a continuous page — New Page Before, Print At Bottom, Reset Page Number, Padding Full Page |
| `BP3202` ⚠ | An element reaches past the right edge of the paper and will be cut off |
| `BP3203` ❌ | Continuous height on a label or crosstab report. Use **Pages ▸ One row per page** for labels |
| `BP3204` ❌ | Continuous height with the paper size left at *Default*. Choose a roll size |
| `BP3205` ⚠ | Text in a colour too light to print — a thermal printer prints black or nothing |

The full list is in [Diagnostic Codes](Reference-14-Diagnostic-Codes).

---

**See also** — [Report Types in Depth](Studio-15-Report-Types-In-Depth) ·
[Page Setup and Printing](Studio-16-Page-Setup-And-Printing) · [Exporting](Studio-18-Exporting)
