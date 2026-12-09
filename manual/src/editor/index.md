# The web editor

The web editor is where you write documents. `stilo serve` starts it on a
folder; open the address it prints in your browser.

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
│ ☰  Stilo          beam-check •                                     │  top bar
├────────────┬────────────────────────────────────────┬──────────┬───┤
│ /          │ 1 │ Beam check                         │ Commands │ ≡ │
│ ▸ library  │ 2 │ Input                              │ ▸ File   │ ! │
│ ▾ packages │   │ - Span: 6 m                        │ ▸ View   │ “ │
│   ▾ beam   │ 3 │ Design load                    2   │ ▸ …      │{x}│
│     beam-… │ 4 │                                    │          │   │
│            │ 5 │                                    │          │   │
│ navigation │ the sheet                              │right pane│   │
└────────────┴────────────────────────────────────────┴──────────┴───┘
                                                        panel rail ↑
```

| Part            | What it shows                                              |
|-----------------|------------------------------------------------------------|
| Top bar         | The name of the open document, with a dot (•) while it has unsaved changes, and a message after saving. |
| Navigation pane | The documents and other files of the folder. Click a document to open it. Folders start folded: click one to unfold it. Double-click a folder to show only that folder; the arrow at the top goes back up. Ctrl+B shows or hides the pane. |
| The sheet       | The open document, as numbered lines on paper. Each line is a cell. The left margin shows the line number and the cell's type; the right margin shows how many comments and errors a cell has. |
| Right pane      | The **commands**, with their shortcuts (F1), the **errors** of the document, the **comments** of a line (Alt+C), or the **variables**: the names of the document and their values. |
| Panel rail      | A narrow bar at the right edge, always shown, with one button per panel of the right pane, from the top: Commands, Errors (with the number of errors), Comments and Variables (**{x}**). A click opens the panel, a second click closes it. |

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
- [Files and folders](files.md): save, create, upload, rename, move,
  download and delete.
- [Keyboard shortcuts](keys.md): all of them, on one page.
