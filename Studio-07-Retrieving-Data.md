# Retrieving Data

**What this chapter covers** — fetching rows to design against, the difference between Retrieve and
Refresh, and what happens when a query fails.

---

## Retrieve

**Data ▸ Retrieve**, or the **Retrieve** button.

What it does depends on the kind of data source, but the result is the same either way — the report
now has real rows and the preview shows them.

| Data source | Retrieve |
|---|---|
| **SQL** | Asks for any argument values, then runs the query against the active profile |
| **External** | Opens **Retrieve External Data** so you can pick a file |

### While it runs

The preview clears and immediately shows the report's **structure** — bands and elements with no
values in them — then a waiting indicator while the rows are fetched, and finally the report with
its rows.

Showing the structure first is deliberate: you can see the layout is right, and roughly how long the
fetch is taking, instead of looking at nothing.

### Arguments

If the report declares retrieval arguments, you are asked for them before anything runs. Cancelling
the prompt cancels the whole Retrieve and leaves the previous rows alone.

![Specify Retrieval Arguments](images/studio-07-retrieval-values.png)

**One prompt covers the whole report.** The arguments belong to the report, not to one query
([Choosing a Data Source](Studio-04-Choosing-A-Data-Source#they-belong-to-the-whole-report)),
so each value you type goes to the main query, to every lookup query that uses that name, and to
every expression that reads it as `@Name`. **Preview → Refresh** keeps using the values from the last
Retrieve; it does not ask again.

| Column | |
|---|---|
| **Position** | The order used when values are passed from code |
| **Used By** | What uses the argument — `Primary` for the main query, lookup datasets by name, and `Expressions` when an expression in the report reads it. `(unused)` when nothing does |
| **Null** | Send no value at all |
| **Remember retrieval arguments** | Keep what you typed for this report file. Available once the report has been saved |

Before the prompt appears, every query is checked: a placeholder in any of them that is **not** one
of the report's arguments stops the Retrieve with a message naming the dataset and the placeholder.
Nothing runs, so you never get a report that is quietly missing rows because a value was left out.

---

## Retrieve and Refresh are different

| | |
|---|---|
| **Data ▸ Retrieve** | Fetch rows again — go back to the database, or read the file again |
| **Preview ▸ Refresh** | Lay the report out again from the rows already fetched |

Editing the layout needs **Refresh**. Changing the data — or the query — needs **Retrieve**.

**Preview ▸ Auto Refresh** does the second one automatically as you edit. On a large report, turn it
off; every edit otherwise re-runs the whole layout.

---

## Rows are not saved

Fetched rows live in the open report for as long as it is open. They are not written to the `.bpt`
file, so a report opened tomorrow shows its structure and waits.

That is why sending someone a report never sends them your data, and why a report file stays small
whatever it was designed against.

---

## When it does not work

| What you see | What it means |
|---|---|
| A message about no data source | The report has none yet. **Design ▸ Data Source…** |
| A message about no columns | An external data source with an empty column list. Define the columns first |
| A message about the connection | No active profile, or it cannot connect. [Connecting to a Database](Studio-05-Connecting-To-A-Database) |
| `These parameters are not retrieval arguments of this report` | A query uses a placeholder the report does not declare. The message names the dataset. Declare it in **Design ▸ Data Source… ▸ Retrieval Arguments…**, or fix the query |
| An error from the database | The query itself. The message is the database's own, unchanged |
| `Retrieve lookup dataset 'X' failed` | One lookup query failed, and **the whole Retrieve was cancelled** |

That last one is worth knowing about. A report whose main query succeeded and whose lookup query
failed would look complete and be quietly wrong, so nothing is kept — the previous rows stay, and
you are told which dataset was at fault.

### No rows is not a failure

A query that returns nothing is a valid answer. The report prints its no-data message if it has one,
or its structure with no detail rows.

---

## After the first Retrieve

If the data source had no column list yet, the columns are filled in from what came back, so field
pickers and expressions know about them straight away without a separate step.

This is a convenience, not a substitute for **Design ▸ Data Source…** — the column list there is
what the report is designed against, and what it will still expect tomorrow.

---

**See also** — [Choosing a Data Source](Studio-04-Choosing-A-Data-Source) ·
[Connecting to a Database](Studio-05-Connecting-To-A-Database) ·
[Preview](Studio-17-Preview)
