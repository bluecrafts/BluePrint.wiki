# Glossary

**What this chapter covers** — the terms used throughout this manual, defined.

---

**Aggregate**
: A calculation across several rows rather than within one — a total, a count, an average. Every
aggregate has a **scope** that says which rows it covers.

**Application identifier**
: A code in brackets that introduces one part of a GS1 barcode, as in `(01)`. See [Barcode
Reference](Reference-06-Barcodes).

**Band**
: A horizontal strip of a report that prints at a defined moment — once at the start, at the top of
every page, once per row, and so on. Bands hold elements. Also called a **section** in the template
file.

**Base directory**
: The folder a template's relative image paths are resolved against. Set automatically when a
template is loaded from a file.

**Canvas report**
: The free-form report type, laid out in bands. The other two are **label** and **crosstab**.

**Category**
: On a chart, what the horizontal axis is divided by.

**Check digit**
: An extra digit at the end of a barcode number, worked out from the others, that lets a scanner
detect a misread.

**Clear margin**
: The blank space a barcode needs around it so that a scanner can find its edges. Taken from inside
the element's box, and counted as part of the barcode when it is aligned. Called **Quiet Zone** in
the property panel.

**Computed element**
: An element that shows the result of an expression rather than a column.

**Crosstab report**
: A report type that arranges data into a matrix, with values summarised where a row and a column
meet.

**Culture**
: The language and regional conventions used to format numbers, dates, and names of days and
months. Set on the report, not taken from the machine.

**Dataset**
: The set of rows a report works with. A report has one main dataset and may have several **lookup
datasets**.

**Detail band**
: The band that prints once for every row.

**Display format**
: Text that controls how a value is written out. It changes the appearance, never the value. See
[Display Format Reference](Reference-05-Display-Formats).

**Element**
: Anything placed in a band — a label, a field, an image, a line, a barcode, a chart.

**Expression**
: A formula written in BluePrint's own small language, used wherever a report needs a value worked
out rather than fixed. See [Expression
Language](Reference-02-Expression-Language).

**Field element**
: An element that shows the value of one column.

**Filter**
: An expression evaluated once per row, after the rows arrive. Rows for which it is not true are
dropped before layout, so they are invisible to totals and to the page count.

**Grapheme**
: A character as a reader sees it, which may be several stored characters — a Thai consonant with its
vowel and tone mark. The `G` functions count these.

**Group**
: A break in the report where rows sharing a value are gathered, with their own heading, footer, and
totals. Groups nest, and level 1 is the outermost.

**Growing to fit**
: An element or band getting taller to hold its contents. Distinct from **wrapping**, which is text
moving to the next line.

**Label report**
: A report type that repeats one small layout across a sheet, for sticky labels.

**Layout**
: The process of turning rows into pages: measuring text, growing bands, breaking pages.

**Lookup dataset**
: A second query, keyed against a value from the current row. Used by the lookup functions and by
subband elements.

**Modules**
: The narrowest bars and squares a barcode is built from. Barcode sizes and clear margins are
measured in them.

**No value**
: The absence of data, distinct from empty text and from zero. Prints as a blank, and spreads through
a calculation. See [Data Types and Missing
Values](Reference-03-Data-Types-And-Null-Behavior).

**Output scale**
: A factor applied to the whole report, changing how large the content is drawn on the paper. Distinct
from **zoom**, which only changes how large it appears on screen.

**Padding**
: The space between an element's frame and its content, set per side in the **Padding** group of the
property panel. Not to be confused with **PaddingFullPage**, which fills the last page with blank rows.

**Page range**
: The text that says which pages to print or export. See [Page Range
Syntax](Reference-12-Page-Range-Syntax).

**Placeholder**
: What appears in place of a value that could not be worked out — the expression in square brackets.
A visible marker rather than a silent blank.

**Portable SQL function**
: A function written inside `{bp:…}` in a query, such as `{bp:Year(OrderDate)}`, that BluePrint
writes the way the connected database expects when the query runs. See [Portable SQL
Functions](Reference-13-Portable-SQL-Functions).

**Provider**
: The object that hands rows to a report. Either one of BluePrint's, or one you write.

**Scope**
: Which rows an aggregate covers: the whole report, the current group at a level, or the current
page.

**Section**
: What a band is called in the template file.

**Series**
: One set of values on a chart, drawn as one line, or one colour of bar.

**Slot**
: One of several streams a band's rows are split into, each selected by its own condition. Elements
say which slot they read with a **slot number**. Used for forms with side-by-side columns fed from
different rows — a payslip with earnings on the left and deductions on the right.

**Slot data**
: The table of conditions that defines the slots.

**Subband**
: An element that repeats a small layout for each row of a lookup dataset — a child table under each
row of the main one.

**Symbology**
: The kind of barcode — Code 128, QR Code, and the rest.

**Template**
: A report definition: layout, query, and formatting, with no data. Saved as a `.bpt` file.

**Tabular mode**
: The Excel export that produces a plain data table with real numbers and dates. The alternative is
**Display layout mode**, which reproduces the printed page.

**Wrapping**
: Text moving to the next line rather than being cut at the right edge. Distinct from **growing to
fit**.

**Zoom**
: How large the report appears on screen. Changes nothing about the report itself.

---

**See also** — [Core Concepts](Start-06-Core-Concepts) ·
[Frequently Asked Questions](Appendix-03-FAQ)
