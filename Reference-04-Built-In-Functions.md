# Built-In Function Reference

**What this chapter covers** — every function you can call in an expression, grouped by what it
does, with its arguments and what it gives back.

Function names are **not case sensitive**: `Upper`, `UPPER` and `upper` are the same function.

Unless a function is listed in [Data Types and Missing
Values](Reference-03-Data-Types-And-Null-Behavior) as one of the exceptions, **a missing
argument gives a missing result** — and that applies to every argument, not only the first.

---

## Logical

| Function | What it does |
|---|---|
| `If(cond, trueVal, falseVal)` | Returns `trueVal` when `cond` is true, otherwise `falseVal` |
| `Iif(cond, trueVal, falseVal)` | Another name for `If` |
| `Switch(cond1, val1, cond2, val2, …, default)` | The first value whose condition is true. With an odd number of arguments the last one is the default |
| `IsNull(value)` | True when the value is missing or empty text |
| `IsNumber(value)` | True when the value is a number, or text that reads as one |
| `IsDate(value)` | True when the value is a date, or text in `yyyy/MM/dd` or `yyyy-MM-dd` form |
| `IsTime(value)` | True when the value is a time, or text in `HH:mm:ss` form |
| `Coalesce(v1, v2, …)` | The first argument that is neither missing nor empty |

`a ?? b` is a shorthand for `Coalesce(a, b)`.

---

## Text

Positions are **1-based**: the first character is position 1.

| Function | What it does |
|---|---|
| `Len(s)` · `Length(s)` | Number of characters |
| `Left(s, n)` | First `n` characters |
| `Right(s, n)` | Last `n` characters |
| `Mid(s, start [, len])` | `len` characters from position `start`; to the end when `len` is left out |
| `Trim(s)` | Removes spaces from both ends |
| `LTrim(s)` · `LeftTrim(s)` | Removes leading spaces |
| `RTrim(s)` · `RightTrim(s)` | Removes trailing spaces |
| `Upper(s)` | Upper case |
| `Lower(s)` | Lower case |
| `WordCap(s)` | Capitalises the first letter of each word, lower-cases the rest |
| `Replace(s, old, new)` | Replaces every occurrence of `old` with `new` |
| `Contains(s, sub)` | True when `s` contains `sub` |
| `StartsWith(s, prefix)` | True when `s` starts with `prefix`. Case sensitive |
| `EndsWith(s, suffix)` | True when `s` ends with `suffix`. Case sensitive |
| `Pos(s, sub [, start])` | Position of `sub` in `s`, or 0 when it is not there. `start` defaults to 1 |
| `LastPos(s, sub)` | Position of the last occurrence, or 0 |
| `Match(s, pattern)` | True when `s` matches the regular expression. Gives up after 200 ms |
| `PadLeft(s, n [, ch])` | Pads on the left up to `n` characters. Never shortens |
| `PadRight(s, n [, ch])` | Pads on the right up to `n` characters. Never shortens |
| `Space(n)` | `n` spaces |
| `Fill(s, n)` | Exactly `n` characters made by repeating `s`, for example `Fill(".", 40)` as a dot leader |
| `TextJoin(sep, a, b, …)` | Joins the values with `sep`, skipping any that are missing or empty so no separator is left dangling |
| `String(v [, mask])` | Turns a value into text. `mask` is a format such as `"N2"` or `"dd/MM/yyyy"` |
| `Asc(s)` | Character code of the first character. Empty text gives 0 |
| `Char(n)` | The character for a character code |
| `Tr(key, arg0, …)` | A named text from the report's translations, in the language of the render. `{0}`, `{1}` … are replaced by the extra arguments. See [Multilingual Reports](Render-16-Multilingual-Reports) |
| `TrIn(key, language, arg0, …)` | The same as `Tr`, in the language you pass, for example a language stored with each row |

### Counting what the reader sees

`Len` and `Left` count storage units. In Thai, Devanagari, and other scripts where marks combine
with a base letter, that can cut a word in the middle of a character. These count what the reader
actually sees instead, and never split a letter from its vowel or tone mark:

| Function | What it does |
|---|---|
| `GLen(s)` | Number of characters as the reader sees them |
| `GLeft(s, n)` | First `n` of those |
| `GRight(s, n)` | Last `n` of those |
| `GMid(s, start, len)` | `len` of those from position `start` |

Use the `G` versions whenever you truncate text that may not be in English.

---

## Numbers

| Function | What it does |
|---|---|
| `Abs(n)` | Absolute value. Keeps the type it was given |
| `Sign(n)` | -1, 0 or 1 |
| `Sqrt(n)` | Square root. A negative value gives a blank |
| `Mod(a, b)` | Remainder of `a` divided by `b`. The same as the `%` operator |
| `Ceiling(n)` | Up to the next whole number |
| `Floor(n)` | Down to the previous whole number |
| `Int(n)` · `Integer(n)` · `Long(n)` | Largest whole number not greater than `n`, so `Int(-1.1)` is `-2` |
| `Dec(v)` · `Decimal(v)` | Converts to an exact decimal. Gives 0 for text it cannot read, but a missing value stays blank |
| `Round(n [, digits])` | Rounds half away from zero. `digits` is 0 to 15, default 0 |
| `Truncate(n [, digits])` | Cuts decimals without rounding: `Truncate(1.999, 2)` is `1.99` |
| `RoundUp(n [, digits])` | Always away from zero: `RoundUp(1.001, 2)` is `1.01` |
| `RoundDown(n [, digits])` | Always toward zero. The same as `Truncate` |
| `Max(a, b, …)` | Largest of the arguments **on this row**. Missing values are skipped |
| `Min(a, b, …)` | Smallest of the arguments **on this row**. Missing values are skipped |
| `BahtText(n)` | Spells a money amount in Thai words, for invoices and cheques |

> `Round`, `Truncate`, `RoundUp` and `RoundDown` keep an exact decimal exact. Use `Truncate` where
> tax rules say to cut rather than round.

> **`Max(a, b)` and `Max(expr for all)` are different functions.** The comma tells them apart: with
> a comma it works across the arguments on one row, without one it works across rows.

---

## Dates and times

| Function | What it does |
|---|---|
| `Date(v)` | The date part only. Text must be in `yyyy/MM/dd` or `yyyy-MM-dd` form, so a date from `{bp:DateText}` or a SQLite date column works as it is |
| `Date(year, month, day)` | Builds a date |
| `Time(v)` | The time part only. Text must be in `HH:mm:ss` form |
| `DateTime(d [, t])` | Combines a date and a time. `t` defaults to midnight |
| `Year(d)` · `Month(d)` · `Day(d)` | Year, month 1 to 12, day 1 to 31 |
| `Hour(t)` · `Minute(t)` · `Second(t)` | Hour 0 to 23, minute and second 0 to 59 |
| `Quarter(d)` | 1 to 4 |
| `DayName(d)` | Day name in the report culture |
| `DayNumber(d)` | Day of week, where **1 is Sunday** |
| `MonthName(v)` | Month name in the report culture. Takes a month number or a date |
| `DaysAfter(d1, d2)` | Days from `d1` to `d2`. Use it for ageing |
| `RelativeDate(d, n)` | `d` plus `n` days. `n` may be negative. Use it for due dates |
| `SecondsAfter(t1, t2)` | Seconds from `t1` to `t2` |
| `RelativeTime(t, n)` | `t` plus `n` seconds |
| `BOMonth(d [, n])` | First day of the month of `d`, shifted `n` months. Use it for period start |
| `EOMonth(d [, n])` | Last day of the month of `d`, shifted `n` months. Use it for period end |
| `DateDiff(part, d1, d2)` | `d2` minus `d1`, measured in `part` |
| `DateAdd(part, n, d)` | Adds `n` of `part` to `d` |

`part` in `DateDiff` and `DateAdd` is one of **year, quarter, month, week, day, hour, minute,
second**.

```
EOMonth(OrderDate)                          last day of the order month
EOMonth(OrderDate, -1)                      last day of the month before
RelativeDate(OrderDate, 30)                 30 days after the order
DaysAfter(RequiredDate, ShippedDate)        days shipped after the required date
DateDiff("month", OrderDate, ShippedDate)   whole months between ordering and shipping
```

---

## Colours

| Function | What it does |
|---|---|
| `RGB(r, g, b)` | An opaque colour. Each channel is 0 to 255 |
| `ARGB(a, r, g, b)` | A colour with transparency, alpha first. Each channel is 0 to 255 |

These are what you use in the expressions that decide a colour per row.

---

## Binary data

Used with image elements.

| Function | What it does |
|---|---|
| `ReadFile(path)` | Reads a file as binary data. The application may restrict which folders can be read |
| `FromBase64(s)` | Decodes base64 text into binary data |
| `ToBase64(bin)` | Encodes binary data as base64 |
| `ToHex(bin)` | Encodes binary data as upper-case hexadecimal |

---

## Report information

None of these take arguments.

| Function | Gives |
|---|---|
| `Page()` · `PageNumber()` | Current page number |
| `TotalPages()` | Total number of pages in the whole report |
| `GroupTotalPages()` | Number of pages in the current run of page numbers. When a group band has **Restart page numbers at each group** turned on, this counts only the pages of the current group, so it pairs with `Page()`. Without such a group it is the same as `TotalPages()` |
| `VPage()` · `TotalVPages()` | Vertical page number, and how many there are |
| `HPage()` · `TotalHPages()` | Horizontal page number, and how many there are |
| `Row()` · `GetRow()` | Detail row number across the whole report, starting at 1 |
| `RowCount()` | Number of rows in the main dataset |
| `GroupNumber()` | Current group level, where the outermost group is 1 |
| `ReportName()` | The report name |
| `Language()` | The language the report is rendered in, such as `"de"`. Without a language, the report's source language |
| `Today()` | Today's date |
| `Now()` | Current date and time |
| `PrintDate()` | The date the report was printed |

The page functions — `Page()`, `PageNumber()`, `TotalPages()`, `GroupTotalPages()`, `VPage()`,
`TotalVPages()`, `HPage()` and `TotalHPages()` — are numbers you can calculate and compare with, not
just text to join:

```
If(PageNumber() = TotalPages(), String(Sum([Freight]), "#,##0.00"), "Carried forward")   last page only
TotalPages() - Page()                                                  pages still to come
String(Page(), "000")                                                  001, 002, …
```

They are known only once the pages are laid out, so the engine works out an expression that uses one
after layout, page by page. Two things follow:

| | |
|---|---|
| **The box does not grow** | **Grow to fit** has no effect on text that uses a page number. Make the box tall enough for its longest text. Verify Report warns about this (`BP1103`) |
| **Not in a filter or a sort** | Rows are filtered and sorted before there are any pages, so a page function there cannot be worked out |

`Today()`, `Now()`, and `PrintDate()` can be shown and formatted — `String(Now(), "HH:mm")` — but not
calculated with, because their value is filled in when the page is drawn. See
[Today, now, and the print date](Reference-05-Display-Formats#today-now-and-the-print-date).

---

## Aggregates

These work across rows. Each takes a scope:

```
Sum(Freight for all)         every row in the report
Sum(Freight for group 1)     the current group at level 1, the outermost
Sum(Freight for page)        the rows on this page
Sum(Freight)                 the same as "for all"
```

A page with no detail rows has nothing in `for page`: `Count` gives 0 and `Sum` gives 0. On a report
that is several sheets wide, `for page` covers the whole row of sheets, so every sheet shows the same
total.

| Function | What it does |
|---|---|
| `Sum(expr for …)` | Total. Missing values are skipped and the value type is kept |
| `Avg(expr for …)` | Average. Missing values are skipped |
| `Count(expr for …)` | How many rows have a value for `expr` |
| `Min(expr for …)` · `Max(expr for …)` | Smallest and largest across the rows |
| `First(expr for …)` · `Last(expr for …)` | Value from the first and last row of the scope |
| `CumulativeSum(expr for …)` · `RunningTotal(expr for …)` | Running total from the first row of the scope up to this one |
| `Percent(expr for …)` | This row as a percentage of the scope total. A zero total gives a blank |
| `CumulativePercent(expr for …)` | Running total up to this row as a percentage of the scope total |

### Count and CumulativeSum look alike and are not

This is the single most common mistake in report expressions:

| Expression | On rows 1, 2, 3 of a 3-row group |
|---|---|
| `Count(1 for group 1)` | `3`, `3`, `3` — the **size** of the group, the same on every row |
| `CumulativeSum(1 for group 1)` | `1`, `2`, `3` — a **sequence** that restarts on each group |

If you want a line number inside a group, it is `CumulativeSum`.

### Using each value once — `distinct`

A detail band often repeats a value that belongs to something larger. When the rows are order lines
(`Orders` joined to `Order Details`), every line carries its order's `Freight`, so
`Sum(Freight for all)` adds it once per line. Put `distinct` and the name that identifies the order
after the scope, and each order is used once:

| OrderID | ProductID | Freight |
|---|---|--:|
| 10248 | 11 | 32.38 |
| 10248 | 42 | 32.38 |
| 10248 | 72 | 32.38 |
| 10249 | 14 | 11.61 |
| 10249 | 51 | 11.61 |

| Expression | Gives |
|---|--:|
| `Sum(Freight for all)` | 120.36 — each order's freight counted once per line |
| `Sum(Freight for all distinct OrderID)` | 43.99 |
| `Count(OrderID for all distinct)` | 2 — orders, not lines |
| `CumulativeSum(1 for all distinct OrderID)` | 1, 1, 1, 2, 2 — an order number that moves on each new order |

How it decides:

- **The first row of each value is the one used.** If the lines of one order carry different
  amounts, the amount on its first line counts. If that line's amount is blank, the order adds
  nothing; later lines are not looked at.
- **More than one name** — `distinct CustomerID, ShipCountry` — uses each combination once.
- **No name** — `Count(OrderID for all distinct)` — uses each different value of the expression
  itself once. Blank values are not counted.
- **Upper and lower case are different values.** Write `distinct Lower(CustomerID)` to treat them as the same.
- **A blank name never matches another blank**, so rows whose name is blank are each counted. This is
  different from grouping, where all the blank rows form one group.
- A value that comes back later in the scope is not counted again — `CumulativeSum` stays where it was.
- `distinct` needs a scope in front of it, and works with `Sum`, `Count`, `Avg`, `Min`, `Max`,
  `CumulativeSum`, `RunningTotal` and `CumulativePercent`. `Percent`, `First` and `Last` do not take it.

---

## Looking up related rows

| Function | What it does |
|---|---|
| `Lookup(dataset, keyValue, keyColumn [, keyValue2, keyColumn2, ...], resultColumn)` | The value of `resultColumn` on the first row where every `keyColumn` equals its `keyValue`. Missing when nothing matches |
| `LookupSet(dataset, keyValue, keyColumn [, keyValue2, keyColumn2, ...], resultColumn)` | The values from **every** matching row |
| `Join(array [, separator])` | Joins the values from `LookupSet` into one piece of text |

`LookupSet` gives back a set of values, so pass it to `Join` or wrap it in `Sum`, `Count`, `Avg`,
`Min` or `Max`:

Here `OrderDetails` is a lookup dataset over the `Order Details` table:

```
Join(LookupSet("OrderDetails", OrderID, "OrderID", "ProductID"), ", ")
Sum(LookupSet("OrderDetails", OrderID, "OrderID", "Quantity"))
```

**Matching on more than one column.** Both functions take further `keyValue, keyColumn` pairs before
`resultColumn`, and a row matches only when **every** pair matches. An order line is identified by
its order and its product together:

```
Lookup("OrderDetails", OrderID, "OrderID", ProductID, "ProductID", "UnitPrice")
```

`resultColumn` is always the last argument, so the count is always even; an odd count is an error.
If any `keyValue` is missing, nothing matches.

When nothing matches, `LookupSet` gives an empty set rather than a missing value, so `Join` on it
gives empty text.

---

## Ready-made expressions

Answers to the questions that come up most often:

| Expression | What it gives |
|---|---|
| `CumulativeSum(1 for group 1)` | A line number that restarts on every group: 1, 2, 3, … |
| `Count(OrderID for group 1)` | How many orders are in the current group — the same value on every row |
| `CumulativeSum(1 for all)` | A line number across the whole report. The same as `Row()` |
| `Sum(Freight for all distinct OrderID)` | Total freight over order lines, with each order counted once |
| `Count(OrderID for all distinct)` | How many different orders — not how many lines |
| `CumulativeSum(1 for all distinct OrderID)` | An order number that moves only on the first line of each order |
| `TextJoin(" ", Address, City, Region, PostalCode)` | Address parts joined with single spaces, with empty ones skipped |
| `Region ?? "-"` | A dash where the region is blank |
| `"Page " + Page() + " of " + TotalPages()` | A page footer |
| `"Page " + Page() + " of " + GroupTotalPages()` | A page footer that starts again for every group, such as Page 1 of 2 on each invoice. The group band needs **Restart page numbers at each group** |
| `Sum(Freight for group 1) / Sum(Freight for all) * 100` | A group's share of the report total |

---

**See also** — [Expression Language](Reference-02-Expression-Language) ·
[Data Types and Missing Values](Reference-03-Data-Types-And-Null-Behavior) ·
[Display Format Reference](Reference-05-Display-Formats)
