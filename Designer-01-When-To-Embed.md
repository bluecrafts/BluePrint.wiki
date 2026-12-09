# When to Embed the Designer

**What this chapter covers** — whether to ship Studio alongside your application or put the report
designer inside it, what the control gives you, and what remains your job.

---

## The choice

| | **Ship Studio** | **Embed the designer** |
|---|---|---|
| Your work | None | Real — see below |
| Who designs reports | Anyone, in a separate application | Your users, inside yours |
| Database connections | Set up in Studio, separately from your application | Yours, already configured |
| Your look and feel | Studio's | Yours |
| Menus and toolbars | Studio's | Yours — the element toolbar comes with the control |
| Best for | Reports maintained by a few people who can be given a tool | Reports your users adjust as part of their daily work |

The honest summary: **shipping Studio costs nothing and embedding costs a few days.** Embed when
report editing belongs inside the flow of your application — when asking a user to leave, open
another program, find the file, set up a connection, and come back is the wrong experience.

---

## What you get

`BluePrintDesignerControl` is a single WPF control that contains the whole design experience:

- The design surface, with rulers, grid, snapping, and band bars
- The element toolbar down the left edge, with the same buttons and icons as Studio — Chart and Sub
  Band appear when you turn them on ([Control Properties](Designer-03-Control-Properties#the-element-toolbar))
- The property panel
- Selection, moving, resizing, alignment
- The expression editor and function picker
- A built-in preview
- Undo, redo, and modified tracking
- Every dialog that edits report content

Drop it in a window and you have a working report designer.

## What is still your job

The control edits **reports**. It knows nothing about your application, so anything that touches
your world is passed in by you:

| You must supply | Why the control cannot |
|---|---|
| Fetching rows when the user presses Retrieve | It does not know where your data lives |
| The dialog for choosing a data source | That means real connections, which are yours |
| Connection and profile management | Same |
| Choosing what a new report starts from | Depends entirely on your application |
| Menus, toolbars, and their state | They are part of your window, not the control — only the element toolbar is built in |
| Saving user preferences | Where those live is your decision |
| Where templates are stored | Files, a database, or something else |

That list is what the days are spent on, and [Events and Host
Callbacks](Designer-04-Events-And-Callbacks) covers all of it.

---

## One boundary worth knowing about

**The designer cannot reach your database, by construction.** It does not reference the database
layer at all. Everything to do with connections reaches it through the callbacks you supply.

This is not a limitation to work around; it is what makes the control usable in an application whose
data access looks nothing like ours. It also means you can be certain the designer will not open a
connection behind your back.

---

## Requirements

| | |
|---|---|
| Framework | .NET 10 for Windows, with WPF |
| Platform | Windows. The designer is a desktop control |
| Assemblies | `BluePrint.Core` · `BluePrint.Expression` · `BluePrint.Render` · `BluePrint.Render.WPF` · `BluePrint.UI` · `BluePrint.Designer` · `BluePrint.Barcode` and `BluePrint.Barcode.Render` |

If your application also runs queries, you reference the database layer **yourself** and register a
driver, exactly as described in [Connecting to a
Database](Render-04-Connecting-To-A-Database).

---

## How much can you get away with?

The work comes in stages, and each is useful on its own:

| Stage | You do | The user can |
|---|---|---|
| 1 | Host the control, load and save files | Design and preview reports with no data |
| 2 | Wire up fetching rows | See real data on the design surface and in the preview |
| 3 | Supply the data-source dialog | Change what a report reads |
| 4 | Build menus and toolbars | Work the way the rest of your application works |
| 5 | Replace individual dialogs | Have a designer that looks entirely like yours |

Stage 1 is one window and about twenty lines. Stage 2 is where it becomes genuinely useful. Stages
3 to 5 are worth doing only if your users will live in it.

---

**See also** — [Hosting the Designer Control](Designer-02-Hosting-The-Control) ·
[Events and Host Callbacks](Designer-04-Events-And-Callbacks)
