# Display Format Reference

**What this chapter covers** — the format text that controls how a value is written out: numbers,
dates, times, text, and true-or-false.

A display format changes **how a value is shown**. It never changes the value itself, and it never
decides whether an element is visible — that is a separate setting.

---

## Which set of rules applies

The format is interpreted according to the **type of the value**, not according to how the format
looks:

| The value is | Rules |
|---|---|
| A number | [Numbers](#numbers) |
| A date, a time, or both | [Dates and times](#dates-and-times) |
| Text | [Text](#text) |
| True or false | [True or false](#true-or-false) |

A format that does not suit the value is ignored and the value is written out plainly. Nothing
fails.

---

## Numbers

### Up to four parts

A number format can have up to four parts, separated by semicolons:

```
positive ; negative ; zero ; no value
```

```
#,##0.00;[RED](#,##0.00);"Zero";"No Data"
```

| The value is | You get |
|---|---|
| `150` | `150.00` |
| `-50` | `(50.00)` in red |
| `0` | `Zero` |
| missing | `No Data` |

You do not have to supply all four:

| Parts given | Behaviour |
|---|---|
| 1 | Used for everything. Negatives get a minus sign |
| 2 | The second is used for negatives |
| 3 | The third is used for zero |
| 4 | The fourth is used when there is no value at all |

The fourth part is the one to know about, because it is the only way to print something in place of a
blank without writing an expression.

### The building blocks

| | Means |
|---|---|
| `0` | A digit. A zero is printed if there is none |
| `#` | A digit, if there is one |
| `.` | The decimal point |
| `,` | The thousands separator |
| `%` | Multiply by 100 and add a per-cent sign |
| `E+00` | Scientific notation |
| `\x` | The character `x` itself, even if it is one of the above |
| `"..."` or `'...'` | That text, exactly |
| Anything else | Itself |

Because anything else is printed as itself, a currency symbol needs no special treatment:

| Format | `1234.5` becomes |
|---|---|
| `#,##0` | `1,235` |
| `#,##0.00` | `1,234.50` |
| `0.00%` | `123450.00%` |
| `0000` | `1235` |
| `0.###` | `1234.5` |
| `$#,##0.00` | `$1,234.50` |
| `฿#,##0.00` | `฿1,234.50` |
| `#,##0;(#,##0)` | `1,235`, and `(1,235)` when negative |

### Colour per part

```
[RED]
```

Put a colour name in square brackets at the front of a part and values matching that part are drawn
in it:

```
#,##0.00;[RED](#,##0.00)
```

Positive numbers in the normal colour, negatives in red and in brackets. This is the accountant's
convention, and because the format itself decides it, no expression is needed.

A colour expression on the element overrides this colour — see
[Which style wins](Reference-09-Property-Reference#which-style-wins).

The decimal separator, the thousands separator, and the currency symbol all follow the report's
culture — see [Culture](#culture).

---

## Dates and times

| | Means | Example |
|---|---|---|
| `d` · `dd` | Day, without and with a leading zero | `6` · `06` |
| `ddd` · `dddd` | Day name, short and full | `Mon` · `Monday` |
| `M` · `MM` | Month number | `7` · `07` |
| `MMM` · `MMMM` | Month name, short and full | `Jul` · `July` |
| `yy` · `yyyy` | Year, two and four digits | `26` · `2026` |
| `H` · `HH` | Hour on a 24-hour clock, without and with a leading zero | `9` · `09` · `14` |
| `h` · `hh` | Hour on a 12-hour clock, without and with a leading zero. Use with `tt` | `2` · `02` |
| `m` · `mm` | Minutes, without and with a leading zero — after an hour (see below) | `5` · `05` |
| `s` · `ss` | Seconds, without and with a leading zero | `7` · `07` |
| `tt` · `t` | The AM or PM marker, in full and as one letter | `PM` · `P` |
| `/` `:` `-` `,` space, anything else | Itself | |

| Format | Gives |
|---|---|
| `dd/MM/yyyy` | `06/07/2026` |
| `d/M/yyyy` | `6/7/2026` |
| `MM-dd-yyyy` | `07-06-2026` |
| `yyyy-MM-dd HH:mm` | `2026-07-06 14:35` |
| `dddd, MMMM dd, yyyy` | `Monday, July 06, 2026` |
| `ddd dd MMM yyyy` | `Mon 06 Jul 2026` |
| `HH:mm:ss` | `14:35:20` |
| `H:m:s` | `14:35:20` |
| `hh:mm tt` | `02:35 PM` |
| `dd/MM/yyyy HH:mm:ss` | `06/07/2026 14:35:20` |

### 12-hour or 24-hour

**The case of the `h` decides, and nothing else.** `H` and `HH` give a 24-hour clock; `h` and `hh`
give a 12-hour clock, whether or not the format also contains `tt`.

| Format | At 14:07 |
|---|---|
| `HH:mm` | `14:07` |
| `hh:mm tt` | `02:07 PM` |
| `hh:mm` | `02:07` — a 12-hour clock with no marker, so 2 p.m. and 2 a.m. look the same |

If you want the time of day without AM or PM, write `HH`.

The marker that `tt` prints follows the report's culture: `PM` in English, and the Thai word for
afternoon in Thai. It is always written in capitals; there is no lower-case form such as `pm`.

### Time formats from other reporting tools

Some reporting tools read time formats differently: they show a 24-hour clock **unless the format
contains an AM/PM marker**, the case of the `h` does not matter, and the marker is written `AM/PM`,
`am/pm`, `A/P`, or `a/p`. The same format text then means something else in BluePrint:

| Format written for such a tool | Write in BluePrint |
|---|---|
| `hh:mm` · `hh:mm:ss` | `HH:mm` · `HH:mm:ss` |
| `h:mm` | `H:mm` |
| `hh:mm AM/PM` · `HH:mm am/pm` | `hh:mm tt` |
| `h:mm A/P` | `h:mm t` |

**Reports brought in with Import are converted for you**, both in the format of each element and in
the format text inside `String(value, 'format')`. You only need this table for formats you copy in by
hand, or for reports imported by an earlier version of BluePrint — import those again, or change `hh`
to `HH` yourself.

### Two things that are forgiving

**Upper and lower case are corrected for you.** `DD/MM/YYYY` and `dd/mm/yyyy` both mean
`dd/MM/yyyy`. You do not have to remember which letters are case-sensitive.

**`m` and `mm` mean minutes only after an hour.** Since months and minutes are written with the
same letters, the position decides:

| Format | The `m` or `mm` is |
|---|---|
| `dd/mm/yyyy` · `d/m/yyyy` | the month — there is no hour before it |
| `HH:mm:ss` · `H:m:s` | minutes — an hour comes immediately before |
| `dd/MM/yyyy HH:mm:ss` | the first is the month, the second is minutes |

Three or four letters (`MMM`, `MMMM`) are always the month name.

So the obvious thing works, and you only need this table when a format surprises you.

Day names, month names, and the AM or PM marker all follow the report's culture.

### Today, now, and the print date

`Today()`, `Now()`, and `PrintDate()` take their value when each page is drawn, so every page of one
report shows the same moment. A format works on them like on any other date:

| Expression or element format | Gives |
|---|---|
| `String(Today(), "dd/MM/yyyy")` | `13/10/2026` |
| `String(Now(), "HH:mm")` | `14:07` |
| `"Printed " + String(PrintDate(), "d MMM yyyy")` | `Printed 13 Oct 2026` |
| An element showing `Today()` with the format `dd.MM.yyyy` | `13.10.2026` |

Without a format, the report's culture decides: `Today()` and `PrintDate()` give its short date, and
`Now()` gives its short date and long time. With `th-TH` that is `13/10/2569` and
`13/10/2569 14:07:09`; with `en-US` it is `10/13/2026` and `10/13/2026 2:07:09 PM`. The same applies
when the date is joined to other text, as in `"Printed " + Today()`.

Because the value is not known until the page is drawn, these three can be **shown and formatted but
not calculated with**. `Year(Today())` and `DateAdd("d", 1, Today())` do not work and show the
expression in brackets instead of a value. To calculate with the current date, do it in the query —
see `Today()`, `AddDays`, and `DiffDays` in [Portable SQL Functions](Reference-13-Portable-SQL-Functions).

---

## Text

| | Means |
|---|---|
| `@`, or no format at all | Show the text as it is |
| `0` | Take the next character from the value |
| `>` | From here on, upper case |
| `<` | From here on, lower case |
| `\x` | The character `x` itself |
| Anything else | Itself, without consuming a character from the value |

| Format | `"1234567890"` becomes |
|---|---|
| `000-00-0000` | `123-45-67890` |
| `@` | `1234567890` |

| Format | `"abc"` becomes |
|---|---|
| `>000` | `ABC` |
| `<000` | `abc` |

This is for **display only**. It does not restrict or check what anybody types — BluePrint reports
show data, they do not collect it.

---

## True or false

```
truthy ; falsy
```

| Format | `true` · `false` |
|---|---|
| `Yes;No` | `Yes` · `No` |
| `Paid;Outstanding` | `Paid` · `Outstanding` |
| `Y;N` | `Y` · `N` |

With no format at all you get `True` and `False`, in English, whatever the culture. If you want
anything else — including another language — set a format.

---

## Named formats

Instead of spelling out a format you can name one, and the right pattern for the report's culture is
used:

| Name | Applies to | `en-US` gives | `th-TH` gives |
|---|---|---|---|
| `[general]` | anything | No formatting at all | the same |
| `[shortdate]` | dates | `M/d/yyyy` | `d/M/yyyy`, with the Buddhist year |
| `[longdate]` | dates | `dddd, MMMM d, yyyy` | the Thai long form |
| `[time]` | times | `h:mm:ss tt` | `H:mm:ss` |
| `[currency]` | numbers | `$#,##0.00` | `฿#,##0.00` |
| `[percent]` | numbers | `0.00%` | the same |

Two can be combined with a space: `[shortdate] [time]`.

Use a named format when the report may be produced for readers in more than one place, and a written
format when the presentation must be identical everywhere — `$#,##0.00` stays dollars whatever the
culture, while `[currency]` does not.

---

## Culture

Formats are interpreted using the **report's own culture**, not the culture of the machine producing
the report. That is what makes the same template produce the same output on a developer laptop and
on a server.

```csharp
report.SetCulture("th-TH");
```

| The report's culture | Behaviour |
|---|---|
| A culture name, such as `en-US` | That culture. The output does not depend on the machine. This includes `Today()`, `Now()`, and `PrintDate()` shown without a format |
| Not set, empty, or `none` | Falls back to the machine's culture — avoid this on a server |
| A name that is not a real culture, such as `en-UU` | Treated as not set. The Designer refuses such a name, but a template written by hand can still contain one |

In the Designer the culture is set under **Layout → Culture** with nothing selected — see
[The Property Panel](Studio-13-The-Property-Panel#report-groups).

With `th-TH`, four-digit years are written as Buddhist-era years automatically. There is no separate
setting for it.

---

**See also** — [Data Types and Missing Values](Reference-03-Data-Types-And-Null-Behavior) ·
[Built-In Function Reference](Reference-04-Built-In-Functions) ·
[Fonts, Text and Culture](Render-11-Fonts-Text-And-Culture)
