# Expressions in the Designer

**What this chapter covers** — the expression editor, finding functions and columns, the two ways of
writing the same call, and how mistakes are reported.

The language itself is in [Expression Language](Reference-02-Expression-Language)
and every function is in [Built-in Functions](Reference-04-Built-In-Functions).
This chapter is about writing them in Studio.

---

## Where expressions appear

| | |
|---|---|
| A **Computed** element | Its whole content |
| A **Barcode** | What to encode |
| **Visible only when…** | On any element |
| **Text colour · Fill colour · Border colour** | Behind the `[fx]` button |
| **Filter** | Which rows to keep |
| **Sort** and **group** keys | What to order and break on |
| A **Slot Data** condition | Which rows go in which slot |
| A **subband's** link key | What to match the child rows against |

All of them open the same editor.

---

## The editor

Four parts:

| | |
|---|---|
| **Expression** | Where you type. It takes as many lines as you like |
| **Expression DBType** | The type the result will be — worked out as you type |
| **Function** | Every built-in function, with its signature |
| **Columns / Compute / Arguments** | The report's columns, its named Computed elements, and its retrieval arguments — shown as `@StartDate  (argument · Date)` |

![Expression editor](images/studio-14-expression-editor.png)

Below the editor are buttons for the operators — `+ - * / ( )` and the rest — for when it is quicker
to press one than to reach for the keyboard.

**Double-click anything in the Function or Columns list to insert it.** That is the reliable way to
get a name right: column names, function names, and argument order all come from the report and the
catalogue rather than from memory. A column goes in as `[Name]`, a retrieval argument as `@Name`.

Retrieval arguments are available in every expression, including the elements inside a SubBand. See
[Referring to a retrieval argument](Reference-02-Expression-Language#referring-to-a-retrieval-argument).

### The type is worked out as you type

**Expression DBType** shows what the expression will produce, updated as you go. It is the quickest
check that an expression means what you think:

```
UnitPrice * Quantity            Decimal
Left(CustomerName, 20)          String
OrderDate                       DateTime
Freight > 500                   Boolean
```

A colour expression that says `Decimal` is not going to produce a colour, and you can see that
before you close the dialog.

### Checking an expression

**Verify** in the editor checks the expression on its own and says what is wrong, with a code:

```
BP1001: Line 1, Column 9: Unexpected token '' (EndOfFile)   it cannot be read
BP1002: Unknown column or compute field: [Amountx]          a name is not known
BP1002: Unknown function: fr_cnv_textdate_to_text()         a function is not known
```

The Property Panel shows the same result under **Expression** as you type, and **Design ▸ Verify
Report** lists it for every expression in the report. All three use one check, so they never
disagree.

An unknown function is usually one that came across from another reporting tool and has no
equivalent yet — write it with the built-in functions, or have it added as a function of your own.

---

## Two ways to write the same thing

Any function can be written either way:

```
Trim(CustomerName)         is the same as    CustomerName.Trim()
Right(CustomerID, 3)       is the same as    CustomerID.Right(3)
Year(OrderDate)            is the same as    OrderDate.Year()
```

**`x.F(a)` means exactly `F(x, a)`** — the value in front becomes the first argument. There is no
difference in behaviour, in speed, or in what is stored in the file.

The second form reads better when calls are nested:

```
Upper(Trim(Left(CustomerName, 20)))
CustomerName.Left(20).Trim().Upper()
```

Use whichever is clearer for the expression in front of you.

---

## When something is wrong

### While you type

The editor checks as you go and shows the problem in a panel under the box — what is wrong and
where. **OK stays available**: you are not trapped in the dialog by a half-finished expression, and
you can copy the message out with right-click ▸ Copy.

Common ones:

| | |
|---|---|
| A name that is not a column or a function | Check the spelling against the lists |
| Not enough arguments | The signature is shown in the Function list |
| A bracket left open | The message says where |

### While the report runs

Some things cannot be known until there are rows — a value that turns out to be missing, a division
by a zero that only appears on one row.

**One row failing never stops the report.** The cell shows the expression in brackets, like
`[=UnitPrice*Qty]`, so the output tells you both that something went wrong and exactly where. The
detail goes to the error list.

> That placeholder is deliberate. A blank cell would be indistinguishable from a genuinely empty
> value, and the report would be quietly wrong instead of obviously wrong.

An expression that uses `@Name` shows the same placeholder when the report has data but no
argument values — for example after you change an argument's type in **Retrieval Arguments**
without retrieving again. The error list says `Retrieval argument values are not available`;
**Rows → Retrieve** fixes it.

---

## Verify Report

**Design ▸ Verify Report** checks the whole report at once, without running it, and lists everything
it finds:

- Expressions that cannot be read, or that use a name the report does not know
- Fields bound to columns that are not in the data
- Two elements with the same name
- Groups that break on a column the rows are not sorted by
- Subbands whose dataset, link key, link column, or contents are not right
- Charts that are set up in a way that cannot work, or will not look as intended
- Mistakes inside portable SQL `{bp:…}`, with their line and column

Each entry in the list shows its **severity**, a **code** such as `BP4406`, and a **message**:

| | |
|---|---|
| **Error** (red) | Must be fixed before the report is right |
| **Warning** (yellow) | The report still prints; BluePrint made a sensible choice for you |

Double-click an entry to select the element it belongs to. **Copy** (Ctrl+C) copies the selected
entries as text, codes included, ready for an email or a ticket. When nothing is found, Verify says
so with `BP0000 — Verify passed: no issues found.`

What each code means and what to do about it: [Diagnostic Codes](Reference-14-Diagnostic-Codes).

Some problems depend on the data and can only be found while the report runs — a date that is out
of range on one row, a chart with more categories than it can show. Those appear in the same list
after a preview.

Run Verify after changing the query, and before handing a report to anyone else. It is the
difference between finding a problem now and finding it in somebody's printout.

---

## Practical advice

**Name the expressions you use more than once.** A Computed element with a name can be referred to
by that name everywhere else — one place to change it, and one place for it to be wrong.

**Write the scope on every aggregate.** `Sum(Freight)` means *the whole report*, so in a group footer
it silently shows the report total against every group. `Sum(Freight for group 1)` says what you
meant.

**Expressions are case-insensitive.** `sum(freight)` and `Sum(Freight)` are the same expression.
Inserting names from the lists keeps them looking consistent anyway.

---

**See also** — [Expression Language](Reference-02-Expression-Language) ·
[Built-in Functions](Reference-04-Built-In-Functions) ·
[Data Types and Missing Values](Reference-03-Data-Types-And-Null-Behavior)
