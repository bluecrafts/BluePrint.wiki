# Thermal and Label Printers

**What this chapter covers** — turning a report into a 1-bit image and into the command languages
that receipt and label printers understand (ESC/POS, TSPL, ZPL, EPL2, EZPL), handing label rows out one at a
time, and sending the result to the printer from your own code.

**You need** — `BluePrint.Render`. Nothing here needs WPF, a printer driver, or Windows.

---

## Why not just print

A receipt designed with a **continuous** page height is one page as long as its content, and a label
roll is one page per row of labels. A Windows printer driver prints onto the paper size it knows;
given a page 50 cm long, drivers shift it, cut it short, or wrap it. So `report.Print`,
`BluePrintPrinter.PrintRendered` and `BuildPaginator` **refuse** both kinds with an
`InvalidOperationException` that says so, and the preview shows the same message instead of printing.

What these printers want is a black-and-white image at the printer's own resolution, wrapped in
the printer's command language. That is what this chapter produces. Designing the reports themselves
is covered in [Receipts and Label Rolls](Studio-19-Receipts-And-Label-Rolls).

---

## The calls

| Call | Returns |
|---|---|
| `report.ExportToMonochrome(options)` | Every page as a `MonochromeBitmap`, in memory |
| `report.OpenMonochrome(options)` | A cursor that converts one page at a time, when you ask for it |
| `bitmap.ToPng()` · `bitmap.ToBmp()` | A 1-bit PNG or BMP file |
| `bitmap.ToPrinterCommands(language, options)` | ESC/POS, TSPL, ZPL, EPL2 or EZPL for that one page |
| `PrinterCommands.Encode(pages, language, options)` | All the pages joined into one print job |
| `bitmap.ToRaw(options)` · `MonoRawWriter.WriteFiles(pages, path, options)` | The image bits only, with no printer commands — see [Image bits for your own printer commands](#image-bits-for-your-own-printer-commands) |

Both report calls use the rows the report holds, like every other export, and always render at an
output scale of 1.0 — the width is set in printer dots instead.

```csharp
using BluePrint.Render;
using BluePrint.Render.Export.Mono;
using BluePrint.Render.Export.Mono.Printers;

var receipt = BluePrintDocument.Load(@"SampleReport\Basic\receipt-80mm.bpt");
receipt.SetData(table);                                          // columns ProductName, Quantity, UnitPrice

var pages = receipt.ExportToMonochrome(new MonochromeExportOptions { WidthDots = 576 });

File.WriteAllBytes(@"out\receipt.png", pages[0].ToPng());       // to look at

byte[] job = PrinterCommands.Encode(pages, PrinterLanguage.EscPos, new PrinterCommandOptions
{
    Initialize = true,                                          // ESC @ before the first page
    EscPos     = { FeedLinesAfter = 4, CutAtEnd = true },
});
```

---

## MonochromeExportOptions

| Property | Default | |
|---|---|---|
| `WidthDots` | `576` | Image width in printer dots, a multiple of 8. The page is scaled to exactly this width. 576 = 80 mm paper at 203 DPI · 512 = 80 mm at 180 DPI · 384 = 58 mm at 203 DPI |
| `Dpi` | `203` | Used only when `WidthDots` is `null`: the page keeps its own width at this resolution, rounded up to a multiple of 8. Right for labels |
| `Threshold` | `176` | Luminance 0 to 255. Darker pixels print black. Raise it if pale text disappears |
| `DitherScope` | `Images` | Where to use dithering instead of the threshold: `None` · `Images` · `ImagesAndCharts` · `All`. Text, lines and barcodes stay sharp under the default |
| `DitherAlgorithm` | `Atkinson` | `Atkinson` · `FloydSteinberg` · `Bayer4x4` |
| `PageRange` | all | Which pages — see [Page Range Syntax](Reference-12-Page-Range-Syntax). For a label roll, a page is a row |
| `StripHeightDots` | `1024` | How tall a slice is rendered at a time. Affects memory only, never the result. At least 256 |
| `Orientation` | `Portrait` | How the image is turned on its way to the printer: `Portrait` · `Landscape` (90° counter-clockwise) · `Portrait180` · `Landscape180`. See [Printing a label sideways](#printing-a-label-sideways) |
| `Mirror` | `false` | Swaps left and right of the design, so the text reads backwards — for clear film that is read from the other side |
| `Negative` | `false` | Prints white on black. Uses far more ribbon and wears the print head faster |

Barcodes are drawn at the printer's resolution, so every bar is a whole number of dots wide and
scans as designed.

---

## MonochromeBitmap

| Member | |
|---|---|
| `Width` · `Height` | In dots |
| `Stride` | Bytes per row, `Width / 8` |
| `Dpi` | The resolution actually used |
| `PageNumber` | The page it came from — for a label roll, the row number |
| `Pixels` | Rows top to bottom, 8 dots per byte, most significant bit first, **1 = black** |
| `this[x, y]` | One dot, `true` = black |
| `Orientation` · `Mirror` · `Negative` | How this image was made. `Width`, `Height` and `Pixels` are always those of the image as it is sent, after turning |

`Pixels` is in the order most printers expect, so you can feed it to a command language this library
does not cover without converting anything.

---

## Printing a label sideways

Design a label the way it is read, and let the printer decide which way it goes through. An 11 × 1 inch
label (279.4 × 25.4 mm) is far wider than a 104 mm print head, but it fits easily on its side: with
`Landscape`, the image sent is as wide as the label is tall.

```csharp
var labels = BluePrintDocument.Load(@"labels\long-label.bpt");   // 279.4 x 25.4 mm, one label per row
labels.SetData(table);

var pages = labels.ExportToMonochrome(new MonochromeExportOptions
{
    WidthDots   = null,                          // keep the label's real size
    Dpi         = 203,
    Orientation = MonoOrientation.Landscape,
});

// pages[0].Width  == 208   (25.4 mm, rounded up to a multiple of 8)
// pages[0].Height == 2233  (279.4 mm)
byte[] job = PrinterCommands.Encode(pages, PrinterLanguage.Zpl, new PrinterCommandOptions { Initialize = true });
```

| `Orientation` | The top edge of the design ends up |
|---|---|
| `Portrait` | At the top — nothing is turned, the bytes are the same as before this option existed |
| `Landscape` | On the left of the image (90° counter-clockwise) |
| `Portrait180` | At the bottom |
| `Landscape180` | On the right of the image |

Which end of the label comes out of the printer first depends on the printer. If a label prints upside
down, choose the `180` form of the same orientation.

What else to know:

- **Turning moves dots, it never resamples them.** A barcode keeps the same bar widths in every
  orientation and scans as designed.
- **`Mirror` is applied to the design before it is turned**, so it means the same thing in every
  orientation: the text reads backwards. `Negative` is applied last, and only to the page itself — the
  few dots added to make the width a multiple of 8 stay white.
- **`Negative` is not `MonoRawPolarity.OneIsWhite`.** Polarity changes what a bit means in a raw file;
  the printed label looks the same. `Negative` changes the printed label.
- **Leave `WidthDots` as `null` for a sideways label**, and set `Dpi` instead. In `Landscape` and `Landscape180`, `WidthDots` is the
  width of the image as sent — the height of the design — and the image is scaled to fill it, so the
  label prints at a different size from the one designed.
- **Commands that give the label size describe the image as sent.** For the example above, ZPL gets
  `^PW208` and `^LL2233`.

Two kinds of report cannot be turned on their side, and opening them with `Landscape` or `Landscape180`
throws at once, before any page is converted. `Portrait180` works for both.

| Report | Exception | Why |
|---|---|---|
| A label roll with more than one label per row | `InvalidOperationException` | Turning the whole row would line the labels up along the roll instead of across it |
| A continuous page height | `ArgumentException` | A page that can be any length would become a page that can be any width |

---

## The printer languages

| | ESC/POS | TSPL | ZPL | EPL2 | EZPL |
|---|---|---|---|---|---|
| Printers | Receipt printers — almost every 58 mm and 80 mm model | Label printers that speak TSPL | Label printers that speak ZPL | Older desktop label printers, and printers set to EPL mode | Godex label printers |
| Image command | `GS v 0` | `BITMAP` | `^GFA` | `GW` | `~G` then one `G` per dot row |
| Output | Binary | Binary | ASCII text | Binary | Binary |
| One page becomes | The image, cut into strips | One label | One label (`^XA … ^XZ`) | One label (`N` · `GW` · `P`) | One label (`^L` … `E`) |

`PrinterCommandOptions`:

| Property | Default | Applies to | |
|---|---|---|---|
| `Initialize` | `false` | all | Set up the printer before the first page: `ESC @` · `SIZE` / `GAP` / `DIRECTION` · `^PW` / `^LL` |
| `Copies` | `1` | all | Copies of each page |
| `EscPos.MaxStripHeight` | `255` | ESC/POS | Rows per image command. 255 is safe on every model |
| `EscPos.FeedLinesAfter` | `0` | ESC/POS | Lines to feed after each page, so the end clears the cutter |
| `EscPos.CutAfter` · `EscPos.CutAtEnd` | `false` | ESC/POS | Cut after every page, or once at the end of the job |
| `EscPos.CutMode` | `Partial` | ESC/POS | `Full` cuts right through. Printers without a full cutter make a partial cut instead |
| `EscPos.OpenDrawer` | `false` | ESC/POS | Open the cash drawer once, after the last cut of the job |
| `EscPos.DrawerPin` · `DrawerOnMs` · `DrawerOffMs` | `Pin2` · `50` · `500` | ESC/POS | Which drawer, and how long to power it (0 to 510 ms) |
| `Tspl.Density` · `Tspl.Speed` | not sent | TSPL | Print darkness (0 to 15) and speed in inches per second. Some printers ignore them |
| `Tspl.GapMm` | not sent | TSPL | The gap between labels, if the printer is not set up for it |
| `Tspl.WidthMm` · `Tspl.HeightMm` | from the image | TSPL | The label size sent with `SIZE` |
| `Tspl.Direction` | `0` | TSPL | `1` prints upside down |
| `Zpl.Compression` | `Z64` | ZPL | `Z64` is compressed and much smaller; `Hex` is accepted by every printer |
| `Zpl.LabelHomeX` · `Zpl.LabelHomeY` | `0` | ZPL | Label home position in dots |
| `Zpl.PrintMode` | not sent | ZPL | `^MM` on every label: `TearOff` · `PeelOff` · `Rewind` · `Cutter` · `Applicator` |
| `Epl.GapDots` | not sent | EPL2 | The gap between labels in dots, sent with `Q`. `0` means continuous media |
| `Epl.Darkness` · `Epl.Speed` | not sent | EPL2 | Darkness 0 to 15. Speed is the printer model's own code, 0 to 6 |
| `Ezpl.GapMm` | not sent | EZPL | The gap between labels in mm, sent with `^Q`. `0` means continuous media |
| `Ezpl.Darkness` · `Ezpl.Speed` | not sent | EZPL | Darkness 0 to 19. Speed 1 to 10 inches per second, depending on the model |

The encoders only return bytes. They never open a port, a socket, or a spooler. EZPL sends each dot row with a one-byte length, so an EZPL image can be at most 2,040 dots wide; a wider one throws `ArgumentException`. Every option that is
left at its default sends nothing extra, so the bytes stay the same as before the option existed.

---

## Image bits for your own printer commands

When your program already has its own printer commands — a language BluePrint does not encode, a
logo stored in the printer, a drawer kick in the middle of the job — ask for the image bits only and
wrap them yourself.

```csharp
using BluePrint.Render;
using BluePrint.Render.Export.Mono;

var receipt = BluePrintDocument.Load(@"SampleReport\Basic\receipt-80mm.bpt");
receipt.SetData(table);
var pages = receipt.ExportToMonochrome(new MonochromeExportOptions { WidthDots = 576 });

var raw = new MonoRawOptions { Polarity = MonoRawPolarity.OneIsWhite };   // the way TSPL and EPL want it
byte[] bits = pages[0].ToRaw(raw);                                      // rows top to bottom
int bytesPerRow = pages[0].RawStride(raw);

// or every page to files, with a manifest that describes them
MonoRawWriter.WriteFiles(pages, @"out\receipt.raw", raw);   // receipt.raw (or receipt_p001.raw …) + receipt.json

// or every page into one stream — the manifest says where each page starts
using var stream = new MemoryStream();
MonoRawManifest manifest = MonoRawWriter.Write(pages, stream, raw);
byte[] json = manifest.ToJson();                           // the same .json that WriteFiles saves
```

| `MonoRawOptions` | Default | |
|---|---|---|
| `Polarity` | `OneIsBlack` | `OneIsWhite` flips every bit |
| `BitOrder` | `MsbFirst` | The high bit of each byte is the leftmost dot. `LsbFirst` reverses that |
| `RowAlignment` | `1` | Pad each row with white to a multiple of 1, 2 or 4 bytes |
| `Layout` | `FilePerPage` | `SingleFile` puts every page in one file; the manifest gives each page's offset |

With the defaults, `ToRaw()` is exactly `bitmap.Pixels`. The bits match the image part of the
commands BluePrint writes, so a program that wraps them gets the same print:

| Wrapped as | Use |
|---|---|
| ESC/POS `GS v 0` · ZPL `^GFA` | `OneIsBlack` · `MsbFirst` · alignment 1 |
| TSPL `BITMAP` · EPL2 `GW` | `OneIsWhite` · `MsbFirst` · alignment 1 |
| EZPL `G`, one row at a time | `OneIsBlack` · `MsbFirst` · alignment 1 |

The manifest (`.json`) holds the format name `bluePrint-mono-raw`, the four options, and for every
page its number, file, offset, length, width, height, bytes per row and DPI. A page that was turned,
mirrored or printed negative also has `orientation`, `mirror` or `negative`; the keys are left out
when they hold the default, so a manifest without them means the image was not changed.

---

## Label rows on demand

A label roll is printed row by row, often with the program waiting for each row to come out before
sending the next. `OpenMonochrome` lays the report out once and converts each row only when you ask
for it.

```csharp
var labels = BluePrintDocument.Load(@"SampleReport\Basic\product-labels.bpt");   // Pages set to One row per page
labels.SetData(table);

using var rows = labels.OpenMonochrome(new MonochromeExportOptions { WidthDots = null, Dpi = 203 });

var options = new PrinterCommandOptions { Initialize = true, Tspl = { GapMm = 3 } };
bool first = true;

while (rows.MoveNext())
{
    var cmd = rows.Current.ToPrinterCommands(PrinterLanguage.Tspl, options);
    Send(cmd);

    if (first) { options.Initialize = false; first = false; }  // set up the printer once
}

void Send(byte[] bytes) { /* your code — see Sending to the printer */ }
```

| Cursor member | |
|---|---|
| `Count` | Rows (pages) in total, known as soon as it opens |
| `MoveNext()` · `Current` | The next row as a `MonochromeBitmap` |
| `Position` | Where the cursor is, from 0 |
| `Get(index)` | Any row again, without moving — for reprinting a label that jammed |

The data is fixed when the cursor opens. A cursor is for one job on one thread.

---

## Sending to the printer

**Network printers** accept raw data on TCP port 9100:

```csharp
byte[] job = File.ReadAllBytes(@"out\receipt.bin");            // or straight from PrinterCommands.Encode

using var tcp = new System.Net.Sockets.TcpClient();
await tcp.ConnectAsync("192.168.1.50", 9100);
await tcp.GetStream().WriteAsync(job);
```

**Printers shared on Windows** accept the same bytes as a raw print job. Copying the file is enough
to try it:

```
copy /b receipt.bin \\SHOP-PC\ReceiptPrinter
```

From code, send the bytes to the Windows spooler with the data type `RAW`. BluePrint leaves this to
your application, because how it reaches the printer — USB, Bluetooth, a serial port, a print
server — is different in every shop.

---

## On a server

None of this needs Windows or a printer, so it runs in a Linux container as it is. The fonts and ICU
requirements are the same as for any other output — see [Server-Side and Headless
Rendering](Render-13-Server-Side-Rendering).

---

**See also** — [Receipts and Label Rolls](Studio-19-Receipts-And-Label-Rolls) ·
[Exporting](Render-06-Exporting) · [Printing](Render-07-Printing)
