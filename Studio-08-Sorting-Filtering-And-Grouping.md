# Sorting, Filtering and Grouping

**What this chapter covers** — choosing which rows print and in what order, breaking them into
groups, and totalling each group.

All three live under **Design ▸ Rows**, and all three belong to the report rather than to the
session, so they are saved with it.

---

## The order things happen in

This is the whole chapter in four lines, and it explains most surprising results:

**1.** The rows arrive · **2.** The **filter** removes some · **3.** The rest are **sorted** ·
**4.** **Groups** are formed by walking the sorted rows

Two consequences follow:

- **A filter changes every total.** Totals count what is left, not what the query returned.
- **Sorting decides grouping.** Groups are formed by breaking wherever the grouping value changes,
  so if the sort does not bring equal values together, one group breaks into several.

---

## Sorting

**Design ▸ Rows ▸ Sort…** opens **Sort Order**.

**Available Columns** on the left, the sort keys on the right. **Add** and **Remove** move columns
between them; **Move Up** and **Move Down** decide which key is applied first.

Each key has a **Direction** you click to toggle between ascending and descending.

Sorting more than one column works as you would expect: the second key breaks ties in the first.

> **Sorting happens after the rows arrive, not in the database.** A query with its own `ORDER BY`
> and a sort here will both run, and this one wins. Prefer sorting in the query when the database
> can do it — for large results it is the faster of the two — and use this when the order depends on
> something the query cannot express.

### Put the whole order here, in one place

A group band can carry its own **Sort within the group**, but you rarely need it. Set the entire
order here instead: same output, and faster on large reports because the rows are sorted once
rather than again inside every group.

List the grouping columns first, outermost group leftmost, then whatever you want the rows inside
the innermost group ordered by:

```
ShipCountry, ShipCity, CustomerID, Freight
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^  ^^^^^^^
        the three groups           inside the innermost group
```

…and leave **Sort within the group** empty on every group band.

> **Get the order of the columns right.** The grouping columns must come first and in the order of
> the levels. Put `Freight` before `CustomerID` and the CustomerID groups will break apart — Verify will warn you
> when that happens.

**When you do still want *Sort within the group*:** when the inside of one level has to run the
opposite way from what the report sort already sets, or when whoever uses the report can change the
grouping but not the report sort.

### Sorting on a computed value

A sort key can name a **Computed** element instead of a column. The expression is worked out for
every row first, then the rows are sorted on the result.

### Text is sorted for reading, not by character code

Names in any language come out in the order a person would expect, rather than the order their
character codes happen to fall in. Upper and lower case make no difference, and the order is the same
on every computer.

The only choice is what happens to **hyphens and apostrophes**. Set it with **Text sort** in the
report's property panel (click an empty part of the design surface, then look in the **Layout**
group):

| Text sort | Result |
|---|---|
| **Standard** | Hyphens and apostrophes count as symbols and come first: `-abc` · `abc` · `co-op` · `coop` |
| **Windows word sort** | They are skipped, as Windows sorts words: `abc` · `-abc` · `coop` · `co-op`. Use it when the report must match the order of an existing Windows application |
| **(host default: …)** | The report does not choose. It uses the default of the program that prints it, which is named in brackets. In Studio that is **Standard** |

The choice is saved in the report, so it sorts the same way wherever it is printed. To start every
new report with one of these, see
[Options and Preferences](Studio-03-Options-And-Preferences#general).

---

## Filtering

**Design ▸ Rows ▸ Filter…** takes an expression that is true or false for each row. Rows for which
it is true are kept.

```
Freight > 0
Region = "WA"
UnitsInStock <= ReorderLevel
Year(OrderDate) = 1997
```

The expression can use anything a Computed element can — see [Expressions in the
Designer](Studio-14-Expressions-In-The-Designer).

> ⚠ **Filtered rows are gone for good.** Nothing later in the report can see them: not a total, not
> a count, not a chart. That is usually exactly what you want — a report of unpaid invoices should
> total the unpaid ones — but it is the reason a total here disagrees with the same total in the
> database.

**Filter in the query where you can.** A filter here fetches every row and then discards some; a
`WHERE` clause never fetches them. On a large table the difference is substantial. Filter here when
the test needs something only the report knows.

`NorthwindBpt/nw-27-client-side-filter.bpt` is the same thing done both ways: its query has no
`WHERE` clause at all and returns every product, and the filter keeps the eighteen worth printing.
Compare it with `nw-22-reorder-list-by-supplier.bpt`, which asks the database the same question.

> A column that is a yes/no flag in the database is worth turning into a number in the query -
> `CASE WHEN Discontinued = 0 THEN 0 ELSE 1 END` - before a filter tests it. Databases disagree
> about what a boolean column returns, and the filter would then mean different things on different
> ones.

---

## Grouping

A group breaks the rows into sections, each with its own heading and its own totals.

### Creating one

**Design ▸ Rows ▸ Create Group…** opens **Group Columns**: choose the columns to break on, in
order, the same way as the sort dialog.

Two bands appear:

| | Prints |
|---|---|
| **Group Header** | Before the first row of each group |
| **Group Footer** | After the last row of each group |

Put the grouping value in the header and the totals in the footer.

### Several levels

Create another group and it nests inside the first. **Group 1 is the outermost.**

```
Group Header 1        Region
  Group Header 2      Salesperson
    Detail            one row
  Group Footer 2      total for the salesperson
Group Footer 1        total for the region
```

The band bar down the left of the design surface shows the level against each band, so the nesting
is visible while you work.

### Totals

Put a **Computed** element in a group footer and give it an aggregate with a **scope**:

```
Sum(Freight for group 1)     the outermost group
Sum(Freight for group 2)     the one inside it
Sum(Freight for all)         the whole report
Count(1 for group 1)         how many rows in the group
```

> ⚠ **The scope decides the answer — not the band the element sits in.** `Sum(Freight)` with no
> scope means `for all`, so a group footer containing it shows the report total against every group,
> with nothing to suggest anything is wrong. Always write the scope.

`GroupNumber()` gives the number of the current group, counting from 1.

### Deleting one

**Design ▸ Rows ▸ Delete Group**, or right-click the band.

You are shown exactly what will happen before anything is removed: which bands go, how many elements
are in each, and — if the group has other groups nested inside it — which levels are **promoted** to
take its place.

Expressions elsewhere in the report that refer to the level being deleted are listed too, so a
`Sum(... for group 2)` somewhere else does not quietly start meaning something different.

### Group settings

Select a group band and the property panel offers:

| | |
|---|---|
| **Group level** | Which level it belongs to, 1 being outermost |
| **Columns the group breaks on** | The same list as the dialog |
| **Sort within the group** | An order applied to the rows inside each group. Usually best left empty — see [Put the whole order here](#put-the-whole-order-here-in-one-place) |
| **Never leave the heading alone at the foot of a page** | Move the heading to the next page rather than print it by itself |
| **Restart page numbers at each group** | For statements printed one customer at a time. `Page()` starts again at 1 for each group; for "Page 1 of 2" use `GroupTotalPages()`, because `TotalPages()` still counts the whole report |

---

## Worked example

`NorthwindBpt/nw-04-employee-sales-by-country.bpt` has two levels — country, then employee —
with a subtotal in each footer and a grand total in the report footer. Open it and change one thing
at a time to see how each setting shows up in the output.

---

**See also** — [Bands and the Design Canvas](Studio-10-Bands-And-The-Design-Canvas) ·
[Expressions in the Designer](Studio-14-Expressions-In-The-Designer) ·
[Built-in Functions](Reference-04-Built-In-Functions)
