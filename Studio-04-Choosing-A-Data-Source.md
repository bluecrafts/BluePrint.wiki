# Choosing a Data Source

**What this chapter covers** — the two kinds of data source, the Data Source dialog, and how the
columns a report is built on are named and matched.

---

## Two kinds

A report has **one** data source. Which kind it is decides who runs the query.

| | The report holds | You supply | Needs a database |
|---|---|---|---|
| **SQL** | The query, and any values it asks for | A connection | ✅ |
| **External Data** | The column list only | The rows | ❌ |

Both give the report the same thing in the end: a set of named columns with a type each. Everything
you build on top — fields, expressions, groups, sorting — works identically.

External Data is not a lesser option. It is how a report runs inside an application that already has
the rows in hand, and how a report can be designed before a database exists.

---

## The Data Source dialog

**Design ▸ Data Source…**, or the **Data Source** button.

What it shows depends on the kind. The heading at the top says which one you are looking at.

### For a SQL data source

The query, in a monospaced box that accepts as many lines as you need.

| Button | |
|---|---|
| **Retrieval Arguments…** | Declare the values the query asks for — the report's arguments |
| **Paste Query…** | Build a query with Quick Select and insert it at the cursor |
| **Paste Argument…** | Pick one of the report's arguments and insert it, as `@Name`, at the cursor |
| **Preview SQL…** | Show the query exactly as it will be sent to a database you choose — see [One query for every database](#one-query-for-every-database) |
| **OK** | Apply the query and rebuild the column list from it |

![The Data Source dialog for a SQL query](images/studio-04-data-source.png)

**OK is refused** while the query uses a placeholder that has no argument of the same name — the
message lists the placeholders. Declare them, or fix the query.

**Pressing OK runs the query for its shape, not its rows.** Studio asks the database what columns
the query returns and what type each one is, and rebuilds the column list from the answer. That is
why the column list is always right — it is not typed in.

> ⚠ **Every OK rewrites the column types — even when you have not touched the query.** The types
> come from the database you are connected to at that moment, whichever it is. A report runs on
> every supported database, but databases describe the same column differently: open a report built
> against SQL Server while connected to SQLite, press OK, and a date column is saved as text and a
> `float` column as a decimal. To keep the types of a particular database, connect to it before you
> press OK — or press **Cancel** if you only came to look.

#### Prefixing column names with the table name

Under the query is a check box, **Prefix column names with the table name when the query joins
tables**. It decides what a column is called when the query reads from more than one table and the
column has no name of its own from `AS`:

```sql
SELECT p.ProductName, c.CategoryName, p.UnitPrice AS Price
FROM Products p JOIN Categories c ON c.CategoryID = p.CategoryID
```

| | `p.ProductName` | `c.CategoryName` | `p.UnitPrice AS Price` |
|---|---|---|---|
| **Ticked** (the default) | `Products_ProductName` | `Categories_CategoryName` | `Price` |
| **Not ticked** | `ProductName` | `CategoryName` | `Price` |

- **Ticked** keeps two columns with the same name apart without any work from you — `Customers_Country`
  and `Suppliers_Country` — and is how reports made with earlier versions were named.
- **Not ticked** gives the names your database's own query tool shows. Use it when a
  report must work on Oracle as well as other databases: Oracle does not always say which table a
  column came from, so ticked names can come out differently there.
- A query that reads **one table**, and a column named with `AS`, get the same name either way.
- The choice is saved with the report and takes effect when you press **OK**. Changing it renames
  columns, so fields and expressions using the old names are listed for you to fix, as described in
  [When the query changes](#when-the-query-changes).
- A new report starts with the value set in **Design ▸ Options…**
  ([Options and Preferences](Studio-03-Options-And-Preferences#general)).
- Lookup datasets do not have this option: they always use the names the database returns.

### For an External data source

The column list, which you maintain yourself, in **External Data — Column Specification**:

| Column | |
|---|---|
| **Column Name** | What expressions and fields refer to |
| **DataType** | The type the value arrives as |
| **Length** | For text |
| **Decimals** | For decimal numbers |

**Add · Delete · Move Up · Move Down.**

> ⚠ **Order matters here, and only here.** External rows are matched to the column list **by
> position** when they arrive from a file — first column to first column. It follows that inserting
> a column in the middle changes what every column after it receives. The `#` shown against each row
> is also the index used by the programmatic API, where the first column is index `0`.

---

## Retrieval arguments

A query can ask for values instead of hard-coding them:

```sql
SELECT * FROM Orders WHERE OrderID = @OrderId
```

Declare each one in **Retrieval Arguments…** with a **Name** and a **Type**. The name is the
placeholder without the `@`. **Paste Argument…** inserts a declared name for you, so a typing
mistake never reaches the query.

A name must start with a letter or `_` and contain only letters, digits and `_` — **OK** is refused
and the dialog lists any name that does not fit (such as `Start Date` or `1st`). **Time** arguments
are a time of day, from `00:00` up to (but not including) `24:00`.

![Retrieval Arguments](images/studio-04-retrieval-arguments.png)

From then on, **Retrieve** asks for the values before it runs the query, and your application can
supply them from code without anyone typing anything.

### They belong to the whole report

The list here is the **only** list of arguments in the report. Lookup datasets
([chapter 1.9](Studio-09-Lookup-Datasets-And-Subbands)) have none of their own — their queries use
these same names, and receive the same values.

| | |
|---|---|
| **One name, one value** | `@FromDate` means the same date in the main query and in every lookup query. For two different dates, declare two arguments |
| **The order is the order of the prompt** | And the order of values passed positionally from code |
| **An argument no query uses is allowed** | It is still asked for, and still has to be supplied by an application. It is useful on its own: expressions can read it as `@Name` — to print the chosen period in a header, for example ([Expression Language](Reference-02-Expression-Language#referring-to-a-retrieval-argument)) |
| **You cannot delete one that is still used** | **Delete** refuses at once and lists what uses it — lookup datasets by name, and expressions by element name (or `Filter`). Remove those references first. Renaming counts as deleting the old name, and is checked when you press **OK** |

The message looks like this:

```
These arguments are still used:

    @StartDate — lookup dataset OrderLine; expression t_period, Filter

Remove those references first, or keep the arguments.
```

`NorthwindBpt/nw-05-invoice.bpt` is built this way: one template, one order per run.

> **This is what BluePrint has instead of report parameters.** There is no separate list of
> parameters to define — a value the query needs is an argument of the query, and the same value is
> available to expressions as `@Name`.

---

## One query for every database

A template does not record which database it runs on — the same report can be printed against
Firebird at one site and SQL Server at another. Most SQL is the same everywhere, but a few everyday
things are not: joining text, taking the year of a date, limiting the number of rows.

Write those as **portable functions** inside `{bp:…}`, and BluePrint writes them the way the
connected database expects:

```sql
SELECT {bp:Year(o.OrderDate)} AS OrderYear, SUM(o.Freight) AS TotalFreight
  FROM Orders o
 WHERE {bp:Year(o.OrderDate)} = @Year
 GROUP BY {bp:Year(o.OrderDate)}
 ORDER BY TotalFreight DESC
 {bp:Limit(10)}
```

Everything outside `{bp:…}` is sent as you wrote it, and a query without any is never changed.

**Preview SQL…** shows what a database will actually receive. Choose the database at the top — it
starts on the one your active connection uses. Comments are removed and portable functions
translated, exactly as when the report runs. The line underneath lists the databases that can run
the query, and warns you if your active connection is not one of them.

![Preview SQL, showing the query as SQL Server receives it](images/studio-04-sql-preview.png)

A mistake inside `{bp:…}` — an unknown name, a wrong number of arguments — is listed by **Design ▸
Verify Report** with its line and column, before the query ever reaches a database.

The functions, what each database does, and the rules for `Limit` are in
[Portable SQL Functions](Reference-13-Portable-SQL-Functions).

---

## How columns are referred to

**By name, never by position.** A field bound to `CustomerName` is written as exactly that in the
report file, and so are expressions, filters, sort keys, and group keys.

```json
{ "name": "CustomerName", "type": "field", "source": "CustomerName" }
```

The consequence you can rely on: **reordering the columns in a query changes nothing.** Renaming one
is what breaks a binding, and renaming is something you can see yourself doing.

---

## When the query changes

Change the SQL, press OK, and the new column list replaces the old one.

| | What happens |
|---|---|
| A column keeps its name | Everything bound to it keeps working |
| **A column that something refers to has gone** | **You are warned. Nothing is deleted** |
| An expression refers to a name that is no longer there | You are warned, and told which expression and which name |

> ⚠ **Nothing is removed on your behalf.** An element left pointing at a column that no longer
> exists stays where it is, marked, so you can decide whether the answer is to fix the query or to
> fix the element. Deleting it for you would be a guess, and the guess is unrecoverable.

**Refreshing the schema needs a live connection.** With no active database profile the column list
is left as it is, and you are told why.

Use **Design ▸ Verify Report** after a schema change to see everything affected at once, rather than
finding out one element at a time.

### Seeing the column list

**Design ▸ Column List…** shows the columns of the report's data source, one row each:

| Column | |
|---|---|
| **#** | The column's position |
| **Name** | The name fields and expressions use |
| **Column Type** | The type saved in the report, with its length or its number of decimal places where it has one — `String (40)`, `Decimal (scale 4)` (four decimal places) |
| **Expression Type** | What an expression sees the column as — `Int`, `Decimal`, `String`, `DateTime`… This is the type **Verify Report** checks against |

The window only shows the columns; to change them, change the query and press **OK** in the
*Data Source* window.

---

## Which to choose

| | Use |
|---|---|
| The rows live in a database Studio can reach | **SQL** |
| Your application already has the rows | **External Data** |
| You are designing before the database exists | **External Data**, and switch later |
| You want the sample reports to work with no setup | **External Data** — the five in `SampleReport/Basic` |

---

**See also** — [Connecting to a Database](Studio-05-Connecting-To-A-Database) ·
[External Data and Slot Data](Studio-06-External-Data-And-Slot-Data) ·
[Retrieving Data](Studio-07-Retrieving-Data) ·
[Supplying Data: Overview](Render-03-Supplying-Data-Overview)
