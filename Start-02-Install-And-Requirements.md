# Install and Requirements

**What this chapter covers** — what you need in place before running BluePrint, and what to install
on a server that has no desktop.

There is no installer. Every product is a folder you copy.

---

## What you need

| You are | You need |
|---|---|
| Running **Studio** | Windows, and the **.NET 10 Desktop Runtime** |
| Adding **Render** to a Windows application | Windows, and the .NET 10 Desktop Runtime |
| Adding **Render** to a service that only writes files | .NET 10 on any operating system it supports |
| Embedding **Designer** | Windows, and the .NET 10 Desktop Runtime |

Studio and Designer are Windows desktop software. Only the file-writing part of Render runs
anywhere else — see [On a server with no desktop](#on-a-server-with-no-desktop).

### The runtime

Two different downloads carry the same version number, and picking the wrong one is the most common
first problem:

| Download | Use it for |
|---|---|
| **.NET Desktop Runtime 10** | Studio, and any application with a window |
| .NET Runtime 10 | A service or console application that never draws anything |

The Desktop Runtime includes the plain one, so if you are unsure, install the Desktop Runtime.

If it is missing, Studio does not start and Windows offers to fetch it for you.

### Windows

Anything still supported by .NET 10 itself. In practice that means **Windows 10 or later**, or
**Windows Server 2016 or later**. Nothing else has to be turned on — no separate framework, no
printer subsystem beyond the printers you already have.

---

## What is in the download

```
BluePrint\
  Studio\                      the report designer application
    BluePrint.Studio.exe
    ...
    DataProvider\              database drivers you add (see below)
  lib\                         the assemblies you reference from your own code
    BluePrint.Core.dll
    BluePrint.Expression.dll
    BluePrint.Render.dll
    BluePrint.Render.WPF.dll
    BluePrint.Designer.dll
    BluePrint.UI.dll
    BluePrint.Barcode.dll
    BluePrint.Barcode.Render.dll
    BluePrint.DataSources.dll
  DataProvider\                ready-made driver folders, one per database
  assets\fonts\                fonts shipped so reports look the same everywhere
  SampleReport\                example templates and data — start here
  manuals\                     this manual
  LICENSE.txt                  the agreement - keep it with anything you redistribute
```

Which of the assemblies you actually reference depends on what you are building. [What You Get and
How to Reference It](Render-01-What-You-Get) has the list.

---

## Installing Studio

1. Unpack the download anywhere you can write — your own folder is fine, `Program Files` is not
   required and brings permission questions with it.
2. Run `BluePrint.Studio.exe`.

That is the whole installation. Nothing is written to the registry, no service is created, and
removing the folder removes the program.

### Check it works

Open `SampleReport/Basic/sales-summary.bpt` from the download, then
**Data ▸ Retrieve**, pick `SampleReport/Basic/data/sales-summary.csv`, and **Preview ▸ Preview**. You should
see a grouped sales report with totals. That path needs no database and no driver.

[Quickstart: Report Author](Start-03-Quickstart-Report-Author) walks through it properly.

---

## Adding a database driver

**BluePrint ships without any database driver.** Nothing in the program can talk to a database
until you add one. This is deliberate — you choose the driver, its version, and its licence terms.

For Studio, a driver is a folder:

1. Copy one folder out of `DataProvider\` in the download to the `DataProvider\` folder next to
   `BluePrint.Studio.exe`.
2. Start Studio and open **Database ▸ Database Profile…**. The database you copied should show its
   driver name beside it instead of *unavailable*.

| Folder | Database |
|---|---|
| `MSSQL` | SQL Server |
| `PostgreSQL` | PostgreSQL |
| `Firebird` | Firebird |
| `SQLite` | SQLite |
| `Oracle` | Oracle |
| `MySQL` | MySQL |

The sample reports in `NorthwindBpt/` use **SQLite**, which is a
single file with no server behind it — so copying the `SQLite` folder is enough to work through
every database example in this manual.

For your **own application**, a driver is a NuGet package and one line of startup code instead. See
[Connecting to a Database](Render-04-Connecting-To-A-Database).

> The licence of the driver you choose is yours to accept, and they are not all alike. [License and
> Notices](Start-07-License-And-Notices) explains why that matters and which one is the awkward
> case.

---

## Deploying your own application

Copy the files. There is no installer step, nothing to register, and nothing written outside your
own folder.

The layout, including the two folders worth planning for up front, is in [What You Get and How to
Reference It](Render-01-What-You-Get).

---

## On a server with no desktop

A service that turns templates into PDF, Excel, HTML, CSV, or images needs no desktop and no
Windows. Leave `BluePrint.Render.WPF` out and the rest runs in a plain container.

Two operating-system packages have to be installed, because reports must break lines and choose
fonts the same way everywhere:

| | Debian and Ubuntu | Alpine |
|---|---|---|
| Line-breaking and sorting rules | `libicu-dev` | `icu-libs` **and `icu-data-full`** |
| Font handling | `fontconfig` | `fontconfig` |

Also set `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false`, and copy the fonts your reports use into the
image.

> ⚠ On Alpine, **`icu-data-full`** matters. The cut-down data package leaves out the word lists for
> Thai and several other languages, so text still appears but breaks in the wrong places — which is
> very hard to recognise from a screenshot.

If the line-breaking rules are missing, the process stops at startup with a message saying so. That
is on purpose: silently breaking text in the wrong place would be worse.

The full container recipe is in [Server-Side and Headless
Rendering](Render-13-Server-Side-Rendering).

---

**See also** — [Quickstart: Report Author](Start-03-Quickstart-Report-Author) ·
[What You Get and How to Reference It](Render-01-What-You-Get) ·
[License and Notices](Start-07-License-And-Notices)
