# Creating and Opening Reports

**What this chapter covers** — the New Report wizard, opening and saving, and working with more than
one report at a time.

---

## New Report

**File ▸ New**, or the **New** button. Two steps, and the first one cannot be changed afterwards.

![The New Report wizard, step 1](images/studio-02-new-report.png)

### Step 1 — the report type

| | Lays out | Choose it for |
|---|---|---|
| **Canvas — Tabular Layout** | Column headings in Page Header, one row of fields repeating in Detail | Lists, statements, anything that reads like a table |
| **Canvas — Form Layout** | Label and field in pairs, stacked down the Detail band | Record cards, forms, one-per-page documents |
| **Label** | One block repeated across and down a sheet | Address labels, barcode stickers, badges |
| **CrossTab** | A matrix built from fields you drag into Row, Column, and Value zones | Totals by two things at once |

The two Canvas entries produce the **same report type**; they differ only in how the first elements
are arranged for you. You can rework either into the other by hand afterwards.

> ⚠ **The report type is fixed once the report is created.** Canvas, Label, and Crosstab lay out
> pages in fundamentally different ways, so there is no conversion between them. Choosing wrongly
> costs you the layout, not the data — the query and the column list can be copied across.

### Step 2 — where the rows come from

| | |
|---|---|
| **Quick Select** | Pick tables and columns from the database and let Studio write the SQL |
| **SQL** | Write the query yourself, with retrieval arguments if you need them |
| **External Data** | Define the columns in advance and supply the rows later, from a file or from code. **No database needed** |

Quick Select and SQL both need a database connection — see [Connecting to a
Database](Studio-05-Connecting-To-A-Database). External Data needs nothing, which is why every
sample directly in the `samples` folder uses it.

Finishing the wizard lays out a first set of elements from the columns you chose. That is a starting
point, not a decision: move, delete, and add whatever you like.

---

## Opening

| | |
|---|---|
| **File ▸ Open…** | Pick a `.bpt` file |
| **File ▸ Recent** | The reports you opened lately, by file name. The full path is in the tooltip |

A report whose file has been moved or deleted stays in the Recent list, and choosing it tells you
the file is missing rather than failing quietly.

---

## Saving

| | |
|---|---|
| **File ▸ Save** | Saves back to the same file. A report that has never been saved asks for a name |
| **File ▸ Save As…** | Saves to a new file and continues working in that one |

Reports are saved as `.bpt` — a text file — so they compare and merge in version control like source
code does.

### What is not in the file

**No connection string, and no password.** The report records *which* data source it wants and the
query to run; the connection itself is a profile on the machine, or a string your application
supplies. Sending someone a `.bpt` never sends them your database credentials.

**No data.** Rows fetched with Retrieve are for designing against; they are not written to the file.

---

## Working with several reports

Each open report has its own tab, and its own selection, zoom, and fetched rows. Switching tabs
switches all of it.

**A report with unsaved changes shows a dot where its tab's close button would be.** Point at the
dot and the close button comes back.

Closing a report with unsaved changes asks whether to save, and offers Cancel. Closing Studio asks
once for each report that still has changes, bringing each one to the front as it asks, so you can
see what you are answering about.

---

## Where to go next

| | |
|---|---|
| The rows | [Choosing a Data Source](Studio-04-Choosing-A-Data-Source) |
| The layout | [Bands and the Design Canvas](Studio-10-Bands-And-The-Design-Canvas) |
| Grid, snapping, and other preferences | [Options and Preferences](Studio-03-Options-And-Preferences) |

---

**See also** — [The Studio Window](Studio-01-The-Studio-Window) ·
[Report Types in Depth](Studio-15-Report-Types-In-Depth) ·
[The `.bpt` File Format](Reference-01-BPT-File-Format)
