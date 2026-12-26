# Exporting

**What this chapter covers** — the five export formats, the options each one offers, and what each
format cannot represent.

**Preview ▸ Export ▸ …**, or the **Export** drop-down on the toolbar: **PDF · Image · HTML · Excel ·
CSV**.

Each opens an options dialog, then asks where to save.

---

## Choosing a format

| You want | Format |
|---|---|
| To send someone the report exactly as it prints | **PDF** |
| To put it on a screen or in an email | **HTML** |
| Someone to sort, filter, or pivot the numbers | **Excel**, Tabular |
| The report as it looks, in a spreadsheet | **Excel**, Display layout |
| To feed another program | **CSV** |
| A picture of each page | **Image** |
| A receipt or label roll for a thermal printer | **Image**, Monochrome (1-bit) |

---

![The PDF export options](images/studio-18-export-pdf.png)

## PDF

The faithful one. What you see in the preview is what is in the file.

| Option | |
|---|---|
| **Encrypt with password** | With an **encryption level**, a **user password**, and a confirmation |
| **Restrict permissions** | A separate **owner password**, and what someone who opens the file with the user password may do |
| **PDF/A-3** | For long-term archiving |
| **Page range** | Which pages — see [Page Range Syntax](Reference-12-Page-Range-Syntax) |
| **Open file after save** | On by default |

### Two passwords

| Password | Who uses it | What they get |
|---|---|---|
| **User password** | Everyone who should read the file | Only what the permissions allow |
| **Owner password** | You, the owner | Everything — print, copy, edit, remove the protection |

These are the names the PDF standard uses. Adobe Acrobat calls them the *Document Open Password* and the
*Permissions Password*.

- Leave the **user password** empty to let anyone open the file while still restricting printing or copying.
- The two passwords must be different, otherwise the restrictions would have no effect.
- Permissions: **printing** (and **high quality** printing), **copying text and images**, **editing**,
  **comments and form filling**, **page assembly**. Screen readers are always allowed.

> ⚠ **Permissions are a request, not a lock.** PDF viewers honor them, but a tool that knows the user
> password can remove them. Only the **user password** keeps people out of the content.

> ⚠ **Passwords and encryption level.** RC4 and AES 128-bit accept plain ASCII letters, digits and
> symbols only. For passwords in Thai or other scripts choose **AES 256-bit** — and avoid the Thai
> vowel **SARA AM** (U+0E33), because PDF readers do not agree on how to read it.

> ⚠ **PDF/A-3 and encryption cannot be combined** in one file — the archival standard does not
> allow it. Choose one.

### PDF/A-3 options

Tick **PDF/A-3**, then **Options...** to choose what the archival file carries. The line under the check
box sums up the choice, for example `PDF/A-3U · 1 attachment · 1 XMP schema`.

![The PDF/A-3 options: attachments](images/studio-18-export-pdf-a3.png)

![The PDF/A-3 options: XMP metadata](images/studio-18-export-pdf-a3-xmp.png)

| Part | |
|---|---|
| **Conformance level** | **PDF/A-3B** — preserves the visual appearance. **PDF/A-3U** — also makes all text searchable and copyable |
| **Title** | The document title in the file's metadata. Empty = the report name |
| **Report definition** | *Automatic* attaches the report (`.bpt`) only when there are no other attachments · *Always attach* · *Never attach* |
| **Attachments** | **Add File...** puts any file inside the PDF — an invoice as XML, for example. Set its **Relationship**: *Alternative* for the same content in another form, *Source* for the file the PDF was made from |
| **XMP Metadata** | Extra metadata properties that a standard asks for: **Add Schema** (prefix, namespace URI, schema name), then **Add Property** |

> ⚠ **The report definition contains SQL and connection names.** Choose *Never attach* for files you send out.

The values for a particular standard — file names, namespaces, properties — come from that standard, not
from BluePrint. Studio remembers the options until it closes; they are not saved with the report.

---

![The image export options](images/studio-18-export-image.png)

## Image

One file per page.

| Option | |
|---|---|
| **Image format** | PNG · JPEG · WEBP · BMP |
| **Quality** | For JPEG |
| **Resolution** | **96 DPI** screen · **150** sharing · **300** print · **600** high quality |
| **Color** | Colour, black and white, or **Monochrome (1-bit)** |
| **Page range** | |

**Black & White** is a greyscale picture of the page. **Monochrome (1-bit)** is something else: one bit
per dot at the printer's own width, for receipt and label printers. Choosing it replaces the format and
resolution with its own settings — **Save as** (PNG, BMP, ESC/POS, TSPL, ZPL, EPL2 and EZPL printer commands, or a raw 1-bit image),
**Width (dots)** and **Threshold**. Receipts and label rolls open the dialog on Monochrome already. See
[Receipts and Label Rolls](Studio-19-Receipts-And-Label-Rolls#getting-it-to-the-printer).

> ⚠ **The original page numbers stay in the file names.** Exporting pages 3 to 5 gives you
> `report_p003` to `report_p005`, not `_p001` to `_p003`. A one-page export can therefore never
> overwrite a page from a full export you did earlier.

Resolution is the size-against-sharpness trade. 300 DPI on A4 is a large file; 96 is fine on screen
and poor on paper.

---

![The HTML export options](images/studio-18-export-html.png)

## HTML

| Mode | |
|---|---|
| **Single file, paged** | One file, each page a separate block — like the preview |
| **Single file, continuous** | One file with no page furniture — for reading on screen or in an email |
| **Multiple files** | Split into chunks with an `index.html` to navigate them |

Use **Multiple files** for very large reports. A browser given a thousand pages in one file struggles
with it.

| Layout | |
|---|---|
| **Absolute** | Pixel-perfect, matching the PDF |
| **Pure table** | Clean markup you can style yourself |

> ⚠ **Pure table drops shapes, lines, and anything overlapping.** It produces a real table from a
> tabular report, which is exactly right for feeding into a page of your own — and wrong for an
> invoice with a frame round it.

Also: **page range**, whether images are embedded in the file, and whether the styles are inline.
Embedded images with inline styles give one self-contained file.

### Sending a report by email

- **As an attachment** — use **Absolute** with embedded images. The reader opens it in a browser and
  it looks like the PDF.
- **As the message itself** — use **Pure table** with inline styles. Gmail and Outlook for Windows
  ignore absolute positions, so an Absolute report falls apart there.

Pure table leaves out Line elements. For a rule under a heading or above a total, set the **bottom
border** of the labels and fields instead. For a double rule, choose **Double** with a width of 3 or
more.

Images embedded in the HTML and charts do not show in the message body in Gmail or Outlook for
Windows. Send those reports as an attachment.

---

![The Excel export options](images/studio-18-export-excel.png)

## Excel

Two modes, and the choice matters more than any option in either of them.

| Mode | Produces |
|---|---|
| **Tabular (data-aware)** | One continuous table. **Numbers stay numbers and dates stay dates**, so sorting, filtering, and pivoting work. No page layout |
| **Display layout (Lite WYSIWYG)** | What you see in the preview, with only the structure it needs: **one row per line of text**, line spacing moved into the row height, no spacer rows or hair-thin columns. **Every cell becomes text** |

**Tabular is what people want about nineteen times in twenty.** Someone asking for "the report in
Excel" almost always means they want to work with the numbers, and Display layout gives them a picture
of a report made out of text.

A **cross-tab report always exports as Display layout**, even with Tabular selected. Its columns come
from the data, so one row per data row would not be the matrix you see in the preview.

> **Where did Layout (WYSIWYG) go?** Earlier versions offered a third mode that copied every edge
> of every box on the page, so elements that were almost but not quite aligned left thin rows and
> columns between them. Display layout has replaced it. Programs that still ask for Layout through the
> API keep working and get a Display layout file.

| Tabular options | |
|---|---|
| **Include header row** | Column names in the first row |
| **AutoFilter on header row** · **Freeze header row** | The usual conveniences |

| Layout options (Display layout) | |
|---|---|
| **Each page → new worksheet**, or **single worksheet with page breaks** | |
| **Page range** | |

> ⚠ **A page range applies to Display layout only.** Tabular output has no pages, so
> asking for one is refused rather than quietly ignored.

### Protection

Two different things, often confused:

| Option | What it does | Keeps the content secret? |
|---|---|:--:|
| **Encrypt with password** — *Password to open* | Encrypts the whole file. Excel asks for the password before it shows anything | ✅ |
| **Protect sheets** — with **Allow sorting** / **Allow filtering** | People can read the data but cannot change it until they choose **Review ▸ Unprotect Sheet** | ❌ |
| **Protect workbook structure** | Sheets cannot be added, deleted, renamed, hidden, or moved | ❌ |
| **Protection password** | Needed to unprotect the sheets or the workbook. Leave it empty to protect without a password | — |

- The two passwords are independent — they may be the same or different.
- Thai and other scripts are fine in either password, up to 255 characters.

> ⚠ **Protecting sheets is not security.** It stops accidental changes; anyone who edits the file can
> remove it. Use **Encrypt with password** when the content must stay private.

> ⚠ **An encrypted file needs Excel 2007 SP3 or later** (or LibreOffice). **Excel for the web cannot
> open encrypted files** — people who open it from OneDrive or SharePoint in a browser must download it
> and open it in desktop Excel.

---

![The CSV export options](images/studio-18-export-csv.png)

## CSV

Plain data. No layout, no pages, no formatting.

| Option | |
|---|---|
| **Field delimiter** | Comma · Semicolon · Tab |
| **Value Mode** | **Formatted** — as shown on the report, `1,234.50` · **Raw (typed)** — invariant numbers and ISO 8601 dates |
| **Include header row** | |
| **Write UTF-8 BOM** | Recommended, so spreadsheets read accented and non-Latin text correctly |

**Value Mode is the setting to get right.** Formatted is for a person reading it; Raw is for another
program, where `1,234.50` is a thousand-separator problem waiting to happen.

---

## What each format cannot do

| | PDF | Image | HTML | Excel Display layout | Excel Tabular | CSV |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| The layout as printed | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Numbers you can calculate with | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Pages, and a page range | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Charts, barcodes, images | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |

The full matrix is in [Export Capability
Matrix](Reference-10-Export-Capability-Matrix).

---

## No copy count

Every format that has pages accepts a **page range**. None of them has a number of copies, because a
file containing the same content three times is not three copies — it is a longer file. Copies
belong to printing, and they are in [Page Setup and
Printing](Studio-16-Page-Setup-And-Printing).

---

**See also** — [Preview](Studio-17-Preview) ·
[Receipts and Label Rolls](Studio-19-Receipts-And-Label-Rolls) ·
[Page Setup and Printing](Studio-16-Page-Setup-And-Printing) ·
[Display Formats](Reference-05-Display-Formats)
