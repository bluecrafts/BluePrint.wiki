# License and Notices

**What this chapter covers** — the licence you get with BluePrint, what you may redistribute, and
the licence consequences of the database driver you choose.

That last one is the part people miss. BluePrint ships **no** database driver, so the one you add is
one you have accepted the terms of — and they are not all alike.

---

## BluePrint itself

BluePrint is released under the **BluePrint Community Library License**. The terms are in
**`LICENSE.txt`**, beside `README.md` at the top of the project repository and at the top of the
download. **That file is the agreement**; the summary below is only a summary, and nothing in this
chapter changes it.

| | |
|---|---|
| **What you get** | Compiled library binaries. No source code is distributed under this licence |
| **Free to use** | For any purpose, **including commercial use** — personal projects, internal tools, and the products and services you sell. No fee and no registration |
| **Free to redistribute** | The library binaries, inside your own application, with the licence and copyright notice kept intact |
| **Needs a commercial licence** | Production use by an enterprise: an organisation whose **annual revenue**, together with the companies it controls or is controlled by, is **above USD 10 million**. Evaluation, development, and testing stay free |
| **Not permitted** | Removing or altering copyright notices; misrepresenting the origin of the software; implying endorsement without written permission; decompiling or reverse engineering the binaries |
| **Warranty** | None. The software is provided as is, and liability is limited as far as the law allows |

If the revenue threshold might apply to your organisation, settle it before you ship rather than
after — it is the one term that changes what you have to do. Commercial licences and questions:
**craftman@bluecrafts.co**.

> This manual is also published as a wiki, which is a separate repository and does not carry
> `LICENSE.txt`. Read it in the repository or in the download.

BluePrint is distributed as compiled assemblies. There is no installer, nothing is registered on the
machine, and deploying it means copying files into your own application's folder.

---

## What ships inside BluePrint

Three kinds of thing, and it is worth knowing which is which.

### Written for BluePrint, no third party involved

| Part | Note |
|---|---|
| **Barcodes and QR codes** | Every symbology is encoded by BluePrint's own code. No barcode library is involved |
| **Excel export** | The spreadsheet writer is BluePrint's own |
| **Charts** | Drawn by BluePrint. No charting library is involved |
| **PDF writing** | BluePrint's own writer |

> Barcodes are worth stating plainly because anyone reviewing licences **looks for** a barcode
> library and, not finding one, assumes something was missed. Nothing was missed — there is no such
> component to declare. The patents on these symbologies have expired and the specifications are
> open standards.

### Third-party components that are redistributed

| Component | Licence | What it is |
|---|---|---|
| **SkiaSharp** · **HarfBuzzSharp** | MIT | Measuring and drawing text |
| **Fluent UI System Icons** | MIT | The toolbar and menu icons |

The table above is the list of third-party components. Each one is covered by the licence named
against it, not by `LICENSE.txt`. **Several of these licences require their notice to travel with
the software** — that is the whole of what they ask in return — so keep each component's copyright
and licence notice with anything you redistribute. Every BluePrint NuGet package carries them in
`THIRD-PARTY-NOTICES.md`, beside `LICENSE.txt`.

### Fonts, and why they are shipped at all

Reports must look the same on a developer's machine and on a server with almost no fonts installed.
Shipping the fonts is what makes that true. Every bundled font is under a licence that explicitly
allows being distributed with a program.

> One font that would otherwise have been an obvious choice is **not** included, because its licence
> would have placed obligations on everyone who redistributes BluePrint. It was replaced with an
> openly licensed font of the same style. Reports that name the original are drawn with the
> replacement, and you can turn that substitution off if you have licensed the original yourself.

---

## The database driver is yours, and so are its terms

**BluePrint contains no database driver.** Not for any system. You add the one you need — as a NuGet
package in your own application, or as a folder for Studio.

Three reasons, and the third is a licensing one:

- **You choose the version.** Drivers ship security fixes on their own schedule, and you should not
  have to wait for a BluePrint release to take one.
- **You ship only what you use.** One driver, not six.
- **You choose the licence.** No driver's terms are imposed on you by us.

That last point is not hypothetical:

| Database | Package | Licence |
|---|---|---|
| SQL Server | `Microsoft.Data.SqlClient` | MIT |
| PostgreSQL | `Npgsql` | PostgreSQL License |
| Firebird | `FirebirdSql.Data.FirebirdClient` | Initial Developer's Public License |
| SQLite | `Microsoft.Data.Sqlite` | MIT |
| Oracle | `Oracle.ManagedDataAccess.Core` | Oracle's own licence — read it |
| MySQL | `MySqlConnector` | MIT |

> ⚠ **MySQL is the case to watch.** The widely used official driver is **GPL-licensed**, which
> places obligations on software that ships with it. `MySqlConnector` is an MIT-licensed driver for
> the same database, and it is the one this manual uses throughout. If you choose the other, that is
> your decision to make with your own legal advice — but make it deliberately.

Verify the licence of any driver against the package itself before you ship. Terms change between
versions, and the package is the authority — not this table.

Each driver folder shipped for Studio contains a `PACKAGE.txt` naming the exact package, its
version, and its licence — and, where the licence requires the text to travel with it, the licence
text as well.

---

## Sample data

The Northwind sample database in `NorthwindDB/` comes from the
[northwind-SQLite3](https://github.com/jpwhite3/northwind-SQLite3) project and is distributed under
its MIT licence.

Everything in the other samples — the companies, the product codes, the numbers — is invented.

---

## What you may redistribute

| | |
|---|---|
| **The BluePrint assemblies**, inside your own application | Yes, with `LICENSE.txt` and the copyright notice kept intact — and subject to the enterprise threshold above |
| **`LICENSE.txt`**, alongside them | Required. It is what makes the redistribution permitted |
| **The notices of the third-party components**, alongside them | Required by several of the third-party licences — the components and their licences are listed under *What ships inside BluePrint* above |
| **The bundled fonts**, with your application | Allowed by each font's licence. Do not sell them on their own |
| **The sample templates**, as a starting point for your own | Yes |

**BluePrint's source code is not distributed and is not yours to pass on.** What you redistribute
are the compiled libraries.

If you are unsure whether a particular arrangement is covered, ask before you ship rather than after
— write to **craftman@bluecrafts.co**.

---

**See also** — [Install and Requirements](Start-02-Install-And-Requirements) ·
[Connecting to a Database](Render-04-Connecting-To-A-Database) ·
[Fonts, Text and Culture](Render-11-Fonts-Text-And-Culture)
