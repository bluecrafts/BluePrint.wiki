# Page Setup and Printing

**What this chapter covers** — choosing paper and margins, selecting a printer, and printing all or
part of a report from Studio.

**You need** — a report open in Studio and at least one printer installed.

---

## Page setup

Page settings belong to the report and are saved with it, so a report prints the same way on every
machine that opens it.

| Setting | Where | Notes |
|---|---|---|
| Paper size | Property panel, report level | *Default* means "ask the selected printer". **Roll 80 mm** and **Roll 58 mm** are for receipt printers |
| Height | Property panel, report level | **Fixed**, or **Continuous (roll paper)** — one page as long as the content. See [Receipts and Label Rolls](Studio-19-Receipts-And-Label-Rolls) |
| Orientation | Property panel, report level | *Default* means "ask the selected printer". Locked to Portrait on a continuous page |
| Margins | Property panel, report level | Set per side |
| Page background | Property panel, report level | Applies to preview, PDF, HTML, and image output |
| Output scale | **Preview ▸ Scaling** | Shrinks or enlarges the whole page |

When paper size or orientation is left at *Default*, the value comes from the printer you have
selected. Choosing a different printer can therefore change the paper size, and with it the number
of pages in the report.

## Choosing a printer

The printer is chosen from the **printer button on the toolbar**, not from the Print dialog. After
you pick one, the preview re-lays the report out for that printer's paper, so what you see is what
will come out.

Duplex, tray, and colour settings live behind **Printer Settings…** in that same printer list,
which opens the standard Windows printer dialog.

## Printing

Choose **Preview ▸ Print**. The Print dialog opens.

> ⚠ A receipt with a **continuous** height, or a label roll printed **one row per page**, does not
> print through a printer driver — Print tells you so. Export it as **Monochrome (1-bit)** instead;
> see [Receipts and Label Rolls](Studio-19-Receipts-And-Label-Rolls#getting-it-to-the-printer).

![The Print dialog, showing the page range box](images/studio-16-print-dialog.png)

| Control | What it does |
|---|---|
| **Printer** | Shows the printer you selected on the toolbar. Read-only here |
| **All** | Prints every page |
| **Current page** | Prints the page shown in the preview |
| **Pages** | Prints only the pages you type. See below |
| Summary line | Reads `N pages will be printed.` and updates as you type |

### Typing a page range

The **Pages** box accepts single pages, ranges, and open-ended ranges:

```
3               page 3 only
1,3,5           pages 1, 3 and 5
2-6             pages 2 through 6
5-              page 5 to the last page
-4              page 1 through 4
1,3,7-9         any combination
```

Pages always print in ascending order, and a page you list twice is still printed once. The
complete set of rules — including the alternative separator, out-of-range values, and reversed
ranges — is in [Page Range Syntax](Reference-12-Page-Range-Syntax).

### Why the printer cannot be changed in the Print dialog

Changing the printer can change the paper size, which changes how the report is laid out and how
many pages it has. A page range you typed while the report had 12 pages would then point at
different content. Selecting the printer first, on the toolbar, means the page count you see in the
preview is the page count you are printing from.

## Exporting part of a report

The same page ranges work when exporting, with two exceptions:

| Format | Page range |
|---|---|
| PDF | Supported |
| Image | Supported — the original page numbers stay in the file names |
| HTML | Supported |
| Excel, Display layout mode | Supported |
| Excel, Tabular mode | Not applicable — there are no pages |
| CSV | Not applicable — there are no pages |

Export has no copy count. A file containing the same content three times is not three copies, it is
a longer file; make three files instead.

---

**See also** — [What Is BluePrint](Start-01-What-Is-BluePrint) ·
[Page Range Syntax](Reference-12-Page-Range-Syntax)
