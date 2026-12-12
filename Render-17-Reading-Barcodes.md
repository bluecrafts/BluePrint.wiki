# Reading Barcodes From Images

**What this chapter covers** — reading barcodes and QR codes back out of photos, scans, screenshots,
raw camera buffers and video, with the reader that ships in the barcode package: what it returns, how
to tell it what to look for so it reads faster, and how to run the example program.

The reader reads every symbology BluePrint can print (see the [Barcode Reference](Reference-06-Barcodes)).
It needs no other software and no licence, and gives the same result on Windows and Linux.

---

## Installing

The reader is part of the package **`BlueCrafts.BluePrint.Barcode`** — the same package that draws
barcodes. Nothing else is needed.

```sh
dotnet add package BlueCrafts.BluePrint.Barcode
```

```csharp
using BluePrint.Barcode;
using BluePrint.Barcode.Reader;
```

Image files are decoded with SkiaSharp. On Linux add the SkiaSharp native package that matches your
system, such as `SkiaSharp.NativeAssets.Linux`. Raw pixel buffers from a camera need no SkiaSharp at all.

---

## Reading an image

```csharp
var reader = new BarcodeReader();
var result = reader.Read("label.jpg");

if (result.IsFound)
    foreach (var barcode in result.Barcodes)
        Console.WriteLine($"{barcode.Symbology}: {barcode.Text}");
else
    Console.WriteLine($"{result.Status}: {result.Message}");
```

| Input | Call |
|---|---|
| A file (JPEG, PNG, WebP, BMP, GIF) | `Read(path)` · `ReadAsync(path)` |
| A stream (an upload, a database column) | `Read(stream)` · `ReadAsync(stream)` |
| The bytes of an image file already in memory | `Read(bytes)` |
| Raw pixels from a camera or a screen grab | `Read(new BarcodeFrame(…))` — see [Camera frames](#camera-frames) |
| A sequence of video frames | `ScanFramesAsync(frames)` · `ReadFramesAsync(frames)` — see [Video](#video) |

**Create the reader once and reuse it.** It keeps no state between calls and can be used from several
threads at the same time.

### The result

A read **always returns a result**. An image that cannot be read is a status, not an exception.

| `Status` | Meaning |
|---|---|
| `Found` | At least one barcode was read. `Barcodes` holds them |
| `NotFound` | The image is fine but holds no barcode that could be read |
| `TimedOut` | The time allowed ran out before anything was found |
| `UnsupportedImageFormat` | The data is not an image, or is a format that is not supported (HEIC, for example) |
| `CorruptImage` | The file looks like an image but cannot be decoded |
| `ImageTooLarge` | The image is bigger than `MaxPixels` or `MaxEncodedBytes` allow |
| `Cancelled` | The cancellation token fired (the async methods throw `OperationCanceledException` instead) |

Each barcode found carries:

| Property | What it holds |
|---|---|
| `Symbology` | The type, for example `QRCode`, `Code128`, `EAN13` |
| `Text` | The data as text |
| `RawBytes` | The data exactly as encoded, for binary content |
| `ContentKind` | `Text`, `Binary`, `Gs1`, `SwissQrBill` or `Mixed` |
| `Gs1Elements` | For GS1 data, the application identifiers and their values, already split |
| `Corners` · `AngleDegrees` | Where the barcode is in the image, and how far it is turned |
| `Confidence` | From 0 to 1. Results below `MinConfidence` (default 0.5) are not returned |
| `IsInverted` | The barcode was light on a dark background |
| `IsMirrored` | The image was mirrored (a front camera) |
| `Info` | Details of the symbol: version, size, error correction level, errors corrected |

---

## Telling the reader what to look for

By default the reader looks for every symbology, tries both dark-on-light and light-on-dark, and stops
at the first barcode. When you know more than that, say so: **every symbology left out is work the
reader skips, and a symbology it does not look for can never be misread as one you wanted.**

```csharp
var reader = new BarcodeReader(new BarcodeReaderOptions
{
    Symbologies = [BluePrint.Barcode.BarcodeSymbology.QRCode, BluePrint.Barcode.BarcodeSymbology.Code128],
    Polarity    = BarcodePolarity.DarkOnLight,
    MaxSymbols  = 4,
});
```

> The report model has a `BarcodeSymbology` of its own, in `BluePrint.Core.Models`, for the barcode
> element of a report. A file that uses both needs the full name, as above, or an alias:
> `using BarcodeSymbology = BluePrint.Barcode.BarcodeSymbology;`. A program that only reads barcodes
> can write `BarcodeSymbology.QRCode`.

### Symbologies

`Symbologies` takes one or more symbologies, in any combination. Leave it `null` (the default) to look
for all of them. For the common cases there are ready-made sets in `BarcodeSymbologySets`:

| Set | Contains |
|---|---|
| `All` | Every symbology — the same as leaving the option empty |
| `Retail` | EAN-13, EAN-8, UPC-A, UPC-E |
| `Linear` | Every one-dimensional symbology |
| `TwoDimensional` | QR Code, Swiss QR, DataMatrix, GS1 DataMatrix, PDF417, Aztec |
| `Gs1` | GS1-128, GS1 DataMatrix and the retail codes |

A few symbologies share the same bars, and the list decides how a symbol is reported:

- **GS1-128 without Code 128** — only Code 128 symbols that carry GS1 data are returned. A plain
  Code 128 label is ignored.
- **EAN-13 without UPC-A** — a UPC-A symbol is reported as the EAN-13 it is equal to (with a leading 0).
- **Swiss QR and QR Code are separate.** Asking for `SwissQR` alone returns only QR-bills.

An empty list, or a value that is not a symbology, is rejected with `ArgumentException` when the reader
is created.

### Effort and time

| `Effort` | Time allowed | Use it for |
|---|---|---|
| `Fast` | 50 ms | Live video, where the next frame is a moment away |
| `Balanced` (default) | 500 ms | Ordinary photos and scans |
| `Thorough` | 3 s | One difficult image — creased, curved, blurred, very small |

`TimeBudget` sets the time allowed directly, whatever the effort. When the time runs out the reader
returns what it has found; if that is nothing, the status is `TimedOut`.

### Polarity

| `Polarity` | Reads | Use it for |
|---|---|---|
| `Auto` (default) | Both | Images from anywhere |
| `DarkOnLight` | Dark bars on a light background only | Printed labels and documents — skips the inverted passes |
| `LightOnDark` | Light bars on a dark background only | Dark-mode screens, laser-etched metal — reads them even with `Fast` effort |

With `Auto`, an inverted barcode is tried only after the normal passes, so `Fast` effort may not reach
it. Choose `LightOnDark` when you know the barcodes are inverted.

### How many, and which

| Option | Default | Effect |
|---|---|---|
| `MaxSymbols` | 1 | How many barcodes one image may return. The reader stops as soon as it has this many |
| `ResultFilter` | none | Decides about each barcode by its content |
| `RegionOfInterest` | whole image | Reads only this rectangle — the aiming frame of a scanning app |
| `MinConfidence` | 0.5 | Results with a lower confidence are not returned |

`ResultFilter` is for an image that holds several barcodes when only one of them matters — an invoice
number among the box labels, for example. A barcode the filter turns down is **not returned, does not
count towards `MaxSymbols`, and the reader keeps looking**:

```csharp
var reader = new BarcodeReader(new BarcodeReaderOptions
{
    MaxSymbols   = 1,
    ResultFilter = b => b.Text.StartsWith("INV-", StringComparison.Ordinal),
});
```

Keep the filter quick and free of side effects. An exception thrown by the filter is passed on to the
caller.

### Other options

| Option | Default | Effect |
|---|---|---|
| `AllowMirrored` | off | Also tries the mirror image (front cameras). Slower |
| `Gs1Parsing` | on | Splits GS1 data into `Gs1Elements` |
| `FallbackCharset` | none | The character set to use when a QR Code does not say which it uses, for example `"windows-874"` |
| `Code39FullAscii` | off | Reads Code 39 in full ASCII mode (`+A` becomes `a`) |
| `ItfAllowedLengths` | any even length | The only ITF lengths to accept. Short ITF reads are easy to get wrong, so list the lengths your labels use |
| `MaxPixels` · `MaxEncodedBytes` | 64 megapixels · 64 MB | Refuses larger images with `ImageTooLarge` — protects a server that reads uploads |

---

## How much the options save

Measured on a 12-megapixel photo **that holds no barcode** — the worst case, where the reader tries
everything it is allowed to before giving up:

| Options | Time |
|---|--:|
| All symbologies, `Auto` | 1.9 s |
| `[QRCode]` | 1.2 s |
| `DarkOnLight` | 1.2 s |
| `[QRCode]` · `DarkOnLight` | 0.7 s |
| `Retail` | 0.3 s |

When the barcode is there and clear, the reader stops early and the difference is small (about 0.1 s
either way). The options matter most for the images that **do not** read, which is where a scanning
app or a batch job spends its time.

---

## Camera frames

A camera gives pixels, not an image file. Wrap them in a `BarcodeFrame` — no copy is made:

```csharp
BarcodeReadResult ReadCameraFrame(BarcodeReader reader, byte[] pixels, int width, int height, int stride)
{
    var frame = new BarcodeFrame(pixels, width, height, stride,
                                 BarcodePixelFormat.Nv12,
                                 BarcodeOrientation.Right);   // the way the phone was held
    return reader.Read(frame);
}
```

The formats accepted are `Gray8`, `Bgra32`, `Rgba32`, `Bgr24`, `Rgb24`, and the camera formats `Nv12`,
`Nv21` and `I420`. `Orientation` takes the EXIF orientation values, so the reader sees the picture the
right way up.

## Video

```csharp
async Task ScanCamera(IAsyncEnumerable<BarcodeFrame> cameraFrames, CancellationToken ct)
{
    var reader = new BarcodeReader(new BarcodeReaderOptions { Effort = BarcodeReadEffort.Fast });

    await foreach (var barcode in reader.ScanFramesAsync(cameraFrames, ct))
        Console.WriteLine($"{barcode.Symbology}: {barcode.Text}  (frame {barcode.FrameIndex})");
}
```

`ScanFramesAsync` takes frames as they arrive and reports **each barcode once**, as soon as it has been
seen with enough confidence. Blurred frames and frames that have not changed are skipped, and a barcode
found in one frame is followed into the next, so a live feed is read in a few milliseconds per frame.
The reader asks for the next frame only when it is ready for it.

`ReadFramesAsync` reads a whole clip and returns one result, with `FrameVotes` on each barcode telling
how many frames agreed on it.

| Option | Default | Effect |
|---|---|---|
| `VideoAcceptConfidence` | 0.7 | A barcode seen once is reported at once if its confidence reaches this |
| `VideoMinVotes` | 2 | Otherwise it must be read the same way in this many frames |
| `VideoFrameStride` | 1 | Reads every Nth frame — for a camera faster than the device |

---

## The example program

The GitHub repository has a console example in `Demo/Demo.Barcode.Reader`. It draws a set of sample
images — one per symbology, a shipping label with three barcodes, a tilted and blurred photo, and a
dark-mode screen — reads them, and prints each file with the barcodes it holds:

```sh
dotnet run --project Demo/Demo.Barcode.Reader
dotnet run --project Demo/Demo.Barcode.Reader -- C:\path\to\your\images
```

Give it a folder to read your own images instead. The last part of the output reads the shipping label
three more times, with `Retail`, with a list of two symbologies, and with a `ResultFilter`, to show what
each option returns.

---

## Good to know

- **Quiet zone.** Linear barcodes need their clear margin on both sides. A barcode cropped to the bars,
  or one with another symbol drawn into its margin, may not read.
- **Resolution.** A one-dimensional barcode reads reliably with about 2 pixels per narrow bar; a
  two-dimensional one with about 3 pixels per module.
- **Server use.** Keep `MaxPixels` and `MaxEncodedBytes` at values that suit your uploads, set a
  `TimeBudget`, and pass the request's cancellation token.
