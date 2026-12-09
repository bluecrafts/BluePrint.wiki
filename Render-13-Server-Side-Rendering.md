# Server-Side and Headless Rendering

**What this chapter covers** — running BluePrint on a server or in a container, what needs a desktop
and what does not, and how it behaves under load.

---

## What needs Windows, and what does not

| Assembly | Needs a desktop |
|---|---|
| BluePrint.Core · BluePrint.Expression · BluePrint.Render · BluePrint.Barcode | ❌ No |
| BluePrint.DataSources | ❌ No |
| **BluePrint.Render.WPF** | ✅ Yes — Windows only |

So:

| You want to | Runs on Linux |
|---|---|
| Export PDF, Excel, HTML, CSV, images | ✅ |
| Show a preview on screen | ❌ |
| Print to a printer | ❌ |

A service that turns templates into files needs nothing from `BluePrint.Render.WPF`. Leave it out
and the whole thing runs in a plain container.

---

## Container setup

Three things, and they are the same three from [Fonts, Text and
Culture](Render-11-Fonts-Text-And-Culture):

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0

# 1. the language rules used to break text into lines
RUN apt-get update \
 && apt-get install -y --no-install-recommends libicu-dev fontconfig \
 && rm -rf /var/lib/apt/lists/*

# 2. do not fall back to a neutral culture
ENV DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false

WORKDIR /app
COPY --from=build /out .

# 3. the fonts your reports use, shipped with the application
COPY assets/fonts ./assets/fonts

ENTRYPOINT ["dotnet", "ReportService.dll"]
```

On Alpine the package names differ, and one of them is easy to get wrong:

```dockerfile
RUN apk add --no-cache icu-libs icu-data-full fontconfig
```

> ⚠ **`icu-data-full`, not the cut-down data package.** The small one leaves out the word lists
> for Thai and its neighbours, so text still renders but breaks in the wrong places — a bug that is
> very hard to trace from a screenshot.

Then, at startup:

```csharp
BpFonts.UseBundledFonts("assets/fonts", fallbackFamily: "Sarabun");
BpFontPolicy.PreferInstalledFonts = false;
```

If the language rules are missing, the process **fails at startup with a clear message**. Do not
work around that — install the package.

> **Build inside the image.** Copying a `bin` folder produced on a Windows machine into a Linux
> image gives you native files for the wrong platform, and the symptoms are confusing. Build in the
> image, or publish for the target runtime.

---

## Concurrency

| Thing | Share it between requests? |
|---|---|
| `BluePrintDocument` | ❌ **No.** One per request |
| `ITextMeasurer` | ✅ **Yes.** Create one, keep it for the life of the process |
| Font setup, driver registration, `ExternalFunctions.Default` | ✅ Set once at startup |
| A `DataTable` given to `report.SetData` | ✅ **Yes**, as long as nobody writes to it — `SetData` reads it without copying |
| `IDataProvider` of your own | Depends on yours |

A document holds the state of one job — its data, its filter, its sort order. Sharing one between
concurrent requests produces results from the wrong request, or a crash. Loading is cheap; load one
per job.

**Reusing the measurer is the single most effective thing you can do for throughput.** Working out
text widths is a large share of layout time, and the answers never change for the same font and
size.

```csharp
public sealed class ReportRenderer
{
    private readonly ITextMeasurer _measurer = new SkiaTextMeasurer();   // one, for the process

    public byte[] RenderPdf(string templatePath, DataTable rows, CancellationToken ct)
    {
        var report = BluePrintDocument.Load(templatePath);               // one, per request
        report.SetData(rows);                                            // no copy

        using var ms = new MemoryStream();
        report.ExportToPdf(ms, measurer: _measurer, ct: ct);
        return ms.ToArray();
    }
}
```

---

## Limit how many run at once

Rendering is CPU-bound and holds the whole page model in memory. Without a limit, a burst of
requests will make every one of them slow and may exhaust memory. Put a cap in front of it:

```csharp
private static readonly SemaphoreSlim _gate =
    new(Math.Max(2, Environment.ProcessorCount - 1));

public async Task<byte[]> RenderAsync(string template, DataTable rows, CancellationToken ct)
{
    await _gate.WaitAsync(ct);
    try   { return RenderPdf(template, rows, ct); }
    finally { _gate.Release(); }
}
```

Queueing is better than thrashing: the slowest request is slower, but every request finishes.

---

## Always pass a cancellation token

A client that gave up should not still be costing you a core.

```csharp
report.ExportToPdf(stream, measurer: _measurer, ct: ct);
```

Layout checks the token as it goes, so a cancelled request stops within a page or so rather than
running to completion.

Give every render a deadline as well as a token:

```csharp
using var cts = CancellationTokenSource.CreateLinkedTokenSource(requestAborted);
cts.CancelAfter(TimeSpan.FromMinutes(2));
```

---

## What to expect

| | |
|---|---|
| Throughput | Ten thousand rows to PDF in under five seconds is the target the engine is built to |
| Memory | Roughly proportional to the number of **pages**, not rows. A wide report with many pages costs more than a long narrow one |
| First render in a process | Slower — fonts are read and caches fill. Render one small report at startup if the first real request must be fast |

---

## Health checks

Check at startup, not when a request arrives:

```csharp
app.MapGet("/health/ready", () =>
{
    var providers = ProviderReadiness.All().ToList();
    bool ok = providers.Any(p => p.IsReady);

    return ok
        ? Results.Ok(new { providers })
        : Results.Json(new { providers }, statusCode: 503);
});
```

Include which database drivers registered, and whether the font folder was found. Both are
configuration mistakes that otherwise surface as a failed report at the worst moment.

---

## A complete example

```csharp
using System;
using System.Data;
using System.IO;
using System.Threading;
using System.Threading.Tasks;
using BluePrint.DataSources;
using BluePrint.Render;
using BluePrint.Render.Data;
using BluePrint.Render.Text;
using BluePrintPdf;

public sealed class ReportService : IDisposable
{
    private readonly ITextMeasurer _measurer;
    private readonly SemaphoreSlim _gate;

    public ReportService()
    {
        BpFonts.UseBundledFonts("assets/fonts", fallbackFamily: "Sarabun");
        BpFontPolicy.PreferInstalledFonts = false;

        BpStandardDrivers.Register(postgresql: Npgsql.NpgsqlFactory.Instance);

        _measurer = new SkiaTextMeasurer();
        _gate     = new SemaphoreSlim(Math.Max(2, Environment.ProcessorCount - 1));
    }

    public async Task<byte[]> RenderPdfAsync(
        string templatePath, DataTable rows, string culture, CancellationToken ct)
    {
        await _gate.WaitAsync(ct);
        try
        {
            using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
            cts.CancelAfter(TimeSpan.FromMinutes(2));

            var report = BluePrintDocument.Load(templatePath);
            report.SetCulture(culture);
            report.SetData(rows);

            using var ms = new MemoryStream();
            report.ExportToPdf(ms, measurer: _measurer, ct: cts.Token);
            return ms.ToArray();
        }
        finally
        {
            _gate.Release();
        }
    }

    public void Dispose() => _gate.Dispose();
}
```

---

**See also** — [Fonts, Text and Culture](Render-11-Fonts-Text-And-Culture) ·
[Diagnostics and Error Handling](Render-14-Diagnostics-And-Errors) ·
[Connecting to a Database](Render-04-Connecting-To-A-Database)
