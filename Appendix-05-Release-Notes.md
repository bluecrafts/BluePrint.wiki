# Release Notes and Compatibility

**What this chapter covers** — what changed in each release, what it means for templates you already
have, and the promise BluePrint makes about opening old files.

---

## The compatibility promise

| | |
|---|---|
| **A template written by an older version opens in a newer one** | Always. Anything the old version did not know about is filled in with a sensible default |
| **A template written by a newer version opens in an older one** | Usually. Keys the older version does not recognise are **skipped rather than rejected**, so the report opens and behaves as it did before that feature existed |
| **A template is upgraded when it is saved** | Yes. Opening an old template and saving it writes the current format |

That second row is why a template can be edited by a mixed set of machines during a rollout without
anything breaking. It also means a feature added in a newer version quietly does nothing in an older
one, which is the behaviour you want from a report file.

**The format version is recorded in the template**, so you can always tell what wrote it.

---

## What is safe to change by hand

A template is JSON, and editing it is supported. Two rules:

| | |
|---|---|
| Save as UTF-8 | Templates commonly contain more than one language |
| A missing key means "the default" | Settings left at their defaults are not written to the file, so do not treat absence as an error |

The second rule matters for anything you write that reads templates. It also means saved files are
small and diff cleanly, so two versions of a report differ only where they actually differ.

See [Report Template File Format](Reference-01-BPT-File-Format).

---

## Release history

### Page header off the first page, page footer off the last page

Two new band settings for forms whose first and last pages look different from the pages in between.

| | |
|---|---|
| **In Studio** | Select the Page Header band and clear **PrintOnFirstPage**, or select the Page Footer band and clear **PrintOnLastPage** |
| **In the template** | `"printOnFirstPage": false` on the `pageHeader` section · `"printOnLastPage": false` on the `pageFooter` section. Left out, the band prints on every page — existing reports are unchanged |
| **What you will notice** | The band's contents are left off that page. On page 1 the content moves up into the page header's space. On the last page the page footer's space is kept, so page breaks and positions do not move |
| **Replaces** | A visibility expression such as `Page() = TotalPages()` on every element of the band |

See [Bands and the Design Canvas](Studio-10-Bands-And-The-Design-Canvas).

### Excel export: Display layout is the only layout mode

Excel export now has two modes: **Tabular** (a plain data table) and **Display layout** (the report
as it looks in the preview). The older **Layout** mode has been removed. It could drop text that the
preview showed, and Display layout covers the same need.

| | |
|---|---|
| **In Studio** | The Export Excel dialog offers **Tabular** and **Display layout** only |
| **In your application** | `ExcelExportMode.Layout` is still accepted, so existing code and PrintServer requests keep working, but it produces exactly the same file as `ExcelExportMode.DisplayLayout` and the compiler warns (`CS0618`). Switch to `DisplayLayout` |
| **What you will notice** | A file exported with `Layout` now has the Display layout structure: one row per line of text, and narrow columns merged |

See [Exporting](Render-06-Exporting).

### Text sort: a fixed order, and a Windows word sort option

**Values that sort as equal now have a fixed order.** Some different values count as equal under the
language rules — the same digit written in two scripts, full-width and normal letters, invisible
characters. Their order used to depend on the order the rows arrived from the database. It is now
always the same. Text in a single script, and upper and lower case, sort exactly as before.

**New: Windows word sort.** A report can now skip hyphens and apostrophes when sorting, the way
Windows sorts words, to match the order of an existing Windows application:

```
Standard          : -abc | 'b | abc | b | can't | cane | cant | co-op | con | coop
Windows word sort : abc | -abc | b | 'b | cane | cant | can't | con | coop | co-op
```

| | |
|---|---|
| **In the template** | `"textSort": "windowsWordSort"` (or `"standard"`). Left out, the report uses the application's default — existing reports are unchanged |
| **In Studio** | **Text sort** in the report's property panel. **Design ▸ Options… ▸ New reports: text sort** writes a choice into every new report |
| **In your application** | `BpCollationPolicy.Mode = BpCollationMode.WindowsWordSort;` sets the default for reports that do not choose. A report's own setting wins |
| **Same everywhere** | The order is worked out by BluePrint itself, so it is identical on Windows and Linux and does not depend on the region setting |
| **Not affected** | Grouping. Values that differ only by a hyphen still form separate groups |

See [Sort order](Render-11-Fonts-Text-And-Culture#sort-order).

**Also changed in the designer:** **Translate** moved from the **Font & Style** group to the
**Content** group, right below **Text**.

### Page numbers work in calculations and conditions

**This changes what some reports print** — mostly totals that are meant to appear only on the last
page. That is a fix, not a regression.

`Page()`, `TotalPages()`, `GroupTotalPages()`, `VPage()`, `HPage()`, `TotalVPages()` and
`TotalHPages()` are only known once the pages are laid out. Previously they could only be joined into
text, such as `"Page " + Page() + " of " + TotalPages()`. Used in a calculation or a condition they
gave a wrong answer without any error. `If(PageNumber() = TotalPages(), …)` was never true, so a total
meant for the last page never printed, and `Page() + 1` printed `11` on page 1.

They are now real numbers wherever they appear. The engine works out every expression that uses them
again for each page, once the page count is known.

| | |
|---|---|
| **Now works** | Arithmetic (`Page() + 1`, `TotalPages() - Page()`), comparisons and `If` (`If(PageNumber() = TotalPages(), …)`), functions (`Max`, `Mod`, `String(Page(), "000")`), conditions that mix data and page numbers (`Max([Freight]) > 0 and PageNumber() = TotalPages()`), and the same expressions through computed fields |
| **Where** | Text, **Visible** conditions, colour expressions, and conditional formats, in every band. Each strip of a wide report gets its own values |
| **`ReportName()`** | Now real text everywhere, so `Upper(ReportName())` and comparisons work. The preview shows the report name too; previously it showed nothing |
| **Unchanged** | Text that only joins page numbers, such as `"Page " + Page() + " of " + TotalPages()`, prints exactly as before. Page layout, page breaks and element sizes are unchanged |
| **Boxes do not grow** | Text that uses the page number is set after the pages are laid out, so **Grow to fit** has no effect on it. Verify Report warns with `BP1103` |
| **A conditional format that depends on the page** | Only its colours are applied. Font, size, alignment and border stay as laid out |
| **Filters and sorting** | Page numbers are not known yet when rows are filtered or sorted, so using one there is now reported as an error rather than silently comparing the wrong thing |
| **Design surface** | With no data, the preview is one page, which is also the last page. A footer such as `If(PageNumber() = TotalPages(), "Total", "Carried forward")` shows the last-page wording there |

**What to do:** check the last page of forms that use `PageNumber() = TotalPages()` — totals, amounts
in words, and payment marks that used to be blank now print. If a page-number text box has
**Grow to fit** on, make the box tall enough for its longest text.

**API changes** — for code that reads rendered pages:

| | |
|---|---|
| **Removed** | `ExpressionEvaluator.Resolve`, `ExpressionEvaluator.IsDeferred`, `ExpressionEvaluator.IsPageDependentPredicate`, `ExpressionEvaluator.EvaluateVisibilityOnPage` |
| **Instead** | Nothing. `RenderedElement.Text` already holds the final text, page numbers included, and `RenderedPage.ElementsInPaintOrder` already leaves out elements that are hidden on that page (`RenderedElement.HiddenOnPage`). Remove the calls |
| **Changed** | `ExpressionEvaluator.ToTemplate` and the `Evaluate` methods have no page to work from, so an expression that uses a page number no longer evaluates there (`ToTemplate` returns `null`). They used to return text with a placeholder in it |

### Every problem has a code

Everything BluePrint reports about a report — in **Verify Report**, in the preview's error list, and
in `Diagnostics.ExpressionErrors` — now carries a **severity**, a **code**, and a **message**:

```
BP4406 Error [Chart] SalesChart: Chart has no values — at least one value (measure) is required
```

| | |
|---|---|
| **Codes** | `BP` and four digits. A code keeps its meaning and is never reused, so it is safe to match on in logs and in code — [Diagnostic Codes](Reference-14-Diagnostic-Codes) |
| **Verify passed** | Shown as a success, `BP0000` |
| **Verify Report checks subbands** | Dataset, link, contents and the functions allowed inside are checked without running the report. Before, these showed only in a preview as **[Unbound]** |
| **Fewer repeated entries** | A subband with no dataset is listed once, not once for every element inside it |
| **One check everywhere** | The Property Panel, the expression editor, the marks on the canvas and Verify Report now check an expression the same way and show the same code. The Property Panel no longer flags a reference to another computed element that Verify accepts |
| **Unknown functions are named** | `BP1002 Unknown function: name()` instead of a general type error |
| **Four problems are now warnings** | A colour expression that is not a colour (`BP1102`), a picture whose rotation could not be applied (`BP4104`), and a CrossTab with more columns than its limits (`BP4311`, `BP4312`). In each case the report still prints correctly, so they no longer count in `ErrorCount`, and a print server with `strict` on no longer refuses the file because of them. Match on the code if you still want to stop on one |
| **API** | `ExpressionError.Code` · `ExpressionError.IsError` · `ReportFilterException.Code` · `BpDiagnostics` |
| **Print server** | Every entry in an error response, in the diagnostics of a JSON response, and in a job's diagnostics now carries its `code`. New fields only — existing clients are unaffected |
| **Existing code** | Unchanged. The one-line text of an entry now starts with the code and severity; anything that parsed the old text should match on `Code` instead |

### One query for every database — portable SQL functions

A query can now write the few things databases disagree on — joining text, parts of a date, adding
days or months, limiting the number of rows — as **portable functions** inside `{bp:…}`. BluePrint
writes them for the database of the connection in use when the query runs, so one template runs on
Firebird, SQL Server, PostgreSQL, MySQL, Oracle and SQLite alike.

```sql
SELECT {bp:Year(OrderDate)} AS OrderYear, SUM(Freight) AS TotalFreight
  FROM Orders
 GROUP BY {bp:Year(OrderDate)}
 ORDER BY TotalFreight DESC
 {bp:Limit(10)}
```

| | |
|---|---|
| **Functions** | `Concat` · `ToText` · `Substr` · `Length` · `Year` · `Month` · `Day` · `Today` · `AddDays` · `AddMonths` · `DiffDays` · `Limit` — [Portable SQL Functions](Reference-13-Portable-SQL-Functions) |
| **Preview SQL…** | New button in the Data Source dialog and the lookup dataset editor: the query as a chosen database receives it |
| **Verify Report** | Lists mistakes inside `{bp:…}` with their line and column |
| **Existing reports** | Unchanged. A query without `{bp:` is sent exactly as before |

> ⚠ **Opening in an older version.** A template that uses portable functions opens in an older
> version, but its query is sent with `{bp:…}` still in it and the database rejects it. Upgrade every
> machine that runs such a report.

### Lookups can match on more than one column

`Lookup`, `LookupSet`, subbands, and charts that read a lookup dataset can now match on several
columns at once — an opening balance per item **and** branch, for example.

| | |
|---|---|
| **Functions** | Give more `keyValue, keyColumn` pairs before the result column: `Lookup("OrderDetails", OrderID, "OrderID", ProductID, "ProductID", "UnitPrice")` |
| **Subband** | **Add Key** in the subband editor adds a pair; the property panel lists the extra pairs under **More Keys** |
| **Chart** | **Add Key** under the link on the Data tab of the chart editor |
| **Every pair must match** | A row that matches on one column but not another is not a match |
| **Existing reports** | Unchanged. A single pair works exactly as before, and templates with one pair are saved exactly as before |

**What to do:** if a report builds one text key out of two columns — joining them in the query and
again in the expression — replace it with one pair per column. The query no longer needs to join
text, so it stops depending on one database's way of doing that, and there is no risk of the two
sides turning numbers into text differently.

> ⚠ **Opening in an older version.** A template that uses more than one pair still opens in an older
> version, but that version matches on the **first pair only**, so a lookup may find a row it should
> not, and a subband or chart may show extra rows. Upgrade every machine that edits or prints such a
> report.

### Thai text now sorts correctly

**This changes the order of rows** in reports that sort on Thai text. That is a fix, not a
regression.

Sorting previously compared text by raw character code. For Thai that is wrong, because the leading
vowels have higher codes than every consonant, so words beginning with one were pushed to the end of
the list, and tone marks pushed words out of dictionary order.

Text is now sorted by proper language rules.

| | |
|---|---|
| **Affected** | Any report sorting on a column of Thai text — at report level, at group level, crosstab row and column headings, chart category order, and `Min` and `Max` over text |
| **Not affected** | Sorting on numbers, dates, or text that is entirely English |
| **Also not affected** | Upper and lower case still make no difference to the order; ASCII still sorts before Thai; group breaks are unchanged, so the **number** of groups is the same — only the order they appear in |
| **Where you see it** | Everywhere: preview, PDF, Excel, CSV, HTML, print, and the sample data on the design surface |

**What to do:** nothing, unless a downstream process depends on the old order. If one does, sort in
the query instead, where you control the collation.

### Wrap text and grow to fit became separate settings

Text elements previously had one setting that did two things: wrap the text **and** grow the box.
They are now independent.

| Setting | Does |
|---|---|
| **Wrap text** | Long text moves to the next line. The box does not change height |
| **Grow to fit** | The box gets taller to hold the lines. Nothing is forced to wrap |

This makes four combinations possible, two of which could not be expressed before:

| You want | Wrap | Grow |
|---|:--:|:--:|
| A multi-line address in a **fixed-height** box on a form, so the layout does not shift | ✅ | ❌ |
| Growth only where the data itself contains line breaks | ❌ | ✅ |
| The previous behaviour | ✅ | ✅ |
| A single line, cut at the edge of the box | ❌ | ❌ |

| | |
|---|---|
| **Existing reports affected?** | **No.** Templates written before this are upgraded when loaded: anything that had the old single setting on gets both, which is identical to what it did before |
| **New files** | Are written in the current format and carry the new key. An older version opening one falls back to the single-setting behaviour |
| **Subbands** | Untouched. "Grow to fit" on a subband means "grow with the number of child rows", which is a different thing |

**Two useful consequences:**

- The design surface now shows the line breaks **as you design**, at exactly the positions the
  preview and PDF will use, including correct word breaking for Thai.
- Excel export ties a cell's wrapping to **wrap text** rather than to growth. A cell whose data
  contains a line break always wraps regardless.

**If you import from another system:** a source format with a single combined flag should map to
**both** settings to preserve its behaviour.

---

## Checking what you have

| You want to know | Look at |
|---|---|
| Which version wrote a template | The version recorded at the top of the file |
| Whether a driver registered correctly | The provider readiness list. See [Connecting to a Database](Render-04-Connecting-To-A-Database) |
| Whether the fonts were found | Set the font folder at startup and log the result |
| Whether a report has problems | Render it and read the diagnostics. See [Diagnostics and Error Handling](Render-14-Diagnostics-And-Errors) |

Those last three are worth putting in a health check rather than discovering when somebody prints
something.

---

## Before you upgrade

For a small number of reports, opening each one and glancing at it is enough. For a large set, the
cheap version of a regression test is:

| | |
|---|---|
| 1 | Export every report to PDF with the version you have now, using fixed data |
| 2 | Upgrade |
| 3 | Export them again the same way |
| 4 | Compare |

Reports that come out identical need no attention. The ones that differ are exactly the list worth
looking at, and it is usually short.

Use fixed data rather than a live query — otherwise every report differs and the comparison tells
you nothing.

---

**See also** — [Known Limitations](Appendix-04-Known-Limitations) ·
[Report Template File Format](Reference-01-BPT-File-Format)
