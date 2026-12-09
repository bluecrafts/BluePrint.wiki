# Data Types and Missing Values

**What this chapter covers** — the kinds of value an expression can produce, how they combine, and
what happens when a value is missing.

---

## The types

| Type | Holds | Notes |
|---|---|---|
| **Text** | Any characters | |
| **Whole number** | Whole numbers, positive or negative | Wide enough that ordinary counting and identifier columns never overflow |
| **Exact decimal** | Numbers with decimals, stored exactly | Use this for money. `0.1 + 0.2` really is `0.3` |
| **Approximate number** | Numbers with decimals, stored approximately | Faster, but small rounding differences are possible |
| **True or false** | | |
| **Date** | A day, with no time | |
| **Date and time** | A day and a time | |
| **Time** | A time, with no day | |
| **Binary** | Raw bytes | Images and files. Cannot be added or compared for order |
| **No value** | Nothing at all | Written `null` |

### What a database column becomes

| Column type | Becomes |
|---|---|
| Text of any width | Text |
| Any size of integer | Whole number |
| Decimal, numeric, money | **Exact decimal** |
| Float, real, double | Approximate number |
| Boolean or bit | True or false |
| Date | Date |
| Datetime of any precision | Date and time |
| Time | Time |
| Unique identifier | Text |
| Blob, image, varbinary | Binary |

A column that is empty in the database becomes **no value**, whatever its type.

### What a literal becomes

| You write | You get |
|---|---|
| `42` | Whole number |
| `3.14` | **Exact decimal** |
| `1.5e10` | Approximate number |
| `"text"` | Text |
| `true` | True or false |
| `'2026-01-15'` | Date |
| `'2026-01-15T09:30'` | Date and time |
| `'09:30'` | Time |

> **`3.14` is exact, not approximate.** Reports are mostly arithmetic about money, so a decimal you
> type is treated as an exact value. `UnitPrice * 0.07` means seven per cent exactly. If you want the
> approximate kind, write it in scientific form: `0.07e0`.

---

## Mixing types in arithmetic

When two numbers of different kinds meet, the narrower one is widened:

```
whole number  →  exact decimal  →  approximate number
```

| Combination | Result |
|---|---|
| Whole number with exact decimal | Exact decimal |
| Whole number with approximate | Approximate |
| Exact decimal with approximate | **Approximate** |

The last row is worth remembering: mixing an exact value with an approximate one gives an
approximate answer. If a total must be exact to the cent, keep every part of the sum exact.

### Converting on purpose

| Function | Gives |
|---|---|
| `Int(n)` · `Integer(n)` · `Long(n)` | Whole number |
| `Dec(v)` · `Decimal(v)` | Exact decimal |
| `String(v)` · `String(v, mask)` | Text |
| `Date(v)` · `Date(y, m, d)` | Date |
| `DateTime(d, t)` | Date and time |
| `Time(v)` | Time |
| `FromBase64(s)` · `ReadFile(path)` | Binary |
| `ToBase64(b)` · `ToHex(b)` | Text, from binary |

> **A missing value is not the same as a value that will not convert.** Every conversion passes a
> missing value straight through, so the answer is a blank. What happens to text that cannot be read
> is decided by the conversion itself:

```
Dec(null)         →  blank    a missing value stays missing
Dec("abc")        →  0        text that cannot be read counts as zero
Int(null)         →  blank
String(null)      →  blank    one argument is a plain conversion
Date("01/09/17")  →  error    the wrong form of text is refused, not blanked
```

`Date` and `Time` are the strict pair: text must be in `yyyy/MM/dd` (or ISO `yyyy-MM-dd`) and `HH:mm:ss` form. Anything
else is an error, and the cell shows the expression in square brackets rather than a blank, so a
date read the wrong way round cannot pass unnoticed.

`String(v, mask)` with two arguments is a **format**, not a plain conversion, so the mask decides
what a missing value looks like. See [Display Formats](Reference-05-Display-Formats).

### Names you may be looking for

There is one conversion per target type, so there is never a choice to make between two names:

| If you expect | Write |
|---|---|
| `Real(v)` · `Number(v)` · `Double(v)` | `Dec(v)` — or nothing at all, since arithmetic widens types on its own |
| `Boolean(v)` · `Bool(v)` | A comparison such as `v != 0`. A number or a piece of text can also be used as a condition directly, where zero and empty text count as false |
| `Cast(v as type)` · `Convert(v, type)` | The conversion for the type you want, from the table above |

---

## Comparing values

Comparison always gives true, false, or no value. A date compares against a date and time as if it
were that day at midnight.

Text comparison with `=` and `!=` is exact. Sorting of text in reports follows proper language
rules, so words are ordered the way a reader expects rather than by character codes.

---

## Dates and arithmetic

| Expression | Result |
|---|---|
| date `+` whole number | Date, that many days later |
| date `-` whole number | Date, that many days earlier |
| date `-` date | Whole number of days between them |
| date and time `+` whole number | Same time, that many days later |
| date and time `-` date and time | Number of days, with decimals |

```
'2026-01-01' + 30                            2026-01-31
'2026-02-01' - '2026-01-01'                  31
'2026-01-02T09:00' - '2026-01-01T00:00'      1.375   (33 hours)
```

Adding a date to a date and time is not allowed. For anything other than days, use `DateAdd` and
`DateDiff`.

---

## Missing values

> **A missing value spreads.** If any part of a calculation has no value, the result has no value.

| Where | Example | Result |
|---|---|---|
| Arithmetic | `Quantity + 1` | no value |
| Comparison | `Quantity > 1` | no value |
| Joining text with `+` | `CompanyName + Region` | no value |
| Text functions | `Trim(x)` · `Upper(x)` · `Len(x)` | no value |
| Date parts | `Year(d)` · `Hour(d)` | no value |
| Maths and conversion | `Abs(x)` · `Round(x, 2)` · `Int(x)` | no value |

This holds for **every** argument, not only the first: `Left(CompanyName, n)` has no value if `n` has no
value, even when `CompanyName` is perfectly good.

A result with no value prints as a **blank**.

### Where it stops

`&&` and `||` stop early when the answer is already settled:

```
null && false   →  false          null || true    →  true
null && true    →  null           null || false   →  null
```

### The functions that do not spread it

These deal with missing values as part of their job, so they keep working:

| Function | With a missing value |
|---|---|
| `IsNull(v)` | `true` |
| `IsNumber(v)` · `IsDate(v)` · `IsTime(v)` | `false` |
| `Coalesce(a, b, …)` and `??` | The first argument that has a value |
| `If` · `Iif` · `Switch` | A missing condition counts as not true, so the other branch is taken |
| `TextJoin(sep, …)` | Skips the empty parts, leaving no stray separators |
| `Join(array, sep)` | An empty set of values gives empty text |
| `Min(a, b)` · `Max(a, b)` | Skips them; all missing gives no value |
| Every aggregate | Skips them |
| `String(v, mask)` | Whatever the mask says to show |
| `BahtText(v)` | The Thai words for zero, because a cheque must never be blank |

### When an aggregate finds nothing

If every row is empty, or there are no rows at all:

| | Result | Why |
|---|:--:|---|
| `Count` | `0` | Counting nothing is zero — a real answer |
| `Sum` | `0` | The accounting convention: a total of nothing is nothing |
| `Avg` | **blank** | The average of nothing is not zero, it is unknown |
| `Min` · `Max` · `First` · `Last` | **blank** | There is nothing to pick |

If you want a zero on the average line, say so:

```
Avg(Coalesce(Freight, 0) for all)   count the empty rows as zero
Coalesce(Avg(Freight for all), 0)   average what is there, then show zero if there is nothing
```

---

## Two things people get wrong

**Empty text is not a missing value.**

```
IsNull("")        →  true     IsNull treats empty text as missing too
Upper("")         →  ""       but the text functions do not - they return empty text
Len("")           →  0
```

**`If` may still give a blank, and that is not the rule spreading.**

```
If(x, 1, 2)       →  2        a missing condition is not true, so the else branch runs
If(true, x, 1)    →  blank    the branch that was chosen simply has no value
Coalesce(x)       →  blank    nothing was passed that had a value
```

In each case the function ran normally. It did not give up the moment it saw a missing value.

---

## Handling missing values

| Tool | Use it for |
|---|---|
| `x ?? "-"` | Show something in place of a blank |
| `Coalesce(a, b, c)` | The first of several that has a value |
| `TextJoin(" ", a, b, c)` | Join parts of an address without double spaces where a line is empty |
| `If(IsNull(x), 0, x)` | Longer form, when you want the test written out |

---

**See also** — [Expression Language](Reference-02-Expression-Language) ·
[Built-In Function Reference](Reference-04-Built-In-Functions) ·
[Units and Numbering](Reference-08-Units-And-Numbering)
