# Expression Language

**What this chapter covers** — how to write an expression: the values you can put in one, the
operators that combine them, and the order they are worked out in.

Expressions appear wherever a report needs a value rather than a fixed piece of text: computed
elements, row filters, visibility rules, colour rules, chart bindings, and barcode contents.

---

## Names are not case sensitive

`Upper(x)`, `UPPER(x)` and `upper(x)` are the same function. `true`, `TRUE` and `True` are the same
value. Column names are matched the same way, so `Freight` finds a column named `FREIGHT`.

## Values you can write

| Kind | Examples | Notes |
|---|---|---|
| Whole number | `42` · `0` · `1000000` | |
| Decimal number | `3.14` · `0.5` · `100.00` | Exact — see [Data Types](Reference-03-Data-Types-And-Null-Behavior) |
| Scientific number | `1.5e10` · `2.0E-3` · `1e5` | Approximate |
| Text | `"hello"` · `'world'` | Either quote style |
| True or false | `true` · `false` | |
| Date | `'2026-01-15'` | Year, month, day |
| Date and time | `'2026-01-15T09:30'` | Seconds optional |
| Time | `'09:30'` · `'14:00:00'` | |
| No value | `null` | |

## Referring to a column

Write the column name on its own:

```
Freight
CustomerName
```

If the name contains a space, or clashes with a word the language already uses, put it in square
brackets:

```
[First Name]
[Order Date]
[if]
```

To include a closing bracket in the name itself, double it: `[Sales]]Amount]` refers to a column
called `Sales]Amount`.

Square brackets are for **column names only**. Function names are always written plainly.

To read a computed element rather than a column, name it the same way you would a column.

## Referring to a retrieval argument

Put `@` in front of the argument's name — the same way the SQL refers to it:

```
"Period: " + String(@StartDate, "dd/MM/yyyy") + " - " + String(@EndDate, "dd/MM/yyyy")
OrderDate between @StartDate and @EndDate
@AsOfDate.Year()
```

The value is the one entered (or sent) for the retrieve that produced the data, and it stays the
same for the whole report — so an argument can be used in any band, including headers and footers,
in filters, visibility and colour rules, charts, and inside aggregates.

- `@StartDate` is always the argument, and `[StartDate]` is always a column. The two never clash,
  even when an argument and a column have the same name.
- Write `@` and the name together, with no space. `"@StartDate"` in quotes is ordinary text, and
  `[@StartDate]` is a column whose name starts with `@`.
- The name must be one of the report's retrieval arguments. Any other name is reported as
  `Unknown retrieval argument` by the editor and by **Verify Report**.
- An argument that was left empty gives no value, just like an empty column — use `??` to supply a
  fallback: `@Branch ?? "All branches"`.
- Before any data has been retrieved there are no argument values yet, so the expression shows
  nothing on the design surface, the same as a column would.
- List-type arguments (such as **Number Array**) cannot be used in expressions.
- **Time** arguments are a time of day, from `00:00` up to (but not including) `24:00`.

Argument names follow the same rule everywhere: start with a letter or `_`, then letters, digits
or `_`. Thai vowel and tone marks that sit above or below a letter are not accepted, so a Thai name
containing one is rejected; a Thai name made only of letters is accepted, and a name such as
`StartDate` always is.

## Comments

`/* ... */` is ignored, whether it sits inside an expression or wraps the whole of it:

```
UnitPrice /* price per unit */ * Quantity        the same as   UnitPrice * Quantity
```

Wrapping an entire expression in a comment leaves it empty, which evaluates to no value and prints
as a blank. That is a convenient way to switch a rule off without deleting it and without breaking
the report.

Comments do not nest: the first `*/` ends the comment.

---

## Operators

| Group | Operators |
|---|---|
| Arithmetic | `+` `-` `*` `/` `%` (remainder) `^` (power) |
| Comparison | `=` `!=` `<>` `<` `<=` `>` `>=` |
| Text and set tests | `like` · `in` · `between`, each of which may be preceded by `not` |
| Logical | `&&` or `and` · `\|\|` or `or` · `!` or `not` |
| Missing value | `??` |

`+` joins text as well as adding numbers.

### The set tests

```
Region in ("WA", "OR", "CA")
Region not in ("WA")
Freight between 100 and 500
Freight not between 100 and 500
CustomerName like "AB%"
CustomerName not like "%test%"
```

`between` includes both ends.

In a `like` pattern, `%` matches any run of characters, `_` matches exactly one, and `\` before
either of them means the character itself. **`like` ignores case** — unlike `StartsWith` and
`EndsWith`, which do not.

Each of these means exactly what the longer form means, so they follow the same rules for types and
for missing values:

| Short form | Same as |
|---|---|
| `x in (a, b, c)` | `x = a \|\| x = b \|\| x = c` |
| `x between lo and hi` | `x >= lo && x <= hi` |
| `x not in (…)` | `!(x in (…))` |

### `??` — use this when that one is empty

```
CustomerName ?? "(no name)"
a ?? b ?? c
```

It gives the left value unless that value is missing, in which case it gives the right one. It is a
shorthand for `Coalesce`, and it groups to the right, so `a ?? b ?? c` is `a ?? (b ?? c)`.

---

## What is worked out first

Highest binding at the top:

| | Operator | Groups |
|---|---|---|
| 1 | `( )` | — |
| 2 | `+` `-` used as a sign, as in `-x` | right to left |
| 3 | `^` | right to left |
| 4 | `*` `/` `%` | left to right |
| 5 | `+` `-` | left to right |
| 6 | `=` `!=` `<>` `<` `<=` `>` `>=` `like` `in` `between` | left to right |
| 7 | `!` · `not` | right to left |
| 8 | `&&` · `and` | left to right |
| 9 | `\|\|` · `or` | left to right |
| 10 | `??` | right to left |

Two of these catch people out:

- **`&&` binds tighter than `\|\|`.** `a \|\| b && c` means `a \|\| (b && c)`.
- **`not` binds tighter than `&&` and `\|\|`.** `not a && b` means `(not a) && b`, not
  `not (a && b)`. If you want the whole condition negated, write the brackets.

When in doubt, add brackets. They cost nothing and they survive the next person to read the report.

---

## Calling a function

```
Upper(CustomerName)
Mid(CustomerID, 1, 3)
Round(Freight * 0.07, 2)
```

Every function is listed in [Built-In Function Reference](Reference-04-Built-In-Functions).

### The dotted form

Any function can also be written after the value it works on:

```
CustomerName.Trim()             the same as   Trim(CustomerName)
CustomerName.Right(5)           the same as   Right(CustomerName, 5)
OrderDate.Year()                the same as   Year(OrderDate)
Freight.String("N2")            the same as   String(Freight, "N2")
CustomerName.Trim().Upper()     the same as   Upper(Trim(CustomerName))
```

The value on the left becomes the first argument. This is only a second way of writing the same
call — there is no function that works one way and not the other, and no difference in result,
including when a value is missing.

Where a function takes no further arguments, the brackets may be dropped: `CustomerName.Length` is
`Length(CustomerName)`.

### Aggregates

Functions that work across rows rather than within one row take a scope instead of a second
argument:

```
Sum(Freight for all)
Sum(Freight for group 1)
Count(1 for page)
```

| Scope | Covers |
|---|---|
| `for all` | Every row in the report. This is what you get if you write no scope at all |
| `for group N` | The rows of the current group at level N, where 1 is the outermost group |
| `for page` | The rows on the current page. On a page with no detail rows, such as a summary page at the end, this is no rows: `Count` gives 0 and `Sum` gives 0 |

After the scope you can add `distinct` to use each value only once. With names after it, each
combination of those values is used once, taking the value from its first row:

```
Count(OrderID for all distinct)               how many different orders
Sum(Freight for all distinct OrderID)         each order's freight once, not once per order line
```

`distinct` works with `Sum`, `Count`, `Avg`, `Min`, `Max`, `CumulativeSum` and `CumulativePercent`, and
always comes after a scope. See [Built-In Function Reference](Reference-04-Built-In-Functions) for the
details.

`Min` and `Max` appear in both worlds, and the comma tells them apart:

```
Max(a, b)             largest of two values on this row
Max(Freight for all)   largest value across all rows
```

---

## Worked examples

```
"Page " + Page() + " of " + TotalPages()

"Page " + Page() + " of " + GroupTotalPages()      page numbers that restart for every group

If(Freight > 500, "Heavy", "Standard")

Round(Freight * 0.07, 2)

TextJoin(" ", Address, City, Region, PostalCode)

Sum(Freight for group 1) / Sum(Freight for all) * 100

CustomerName.Trim().Upper()

ShipCountry = "Germany" && Freight between 100 and 500

OrderDate >= '1997-01-01' && OrderDate < '1998-01-01'
```

---

**See also** — [Data Types and Missing Values](Reference-03-Data-Types-And-Null-Behavior) ·
[Built-In Function Reference](Reference-04-Built-In-Functions) ·
[Display Format Reference](Reference-05-Display-Formats)
