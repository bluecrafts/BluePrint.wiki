# Lookup Datasets and Subbands

**What this chapter covers** — bringing in a second query keyed on the current row, reading single
values from it in an expression, and printing a block of child rows under each row.

This is what BluePrint has instead of nested sub-reports.

---

## The one-dataset rule, and the way round it

A report has one dataset: the rows it prints, one Detail band each. That does not change.

What you can add is any number of **lookup datasets** — extra queries that are not printed row by
row, but **reached into by key**.

Two things use them:

| | For |
|---|---|
| **`Lookup` · `LookupSet` · `Join`** in an expression | Pulling a value, or several, into a field |
| A **Subband** element | Printing a block of child rows underneath the current row |

---

## Defining a lookup dataset

**Design ▸ Lookup Datasets…**

The list shows each dataset's **Name**, how many **Columns** it has, and the start of its **SQL**.
**Add…**, **Edit…**, **Delete**.

Each one needs:

| | |
|---|---|
| **Name** | What expressions and subbands refer to. Unique within the report |
| **SQL** | The query. Usually the whole child table, not one row |

![Editing a lookup dataset](images/studio-09-lookup-dataset.png)

| Also in the editor | |
|---|---|
| **Columns** | Rebuilt from the query **every time** you press **OK**, names and types, from the database you are connected to — as for the main data source |
| **Report arguments** | The report's arguments, **read-only** — the names this query may use |
| **Paste Query…** | Build a query with Quick Select and insert it at the cursor |
| **Paste Argument…** | Pick one of the report's arguments and insert it, as `@Name`, at the cursor |
| **Preview SQL…** | Show the query as a chosen database will receive it — portable `{bp:…}` functions work here as in the main query ([Choosing a Data Source](Studio-04-Choosing-A-Data-Source#one-query-for-every-database)) |

### Arguments come from the report

A lookup dataset has **no arguments of its own**. Its query uses the report's arguments — declared in
**Design ▸ Data Source… ▸ Retrieval Arguments…** — by name, and gets the same values as the main query
from the same prompt.

```sql
SELECT d.OrderID AS LineOrderID, p.ProductName AS LineProductName, d.Quantity AS LineQuantity
FROM {bp:Name(Order Details)} d
JOIN Products p ON p.ProductID = d.ProductID
JOIN Orders o   ON o.OrderID   = d.OrderID
WHERE o.OrderDate >= @FromDate          -- the report's FromDate
```

![Paste Argument](images/studio-09-paste-argument.png)

| | |
|---|---|
| **OK is refused** | when the query uses a name that is not one of the report's arguments. There is no shortcut to add one from here — adding an argument changes what the whole report asks for, so it is done in one place |
| **The report has no arguments yet** | **Paste Argument…** says so and points to the Data Source dialog |
| **Deleting an argument** | is refused while any lookup query still uses it ([Choosing a Data Source](Studio-04-Choosing-A-Data-Source#they-belong-to-the-whole-report)) |

> **Reports saved by an earlier version**, where a lookup dataset listed its own arguments, are
> converted when opened: those arguments are added to the end of the report's list, a name already
> there is not added twice, and the lookup's own list is dropped when the report is saved. The prompt
> asks the same questions, in the same order, as before.

> **Name calculated columns and repeated names with `AS`.** A lookup finds its columns by name, and
> a calculation like `Quantity * UnitPrice` — or a second `OrderID` from another table — is named
> differently by each database. Give such columns a name of your own and the report works on every
> database.

> **Write the query to return everything you will look into, once.** It runs once per Retrieve, not
> once per row, and the matching happens in the report. A query with a `WHERE` clause naming a
> single order gives you that order only.

> ⚠ **A lookup dataset must be a query.** An external dataset can be filled from code, but there is
> no way to fill one from a file in Studio, so a lookup dataset defined as External is always empty
> here. Use a query.

---

## Reading values from one

| | Gives |
|---|---|
| `Lookup(dataset, keyValue, keyColumn, resultColumn)` | The value from the **first** matching row |
| `LookupSet(dataset, keyValue, keyColumn, resultColumn)` | The values from **every** matching row |
| *(both)* `…, keyValue2, keyColumn2, …` before `resultColumn` | Match on more than one column — see [below](#matching-on-more-than-one-column) |
| `Join(values [, separator])` | Those values as one piece of text |

```
Lookup("Customers", CustomerId, "CustomerId", "CompanyName")

Join(LookupSet("OrderLines", OrderId, "LineOrderID", "LineProductName"), ", ")

Sum(LookupSet("OrderLines", OrderId, "LineOrderID", "LineTotal"))
```

The last one is the useful pattern: `LookupSet` gives a set of values, and the aggregate functions
take a set directly. That is how a line on an order list shows the order's total without printing
its lines.

`Lookup` gives a missing value when nothing matches; `LookupSet` gives an empty set, so `Join` on it
gives empty text rather than failing.

`NorthwindBpt/nw-11-lookup-functions.bpt` uses all three side by side.

### Matching on more than one column

When one column is not enough to identify a row — an order line per **order and product**, a
price per **product and price list** — give more pairs of value and column. Every pair must match:

```
Lookup(dataset, keyValue1, keyColumn1, keyValue2, keyColumn2, ..., resultColumn)

Lookup("OrderDetails", OrderID, "OrderID", ProductID, "ProductID", "UnitPrice")
```

| | |
|---|---|
| **The result column is always the last argument** | However many pairs come before it |
| **Pairs are value, then column** | So the number of arguments is always even — an odd count is reported as an error |
| **Every pair must match** | A row that matches the order but not the product is not a match |
| **An empty value matches nothing** | If any of the values is missing, the result is missing (`Lookup`) or empty (`LookupSet`) |
| **Numbers and text compare the same way as with one column** | `1` matches `1.00`; upper and lower case make no difference |

`LookupSet` takes the same pairs.

> **Do not glue the columns into one piece of text** to make a single key — for example
> `OrderID || '|' || ProductID` in the query and the same thing built again in the expression. It only
> works while both sides turn numbers into text in exactly the same way, and it ties the query to one
> database's way of joining text. Return the columns as they are and give one pair for each.

---

## Subbands

A **Subband** prints a block of rows from a lookup dataset underneath the current row — order lines
under each order.

### Setting one up

Place a Subband from the toolbox, then open its editor:

| | |
|---|---|
| **Dataset** | Which lookup dataset the rows come from |
| **Link Keys** | One row per pair: the **column** in the dataset, and an **expression** giving the value to match it against — usually the current row's key, such as `OrderId` |
| **Row Height** | How tall each child row is |
| **Auto Row Height** | Let a row grow to fit its content |
| **Row Separator** | Draw a line between child rows |

Then place elements inside the subband, laid out as one child row. That row is repeated for every
match.

**Matching on more than one column.** Press **Add Key** in the editor to add another pair, and
**Remove** to take one away. Every pair must match, exactly as with
[`Lookup`](#matching-on-more-than-one-column). The property panel shows the first pair directly and
the others under **More Keys**; **Link Keys...** opens the editor to change them.

![The subband editor matching on item and branch](images/studio-09-subband-link-keys.png)

### Children must be Computed, not Field

Inside a subband the allowed element types are:

**Computed · Label · Line · Shape · Image · Barcode**

**Field is not among them**, which surprises everyone once.

The reason is which rows an element reads. A **Field** reads the report's main dataset — the order,
not the line. Inside a subband you want the *child* row, and that is what a **Computed** element
naming the child dataset's column gives you:

```
LineProductName      in a Computed element inside the subband
```

Allowing Field here would give you an element bound to the wrong dataset with nothing on screen to
say so. Refusing it moves the problem to the moment you build the report, rather than the moment
somebody reads the output.

`NorthwindBpt/nw-10-orders-with-lines.bpt` is a complete worked example.

![A subband printing order lines under each order](images/studio-09-subband.png)

### The limits

| | |
|---|---|
| **A subband is not a nested report** | It prints rows from a dataset. It has no bands of its own, no grouping, and no page handling |
| **Subbands do not nest** | One level of children. A child's children are not supported |
| **The whole block moves as one** | It grows with the number of matching rows and pushes what follows down the page |

---

## Choosing between them

| You want | Use |
|---|---|
| One value from another table | `Lookup` |
| One value, where the match needs two or more columns | `Lookup` with one value–column pair per column |
| Several values as text on one line | `Join(LookupSet(...))` |
| A total of the child rows | `Sum(LookupSet(...))` |
| **The child rows themselves, printed** | **A subband** |

---

**See also** — [Choosing a Data Source](Studio-04-Choosing-A-Data-Source) ·
[Element Reference](Studio-12-Element-Reference) ·
[Built-in Functions](Reference-04-Built-In-Functions)
