# Connecting to a Database

**What this chapter covers** — adding the database driver your application needs, registering it at
startup, checking it is ready, running a report's queries — on a connection BluePrint opens or on
one your application already holds — and reading the errors.

**You need** — a reference to `BluePrint.DataSources`.

---

## BluePrint ships no database driver

Not one. Your application picks the driver **and its version**, and hands it to BluePrint when it
starts. There are two good reasons for this:

- **You control the version.** Database drivers ship security fixes on their own schedule. You
  should not have to wait for a BluePrint release to take one.
- **You control the licence.** Some drivers carry licence terms that would not suit every
  application. None of them are forced on you.

The cost is one line of startup code.

---

## Step 1 — add the package

Only for the systems you actually use.

| Database | Package | Factory to pass |
|---|---|---|
| SQL Server | `Microsoft.Data.SqlClient` | `SqlClientFactory.Instance` |
| PostgreSQL | `Npgsql` | `NpgsqlFactory.Instance` |
| Firebird | `FirebirdSql.Data.FirebirdClient` | `FirebirdClientFactory.Instance` |
| SQLite | `Microsoft.Data.Sqlite` **plus `SQLitePCLRaw.bundle_e_sqlite3`** | `SqliteFactory.Instance` |
| Oracle | `Oracle.ManagedDataAccess.Core` | `OracleClientFactory.Instance` |
| MySQL | `MySqlConnector` | `MySqlConnectorFactory.Instance` |

```xml
<PackageReference Include="Npgsql" Version="10.0.3" />
```

> ⚠ **SQLite needs a second package, and you must pin its version yourself.** Reference
> `SQLitePCLRaw.bundle_e_sqlite3` at **3.0.5 or later**. Without it you may end up with an older
> version carrying a known vulnerability, brought in without you noticing. If the native part is
> missing altogether you will see a message about being unable to load `e_sqlite3`; BluePrint
> recognises that one and tells you which package to add.

## Step 2 — register at startup

```csharp
using BluePrint.DataSources;

BpStandardDrivers.Register(
    postgresql: Npgsql.NpgsqlFactory.Instance);
```

Register several at once by naming the ones you need and leaving the rest out:

```csharp
BpStandardDrivers.Register(
    mssql:      Microsoft.Data.SqlClient.SqlClientFactory.Instance,
    postgresql: Npgsql.NpgsqlFactory.Instance,
    sqlite:     Microsoft.Data.Sqlite.SqliteFactory.Instance);
```

| | |
|---|---|
| Calling it twice with the same factory | Fine — it does nothing the second time |
| Calling it twice with a **different** factory for the same database | Throws. Two drivers for one database is a configuration mistake, not something to resolve silently |
| A driver older than the supported minimum | Throws at registration, naming the version found, the minimum, and where the file came from |
| A driver BluePrint does not recognise | Accepted, with a warning that it has not been through our compatibility tests |

To see the warnings:

```csharp
BpDataProviders.Warn = w => logger.LogWarning("{Warning}", w);
```

Do this **before** the first report is opened.

## Step 3 — check it is ready

```csharp
foreach (var p in ProviderReadiness.All())
    Console.WriteLine($"{p.Provider,-11} ready={p.IsReady}  {p.Driver ?? p.Reason}");
```

```csharp
Console.WriteLine(BpStandardDrivers.Describe());
```

Use this at startup, not at the moment somebody presses Print.

| Kind of application | What to do with it |
|---|---|
| Desktop | Disable the connection options for databases that are not ready |
| Service | Include it in your health or readiness endpoint |

Finding out that a driver is missing when a user is halfway through a task is the worst possible
time to find out.

---

## Running a report's queries

**Loading a template does not run its query.** `BluePrintDocument` never opens a connection until you
call `RetrieveAsync`, which runs the template's queries and keeps the rows in the report — BluePrint is
**BluePrintDocument-centric**, so every export, print and preview then reads them from there:

```csharp
var report = new BluePrintDocument();
report.LoadBpt(File.ReadAllText(@"reports\SalesSummary.bpt"));

var profile = new ConnectionProfile
{
    ProviderType             = DatabaseProviderType.PostgreSQL,
    ConnectionStringOverride = configuration.GetConnectionString("Sales"),   // stays outside the template
};

await report.RetrieveAsync(profile,
    new Dictionary<string, object?> { ["StartDate"] = new DateTime(2026, 9, 1) });

report.ExportToPdf(@"out\SalesSummary.pdf");
```

One call covers the whole report:

| | |
|---|---|
| **The main query and every lookup dataset** | Run one after another, each given the report's argument values |
| **Argument values for expressions** | Kept with the data, so `@StartDate` in an expression shows the value the query used |
| **Checked before anything is sent** | An argument name the report does not declare, or a placeholder in any query that has no argument, throws `ArgumentException` without touching the database |
| **A dataset with no query yet** | Comes back empty rather than failing |
| **Lookup datasets that are external data** | Left out — supply them from code (see [Supplying Data Programmatically](Render-05-Supplying-Data-Programmatically#lookup-datasets)) |

Pass your own `IReportQueryService` as `queryService:` to add retries, metrics, or a per-tenant
timeout around every query.

---

## Using a connection you already have

If your application already holds an open connection — inside a transaction, with a session set up,
from its own pool — hand that to BluePrint instead of a profile. The report then sees exactly what
your code sees, including rows written in the transaction and not yet committed.

```csharp
await using var connection = Npgsql.NpgsqlFactory.Instance.CreateConnection()!;   // your own connection
connection.ConnectionString = connectionString;
await connection.OpenAsync(ct);
await using var tx = await connection.BeginTransactionAsync(ct);

// ... your code writes the order inside tx ...

var args = new Dictionary<string, object?> { ["OrderId"] = 11077 };
await report.RetrieveAsync(connection, args, new DbQueryOptions { Transaction = tx }, ct: ct);

report.ExportToPdf(@"out\invoice.pdf");

// a single dataset rather than the whole report
DataTable lines = await new ReportQueryService().ExecuteAsync(
    connection, report.Definition.DataSource!, args, new DbQueryOptions { Transaction = tx }, ct);

await tx.CommitAsync(ct);   // the connection and the transaction are still yours
```

| | |
|---|---|
| **No registration needed** | The driver comes with the connection; BluePrint works out which database it is. It still applies the same minimum-version check as `Register` |
| **An open connection** | Used as it is, and left open |
| **A closed connection** | Opened, used for every dataset, and closed again — also when a query fails or is cancelled |
| **Disposing** | BluePrint never disposes a connection you pass in |
| **A transaction is open on the connection** | You **must** pass it in `DbQueryOptions.Transaction`. Most drivers refuse to run a command that is not attached to the pending transaction |
| **A transaction from a different connection** | Throws `ArgumentException`. Some drivers would otherwise accept it without a word and run outside it |
| **A driver BluePrint does not recognise** | Set `DbQueryOptions.ProviderType`. Setting it to a database that contradicts a driver BluePrint does recognise throws `ArgumentException` |
| **Not allowed** | A data reader still open on the connection, or using one connection from several threads at once |

> ⚠ **PostgreSQL:** when a query fails inside a transaction, PostgreSQL marks the whole transaction
> as failed, and every later command in it fails until you roll back. That is how PostgreSQL works;
> BluePrint does not hide it.

---

## A lookup that lives in another database

A retrieve runs every query of the report on the one connection it is given. When a lookup dataset
has to come from a different database, fetch its rows yourself and hand them over; rows handed over
this way win over the retrieve for that dataset, whichever order the two calls come in:

```csharp
// catalogRows: the result of your own query on the catalog database - a DataTable, or a List<T> of objects
report.SetLookupData("ProductCatalog", catalogRows);
```

`OverrideConnection`, `OverrideLookupConnection` and `ResolveLookupConnection` have been removed:
they stored a connection string that nothing in BluePrint ever opened.

---

## One template, several databases

A template does not name its database, so the same file can run against SQL Server at one site and
Firebird at another. Where the SQL itself differs — joining text, the year of a date, limiting the
rows — the template uses **portable functions** written as `{bp:…}`, and BluePrint writes them for
the database of the connection in use when the query runs. There is nothing to configure.

> ⚠ **Do not run the template's query with your own `DbCommand`.** Portable functions and `@Name`
> placeholders have to be rewritten for your database first — `RetrieveAsync` and
> `ReportQueryService` do that, on a profile or on your own connection. If you must run the text
> yourself, translate it first:

```csharp
string toRun = BpSql.Translate(definition.DataSource!.Sql, DatabaseProviderType.MSSQL)!;
```

The functions and what each database supports are in
[Portable SQL Functions](Reference-13-Portable-SQL-Functions).

---

## Errors and what they mean

| Message mentions | Cause | Fix |
|---|---|---|
| No provider registered for a database | `Register` was never called, or not for that database | Register at startup |
| A version below the minimum | The driver package is too old | Upgrade the package |
| Unable to load `e_sqlite3` | The SQLite native package is missing | Add `SQLitePCLRaw.bundle_e_sqlite3` |
| A driver that has not been verified | You registered a driver we have not tested | Usually fine — check your results |
| Login, network, or timeout errors | These come from the driver itself | The driver documentation is the place to look |
| `invalid {bp:...} escapes`, or a `{bp:…}` function that is `not supported on` that database | The query's portable functions — nothing was sent to the database | See [Portable SQL Functions](Reference-13-Portable-SQL-Functions#messages) |
| `cannot tell which DBMS the connection … is for` | You passed a connection from a driver BluePrint does not recognise | Set `DbQueryOptions.ProviderType` |
| `the transaction does not belong to this connection or has already completed` | The transaction you passed is from another connection, or was already committed or rolled back | Pass the transaction that is open on this connection |
| `the connection is in state 'Broken'` (or `Connecting`, `Executing`, `Fetching`) | The connection you passed is not ready | Pass a connection that is open or closed |

---

## A complete example

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;
using BluePrint.DataSources;
using BluePrint.Render;

class Program
{
    static async Task Main()
    {
        BpDataProviders.Warn = w => Console.WriteLine($"warning: {w}");

        BpStandardDrivers.Register(
            postgresql: Npgsql.NpgsqlFactory.Instance);

        foreach (var p in ProviderReadiness.All())
            Console.WriteLine($"{p.Provider,-11} ready={p.IsReady}  {p.Driver ?? p.Reason}");

        var report = new BluePrintDocument();
        report.LoadBpt(File.ReadAllText(@"reports\SalesSummary.bpt"));

        var profile = new ConnectionProfile
        {
            ProviderType             = DatabaseProviderType.PostgreSQL,
            ConnectionStringOverride = "Host=localhost;Database=sales;Username=app;Password=secret",
        };

        await report.RetrieveAsync(profile,
            new Dictionary<string, object?> { ["StartDate"] = new DateTime(2026, 9, 1) });

        report.ExportToPdf(@"out\SalesSummary.pdf");
        Console.WriteLine("written");
    }
}
```

---

**See also** — [Supplying Data: Overview](Render-03-Supplying-Data-Overview) ·
[Server-Side and Headless Rendering](Render-13-Server-Side-Rendering)
