# External Data and Slot Data

**What this chapter covers** — designing a report against a column list with no database behind it,
importing rows from a file to design with, and Slot Data, which prints one band's rows in two or
more columns side by side.

The two subjects share a chapter because both are about arranging rows rather than fetching them.

---

## Part 1 — External data

An external data source holds the **column list only**. The rows come later — from a file while you
design, and from your application when the report runs for real.

### Why you would choose it

| | |
|---|---|
| The application already has the rows | It has them from its own query, its own service, its own cache |
| There is no database yet | Design against the columns you know you will have |
| The rows are not in a database at all | A spreadsheet, a feed, a calculation |
| The report must run anywhere with no setup | The five samples in `samples` work this way |

### Defining the columns

**Design ▸ Data Source…** opens **External Data — Column Specification**.

| | |
|---|---|
| **Column Name** | What fields and expressions refer to |
| **DataType** | The type the value arrives as |
| **Length** · **Decimals** | For text, and for decimal numbers |

**Add · Delete · Move Up · Move Down.**

> ⚠ **The order is part of the definition.** Rows imported from a file are matched to this list
> **by position** — first column to first column, regardless of what the file calls them. Inserting a
> column in the middle therefore shifts everything after it. The `#` beside each row is the same
> index the programmatic API uses, counting from `0`.

![The column specification for an external data source](images/studio-06-column-spec.png)

### Bringing in rows to design with

**Data ▸ Retrieve** opens **Retrieve External Data**.

| | |
|---|---|
| **Format** | Text · **CSV** · Excel · JSON |
| **File** | **Browse…** for it |
| **First row is header** | For CSV and Text |
| **Delimiter** | Comma · Tab · Semicolon · Pipe — for Text |
| **Encoding** | Auto-detect, or a specific one |
| **Sheet** | For Excel |
| **Root path** | For JSON, when the array is not at the top level |

A **preview of the first five rows, matched to the column list**, updates as you change the
settings. If it is empty or the values are in the wrong columns, the format or the delimiter is
wrong — fix it and watch the preview rather than pressing Retrieve to find out.

Press **Retrieve** and the rows are loaded.

**The settings are remembered per report**, so the next Retrieve on the same report offers the same
file and format.

> **The rows are not saved in the report.** They are there to design against. The `.bpt` file keeps
> the column list; a report opened tomorrow shows its structure and waits for rows again.

---

## Part 2 — Slot Data

Slot Data splits one band's rows into **columns that print side by side**, rather than one after
another.

### The problem it solves

A payslip: earnings down the left, deductions down the right, both from the same query, and the
first earning printing level with the first deduction.

Grouping cannot do this. A group prints one section after another, so earnings would fill the page
and deductions would follow underneath. Slot Data prints them **beside** each other.

### How it works

You define **slots**, each with a **condition**:

```
Slot 1    Type = "Income"
Slot 2    Type = "Expense"
```

Each row is tested against each condition and joins the slot whose condition it satisfies. Then each
element in the band is given a **Slot No** saying which slot it reads from.

Printing the band's first line takes **row 1 of slot 1** and **row 1 of slot 2** together. The second
line takes row 2 of each, and so on. The band repeats until the longest slot runs out; where one slot
is shorter than another, its side is simply blank.

### Setting it up

1. **Design ▸ Rows ▸ Slot Data…**
2. **Add** a slot, then **…** to write its condition — an expression that is true or false per row.
3. **Edit** and **Delete** change the list. **OK** applies it.
4. On the design surface, select each element and pick its slot from **Slot No** in the property panel.
   The list shows every slot with its condition. Select several elements to give them the same slot at once.

An element with no Slot No behaves as it always has, reading the row the band is on. To take an element
out of its slot, pick **(none)**. If an element names a slot that is no longer in Slot Data, the list
shows it as **(not defined)** and keeps it until you pick something else.

### What to watch for

| | |
|---|---|
| **Slots work within each group** | With grouping on, rows are split into slots separately inside every group — which is usually what a per-group form wants |
| **With no grouping, slots cover the whole dataset** | The report is treated as one group |
| **A row that satisfies no condition appears in no slot** | It is not an error, and it is not printed. Check the conditions cover everything you expect |
| **Conditions are not exclusive for you** | Every condition is tested against every row, so a row satisfying two conditions is printed in **both** slots. Write the conditions so that cannot happen unless you mean it |
| **Give every data element in the band a Slot No** | Leave one without, and it is that element which decides how many lines the band prints — the row count of the whole group, not the longest slot. Labels, lines and shapes do not count |
| **A total belongs to an element with no Slot No** | In a group footer, an element with a Slot No shows the last row of *that slot*. Totals for one side are easier written as a condition inside the sum: `Sum(Iif(Kind = "C", Amount, 0) for group 1)` |
| **To count rows within a group, use `RowOfGroup()`** | `Row()` and `GetRow()` number the rows of the **whole report** and do not start again in each group. A group that starts on row 38 would put its first row in the even slot. `RowOfGroup()` starts at 1 in every group |
| **A group total in a condition takes the whole group or none of it** | `Sum(x for group 1)` has the same value on every row of the group, so every row of that group lands in the same slot. Verify warns about it (`BP3304`), also when the total is hidden inside a computed value the condition uses |
| **Verify checks the conditions** | A condition that cannot be worked out puts no row in its slot. Verify reports it with the name `Slot n`, and so does the preview's error list when it happens while the report runs. See [Diagnostic Codes](Reference-14-Diagnostic-Codes), `BP3301`-`BP3305` |

### A worked example

`NorthwindBpt/nw-29-order-settlement-slip.bpt` prints one slip per order: everything charged on the
left, the discounts given on the right, and the net underneath. Both columns come from one query
that returns each kind of row with a `Kind` column to tell them apart, and the two slots test it:

```
Slot 1    Kind = "C"        the goods, at full price
Slot 2    Kind = "D"        the discounts
```

Order 10248 has nothing on the right because none of its lines were discounted. Order 10250 has
three lines on the left and two on the right, so the band prints three lines and leaves the last
one blank on the right.

### A second example: one list in two columns

`NorthwindBpt/nw-36-slot-by-row-of-group.bpt` groups products by category and prints each category
in two columns, odd rows on the left and even rows on the right:

```
Slot 1    Mod(RowOfGroup(1), 2) = 1
Slot 2    Mod(RowOfGroup(1), 2) = 0
```

Every category starts on the left, because `RowOfGroup(1)` starts at 1 again in each one.
`nw-37-slot-by-cumulative-sum.bpt` writes the same thing as `CumulativeSum(1 for group 1)` and prints
the same page.

---

**See also** — [Choosing a Data Source](Studio-04-Choosing-A-Data-Source) ·
[Retrieving Data](Studio-07-Retrieving-Data) ·
[Supplying Data Programmatically](Render-05-Supplying-Data-Programmatically)
