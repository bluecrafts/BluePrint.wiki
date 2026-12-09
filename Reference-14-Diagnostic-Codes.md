# Diagnostic Codes

**What this chapter covers** — every code BluePrint attaches to a problem it finds, what each one
means, and what to do about it.

---

## Reading an entry

Every problem BluePrint reports carries three things:

| | | Example |
|---|---|---|
| **Severity** | `Error` · `Warning` · `Success` | `Error` |
| **Code** | `BP` followed by four digits | `BP4406` |
| **Message** | What happened, in English | `Chart has no values — at least one value (measure) is required` |

Each entry also names **where** it happened — the element, the kind of expression, and the text of
the expression. The code tells you **what** happened; the same code can appear in several places. A
syntax mistake is `BP1001` whether it is in the filter or in a colour rule.

| Severity | Meaning |
|---|---|
| **Error** | Must be fixed. A value is wrong, or something could not be drawn |
| **Warning** | BluePrint made a sensible choice for you and the report still prints. Worth a look |
| **Success** | A check finished and found nothing. Only ever the result of **Verify Report** |

In one line — in a log, or when you copy an entry from the error list — an entry reads:

```
BP4406 Error [Chart] SalesChart: Chart has no values — at least one value (measure) is required
```

### The promise about codes

| | |
|---|---|
| **A code keeps its meaning** | The wording of a message may be improved; what the code stands for does not change |
| **A code is never reused** | A code that is withdrawn stays reserved, so a code in an old log still means what it meant |
| **Each code has one severity** | You can decide what to do from the code alone |

That makes codes safe to match on — in a log search, an alert, or code that decides whether a
document may be sent.

### Where a code can appear

The **Found by** column below says when a problem shows up:

| | |
|---|---|
| **Verify** | **Design ▸ Verify Report** in the designer, before the report runs. Needs no data |
| **Render** | While the report runs — in the preview's error list, and in `Diagnostics.ExpressionErrors` |

A problem that depends on the data itself — a date that is out of range on one row, a chart with too
many categories — can only be found when the report runs.

The expression codes `BP1001`–`BP1004` also appear as you type: under **Expression** in the Property
Panel, and from **Verify** in the expression editor. It is the same check Verify Report makes, so the
code you see there is the code Verify lists.

### The number tells you the area

| Range | Area |
|---|---|
| `BP0xxx` | Success |
| `BP1xxx` | Expressions |
| `BP2xxx` | Data — the filter, field bindings, how the data's columns line up with the report, lookup datasets, portable SQL |
| `BP3xxx` | The structure of the report — element names, groups, continuous (roll paper) pages, slot data |
| `BP41xx` | Images |
| `BP42xx` | Subbands |
| `BP43xx` | CrossTab reports |
| `BP44xx` | Charts — how the chart is set up |
| `BP45xx` | Charts — what the data did to the chart |
| `BP46xx` | Rotated text |

---

## BP0xxx — Success

| Code | Severity | Found by | Meaning |
|---|---|---|---|
| `BP0000` | Success | Verify | Verify found no problems |

---

## BP1xxx — Expressions

| Code | Severity | Found by | Meaning | What to do |
|---|---|---|---|---|
| `BP1001` | Error | Verify · Render | The expression cannot be read — a missing bracket, an operator with nothing after it | Open the expression; the message says where reading stopped |
| `BP1002` | Error | Verify | A name is not known — a column, a computed value, a function, or a lookup dataset | Check the spelling against the lists in the expression editor. After a query change, the column may have been renamed. An unknown function has usually come from another reporting tool: rewrite it with built-in functions, or add it as a function of your own. When the message says a computed value *has an error in its own expression*, the name is fine — fix the error listed for that computed value and this one goes away |
| `BP1003` | Error | Verify | The result of the expression cannot be worked out, and no single unknown name explains it | Split the expression and check each part |
| `BP1004` | Error | Verify | Computed values refer to each other in a loop — for example `A` uses `B` and `B` uses `A` — so none of them can be worked out. The message shows the loop, such as `A → B → A` | Break the loop: rewrite one of the computed values so it uses columns instead of the other computed value. A computed value that only *uses* a value in the loop is listed too; it is fixed when the loop is |
| `BP1101` | Error | Render | The expression failed while it ran — for example a date that does not exist. For a slot expression the row is left out of that slot, and the entry is named `Slot n` | The message names the function and the value. Guard the input, or correct the data |
| `BP1102` | Warning | Render | A colour expression gave a value that is not a colour | Return `#RRGGBB`, `#AARRGGBB`, or `Transparent`. The element keeps its fixed colour meanwhile |
| `BP1103` | Warning | Verify | A text box uses the page number (`Page()`, `TotalPages()`, ...) and has AutoHeight on | The text is set after the pages are laid out, so the box keeps its designed height. Make the box tall enough for the longest text, or turn AutoHeight off |
| `BP1104` | Warning | Verify | A Bold, Italic, Underline or Strikethrough expression is set where it cannot work: on an element that is not text, or it uses the page number (`Page()`, `TotalPages()`, ...) | The element uses its fixed setting instead. Move the expression to a label, field or computed field, or remove the page-number part |

---

## BP2xxx — Data

| Code | Severity | Found by | Meaning | What to do |
|---|---|---|---|---|
| `BP2001` | Error | Render | The report filter failed while it ran. **No rows are shown**, and exports stop with `ReportFilterException` | Fix the filter. Showing unfiltered data would be worse than showing none |
| `BP2101` | Error | Verify | A field is bound to a column that is not in the data | Rebind the field, or bring the column back into the query |
| `BP2102` | Warning | Render | The data has a different number of columns than the report declares, so columns were matched **by name** instead of by position. The message lists declared columns the data does not have — they print empty | Make the query or the table you supply return the same columns, in the same order, as the report declares |
| `BP2103` | Warning | Render | A column's data is of a kind the report does not expect — a number where it declares a date, text where it declares an image. Columns are matched **by position**, so this nearly always means the columns are in a different order | Put the columns in the order the report declares, or refresh the report's columns from the query |
| `BP2104` | Warning | Render | Some values could not be turned into the column's declared type and were left empty — or, for a column declared as binary, were kept as they came. The message gives the column and how many values | Correct the data, or correct the column's declared type in the report |
| `BP2201` | Error | Verify · Render | A chart or subband names a lookup dataset that does not exist | Pick an existing dataset, or add it in **Design ▸ Lookup Datasets** |
| `BP2202` | Error | Verify · Render | A link column is not in the lookup dataset | Choose a column the lookup query returns |
| `BP2203` | Warning | Render | A lookup dataset lists columns that its data does not have, so looking them up gives nothing. The message names the dataset and the columns | Open the lookup dataset and press **OK** to refresh its columns from the query |

### BP25xx — Portable SQL

Found by **Verify**, before the query reaches a database. The message starts with `DataSource SQL:`
or `Lookup dataset '…' SQL:` and ends with the line and column. See
[Portable SQL Functions](Reference-13-Portable-SQL-Functions).

| Code | Severity | Meaning |
|---|---|---|
| `BP2501` | Error | `{bp:` is not followed by a function name |
| `BP2502` | Error | A function name is not followed by `(` |
| `BP2503` | Error | A function call is missing its `)` |
| `BP2504` | Error | A `{bp:…}` is missing its closing `}` |
| `BP2505` | Error | An argument is empty |
| `BP2506` | Error | One `{bp:…}` is written inside another |
| `BP2511` | Error | The function is not a portable SQL function |
| `BP2512` | Error | The function has the wrong number of arguments |
| `BP2513` | Error | `Limit` is written inside another function — it must stand on its own |
| `BP2521` | Error | `Name(…)` needs a plain table or view name as it is written, not a quoted name or an expression |
| `BP2522` | Error | `Name(…)` is written inside another function — it gives a table name, not a value |
| `BP2531` | Error | `Limit` is not the last thing in the statement |
| `BP2532` | Error | `Limit` is inside parentheses or a subquery |
| `BP2533` | Error | `Limit` appears more than once |
| `BP2534` | Error | `Limit` is combined with `UNION`, `INTERSECT` or `EXCEPT` |
| `BP2535` | Error | The argument of `Limit` is not a whole number of zero or more, or an `@argument` |
| `BP2536` | Warning | `Limit` without `ORDER BY` — which rows you get is up to the database |

---

## BP3xxx — Report structure

| Code | Severity | Found by | Meaning | What to do |
|---|---|---|---|---|
| `BP3001` | Error | Verify | Two elements have the same name. Names must be unique across the whole report, including the elements inside subbands | Rename one of them in the Property Panel |
| `BP3101` | Warning | Verify · Render | A group breaks on a column the rows are not sorted by, so the same value can start a group more than once | Set the order in **Design ▸ Rows ▸ Sort**, or add `ORDER BY` to the query |
| `BP3201` | Warning | Verify | The page height is set to continuous (roll paper), so an option that depends on the page bottom does nothing: New Page Before, Reset Page Number, Print At Bottom or Padding Full Page | Turn the option off, or set the page height back to Fixed |
| `BP3202` | Warning | Verify | An element reaches past the right edge of a continuous page. Roll paper has no horizontal pages, so the part outside is cut off | Make the element narrower or move it left |
| `BP3203` | Error | Verify | Continuous page height is set on a label or CrossTab report. Only canvas reports can use it, so the report is printed with a fixed page height | Set the page height back to Fixed |
| `BP3204` | Error | Verify | The page height is continuous but the paper size is Default. Without a printer the width becomes A4 | Choose a paper size with a fixed width, such as Roll 80 mm |
| `BP3205` | Warning | Verify | Text on a continuous page or a roll label (one row of labels per page) uses a light color. Thermal printers print only black, so light text disappears | Use a dark text color |
| `BP3301` | Error | Verify | A slot expression uses a group level the report does not have — `RowOfGroup()` in a report without groups, or `RowOfGroup(2)` / `for group 2` with only one group. No row enters the slot, so the elements bound to it print nothing | Add the group, or change the level in **Design ▸ Rows ▸ Slot Data** |
| `BP3302` | Error | Verify | A slot expression gives a number, text or date instead of true or false. No row enters the slot | Compare the value, for example `Mod(RowOfGroup(), 2) = 1` |
| `BP3303` | Error | Verify | An element has a Slot No that is not in **Slot Data**, so it shows no data | Add the slot in **Design ▸ Rows ▸ Slot Data**, or change the element's Slot No |
| `BP3304` | Warning | Verify | A slot expression uses a group total such as `Sum(x for group 1)` — written directly or inside a computed value it refers to. The total is the same on every row of the group, so the slot takes all of a group's rows or none of them | If you meant to number the rows of a group, use `RowOfGroup()` instead. If you meant to pick whole groups, the warning can stay |
| `BP3305` | Error | Verify | A slot expression uses a page total (`for page`), directly or inside a computed value. Pages are not known yet when rows are split into slots, so no row enters the slot | Use a group total or a column instead |
| `BP3401` | Error | Verify | A language in the report's translations is not a valid language tag — the source language, a supported language, or the language of a translation | Use a tag such as `en`, `th` or `en-GB` |
| `BP3402` | Error | Verify | The report maps a language to a culture that does not exist, so numbers and dates cannot follow that language | Use a culture such as `en-US` or `th-TH` |
| `BP3403` | Error | Verify | An element has a translation in the report's own source language. The original text belongs in the element, so the two can disagree | Remove that translation and edit the element's text instead |
| `BP3404` | Error | Verify | A named text used by `Tr()` has no text in the source language. When a translation is missing, `Tr()` shows the key itself | Add the source-language text |
| `BP3405` | Warning | Verify | A translation does not belong to any translatable element: the element was renamed or deleted, the element type cannot be translated, or a computed value is no longer a single text in quotes. Also reported when the element is set not to be translated (**Translate** cleared) but a translation is still in the report | Rename or remove the translation. For a computed value, use `Tr()` in its expression |
| `BP3406` | Warning | Verify | `Tr("key")` uses a key that is not in the report's named texts, so the key itself is shown — unless the application supplies the text | Add the named text, or check the spelling of the key |
| `BP3407` | Warning | Verify | A language the report says it supports is missing some translations. Those texts show in the source language. Translations the application keeps outside the report count only when they are passed to Verify (`doc.Verify()`, or translation files next to the report in Studio) | Add the missing translations. For a name that is the same in every language, clear **Translate** on the element |
| `BP3408` | Warning | Verify | A translation of a named text uses different placeholders (`{0}`, `{1}` …) from the source text, so a value is missing or shown twice | Use the same placeholders; their order may differ |
| `BP3409` | Warning | Verify | The source language is English (the default) but most label texts are in Thai. English renders then never look up the English translations | Set the source language to `th` |
| `BP3410` | Warning | Verify | A translation is wider or taller than its element although the source text fits, so it is cut off in that language | Shorten the translation, widen the element, or turn on **Wrap Text** and **Auto Height** |
| `BP3411` | Warning | Verify | A translation uses characters the element's font does not have, so they print as empty boxes in that language. The message lists the characters by code | Choose a font that covers the language, for example a Noto font for that script, or add a font rule for that language |
| `BP3412` | Error | Verify | A font rule in the report's language settings is not valid: the language tag is not real, the font to replace or the replacement font is empty, or the size scale is outside 0.5 to 2.0 | Correct the rule |
| `BP3413` | Warning | Verify | A font rule names a font that no element in the report uses, so the rule changes nothing. This is usually a spelling mistake in the font name | Correct the font name, or remove the rule |

---

## BP41xx — Images

All found while the report runs. The element shows its error picture, or nothing, depending on
its settings.

| Code | Severity | Meaning | What to do |
|---|---|---|---|
| `BP4101` | Error | The image file was not found | A relative path is taken from the folder of the template |
| `BP4102` | Error | The image file could not be read | Check permissions, or whether another program has it open |
| `BP4103` | Error | The image could not be decoded — an unknown or damaged format | Save it again as PNG or JPEG |
| `BP4104` | Warning | The picture's rotation could not be applied. It is drawn, but may be turned | Rotate the file itself and save it without rotation information |
| `BP4105` | Error | **Transparent Color** is not a valid colour | Use `#RRGGBB` |
| `BP4106` | Error | **Transparent Color** or **Grayscale** could not be applied | The picture is drawn without the effect |

---

## BP42xx — Subbands

| Code | Severity | Found by | Meaning |
|---|---|---|---|
| `BP4201` | Error | Verify · Render | The subband has no settings |
| `BP4202` | Error | Verify · Render | The subband has nothing inside it |
| `BP4203` | Error | Verify · Render | The row height is not greater than zero |
| `BP4204` | Error | Verify · Render | No lookup dataset is chosen |
| `BP4205` | Error | Verify · Render | A link key is not set |
| `BP4206` | Error | Verify · Render | A link key expression cannot be read |
| `BP4207` | Error | Verify · Render | An element of a kind that cannot go inside a subband. Allowed: Computed, Label, Line, Shape, Image, Barcode |
| `BP4208` | Error | Verify · Render | An expression inside the subband cannot be read |
| `BP4209` | Error | Verify · Render | An expression inside the subband uses a column that is not in the subband's own dataset |
| `BP4210` | Error | Verify · Render | An expression inside the subband uses something not allowed there — an aggregate, `Lookup`, `LookupSet`, `Row`, `GroupNumber`, `RunningTotal`, `CumulativeSum` |
| `BP4211` | Error | Render | There were more rows than the subband could show, and the rest were cut off |

A subband with any problem other than `BP4211` prints **[Unbound]** in its place. When the dataset is
not chosen or not found, only that one problem is listed — not a separate one for every element
inside.

---

## BP43xx — CrossTab reports

All found while the report runs.

| Code | Severity | Meaning | What to do |
|---|---|---|---|
| `BP4301` | Error | The CrossTab has not been set up | **Design ▸ CrossTab** |
| `BP4302` | Error | There is no value to show in the cells | Add at least one value |
| `BP4303` | Error | There is nothing on the rows or the columns | Add at least one field to either |
| `BP4311` | Warning | More distinct columns than the column limit. The rest were merged into **Others**, or dropped | Use a field with fewer values — a month rather than a date — or filter the data |
| `BP4312` | Warning | The columns spread across more pages side by side than the page limit | The same remedy |

---

## BP44xx — Charts: how the chart is set up

| Code | Severity | Found by | Meaning |
|---|---|---|---|
| `BP4401` | Error | Verify · Render | The chart has no settings |
| `BP4402` | Error | Verify · Render | A chart in the Detail band must read a lookup dataset |
| `BP4403` | Error | Verify · Render | Charts cannot go in this band |
| `BP4404` | Error | Verify · Render | Charts cannot go in the background or foreground layer |
| `BP4405` | Error | Render | The chart is taller than the printable part of the page |
| `BP4406` | Error | Verify | The chart has no values |
| `BP4407` | Error | Verify | Pie and doughnut charts cannot have a series group |
| `BP4408` | Warning | Verify | Pie and doughnut charts use only the first value |
| `BP4409` | Error | Verify | The palette is **Named** but no name is given |
| `BP4410` | Warning | Verify · Render | The named palette does not exist; the standard palette is used |
| `BP4411` | Warning | Verify | The palette is **Custom** but has no colours; the standard palette is used |
| `BP4412` | Error | Verify | Scatter and bubble charts need a category — it is the X value |
| `BP4413` | Warning | Verify | A bubble chart has no second value for the bubble size |
| `BP4414` | Warning | Verify | The category scale setting does not apply to this kind of chart |
| `BP4415` | Warning | Verify | Pie and doughnut charts have no value axis; axis and per-value chart type settings are ignored |
| `BP4416` | Error | Verify | A value's axis must be 0 (primary) or 1 (secondary) |
| `BP4417` | Warning | Verify | A value's own chart type cannot be combined — use Column, Line or Area |
| `BP4418` | Warning | Verify | A value's own chart type is ignored on horizontal bar charts |
| `BP4419` | Warning | Verify | On a chart, conditional formats change only the colour of a point — set a back colour on the rule |
| `BP4420` | Warning | Verify | Downsampling applies to line and area charts only |
| `BP4421` | Warning | Verify | A 100% chart with a single series shows every bar full |
| `BP4422` | Error | Verify | A chart expression must not contain an aggregate — the chart adds up the values itself |
| `BP4423` | Warning | Verify | A chart expression uses a computed value that is itself a total; its scope may not match the chart |
| `BP4424` | Warning | Verify | A value adds up text; a count is used instead |
| `BP4425` | Warning | Verify | No category and no series group — the chart shows a single point |
| `BP4426` | Warning | Verify · Render | More than 24 series — too many to read |
| `BP4427` | Warning | Verify | The chart is smaller than 2 cm; axes, legend and labels suffer |

## BP45xx — Charts: what the data did

All found while the report runs, because they depend on the rows.

| Code | Severity | Meaning |
|---|---|---|
| `BP4501` | Warning | More categories than the hard limit; the rest were merged into **Others**, or dropped |
| `BP4502` | Warning | A value is not a number, so a count was used instead of a sum |
| `BP4503` | Warning | The aggregate is **None** but some categories have several rows; the first row's value is used |
| `BP4504` | Warning | There were more points than can be drawn usefully, so a representative set is shown |
| `BP4505` | Warning | Only some of the categories are shown |
| `BP4506` | Warning | A pie or doughnut had negative values; their size without the sign is used |

## BP46xx — Rotated text

All found by Verify. The report still prints; each code tells you that a setting is not used the way it reads.

| Code | Severity | Found by | Meaning |
|---|---|---|---|
| `BP4601` | Warning | Verify | The text angle is below -90 or above 90 degrees; the text is drawn at -90 or 90 |
| `BP4602` | Warning | Verify | **AutoHeight** is on, but rotated text keeps the height you drew |
| `BP4603` | Warning | Verify | **Wrap Text** is on, but slanted text does not wrap; only line breaks you typed start a new line (text at 90 or -90 degrees still wraps) |
| `BP4604` | Warning | Verify | A text angle is set on an element that is not a Label, Field or Computed element, so it is ignored |

## BP47xx — Stretch to band

All found by Verify. The report still prints; the element keeps the height you drew.

| Code | Severity | Found by | Meaning |
|---|---|---|---|
| `BP4701` | Warning | Verify | **Stretch to band** is on, but the band is not **AutoHeight**, so every row has the same height and there is nothing to stretch to |
| `BP4702` | Warning | Verify | The line is slanted or drawn upwards; only its second end point (Y2) moves down as the row grows, so its angle changes |
| `BP4703` | Warning | Verify | **Stretch to band** is set on an element that is not a Line, Shape, Label, Field or Computed element, so it is ignored |
| `BP4704` | Warning | Verify | **Stretch to band** has no effect where the element is: in a label or crosstab report, on the background or foreground layer, inside a sub band, or on a horizontal line |

---

**See also** — [Expressions in the Designer](Studio-14-Expressions-In-The-Designer) ·
[Diagnostics and Error Handling](Render-14-Diagnostics-And-Errors) ·
[Troubleshooting](Appendix-02-Troubleshooting)
