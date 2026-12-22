# Files and folders

## Save

**Ctrl+S** saves the document to its file. A dot (•) after the name in
its tab means that there are unsaved changes; after saving, the top bar
says *Saved*.

A line that you are still editing is kept and saved too, as if you had
pressed **Ctrl+Enter**. If the line refuses the edit, it stays open with its
message, nothing is saved, and the top bar says *Not saved: correct the cell
being edited*.

If the file changed on disk since you opened it (another window, or another
program, saved it), Stilo does not overwrite it: the top bar says *Not
saved: changed on the server, reload it*. Copy your changes, run **Reload
document** from the **File** menu, and apply them again.

A *Not saved* message is colored, so you do not miss it: as a warning when
you can fix it in the editor (a read-only document, a line to correct), and
as an error when the server refused the save or could not be reached.

Opening another document keeps your unsaved changes, in the tab of the
document: see [Tabs](#tabs). Before you close a tab with unsaved changes,
Stilo asks whether to save them, in a dialog of its own. Before you close
the page with unsaved changes, the browser asks.

Stilo's dialogs say on their buttons what they do, as **Save**, **Discard**,
**Delete** or **Rename**. **Enter** answers yes, **Escape** no.

## Tabs

Each open document has a tab, in the bar over the document. Opening a
document, from the navigation pane or by a link, opens a new tab, or goes
to the tab it already has.

- Each tab keeps its document as you left it: unsaved changes, undo
  history, selected line and scroll position. Going to another tab never
  asks to save.
- A tab shows • while its document has unsaved changes.
- **×** on a tab, a middle click on it, or **Alt+W** closes it, and asks
  first if there are unsaved changes.
- **Alt+Page Down** and **Alt+Page Up** go to the next and the previous
  tab.
- A document shown again is computed again, so it has the latest values of
  the documents it imports.

## The navigation pane

The navigation pane, on the left, takes the full height of the window.
Its **‹** button closes it; while it is closed, the **☰** button over the
document opens it. **Ctrl+B** does both.

- Click a document to open it. Documents are listed without the `.texl`
  extension.
- Other files are listed too, greyed out, with their full name. Click a
  text file (Markdown, CSV, JSON, a Python script and many others) to open
  it in the [text editor](#text-files). Click any other file, such as an
  image, a PDF or a spreadsheet, to open it in a new browser tab; a file
  that the browser cannot show downloads.
- Folders start folded, at every level. Click a folder to fold or unfold it;
  a folder folded again remembers what you opened inside it. The folders of
  the open document, and of an item you just added, moved or uploaded, open
  so that you see it. Double-click a folder to show only that folder; the
  arrow at the top of the pane goes back up.
- A [package](packages.md) folder has its own icon, a folder with a small
  box on it.
- A [packed package](packages.md#packed-packages) (`.texlz`) has its own
  icon and a lock. Click it to open its main document, `index.texl`;
  double-click it, or click its arrow, to unfold it and see what is inside.
  Its documents open read-only.
- Right-click a document, a folder or the empty area of the tree for a menu of
  commands, or use the `⋯` button of a row or of the pane's header. The header
  also has buttons for New document and New folder, greyed out where nothing
  can be added.
- In a folder kept in git, letters mark the files changed since the last
  commit: see [Versions](versions.md#marks-in-the-navigation-pane).

Each document has its own address in the browser, so you can bookmark it,
and the browser's back button goes to the document you had open before.

## New documents and folders

**New document…** (**Alt+N**) asks for a name, in the tree, and creates the
document in the folder you right-clicked. The header button and **Alt+N** use
the folder of the item you last used in the tree. The name gets `.texl` if it
does not have it. Stilo does not overwrite an existing document.

**New file…** creates a text file the same way, under the name you type,
extension included, as `notes.md` or `loads.csv`, and opens it in the
[text editor](#text-files). With `.texl`, it makes a document, as New
document… does.

**New folder…** creates a folder the same way.

## Upload files

**Upload files…**, in the menu of a folder or of the pane, adds files from
your computer to the folder: drawings, photos, data. Pick one or several in
the dialog that opens. A file whose name is already taken in the folder is
not uploaded; the top bar says which ones.

A document can then show or link to the file: see
[Links to read](linking.md#links-to-read).

## Managing documents and folders

These commands are in the menus of the navigation pane, and in the
**Navigation pane** menu of the [menu bar](#the-menu-bar), where they act on
the item you last used in the tree. They work on other files as on
documents, except Duplicate. The menu of a line in the
sheet is in [Lines and cells](lines.md#the-menu-of-a-line).

| Command            | What it does                                          |
|--------------------|-------------------------------------------------------|
| **Rename** (F2)    | Changes the name of a document, file or folder, in its row of the tree. A rename cannot add or remove the `.texl` extension: a document stays a document. |
| **Move to…**       | Moves a document, file or folder to a folder you choose. |
| **Duplicate**      | Copies a document next to it, under a name you give, and opens the copy. Documents only. |
| **Download**       | Saves a document, file or packed package on your computer, through the browser. Folders cannot be downloaded. |
| **Copy relative path** | Copies the address of a document, file, folder or packed package, relative to the open document, ready for `texl.import`, a Markdown link or an image. |
| **Copy package path** | Copies the address from the [package folder](packages.md#-the-package-folder), as `~/library/steel.texl`. It stays right wherever the open document moves in its package. Only for items in the package of the open document. |
| **Delete** (Delete) | Moves a document, a file or a folder with everything in it to the trash. |
| **Edit as text**   | Opens a file that Stilo does not know as text, as an SVG drawing, in the [text editor](#text-files). Not for documents. |
| **Open in a new browser tab** | Opens a file that is not a document in a new browser tab, as Stilo does for files that are not text. |
| **Open as root**   | Shows only this folder in the pane, as a double click does. |
| **Refresh**        | Reads the tree again.                                 |
| **Show other files** | Shows or hides the files that are not documents, and the folders that hold only such files. It is on by default, and the browser remembers it. |

Commands that do not apply to an item, in the menus and in the menu bar,
are greyed out, with the reason.

**F2** and **Delete** work on the tree only while an item of the tree has the
focus; elsewhere they act on the lines of the sheet.

> **Links do not follow.** Rename and Move to… warn you that links to the item
> will stop working: links and imports in other documents are not updated.

If the item holds the open document, Stilo offers to save your changes first.
The document stays open at its new address, with a fresh undo history.

### Read-only documents and folders

Some documents and folders cannot be changed: those inside a
[packed package](packages.md#packed-packages), and those that Stilo has no
permission to change on your computer. The navigation pane shows them with a
lock. A read-only document opens with *Read-only* in the top bar, and the
reason; you can read it, copy from it and import it, but not save, rename,
move or delete it. Nothing can be added to a read-only folder.

### Delete and the trash

Delete asks first. Nothing is erased: a document or file goes to a hidden
`.trash` folder at the top of the served folder, inside a folder named after
the time of the deletion. To get it back, move it out with your file manager,
as Stilo has no command for it. A deleted open document closes.

The folder of a deleted document stays, even if empty. Deleting a folder moves
everything in it, documents and other files, to the trash, and the folder is
gone. The question before it says how many documents and other files go with
it.

## Text files

A text file that is not a document, such as a Markdown note, a CSV table of
loads, a JSON or YAML file or a Python script, opens in a tab of its own,
in a text editor: the one of the lines being edited, with line numbers and
the colors of the file's language.

It is saved (**Ctrl+S**), undone, closed and kept in
[versions](versions.md) as a document is. Saving changes only what you
edited: Windows line breaks and the other details of the file stay as they
were. A file that is not text, or not in the UTF-8 encoding, does not open,
so that it cannot be damaged.

The commands on lines, and Show source, do not apply to a text file.
Its address in the browser is `/?file=` followed by its path.

## The menu bar

The commands are in the menu bar at the top of the window, as in Word:
**File**, **Navigation pane**, **View**, **Document**, **While editing a
cell**, and, in a folder kept in git, **Versions**. Each command shows its
keys.

**F1** opens the menu bar. The arrow keys move through the menus and
their commands, **Enter** runs one, and **Escape** closes the menu. The
browser may ask before **Paste** runs from a menu.

In a narrow window, the last menus move into a **⋮** menu at the end of
the bar. On a touch screen (a phone, a tablet), the whole menu is the
**⋮** button at the top right. On a phone the sheet keeps most of the
width of the screen, and a wide table scrolls sideways.

**Show source** (**Alt+U**) shows the document's text, read-only, in place of
the editor, with your unsaved changes. **Alt+U** again, the close button or any
editor command goes back to the editor, with its undo history kept.

**Alt+T** switches between the dark and the light theme. The browser
remembers your choice. In the dark theme, a line being edited colors its
formulas and Markdown in colors made for a dark background.

## The file

Every document is a plain text file, which any text editor can open. Each
line of the sheet starts with a marker, as `<!--{ bek4 : markdown }-->`,
with its name and its type. [The document format](../file-format.md)
describes it.
