# Connecting to a Database

**What this chapter covers** — adding the driver for your database, creating and testing a connection profile,
and checking which driver Studio loaded when something is not right.

Two steps, in this order. The driver comes first, because until it is there the database is not even
offered to you.

---

## Studio ships without database drivers

Not one, for any database. Nothing in Studio can reach a database until you add a driver.

This is deliberate. A driver is third-party software with its own version history and its own
licence, and neither should be forced on you by a reporting tool. The cost is one folder to copy,
once.

> **Developers embedding BluePrint do this differently** — a NuGet package and one line of startup
> code. See [Connecting to a Database](Render-04-Connecting-To-A-Database) in the
> integration guide. The two methods are not interchangeable: Studio has no project to add a package
> to, and an application has no folder beside `BluePrint.Studio.exe`.

---

## Step 1 — add the driver

The release contains a `DataProvider` folder holding one ready-made folder per database.

**Copy the folder for your database into a folder named `DataProvider` beside
`BluePrint.Studio.exe`, then restart Studio.**

```
<the folder Studio is in>\
  BluePrint.Studio.exe
  DataProvider\
    SQLite\          <- copied in, unchanged
```

Six folder names are accepted, and they are the only six:

**`MSSQL` · `PostgreSQL` · `Firebird` · `SQLite` · `Oracle` · `MySQL`**

Each folder also carries a `PACKAGE.txt` naming the driver, its version, and its licence.

### Three rules that are easy to break

- **Both names are exact.** `DataProvider` and, inside it, the database name. A folder called
  `SQLite-backup` or `SQLite 2` is ignored — deliberately, because two folders for the same database
  would leave Studio choosing between them.
- **One folder per database.** Do not merge drivers into a single folder. They depend on different
  versions of the same support libraries, and merged they collide.
- **Keep the folder as it came.** Removing files from it, or copying files into it from somewhere
  else, is the usual cause of a driver that appears and then fails.

**Drivers are read once, at startup.** A folder that is there is used; one you delete is gone at the
next start. There is no setting, and nothing is remembered anywhere else — which is what stops a
report from working on one machine and not on another for reasons nobody can see.

---

## Step 2 — create a profile

**Database ▸ Database Profile…** lists the six databases as a tree. A database whose driver is
installed shows the driver beside its name; one without a driver is greyed out and marked
**unavailable** (see [Checking the driver](#checking-the-driver) below).

The buttons on the right follow what is selected in the tree:

| Selected | Buttons |
|---|---|
| A database | **New Profile** · **Provider Information** |
| A profile | **Connect** · **Disconnect** · **Properties** · **Delete** |

The same commands are on the right-click menu, which also has **Duplicate Profile** (see
[Copying a profile](#copying-a-profile)).

![The Database Profile window, with a Northwind profile for every database and SQLite selected](images/studio-05-database-profile.png)

1. **Select the database you want and click New Profile.** It is greyed out on any database whose
   driver is not installed, so you find out now rather than when a report fails to print.
2. **Fill in the connection details.** The window opens with sensible defaults already in place —
   see [What a new profile starts with](#what-a-new-profile-starts-with). What is asked for depends
   on the database:

| | Asks for |
|---|---|
| SQL Server | Server · Database · User ID · Password, or Windows authentication |
| PostgreSQL · MySQL | Server · Port · Database · User ID · Password |
| Firebird | Data Source · Port · Database · User · Password · Role · Charset |
| Oracle | **Basic:** Host · Port · Service Name — or **TNS / Descriptor:** Data Source — then User ID · Password · Schema |
| **SQLite** | **Data Source** — the path to the `.db` file, with a **…** button to browse for it. Password only if the file is encrypted |

3. **Click Test Connection** to check the details without saving them. The result appears in the
   line above the buttons — see [Testing a connection](#testing-a-connection).
4. **Save**. The new profile is selected; click **Connect**. A tick appears beside it.

The profile with the tick is the **active** one — the one Retrieve uses and the one the Data Source
dialog asks for a column list. Only one profile is active at a time, so connecting one disconnects
the others. **Disconnect** leaves no profile active. Double-clicking a profile connects it too.

**Connect only succeeds against a database that answers.** Studio opens a real connection first; if
that fails it tells you why, and the profile you had active before stays active. The same check runs
when you change the settings of the active profile — if the new settings no longer connect, the
changes are still saved, but the profile stops being active until you fix them and click **Connect**.

> **Profiles are stored on the machine, not in the report.** A `.bpt` file records which data source
> it wants and the query to run, and never a connection string or a password. Sending a report to a
> colleague never sends them your credentials — they point it at their own profile.

### What a new profile starts with

- **Server is `localhost`** for every database that has a server. Change it if the database is on
  another machine.
- **Grey text in an empty box is a hint, not a value.** Two kinds:
  - **The value used when you leave the box empty** — the standard port (`5432` · `3306` · `3050` ·
    `1521`), the Firebird user `SYSDBA`, and for Oracle `(login user)` in Schema, which means the
    tables of the user you log in as. Leave the box empty and that is exactly what is used.
  - **A suggestion only** — the usual administrator name (`sa` · `postgres` · `root`). An empty User ID
    is sent empty; type the name you actually use.
- **A password is never filled in**, not even the well-known default of a database.
- **The profile name follows what you type.** A new profile starts as `PostgreSQL 1`, `SQLite 1`, …;
  once you choose the database it becomes `localhost/Northwind` for a server and database, or
  `northwind` for a SQLite file. It stops following as soon as you type a name of your own; clear the
  name box and it starts following again.
- **Two profiles for the same database cannot share a name.** A name already taken gets `_1`, `_2`, …
  added automatically; typing one yourself is refused when you save. Profiles for *different*
  databases may share a name — every example in this chapter is called `Northwind`.

The pictures for each database are in [Settings for each database](#settings-for-each-database).

### Testing a connection

**Test Connection** tries the details on the screen, without saving them. While it waits, the line
above the buttons says where it is connecting to, counts the seconds, and offers **Stop**:

| You see | Meaning |
|---|---|
| **Connecting to localhost:5432 …  3 s  Stop** | Still waiting. **Stop** gives you the window back at once; **Cancel** stops and closes |
| ✅ **Connected in 0.4 s** | The details work |
| ❌ **Cannot reach localhost:5433 — …** | The reason, in one line. Point at it for the full text; right-click to copy it |

The message disappears as soon as you change anything, because it no longer describes what is on
the screen. **Connect** in the Database Profile window shows the same line along the bottom of that
window while it waits.

**A wrong server or port fails within 3 seconds.** Before handing over to the driver, Studio checks
that something is listening at that address, so a typing mistake does not leave you waiting. Everything
else — a wrong password, a database that does not exist — is reported by the database itself, and
any connection gives up after **15 seconds**.

> The 3-second check is skipped where the port cannot be known in advance: a SQL Server named
> instance (`server\SQLEXPRESS`) or SQL Server on this computer without a port, an Oracle TNS alias,
> and SQLite. Those go straight to the driver.

### Choosing the database from the server

For **SQL Server, PostgreSQL and MySQL**, the **…** button beside **Database** asks the server which
databases you may use and lets you pick one. It becomes available once there is enough to log in —
Server and User ID, or Server and Windows authentication for SQL Server. Until then, point at it to
see what is missing.

![Choosing a database from a PostgreSQL server](images/studio-05-select-database.png)

- **Only databases your login can open are listed.** One you can see but not open would fail as
  soon as you connected.
- **System databases are hidden** (`master`, `mysql`, …). Tick **Show system databases** to see them.
- Type in **Filter** to narrow a long list; double-click to choose.

For **Firebird** and **SQLite** the **…** button opens a file instead. A Firebird database is a path
**on the server**, so browsing only helps when the server is this computer.

### Oracle — Basic or TNS

Oracle has no "Database" box, because Oracle names a database differently: you connect to a
**service** on a host — `FREEPDB1`, `XEPDB1`, `ORCLPDB1`, whatever your administrator set up — and
inside it, each user's tables form a **schema**.

| Connection type | Fill in | Use it when |
|---|---|---|
| **Basic** | Host · Port (empty = `1521`) · **Service Name** | You know the host and the service name. The usual case |
| **TNS / Descriptor** | **Data Source** — a TNS alias, an EZ-connect string, or a full connect descriptor | Your company uses `tnsnames.ora`, or the database is identified by a SID |

A new profile starts in Basic. A profile made before Basic existed opens in TNS / Descriptor, with
its Data Source unchanged, and connects exactly as before.

**Schema** is optional. Empty means the tables of the user you log in as. To report on another
user's tables, use the **…** button beside it: it lists every schema you can see tables in, with
Oracle's own system schemas hidden.

![Choosing a schema on an Oracle database](images/studio-05-select-schema.png)

### Copying a profile

Right-click a profile and choose **Duplicate Profile** to make a copy with everything in it,
password included — useful when a second profile differs by one setting, such as another database on
the same server. The copy is placed under the original, named with `_1` (or the next free number),
and is not active until you connect it.

### Trying it with the samples

`NorthwindDB/SQLite/northwind.db` is a complete Northwind database in a single SQLite file, so the
whole of this chapter can be worked through with no server:

```
Data Source   NorthwindDB\SQLite\northwind.db
```

Copy the `SQLite` folder in, make a profile pointing at that file, set it active, and every report
in `NorthwindBpt/` runs.

> The same folder holds the same tables and rows as a SQL script for SQL Server, PostgreSQL, MySQL,
> Oracle and Firebird, if you would rather work against a server.

---

## Settings for each database

Each database below is shown twice: the **New Profile** window exactly as it opens, and the same
window filled in for the Northwind sample after **Test Connection** succeeded. The second picture is
of a real connection; only the password is hidden.

The file-based databases were copied to `C:\Database` for these pictures. Put yours wherever you
like — the path is simply what you type or browse to.

### SQL Server

![A new SQL Server profile](images/studio-05-default-mssql.png)

![A SQL Server profile connected to Northwind](images/studio-05-connect-mssql.png)

| | Example |
|---|---|
| Server | `localhost\SQLEXPRESS2025` — a named instance. Use `server,port` for a fixed port |
| Database | `Northwind` — or choose it with **…** |
| Windows Authentication | ticked — log in as your Windows account; User ID and Password disappear |

### PostgreSQL

![A new PostgreSQL profile](images/studio-05-default-postgresql.png)

![A PostgreSQL profile connected to Northwind](images/studio-05-connect-postgresql.png)

| | Example |
|---|---|
| Server | `localhost` |
| Port | empty — `5432` is used |
| Database | `northwind` — or choose it with **…** |
| User ID · Password | `postgres` and its password |

### MySQL

![A new MySQL profile](images/studio-05-default-mysql.png)

![A MySQL profile connected to Northwind](images/studio-05-connect-mysql.png)

| | Example |
|---|---|
| Server | `localhost` |
| Port | empty — `3306` is used |
| Database | `northwind` — or choose it with **…** |
| User ID · Password | `root` and its password |

### Firebird

![A new Firebird profile](images/studio-05-default-firebird.png)

![A Firebird profile connected to Northwind](images/studio-05-connect-firebird.png)

| | Example |
|---|---|
| Data Source | `localhost` — the machine the Firebird server runs on |
| Port | empty — `3050` is used. Set it when two Firebird versions run on one machine |
| Database | `C:\Database\NORTHWIND.FDB` — the path **as the server sees it** |
| User · Password | User left empty, so `SYSDBA` is used, with its password |
| Charset | `UTF8` |

### Oracle

![A new Oracle profile](images/studio-05-default-oracle.png)

![An Oracle profile connected to Northwind](images/studio-05-connect-oracle.png)

| | Example |
|---|---|
| Connection type | **Basic** |
| Host | `localhost` |
| Port | empty — `1521` is used |
| Service Name | `XEPDB1` — the service of the database, from your administrator |
| User ID · Password | `northwind` and its password |
| Schema | empty — Northwind's tables belong to the user `northwind` itself |

### SQLite

![A new SQLite profile](images/studio-05-default-sqlite.png)

![A SQLite profile connected to Northwind](images/studio-05-connect-sqlite.png)

| | Example |
|---|---|
| Data Source | `C:\Database\northwind.db` — or browse to it with **…** |
| Password | empty — the file is not encrypted |

A new SQLite profile has nothing filled in: there is no server, and no file to guess.

---

## Checking the driver

The **Database Profile** tree shows what Studio found at startup:

- **`SQLite - Microsoft.Data.Sqlite 10.0.10`** — the driver is installed. The name and version
  after the dash are the driver Studio loaded.
- **`Oracle - unavailable`**, greyed out — no driver is working for that database. Point at it and
  the tooltip gives the reason in full.

Click the round **i** icon at the end of an installed database to see where its driver came from. The window
only reports; there is nothing to change in it, because the folder is the setting.

| Field | |
|---|---|
| **Provider** | The database |
| **Status** | **Library** — loaded from the `DataProvider` folder · **Application** — built into the program · **Application (package ignored)** — both exist, and the built-in one wins |
| **Driver** | The driver and version. `(untested)` means it has not passed BluePrint's own tests |
| **Loaded from** | Which folder it came from. Point at it for the full path |

![The Data Provider Information window for SQLite](images/studio-05-provider-info.png)

### What the messages mean

When a driver folder is there but does not load, the tooltip of the **unavailable** entry names
**the folder**, **what went wrong**, and **what to do**. The ones you are most likely to see:

| Message says | What happened |
|---|---|
| *it declares provider 'X' but the folder is named 'Y'* | The package was unpacked into the wrong folder. Move it into the one named after its database |
| *native library 'e_sqlite3' is missing* | Files are missing from the folder. Unpack the package again rather than copying files in |
| *was not produced by 'dotnet publish'* | The same cause — the folder was assembled by hand |
| *No driver is registered for X* | Studio found no folder for that database at all. Check that it is named exactly as in Step 1 and sits in `DataProvider` beside the executable — a folder with any other name is ignored |

> ⚠ **A driver that fails never stops Studio from starting.** It is reported on its own entry, with
> the reason, and every other driver still works. A program that refused to start because of a
> driver would leave you unable to open the window that tells you how to fix it.

---

## When it still does not work

| | Check |
|---|---|
| The database is missing from the profile tree, and **New Profile** is greyed out | The driver. Step 1 |
| It is marked **unavailable** although its folder is there | The tooltip on that entry. It names the missing piece |
| Everything looks right but Retrieve says there is no connection | A profile is defined but not connected — select it and click **Connect** |
| **Cannot reach** *server*:*port* | Nothing answers at that address — the server name, the port, whether the database service is running, or a firewall between you |
| **Connect** or **Test Connection** fails with a message from the database | The database was reached and refused — usually the user name, the password, or the database name. The message is the database's own |
| It worked yesterday | Whether the `DataProvider` folder is still beside the executable — an installer or an update that replaces the program folder can take it with it |

---

**See also** — [Choosing a Data Source](Studio-04-Choosing-A-Data-Source) ·
[Retrieving Data](Studio-07-Retrieving-Data) ·
[Troubleshooting](Appendix-02-Troubleshooting)
