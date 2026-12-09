# Page Range Syntax

**What this chapter covers** — the text you type wherever BluePrint asks which pages to produce:
the Print dialog, and the page-range option of every export that supports one.

---

## What you can type

| You type | Meaning |
|---|---|
| `3` | one page |
| `1,3,5` | several pages |
| `2-6` | a range, both ends included |
| `5-` | that page through the last page |
| `-4` | page 1 through that page |
| `1,3,7-9` | any mixture of the above |

Pages are numbered from **1**. Spaces are ignored, so `1, 3 - 5` is the same as `1,3-5`. A
semicolon works as well as a comma, for keyboards and locales where that is easier: `1;3;5`.

## What you get back

| You type, in a 12-page report | You get |
|---|---|
| `2-6` | 2, 3, 4, 5, 6 |
| `5-` | 5 through 12 |
| `-4` | 1, 2, 3, 4 |
| `5,1,3` | 1, 3, 5 — always in ascending order |
| `9-5` | 5 through 9 — a backwards range is read as the range it describes |
| `5-999` | 5 through 12 — anything past the last page is trimmed |
| `1-5,3,4-8` | 1 through 8 — overlaps are merged, nothing is printed twice |

Two rules are worth remembering because they surprise people:

- **The order you type does not change the order you get.** Pages always come out in ascending
  order, because printers and duplex units need them that way. To print pages in a custom order,
  print more than once.
- **Listing a page twice does not print it twice.** Use a copy count for that.

## What is rejected

| Problem | What happens |
|---|---|
| `0`, `1-a`, `1..5`, a bare `-` | Rejected as you type it |
| Nothing typed at all | Rejected — choose *All* instead |
| A range entirely past the end, such as `50-60` in a 12-page report | Accepted as text, but reported as an error when you print or export, because it selects no pages |

## Where page ranges apply

| Output | Page range | Copies |
|---|---|---|
| Print | Yes | Yes |
| PDF | Yes | No |
| Image | Yes — the original page numbers stay in the file names | No |
| HTML | Yes — a per-file page limit counts only the pages you selected | No |
| Excel, Display layout mode | Yes | No |
| Excel, Tabular mode | No — the output has no pages | No |
| CSV | No — the output has no pages | No |

Exporting has no copy count. A file containing the same content three times is not three copies; it
is a longer file. Make three files instead.

## Two selections you cannot type

These are available when printing from your own application code, but there is no box for them in
the Print dialog:

| Selection | Meaning |
|---|---|
| **Odd or even pages only** | Filters by the printed page number, not by position in your list |
| **Reverse order** | Produces the selected pages from last to first |

They are applied after your list has been read, trimmed to the report, sorted, and de-duplicated:
first the odd or even filter, then the reversal. In a 10-page report, `2-8` limited to odd pages and
reversed produces 7, 5, 3.

Together they cover two-sided printing on a printer with no duplex unit: print the odd pages, turn
the stack over, then print the even pages in reverse.

---

**See also** — [Page Setup and Printing](Studio-16-Page-Setup-And-Printing) ·
[What Is BluePrint](Start-01-What-Is-BluePrint)
