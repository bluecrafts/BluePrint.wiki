# Portable SQL Functions

**What this chapter covers** — how to write one query that runs on every database BluePrint
supports, the functions available for it, and what each database does differently.

---

## Why

A template does not record which database it runs against. The same `.bpt` can be printed by one
customer on Firebird and by another on SQL Server. The query in it, however, is sent to the database
**as written** — and databases disagree on some everyday things:

| You want | Firebird | SQL Server | PostgreSQL | MySQL |
|---|---|---|---|---|
| Join text | `a \|\| b` | `a + b` | `a \|\| b` | `CONCAT(a, b)` |
| The year of a date | `EXTRACT(YEAR FROM d)` | `YEAR(d)` | `EXTRACT(YEAR FROM d)` | `YEAR(d)` |
| The first 10 rows | `… ROWS 10` | `SELECT TOP (10) …` | `… LIMIT 10` | `… LIMIT 10` |

Write the difference as a **portable function** instead, and BluePrint writes it the way the database
that is actually connected expects.

```sql
SELECT {bp:Year(o.OrderDate)} AS OrderYear, SUM(o.Freight) AS TotalFreight
  FROM Orders o
 WHERE {bp:Year(o.OrderDate)} = @Year
 GROUP BY {bp:Year(o.OrderDate)}
 ORDER BY TotalFreight DESC
 {bp:Limit(10)}
```

---

## How it works

| | |
|---|---|
| **Only what is inside `{bp:…}` changes** | The rest of the query is sent exactly as you wrote it, so every feature of your database is still available |
| **A query with no `{bp:` is never touched** | Existing reports are not affected in any way |
| **It happens when the query runs** | Against the database of the connection in use — the same template works everywhere |
| **Mistakes are found at design time** | **Design ▸ Verify Report** lists an unknown function, a wrong number of arguments, or a misplaced `Limit`, with its line and column |
| **Nothing reaches the database when it is wrong** | An invalid escape, or a function that database cannot run, stops before the connection is opened |

To see what will be sent, press **Preview SQL…** in the Data Source dialog or the lookup dataset
editor — see [Choosing a Data Source](Studio-04-Choosing-A-Data-Source#one-query-for-every-database).

---

## Writing them

```
{bp:Name(argument, argument, …)}
```

- `bp:` and the function names are not case sensitive.
- An argument can be any SQL — a column, a literal, an `@argument`, a function of your database, an
  expression. It is passed through as written.
- **Nest without repeating `{bp:`** — inside an escape, a portable function name followed by `(` is
  itself translated:

  ```sql
  {bp:Concat(ToText(o.OrderId), '-', o.Region)}
  ```

- Commas and brackets inside strings are fine: `{bp:Concat(a, ',', b)}` has three arguments.
- An escape inside a string literal or a comment is left alone.

---

## The functions

### Text

| Function | Result |
|---|---|
| `Concat(a, b, …)` | The values joined. **Empty if any value is missing** (see [Data Types and Missing Values](Reference-03-Data-Types-And-Null-Behavior)). Numbers are turned into text for you |
| `ToText(x [, length])` | `x` as text, at most `length` characters (255 if omitted). Portable for whole numbers and text — not for dates or decimals, whose text form differs by database |
| `Substr(s, start [, length])` | Part of `s`. `start` counts from **1**. Without `length`, to the end |
| `Length(s)` | The number of characters, **including trailing spaces**. Thai characters count as one each |

### Dates

| Function | Result |
|---|---|
| `Year(d)` · `Month(d)` · `Day(d)` | That part of the date, as a whole number |
| `Today()` | Today's date on the **database server**, without a time |
| `AddDays(d, n)` | `n` days later (earlier when `n` is negative) |
| `AddMonths(d, n)` | `n` months later. A day past the end of the new month becomes its last day — 31 January plus one month is 28 February, and 28 February plus one month is 28 March |
| `DiffDays(a, b)` | The number of days from `a` to `b`, comparing dates only |
| `DateText(d)` | The date as **text** in `yyyy-MM-dd` form — `1996-07-04` on every database and every machine |

**Why `DateText` matters.** A date column comes back as a date, and a date is printed in the format
of the machine that runs the report — `7/4/1996 12:00:00 AM` on one, `04/07/1996 00:00:00` on
another. When a report has to show the same text everywhere, ask the query for text.

### Table and view names

| Function | Result |
|---|---|
| `Name(table name)` | The name written the way this database wants it: `[Order Details]`, `` `Order Details` `` or `"Order Details"` |

A name with a space in it has to be quoted, and **the quoting differs**: double quotes work
everywhere except MySQL, which reads them as a piece of text; back-ticks work only on MySQL and
SQLite; square brackets only on SQL Server. So a query that reads such a table cannot be written
once by hand — write the name through `Name` instead:

```sql
SELECT o.OrderID, od.Quantity
  FROM Orders o
  JOIN {bp:Name(Order Details)} od ON od.OrderID = o.OrderID
```

| | |
|---|---|
| **Write the name as it is** | No quotes around it, and not an expression or an `@argument` |
| **Letters, digits, spaces, `_` and `$` only** | A name is put straight into the statement, so anything else is refused in **Verify** |
| **It is a name, not a value** | It cannot be used inside another function such as `Concat` |
| **One name at a time** | For a schema, write it outside: `myschema.{bp:Name(Order Details)}` |

### Row limit

| Function | Result |
|---|---|
| `Limit(n)` | At most `n` rows. `n` is a whole number or an `@argument` |

`Limit` is part of the statement rather than a value, so it has rules of its own:

| | |
|---|---|
| **Last in the statement** | After `ORDER BY`. SQL Server moves it to the front as `TOP` for you |
| **Once, at the outer level** | Not inside a subquery or brackets |
| **Not with `UNION`, `INTERSECT` or `EXCEPT`** | Databases apply a limit to such a statement differently, so the result would depend on the database |
| **Use it with `ORDER BY`** | Without one, which rows you get is up to the database. Verify reports this as a warning |

---

## Not needed — these already work everywhere

Do not wrap these in `{bp:…}`; write them as usual:

`COALESCE` · `NULLIF` · `CASE WHEN` · `UPPER` · `LOWER` · `TRIM` · `CAST(x AS INTEGER)` ·
`CAST(x AS DECIMAL(p, s))` · `CAST(x AS DATE)` · `CURRENT_TIMESTAMP` · `ABS` · `ROUND` · `SUM` ·
`COUNT` · `MIN` · `MAX` · `AVG` · every kind of `JOIN`

---

## Database support

Every function gives the same result on every database, except where marked. The results have been
checked against real servers: Firebird 2.5 and 5, SQL Server 2025, PostgreSQL 18, MySQL 8.4,
Oracle 23 and SQLite.

| Function | Firebird | SQL Server | PostgreSQL | SQLite | MySQL | Oracle |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| `Concat` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (1) |
| `ToText` · `Substr` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `Length` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (1) |
| `Year` · `Month` · `Day` · `Today` · `AddDays` · `DiffDays` | ✅ | ✅ | ✅ | ✅ (2) | ✅ | ✅ |
| `AddMonths` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| `DateText` · `Name` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `Limit` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

1. **Oracle treats empty text as missing.** `Concat('', 'x')` and `Length('')` are empty on Oracle,
   `x` and `0` elsewhere. This is how Oracle works throughout, not something BluePrint can change.
2. **SQLite has no date type.** `Today` and `AddDays` return text such as `2026-09-18` — it sorts and
   compares correctly, but arrives in the report as text.

**❌ means the function is refused on that database**, with a message saying why, rather than
translated into something that gives a different answer. SQLite and Oracle cannot add months with
the end-of-month rule above. Calculate the date in a report expression instead.

**Minimum versions:** Firebird 2.5 · SQL Server 2017 · PostgreSQL 12 · SQLite 3.25 · MySQL 8.0 ·
Oracle 12c.

---

## When your own code runs the query

If your application goes through BluePrint to reach the database, nothing needs doing. If it runs
the query itself and hands BluePrint the rows, translate the query first:

```csharp
using BluePrint.DataSources;

string toRun = BpSql.Translate(definition.DataSource!.Sql, DatabaseProviderType.PostgreSQL)!;

// Which databases can run this query at all
IReadOnlyList<DatabaseProviderType> canRun = BpSql.SupportedProviders(definition.DataSource!.Sql);
```

`Translate` returns the query unchanged when it has no portable functions, and throws a
`BpDataProviderException` naming the problem when it cannot be translated.

---

## Messages

| Message | Meaning |
|---|---|
| `Unknown BluePrint SQL function 'Concatt'` | Not one of the functions above — usually a typing mistake |
| `'Substr' expects 2 or 3 arguments, got 1` | Wrong number of arguments |
| `Expected '}' to close the {bp:...} escape` · `Missing ')' to close 'Concat('` | The escape is not closed |
| `Do not nest '{bp:' inside an escape …` | Write the inner function name directly |
| `'Limit' must be the last element of the statement (after ORDER BY)` | Move it to the end |
| `'AddMonths' is not supported on Oracle (…)` | Refused on purpose on that database — see the table above |
| `'Name' expects a plain table or view name written as it is, got '…'` | Remove the quotes around the name, and do not use an expression or an `@argument` |
| `'Name' produces a table name, not a value, …` | `Name` cannot be nested inside another function |
| `the SQL contains invalid {bp:...} escapes: …` | Raised when a report runs with any of the design-time problems above |

Each design-time message ends with its position, such as `(line 2, column 7)`.

---

**See also** — [Choosing a Data Source](Studio-04-Choosing-A-Data-Source) ·
[Connecting to a Database](Render-04-Connecting-To-A-Database) ·
[Known Limitations](Appendix-04-Known-Limitations)
