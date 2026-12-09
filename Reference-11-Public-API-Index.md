# Public API Index

**What this chapter covers** — an index of the types this manual documents, grouped by namespace,
with the chapter that covers each.

Only what an application actually calls is listed. Everything here is verified against the shipped
assemblies.

---

## `BluePrint.Render`

The entry point for everything.

| Type | | Covered in |
|---|---|---|
| **`BluePrintDocument`** | Load a template, supply data, render, export | [2.2](Render-02-Loading-A-Report) |
| `.Load(path)` · `.LoadAsync(path, ct)` | From a file | [2.2](Render-02-Loading-A-Report) |
| `.Parse(json, baseDirectory)` | From text | [2.2](Render-02-Loading-A-Report) |
| `.FromDefinition(definition, baseDirectory)` | From a report in memory | [2.2](Render-02-Loading-A-Report) |
| `.Definition` | The report being rendered | [2.2](Render-02-Loading-A-Report) |
| `.Render(provider, outputScale, measurer, ct)` | Lay it out and return the pages | [2.9](Render-09-Expressions-At-Runtime) |
| `.ExportToPdf(...)` · `.ExportToExcel(...)` · `.ExportToCsv(...)` | To a file or a stream | [2.6](Render-06-Exporting) |
| `.ExportToHtml(...)` · `.ExportToImage(...)` | To files, returning the paths | [2.6](Render-06-Exporting) |
| `.Data` · `.SetExternalData(table)` | Supply rows from code | [2.5](Render-05-Supplying-Data-Programmatically) |
| `.LookupData(name)` · `.SetLookupData(name, table)` | Supply lookup rows | [2.5](Render-05-Supplying-Data-Programmatically) |
| `new BluePrintDocument()` · `.LoadBpt(bpt)` · `new BluePrintDocument(bpt)` · `.IsLoaded` | Create a report, then load the content of a `.bpt` into it | [2.2](Render-02-Loading-A-Report) |
| `.RetrieveAsync(connection, args, options, queryService, ct)` · `.RetrieveAsync(profile, args, queryService, ct)` | Run the report's queries and keep the rows in the report | [2.4](Render-04-Connecting-To-A-Database) |
| `.SetData(list)` · `.SetData(table)` (no copy) · `.SetData(dataSet)` · `.SetLookupData(name, list)` · `.ClearData()` · `.DataProvider` | Rows you already have, kept in the report; export and preview then use them | [2.5](Render-05-Supplying-Data-Programmatically) |
| `.SetSql(sql, arguments)` | Replace the query | [2.3](Render-03-Supplying-Data-Overview) |
| `.SetArgumentValues(values)` | Values that expressions read as `@Name` | [2.5](Render-05-Supplying-Data-Programmatically) |
| `.SetFilters(expression)` · `.SetSortColumns(rules)` · `.SetCulture(culture)` | Shape the rows | [2.3](Render-03-Supplying-Data-Overview) |
| `.RegisterFunctions(registry)` | Your own functions | [2.10](Render-10-Custom-Functions) |
| `.NoDataMessage` · `.OnNoData` | When the query returns nothing | [2.2](Render-02-Loading-A-Report) |

## `BluePrint.Render.Data`

| Type | | Covered in |
|---|---|---|
| **`IDataProvider`** | One method: hand back the rows | [2.3](Render-03-Supplying-Data-Overview) |
| **`CachedDataProvider`** | ❌ Not public since 1.0.59 — rows go in with `report.SetData(table)` (no copy), `report.SetData(list)` or `report.RetrieveAsync(...)` | [2.3](Render-03-Supplying-Data-Overview) |
| **`IRetrievalArgumentProvider`** | Optional, on your own provider: the argument values for `@Name` | [2.3](Render-03-Supplying-Data-Overview) |
| **`RetrievalArgumentValidator`** | Check argument values before you run the query | [2.14](Render-14-Diagnostics-And-Errors) |
| **`DataSourceEditor`** | What `report.Data` is: add, edit, delete rows | [2.5](Render-05-Supplying-Data-Programmatically) |

## `BluePrint.Render.Models`

| Type | | Covered in |
|---|---|---|
| **`RenderedDocument`** | The laid-out report. `.Pages`, `.TotalPages`, `.Diagnostics` | [2.9](Render-09-Expressions-At-Runtime) |
| **`RenderDiagnostics`** | Row and page counts, stage timings, problems found | [2.14](Render-14-Diagnostics-And-Errors) |
| **`ExpressionError`** | One problem: severity, code, message, and where — scope, element, expression | [2.14](Render-14-Diagnostics-And-Errors) |
| **`BpDiagnostics`** | Every diagnostic code. `.All` · `.Find(code)` — each with its code, severity and a short title | [R.14](Reference-14-Diagnostic-Codes) |

## `BluePrint.Render.Engine`

| Type | | Covered in |
|---|---|---|
| **`ReportVerifier`** | `.Verify(report)` — what **Verify Report** finds, without running the report. Empty means it passed; `.Passed` is the `BP0000` success entry | [3.9](Designer-09-Preview-In-Your-Host) |

## `BluePrint.Render.Printing`

Page selection and job settings. In `BluePrint.Render`, not the WPF assembly, because exports use
them too.

| Type | | Covered in |
|---|---|---|
| **`BluePrintPageRange`** | `.All` · `.Parse(text)` · `.TryParse(...)` · `.FromTo(a, b)` · `.Current` · `.Resolve(total, current)` | [R.12](Reference-12-Page-Range-Syntax) |
| **`BluePrintJobSettings`** | `Range` · `Copies` · `Collate` · `CopyHandling` · `JobName` · `CurrentPage` | [2.7](Render-07-Printing) |

## `BluePrint.Render.Export.*`

One namespace per format.

| Type | Namespace | Covered in |
|---|---|---|
| **`PdfExportOptions`** · **`BluePrintPdfRenderer`** · `PdfEncryptionLevel` · `PdfPermissions` | `.Export.Pdf` | [2.6](Render-06-Exporting) |
| **`ExcelExportOptions`** · `ExcelSheetProtection` | `.Export.Excel` | [2.6](Render-06-Exporting) |
| **`HtmlExportOptions`** | `.Export.Html` | [2.6](Render-06-Exporting) |
| **`CsvExportOptions`** | `.Export.Csv` | [2.6](Render-06-Exporting) |
| **`ImageExportOptions`** | `.Export.Image` | [2.6](Render-06-Exporting) |
| **`MonochromeExportOptions`** · **`MonochromeBitmap`** · `MonochromePageCursor` · `MonochromeRenderer` · `MonoDitherScope` · `MonoDitherAlgorithm` · `MonoOrientation` | `.Export.Mono` | [2.15](Render-15-Thermal-And-Label-Printers) |
| **`MonoRawWriter`** · **`MonoRawOptions`** · `MonoRawManifest` · `MonoRawPage` · `MonoRawPolarity` · `MonoRawBitOrder` · `MonoRawLayout` | `.Export.Mono` | [2.15](Render-15-Thermal-And-Label-Printers#image-bits-for-your-own-printer-commands) |
| **`PrinterCommands`** · **`PrinterCommandOptions`** · `PrinterLanguage` · `EscPosOptions` · `TsplOptions` · `ZplOptions` · `ZplCompression` · `EscPosCutMode` · `EscPosDrawerPin` · `ZplPrintMode` · `EplOptions` · `EzplOptions` | `.Export.Mono.Printers` | [2.15](Render-15-Thermal-And-Label-Printers) |

The renderers also take a `RenderedDocument` directly, which is how you inspect a report before
writing the file.

## `BluePrint.Render.Text`

| Type | | Covered in |
|---|---|---|
| **`ITextMeasurer`** · **`SkiaTextMeasurer`** | Text measurement. Create one and reuse it | [2.13](Render-13-Server-Side-Rendering) |
| **`BpFonts`** | `.UseBundledFonts(folder, fallbackFamily)` · `.UseBundledFontsAuto(...)` | [2.11](Render-11-Fonts-Text-And-Culture) |
| **`BpCollationPolicy`** | How text is sorted for reports that do not choose: `.Mode` (`BpCollationMode.Standard` · `.WindowsWordSort`) · `.Locale` · `.Enabled`. Set once before the first render | [2.11](Render-11-Fonts-Text-And-Culture#sort-order) |

## `BluePrintPdf`

| Type | | Covered in |
|---|---|---|
| **`BpFontPolicy`** | `.PreferInstalledFonts` | [2.11](Render-11-Fonts-Text-And-Culture) |

> ⚠ Note the namespace: `BpFontPolicy` is in **`BluePrintPdf`**, not under `BluePrint.Render`.

---

## `BluePrint.Render.WPF` — Windows only

| Type | Namespace | Covered in |
|---|---|---|
| **`BluePrintPreviewControl`** | `.Controls` | [2.8](Render-08-Preview-Control) |
| **`PreviewIconKeys`** · **`PreviewIconResolver`** | `.Controls` — `.IconResolver` on the control | [2.8](Render-08-Preview-Control#your-own-toolbar-icons) |
| **`BluePrintPrinter`** | `.Printing` | [2.7](Render-07-Printing) |
| `.Print(report, printerName, provider, outputScale, pageOverride, job)` | | [2.7](Render-07-Printing) |
| `.PrintRendered(rendered, printerName, showDialog, job)` | | [2.7](Render-07-Printing) |
| `.BuildPaginator(rendered, job)` · `.BuildFixedDocument(rendered)` | Feed your own pipeline | [2.7](Render-07-Printing) |

---

## `BluePrint.Expression` — the only assembly your functions reference

| Type | Namespace | Covered in |
|---|---|---|
| **`IExternalFunction`** | `.Functions` | [2.10](Render-10-Custom-Functions) |
| **`IExternalFunctionModule`** | `.Functions` | [2.10](Render-10-Custom-Functions) |
| **`ExternalFunctionRegistry`** | `.Functions` | [2.10](Render-10-Custom-Functions) |
| **`IExternalFunctionRegistry`** | `.Functions` | [2.10](Render-10-Custom-Functions) |
| **`ExternalFunctions`** | `.Functions`. `.Default` sets them for the whole application | [2.10](Render-10-Custom-Functions) |
| **`BpType`** | `.Types`. The return type you declare | [R.3](Reference-03-Data-Types-And-Null-Behavior) |

---

## `BluePrint.DataSources`

| Type | | Covered in |
|---|---|---|
| **`BpStandardDrivers`** | `.Register(mssql:, postgresql:, firebird:, sqlite:, oracle:, mysql:)` · `.Describe()` | [2.4](Render-04-Connecting-To-A-Database) |
| **`BpDataProviders`** | `.Register(type, name)` · `.Warn` | [2.4](Render-04-Connecting-To-A-Database) |
| **`ProviderReadiness`** | `.All()` — what is registered and whether it works | [2.4](Render-04-Connecting-To-A-Database) |
| **`BpSql`** | `.Translate(sql, database)` — the query as that database receives it · `.SupportedProviders(sql)` — which databases can run it | [R.13](Reference-13-Portable-SQL-Functions) |
| **`ReportQueryService`** | `.ExecuteAsync(profile, dataSource, args, ct)` · `.ExecuteAsync(connection, dataSource, args, options, ct)` — one dataset | [2.4](Render-04-Connecting-To-A-Database) |
| **`DbQueryOptions`** | On your own connection: `.Transaction` · `.ProviderType` · `.CommandTimeoutSeconds` | [2.4](Render-04-Connecting-To-A-Database) |

---

## `BluePrint.Core`

The report model. Read it freely; prefer the methods above for changing it.

| Type | Namespace | Covered in |
|---|---|---|
| **`ReportDefinition`** | `.Models` | [R.1](Reference-01-BPT-File-Format) |
| **`SectionDefinition`** · **`ElementDefinition`** · **`ElementStyle`** · **`ElementBounds`** | `.Models` | [R.9](Reference-09-Property-Reference) |
| **`DataSourceDefinition`** · **`LookupDataSourceDefinition`** · **`RetrievalArgument`** | `.Models` | [1.4](Studio-04-Choosing-A-Data-Source) |
| **`ReportDataSet`** | `.Models`. A whole report's rows in one object - `.Primary` · `.Lookups` · `.ArgumentValues` - for `report.SetData(dataSet)` | [2.4](Render-04-Connecting-To-A-Database) |
| **`BarcodeSettings`** | `.Models` | [R.6](Reference-06-Barcodes) |
| **`ChartDefinition`** and its parts | `.Models` | [R.7](Reference-07-Charts) |
| **`SubBandDefinition`** | `.Models` | [1.9](Studio-09-Lookup-Datasets-And-Subbands) |
| **`SortRule`** · **`SortGroup`** · **`GroupSortColumn`** | `.Models` | [1.8](Studio-08-Sorting-Filtering-And-Grouping) |
| **`ConditionalFormat`** | `.Models` | [1.13](Studio-13-The-Property-Panel) |
| **`BptSerializer`** | `.Serialization`. `.Serialize` · `.Deserialize` · `.Load` · `.Save` | [3.8](Designer-08-File-Handling) |

### Enumerations

| | Values |
|---|---|
| `ReportType` | `Canvas` · `Label` · `CrossTab` |
| `MeasureUnit` | `Cm` · `Inch` · `Pixel` |
| `ElementType` | `Label` · `Field` · `Computed` · `Image` · `Line` · `Shape` · `Barcode` · `Chart` · `SubBand` |
| `BandType` | `ReportHeader` · `PageHeader` · `GroupHeader` · `Detail` · `GroupFooter` · `ReportFooter` · `PageFooter`, plus `Background` and `Foreground` for whole-page watermarks and stamps |
| `HAlign` | `Left` · `Center` · `Right` |
| `VAlign` | `Top` · `Middle` · `Bottom` |
| `BorderLineStyle` | `None` · `Solid` · dashed and dotted variants |
| `BarcodeSymbology` | 14 types — see [R.6](Reference-06-Barcodes) |
| `BarcodeEcLevel` | `L` · `M` · `Q` · `H` |
| `ChartType` | 14 types — see [R.7](Reference-07-Charts) |
| `ChartAggregate` | `Sum` · `Count` · `Avg` · `Min` · `Max` · `None` |
| `ChartPalette` | `Office` · `Pastel` · `Modern` · `Vivid` · `Mono` · `Custom` · `Named` |
| `PageOrientation` | `Portrait` · `Landscape` · `Default`, meaning "ask the printer" |
| `PageHeightMode` | `Fixed` · `Continuous` — one page as long as the content, for receipt printers |
| `LabelPageMode` | `Sheet` · `RowPerPage` — one row of labels per page, for label rolls |
| `TextSortMode` | `Standard` · `WindowsWordSort` — `ReportDefinition.TextSort`; `null` leaves the choice to the application — see [2.11](Render-11-Fonts-Text-And-Culture#sort-order) |

**`PaperSize`** is not an enumeration but a named size with its dimensions in millimetres. The
standard ones are ready to use — `PaperSize.A4`, `A3`, `Letter`, the receipt rolls `Roll80` and
`Roll58` (their printable widths, 72 mm and 48 mm), and the rest — and
`PaperSize.FindStandard(width, height)` names a size from its measurements. A size of your own is
just a name and two numbers.

---

## `BluePrint.Designer` — Windows only

| Type | Namespace | Covered in |
|---|---|---|
| **`BluePrintDesignerControl`** | `.Controls` | [3.3](Designer-03-Control-Properties) · [3.4](Designer-04-Events-And-Callbacks) |
| `BluePrintDesignerControl` for a property panel of your own: `.SelectionChanged` · `.SelectedElements` · `.ApplyElementChange` · `.ApplyReportChange` | `.Controls` | [3.3](Designer-03-Control-Properties#a-property-panel-of-your-own) |
| **`CommandRegistry`** · **`IShellCommand`** | `.Commands` | [3.5](Designer-05-Commands-Menus-And-Toolbars) |
| **`ElementToolCatalog`** · **`ElementToolItem`** | `.Commands` | [3.3](Designer-03-Control-Properties#the-element-toolbar) · [3.5](Designer-05-Commands-Menus-And-Toolbars#an-element-toolbox-of-your-own) |
| **`DesignerDialogs`** · **`DesignerDialogSet`** | `.Dialogs` | [3.6](Designer-06-The-Dialog-Contract) |

## `BluePrint.UI` — Windows only

| Type | | Covered in |
|---|---|---|
| **`BpTheme`** | `.SetMode(mode)` · `.Mode` · `.EffectiveMode` · `.ModeChanged` | [3.10](Designer-10-Extending-The-Designer) |
| **`BpThemeMode`** | `System` · `Light` · `Dark` | [3.10](Designer-10-Extending-The-Designer) |
| **`BpMultiSizeIcon`** | `.Load(assembly, name, px)` — the icon file that fits the screen's DPI | [3.5](Designer-05-Commands-Menus-And-Toolbars#an-element-toolbox-of-your-own) |
| **`BpIconGlyph`** | `.Create(load)` — an icon drawn in the text colour, so it follows light and dark mode | [3.5](Designer-05-Commands-Menus-And-Toolbars#an-element-toolbox-of-your-own) |

---

## What is not here

Anything not listed is not part of the supported surface, even if it is technically reachable. Types
outside this index can change between releases without notice.

If something you need is missing, that is worth telling us about — the answer is usually either a
supported way to do it, or a good reason to add one.

---

**See also** — [What You Get and How to Reference It](Render-01-What-You-Get) ·
[Property Reference](Reference-09-Property-Reference)
