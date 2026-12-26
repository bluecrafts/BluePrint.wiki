# Exporting

**What this chapter covers** — producing PDF, Excel, HTML, CSV, and image output from code, the
options for each, and how to cancel a long export.

---

## The calls

| Format | To a file | To a stream | Returns |
|---|:--:|:--:|---|
| PDF | `ExportToPdf(path, …)` | `ExportToPdf(stream, …)` | nothing |
| Excel | `ExportToExcel(path, …)` | `ExportToExcel(stream, …)` | nothing |
| CSV | `ExportToCsv(path, …)` | `ExportToCsv(stream, …)` | nothing |
| HTML | `ExportToHtml(path, …)` | — | the file paths written |
| Image | `ExportToImage(path, …)` | — | the file paths written |
| Monochrome (1-bit) | — | — | the pages as `MonochromeBitmap` — `ExportToMonochrome(…)` |

HTML and image output can be more than one file, so those two write to disk and hand back the list
of what they produced. Monochrome output is for receipt and label printers and comes back in memory,
ready to become ESC/POS, TSPL or ZPL — see [Thermal and Label
Printers](Render-15-Thermal-And-Label-Printers).

Every one of them uses the rows the report holds — from `RetrieveAsync`, `SetData` or `report.Data`
(BluePrint is BluePrintDocument-centric). A report that holds no rows exports its layout with no data.

```csharp
report.ExportToPdf(@"out\report.pdf");                      // structure only - no rows yet

report.SetData(rows);                                       // or: await report.RetrieveAsync(connection, args)
report.ExportToPdf(@"out\report.pdf");                      // with data
```

An `IDataProvider` you wrote yourself can still be passed as the optional argument after the path or
stream; it then wins over the rows the report holds.

**When you pass a stream, you own it.** These methods do not close it.

```csharp
using var stream = File.Create(@"out\report.pdf");
report.ExportToPdf(stream);
```

---

## PDF

```csharp
// keep the owner password out of source code - read it from configuration
string ownerPasswordFromConfig = Environment.GetEnvironmentVariable("REPORT_PDF_OWNER_PASSWORD")!;

report.ExportToPdf(@"out\report.pdf", outputScale: 1.0,
    options: new PdfExportOptions
    {
        EnableEncryption = true,
        EncryptionLevel  = PdfEncryptionLevel.Aes256Bit,
        UserPassword     = "open-1234",               // needed to open the file
        OwnerPassword    = ownerPasswordFromConfig,   // full access - keep it out of source code
        Permissions      = PdfPermissions.Print | PdfPermissions.PrintHighQuality | PdfPermissions.Accessibility,
        PageRange        = BluePrintPageRange.Parse("1,3,7-9"),
    });
```

| Option | Default | Meaning |
|---|---|---|
| `EnableEncryption` | off | Password-protect the file |
| `EncryptionLevel` | 256-bit AES | `Rc128Bit` · `Aes128Bit` · `Aes256Bit` |
| `UserPassword` | none | Needed to **open** the file. An empty string lets anyone open it, while the permissions still apply |
| `OwnerPassword` | none | Gives **full access**. Left out while permissions are restricted, a random one is generated, so nobody gets full access |
| `Permissions` | `All` | What someone who opens the file with the user password may do |
| `Password` | none | Older single-password form: used as both the user and the owner password. New code should use the two above |
| `EnablePdfA3` | off | Produce a long-term archival file (PDF/A-3). Cannot be combined with encryption |
| `PdfA3` | none | The details of the PDF/A-3 file - level, attached files, XMP properties. See [PDF/A-3](#pdfa-3-attached-files-and-xmp) below |
| `PageRange` | all pages | Which pages to include |
| `OpenAfterSave` | off | A hint for the calling application - the export itself never opens the file |

### Passwords and permissions

The names follow the PDF standard: the **user password** opens the file, the **owner password** unlocks
everything. Studio's export dialog uses the same two names - see [Exporting](Studio-18-Exporting).

`PdfPermissions` is a set of flags:

| Flag | Allows |
|---|---|
| `Print` | Printing (low resolution unless `PrintHighQuality` is also set) |
| `PrintHighQuality` | Full-quality printing - only together with `Print` |
| `Copy` | Copying text and images |
| `Modify` | Editing the content |
| `Annotate` | Adding comments, changing form fields |
| `FillForms` | Filling in forms |
| `Assemble` | Inserting, deleting and rotating pages |
| `Accessibility` | Text extraction for screen readers - keep it on |
| `None` · `All` | Nothing · everything |

> ⚠ **Permissions are a request, not a lock.** PDF viewers honor them, but a tool that knows the user
> password can remove them. Only the user password keeps people out of the content.

**Wrong options throw before anything is written** - no file is created and nothing reaches the stream:

| Situation | Exception |
|---|---|
| `EnablePdfA3` together with `EnableEncryption` | `InvalidOperationException` |
| Encryption on, but no user password, no owner password and no restricted permission | `ArgumentException` |
| Permissions restricted, but the owner password equals the user password | `ArgumentException` |
| A non-ASCII password with `Rc128Bit` or `Aes128Bit` - use `Aes256Bit` for other scripts | `ArgumentException` |
| An `Aes256Bit` password that PDF readers would read differently: the Thai vowel SARA AM (U+0E33), non-ASCII spaces, control characters | `ArgumentException` |
| `UserPassword`, `OwnerPassword` or restricted permissions set while `EnableEncryption` is off | `ArgumentException` |

To check the options before a long render - on a server, for example - call `options.Validate()`. It
applies the same rules and throws the same exceptions.

### PDF/A-3: attached files and XMP

PDF/A-3 is the archival PDF that may carry other files inside it. Electronic invoices use it: one file a
person reads, with the invoice data inside it as XML for a machine. BluePrint writes the whole file in one
export - there is no second step that opens the PDF again.

```csharp
byte[]   xmlBytes = File.ReadAllBytes("invoice.xml");   // the machine-readable invoice
DateTime issuedAt = new DateTime(2026, 1, 15, 9, 30, 0);

var pdfA3 = new PdfA3ExportOptions
{
    Conformance           = PdfAConformance.U,   // U: every text can be searched and copied
    EmbedSourceDefinition = false,               // do not attach the .bpt
    Title                 = "Invoice INV-0001",  // dc:title; left empty = the report name
};
pdfA3.Attachments.Add(new PdfAttachment
{
    Name         = "invoice.xml",
    Data         = xmlBytes,
    MimeType     = "text/xml",
    Relationship = PdfAttachmentRelationship.Alternative,   // the same content, for a machine
    Description  = "Invoice XML data",
    ModDate      = issuedAt,                                 // when the data last changed
});

var schema = new XmpSchema { Name = "Example Invoice Schema", NamespaceUri = "urn:example:invoice#", Prefix = "inv" };
schema.Properties.Add(new XmpProperty { Name = "DocumentType", Value = "Invoice", Description = "Type of the document" });
pdfA3.XmpSchemas.Add(schema);

report.ExportToPdf(@"out\invoice.pdf", options: new PdfExportOptions { EnablePdfA3 = true, PdfA3 = pdfA3 });
```

| `PdfA3ExportOptions` | Default | Meaning |
|---|---|---|
| `Conformance` | `B` | `B` - the page looks right for the long term. `U` - in addition, every text maps to Unicode, so it can be searched and copied |
| `Attachments` | none | Files to carry inside the PDF, in the order given |
| `EmbedSourceDefinition` | automatic | Attach the report definition (`.bpt`). Automatic = only when there are no other attachments |
| `XmpSchemas` | none | Your own XMP properties. BluePrint writes the extension schema that PDF/A requires for them |
| `Title` | report name | The document title in the XMP metadata |

| `PdfAttachmentRelationship` | Use it for |
|---|---|
| `Source` | The file the PDF was made from (the `.bpt`) |
| `Alternative` | The same content in another form - an invoice as XML |
| `Data` | Data behind what the page shows, such as the figures of a chart |
| `Supplement` | Something that goes with the document but says something else |
| `FormData` · `Schema` · `Unspecified` | As in the PDF standard |

> ⚠ **The report definition contains SQL and connection names.** Set `EmbedSourceDefinition` to `false` for
> files that leave your organization. With other attachments present it is left out automatically.

- File names, namespaces and property names come from **the standard you follow**, not from BluePrint.
  BluePrint has no mode for any country's rules - it writes what it is given and checks only what PDF/A-3
  itself requires. The Thai e-Tax invoice is worked through in the `Demo.ETaxInvoice` sample on GitHub.
- Wrong names - an empty or duplicate attachment name, a MIME type that is not `type/subtype`, an XMP
  prefix the standard reserves - throw `ArgumentException` before anything is written.
- Setting `PdfA3` without `EnablePdfA3` also throws, so a forgotten switch is not silently ignored.
- Check the result with a PDF/A validator such as veraPDF.

## Excel

Two very different modes:

```csharp
report.ExportToExcel(@"out\report.xlsx", options: new ExcelExportOptions
{
    Mode             = ExcelExportMode.Tabular,   // the default
    IncludeHeaderRow = true,
    AutoFilter       = true,
    FreezeHeaderRow  = true,
    SheetName        = "Sales",
});
```

| Mode | Produces |
|---|---|
| **Tabular** (default) | A plain data table with real numbers and dates, ready to sort, filter, and pivot. No page layout |
| **DisplayLayout** | The report as it looks in the preview, sheet by sheet, with only the structure it needs: one row per line of text, line spacing moved into the row height, columns narrower than about 3 mm merged |

> ⚠ **The old `ExcelExportMode.Layout` mode has been removed.** The value is still accepted, so existing
> code and PrintServer requests that send it are not broken, but it now produces exactly the same file
> as `DisplayLayout` and the compiler warns (`CS0618`). Switch to `ExcelExportMode.DisplayLayout`.

| Option | Applies to | Meaning |
|---|---|---|
| `Mode` | all | Tabular or DisplayLayout |
| `IncludeHeaderRow` · `AutoFilter` · `FreezeHeaderRow` · `SheetName` | Tabular | The usual table conveniences |
| `LayoutPageBreak` | DisplayLayout | Whether each page becomes a new worksheet |
| `PageRange` | **DisplayLayout only** | Which pages to include |
| `OpenAfterSave` | all | Ignored when writing to a stream |

A **cross-tab report always exports as `DisplayLayout`**, even when `Mode` is `Tabular`: its columns
are built from the data, so a row per data row would not be the matrix the report shows.

> ⚠ **Passing a page range in Tabular mode throws.** Tabular output has no pages, so a page range
> could not be honoured. It is rejected rather than ignored, so the mistake surfaces at once.

### Password to open, and protecting sheets

```csharp
// keep the protection password out of source code - read it from configuration
string protectPasswordFromConfig = Environment.GetEnvironmentVariable("REPORT_XLSX_PROTECT_PASSWORD")!;

report.ExportToExcel(@"out\salary.xlsx", options: new ExcelExportOptions
{
    OpenPassword       = "open-1234",                     // encrypts the whole file
    SheetProtection    = ExcelSheetProtection.ReadOnly,   // read, sort and filter - but not edit
    ProtectWorkbookStructure = true,                      // no adding, deleting or renaming sheets
    ProtectionPassword = protectPasswordFromConfig,       // needed to unprotect
});
```

| Option | Default | Meaning |
|---|---|---|
| `OpenPassword` | none | **Encrypts** the file (AES-256, the format Excel itself uses). Empty or `null` = not encrypted |
| `SheetProtection` | `null` | Protect every worksheet. The value says what people **may still do**; `null` means not protected |
| `ProtectWorkbookStructure` | off | Lock the sheet list |
| `ProtectionPassword` | none | Needed to unprotect. Empty = protected without a password |

`ExcelSheetProtection` flags: `SelectLockedCells` · `SelectUnlockedCells` · `FormatCells` · `FormatColumns` ·
`FormatRows` · `InsertRows` · `InsertColumns` · `DeleteRows` · `DeleteColumns` · `Sort` · `AutoFilter` ·
`ReadOnly` (select, sort and filter) · `All` · `None` (nothing at all — not even selecting a cell).

> ⚠ **Protecting sheets is not security** — it stops accidental changes only. Only `OpenPassword`
> keeps the content private.

> ⚠ **An encrypted file is built in memory first** — about twice the file size, briefly. Without
> `OpenPassword` the export still streams as before.

> ⚠ Encrypted files need **Excel 2007 SP3 or later** (or LibreOffice). **Excel for the web cannot open them.**

**Wrong options throw before anything is written** (no file is created, nothing reaches the stream):

| Situation | Exception |
|---|---|
| A password longer than 255 characters | `ArgumentException` |
| A password with control characters | `ArgumentException` |
| `ProtectionPassword` set, but neither `SheetProtection` nor `ProtectWorkbookStructure` | `ArgumentException` |

Call `options.Validate()` to check the options before a long render.

## CSV

```csharp
report.ExportToCsv(@"out\report.csv", options: new CsvExportOptions
{
    Delimiter        = ",",
    Encoding         = Encoding.UTF8,
    WriteBom         = true,
    IncludeHeaderRow = true,
    ValueMode        = CsvValueMode.Formatted,
    QuotePolicy      = CsvQuotePolicy.Minimal,
    LineEnding       = "\r\n",
});
```

Those are the defaults. `ValueMode` decides whether a number goes out as the reader sees it on the
page, or as its raw value. CSV has no pages, so there is no page range.

## HTML

```csharp
IReadOnlyList<string> files = report.ExportToHtml(@"out\report.html",
    outputScale: 1.0,
    options: new HtmlExportOptions
    {
        Mode            = HtmlExportMode.SingleFilePaged,
        EmbedImages     = true,
        InlineCss       = false,
        MaxPagesPerFile = 0,
        Title           = "Sales Summary",
        PageRange       = BluePrintPageRange.FromTo(1, 20),
    });
```

| Option | Default | Meaning |
|---|---|---|
| `Mode` | one file, paged | One file, or split into several |
| `LayoutMode` | absolute | How faithfully the page layout is reproduced |
| `EmbedImages` | on | Put images in the file rather than beside it |
| `InlineCss` | off | Put the styles in the file rather than in a separate one |
| `MaxPagesPerFile` | 0 (no limit) | Split point when producing several files. It counts **only the pages the range selected** |
| `Title` | report name | The page title |
| `PageRange` | all pages | Which pages to include |

`EmbedImages` with `InlineCss` gives you a single self-contained file. How to send it by email depends
on where the report goes:

- **As an attachment** — keep the default `HtmlLayoutMode.Absolute`. The reader opens it in a browser
  and it looks like the PDF.
- **As the message itself** — use `HtmlLayoutMode.TableLayout` with `InlineCss`. Gmail and Outlook for
  Windows ignore absolute positions, so an absolute report falls apart there.

The table layout leaves out Line elements. For a rule under a heading or above a total, set the bottom
border of the labels and fields instead. For a double rule, use the `Double` style with a width of 3
or more.

Images embedded in the HTML and charts do not show in the message body in Gmail or Outlook for
Windows. Send those reports as an attachment.

## Images

```csharp
IReadOnlyList<string> files = report.ExportToImage(@"out\report.png",
    outputScale: 1.0,
    options: new ImageExportOptions
    {
        Format          = ImageExportFormat.Png,
        Dpi             = 200,
        Quality         = 90,
        BackgroundColor = "#FFFFFF",
        ColorMode       = ImageColorMode.Color,
        PageRange       = BluePrintPageRange.Parse("3-5"),
    });
```

One file per page. The **original page numbers stay in the file names**, so exporting pages 3 to 5
gives `report_p003.png` through `report_p005.png`, not `_p001` to `_p003`. That holds even when the
range selects a single page, so a one-page export can never overwrite a full export done earlier.

`Quality` applies to JPEG. `Dpi` is where you trade file size against sharpness.

---

## Scaling

`outputScale` shrinks or enlarges the whole page. It is accepted by PDF, HTML, and image export,
which are laid out page by page. Excel Tabular and CSV do not take it, because they have no page
layout to scale.

---

## Choosing pages

Every format that has pages takes a `PageRange`:

```csharp
var all   = BluePrintPageRange.All;
var some  = BluePrintPageRange.Parse("1,3,7-9");
var range = BluePrintPageRange.FromTo(5, 12);
```

The text form is described in [Page Range
Syntax](Reference-12-Page-Range-Syntax). There is no copy count on any export: a
file containing the same content three times is not three copies, it is a longer file.

---

## Cancelling

PDF, HTML, and image export take a cancellation token, and honour it while laying the report out:

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));

try
{
    report.ExportToPdf(stream, ct: cts.Token);
}
catch (OperationCanceledException)
{
    logger.LogWarning("Report took too long and was cancelled");
}
```

---

## Reusing the text measurer

Working out how wide text is takes real time, and the result never changes for the same font and
size. In a service that renders many reports, create one measurer and pass it to every call:

```csharp
var measurer = new SkiaTextMeasurer();     // create once, keep for the life of the process

report.ExportToPdf(stream, measurer: measurer, ct: ct);
```

This is the single most effective thing you can do for throughput. See [Server-Side and Headless
Rendering](Render-13-Server-Side-Rendering).

---

## A complete example

```csharp
using System;
using System.IO;
using System.Threading;
using BluePrint.Render;
using BluePrint.Render.Data;
using BluePrint.Render.Export.Pdf;
using BluePrint.Render.Export.Excel;
using BluePrint.Render.Export.Html;
using BluePrint.Render.Printing;

class Program
{
    static void Main()
    {
        var report = new BluePrintDocument();
        report.LoadBpt(File.ReadAllText(@"reports\SalesSummary.bpt"));
        report.SetData(LoadSalesTable());   // the rows stay in the report - every export below uses them

        Directory.CreateDirectory("out");

        using var cts = new CancellationTokenSource(TimeSpan.FromMinutes(2));

        using (var pdf = File.Create(@"out\SalesSummary.pdf"))
        {
            report.ExportToPdf(pdf, options: new PdfExportOptions
            {
                PageRange = BluePrintPageRange.Parse("1-10"),
            }, ct: cts.Token);
        }

        report.ExportToExcel(@"out\SalesSummary.xlsx", options: new ExcelExportOptions
        {
            Mode      = ExcelExportMode.Tabular,
            SheetName = "Sales",
        });

        var html = report.ExportToHtml(@"out\SalesSummary.html",
            options: new HtmlExportOptions { EmbedImages = true, InlineCss = true });

        Console.WriteLine($"HTML written: {string.Join(", ", html)}");
    }

    static System.Data.DataTable LoadSalesTable() => /* your query */ new();
}
```

---

**See also** — [Printing](Render-07-Printing) ·
[Page Range Syntax](Reference-12-Page-Range-Syntax) ·
[Export Capability Matrix](Reference-10-Export-Capability-Matrix)
