# Known Limitations

**What this chapter covers** — what BluePrint does not do in this version, and the differences in
output that are accepted rather than treated as faults.

Everything here is deliberate and documented so you can plan around it. If one of these blocks
something you need, it is worth telling us — several were left out for want of a real use case rather
than because they are impossible.

---

## Not in this version

| | Why, and what to do instead |
|---|---|
| **Nested subbands** | A subband prints a lookup dataset under each row of the main one, which covers a child table. A subband inside a subband is not supported. Restructure as two sibling subbands, or a second report |
| **A browser-based designer** | Studio and the designer control are Windows desktop software. Reports can be *produced* on Linux; they cannot be *designed* there |
| **Scheduling and delivery** | BluePrint produces a file or a printed page. Deciding when to run and where to send it belongs to your application or your scheduler |
| **OLAP and multidimensional sources** | Data comes from a query, from your code, or from a file. A crosstab report summarises rows; it does not read a cube |
| **Interactive charts** | A report is a page. There is nothing to hover over, click, or drill into |
| **Data entry** | Reports show data. There are no input controls, and the text formats do not restrict what anyone types |
| **Editable output** | Every format is a finished document. Nothing round-trips back into a template |
| **A copy count on exports** | A file containing the same content three times is a longer file, not three copies. Make three files |
| **Changing a report's type** | Canvas, label, and crosstab are laid out in fundamentally different ways. Create a new report |
| **More than two value axes on a chart** | Two is already the practical limit of what a reader can follow |
| **3D charts** | Left out on purpose. They make values harder to read, not easier |
| **Trend lines, error bars, chart annotations** | Not in this version |
| **Micro QR, MicroPDF417, Compact PDF417** | The full-size forms are supported; the reduced variants are not |
| **Translation of the built-in interface** | Studio and the designer's own dialogs are in English. Report *content* is in any language, including scripts that need proper word breaking |

---

## Accepted differences in output

These are real, small, and will not be changed. Knowing about them saves time when comparing two
machines.

### Text width can differ by a fraction of a pixel between platforms

The drawing library's platform builds can report glyph widths differing in the last fraction of a
pixel. **Pagination, line breaks, and positions are unaffected.** The visible effect is confined to
text that is shortened with an ellipsis — a long chart label may lose one character more or one fewer
on Linux than on Windows.

We tried removing it by rounding widths to whole pixels. That made other things worse and was
reverted.

### A report may look slightly different on a machine without your fonts

If a report names a font that is not available, a substitute is used, and a substitute has different
widths. That changes where lines break.

This is avoidable, and the fix is in your hands: ship the fonts with your application and tell
BluePrint to use that folder rather than whatever is installed. See [Fonts, Text and
Culture](Render-11-Fonts-Text-And-Culture).

### Excel in Display layout mode is an approximation

A spreadsheet is a grid of cells; a report page is not. Row heights, border widths, and diagonal
lines cannot be reproduced exactly. The details are in [Export Capability
Matrix](Reference-10-Export-Capability-Matrix).

If fidelity matters, use PDF. If usable numbers matter, use Excel in Tabular mode. Display layout mode is
for the case where somebody genuinely wants the page inside a spreadsheet.

### HTML depends on the reader's browser

Fonts must be available to the browser or it substitutes one, and line breaks then differ. Embedding
the images and the styles produces a single self-contained file, which removes every variable except
the fonts.

### Printing does not fill the page background

Printers do not paint the paper. A report with a background colour shows it in the preview, in PDF,
in an image, and in HTML, but not on paper. Use a shape sized to the page if you need a printed
background.

---

## Behaviour that surprises people but is correct

Worth listing, because these get reported as faults:

| | |
|---|---|
| **A missing value spreads.** `Quantity + 1` is blank when `Quantity` is empty | Anything else would hide the fact that data was missing. Write `Quantity ?? 0` when you want a substitute |
| **`Sum` of nothing is 0, but `Avg` of nothing is blank** | A total of nothing is nothing; an average of nothing is unknown, not zero |
| **Listing a page twice prints it once** | Page ranges select pages. Use a copy count to print something twice |
| **Pages always come out in ascending order** | Printers and duplex units need them that way. Print twice for a custom order |
| **Changing the printer can change the page count** | Only when the paper is left as *Default*, which means "ask the printer". Name the size to fix it |
| **Dark mode does not darken the report** | The report has to match what comes out of the printer |
| **A broken expression does not stop the report** | It prints a visible marker instead. A hundred-page report should not be lost to one typo — but check the diagnostics before delivering the file |
| **On Oracle, `{bp:Concat('', 'x')}` is empty** | Oracle treats empty text as missing everywhere, so joining it gives a missing value. Other databases give `x` |
| **`{bp:AddMonths}` is refused on SQLite and Oracle** | Neither can add months with the end-of-month rule every other database uses, and a function that quietly gives a different date is worse than one that refuses. Calculate the date in a report expression |
| **Preview SQL shows `@Name` for Oracle** | Oracle's `:Name` placeholders are written at the moment the query runs, after the preview |

---

## Reporting something

If you hit a limit that is not listed here, or one of these is a genuine blocker for you, say so.
The distinction that helps most is between **"this cannot work at all"** and **"this is awkward"** —
both are worth hearing, and they get handled differently.

---

**See also** — [Frequently Asked Questions](Appendix-03-FAQ) ·
[Troubleshooting](Appendix-02-Troubleshooting) ·
[Export Capability Matrix](Reference-10-Export-Capability-Matrix)
