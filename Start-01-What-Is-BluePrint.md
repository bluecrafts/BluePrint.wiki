# What Is BluePrint

**What this chapter covers** — the three products that make up BluePrint, who each one is for, and
which parts of this manual you should read.

---

## The three products

BluePrint is a business reporting platform for Windows desktop applications. It ships as three
separate products that share one report file format.

| Product | You are | What you do with it |
|---|---|---|
| **BluePrint Studio** | A report author | Design report templates, connect them to your data, preview, print, and export |
| **BluePrint Render** | An application developer | Load a template in your own application and print, preview, or export it |
| **BluePrint Designer** | An application developer | Embed the report designer in your own application so that your users can edit templates |

All three read and write the same template file, so a template designed in Studio runs unchanged
inside your own application.

## What a report can produce

| Output | Notes |
|---|---|
| **Print** | Any installed Windows printer |
| **PDF** | No additional software required |
| **Excel** | Two modes: Tabular (a plain data table) or Display layout (the page as it looks) |
| **HTML** | One file, or split across several files |
| **CSV** | Plain data only |
| **Image** | PNG, JPEG, WEBP, or BMP — one file per page |

Printing and most export formats let you choose which pages to produce. The text format for that is
described in [Page Range Syntax](Reference-12-Page-Range-Syntax), and the Studio
side of it in [Page Setup and Printing](Studio-16-Page-Setup-And-Printing).

## What BluePrint is not

- It is not a cloud or browser-based designer. Studio and Designer are Windows desktop software.
- It does not schedule or deliver reports for you.
- It does not read OLAP cubes.
- It does not ship a database driver. You add the driver for your own database — every product
  page in this manual says how.

## Where to go next

| If you want to | Read |
|---|---|
| Design your first report | [Page Setup and Printing](Studio-16-Page-Setup-And-Printing) |
| Look up the exact page-range rules | [Page Range Syntax](Reference-12-Page-Range-Syntax) |
