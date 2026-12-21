# The web editor

The web editor is where you write documents. `stilo serve` starts it on a
folder; open the address it prints in your browser. `stilo edit` opens it
in a window of its own instead (see [stilo edit](../cli/edit.md)).

This part of the manual teaches the editor, one topic per page. It is best
read with Stilo open beside it, so you can try each step:

1. Serve the sample documents, as in [Getting started](../getting-started.md):

    ```sh
    stilo serve examples
    ```

2. Open <http://127.0.0.1:8010/packages/beam/beam-check.texl>, or press
   **Alt+N** to create a practice document of your own.

On a Mac, use **⌘** where this manual says **Ctrl**, and **⌥** (Option) for
**Alt**.

## The window

```text
┌────────────────────────────────────────────────────────────────────┐
│ ¶stilo  File  Navigation pane  View  Document  …                   │  menu bar
├────────────┬────────────────────────────────────────┬──────────┬───┤
│ ‹  /       │ beam-check •  basis-of-design  ×       │          │   │  top bar
├────────────┼───┬────────────────────────────────────┤ Errors   │ ! │
│ ▸ library  │ 1 │ Beam check                         │          │ “ │
│ ▾ packages │ 2 │ Input                              │ 2 errors │{x}│
│   ▾ beam   │   │ - Span: 6 m                        │ …        │   │
│     beam-… │ 3 │ Design load                    2   │          │   │
│            │ 4 │                                    │          │   │
│ navigation │   │ the sheet                          │right pane│   │
└────────────┴───┴────────────────────────────────────┴──────────┴───┘
                                                        panel rail ↑
```

| Part            | What it shows                                              |
|-----------------|------------------------------------------------------------|
| Menu bar        | All the commands, in menus, each with its keys: see [The menu bar](files.md#the-menu-bar). **F1** opens it. |
| Navigation pane | The documents and other files of the folder, at the full height of the window. Click a document to open it. Folders start folded: click one to unfold it. Double-click a folder to show only that folder; the arrow at the top goes back up. Its **‹** button, or Ctrl+B, closes it; **☰** opens it again. |
| Top bar         | A tab for each open document, with a dot (•) while it has unsaved changes: see [Tabs](files.md#tabs). Messages, such as *Saved*, show on its right. |
| The sheet       | The open document, as numbered lines on paper. Each line is a cell. The left margin shows the line number and the cell's type; the right margin shows how many comments and errors a cell has. |
| Right pane      | The **errors** of the document, the **comments** of a line (Alt+C), or the **variables**: the names of the document and their values. In a folder kept in git, also its [**history** and **conflicts**](versions.md). |
| Panel rail      | A narrow bar at the right edge, always shown, with one button per panel of the right pane: Errors (with the number of errors), Comments, Variables (**{x}**), and History and Conflicts in a folder kept in git. A click opens the panel, a second click closes it. |

On a phone or a tablet, the menu is the **⋮** button at the top right,
and the sheet keeps most of the width of the screen.

## Your first steps

1. Press **↓** to select the next line, and **↑** to go back. You can also
   click a line.
2. Press **Enter** on a line: you see the text it is written with.
3. Press **Escape** to leave the line without changes.
4. Right-click a line: a menu shows what you can do with it.

The next pages go further:

- [Lines and cells](lines.md): edit, insert, move and delete lines.
- [Writing text](writing.md): rich text, Markdown and equations.
- [Formulas](formulas.md): values that compute themselves.
- [Errors](errors.md): what a wrong formula shows, and how to find the cause.
- [Cell types](cell-types.md): rich text, Markdown, text, formulas, tables,
  data tables and charts.
- [Comments](comments.md): notes on a line.
- [Linking documents](linking.md): use the values of another document, and
  link to documents, images and other files.
- [Packages and references](packages.md): a folder of documents that belong
  together, with the references they use, and packed packages.
- [Files and folders](files.md): save, tabs, create, upload, rename, move,
  download and delete; text files; the menu bar.
- [Versions](versions.md): commit, sync and history, in a folder kept in
  git.
- [Keyboard shortcuts](keys.md): all of them, on one page.
