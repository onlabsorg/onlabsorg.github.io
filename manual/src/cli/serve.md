# stilo serve

```text
stilo serve [folder] [--host HOST] [--port PORT] [--web WEB]
```

Serves a folder of Texl documents, and the web editor that edits them, over
HTTP. To open Stilo in a window of its own instead, without a browser, use
[`stilo edit`](edit.md).

```sh
stilo serve ~/reports
```

```text
Stilo: serving /home/ada/reports at http://127.0.0.1:8010/ (press Ctrl+C here to stop)
```

Open the address in your browser to see the folder in the editor. Press
Ctrl+C in the terminal to stop the server; it says *Stilo: stopped.
Goodbye!*

## Arguments and options

| Argument      | Default          | Meaning                                         |
|---------------|------------------|-------------------------------------------------|
| `folder`      | the current folder | The folder of the documents, or a [packed package](#edit-a-packed-package) to edit. A folder is the root of the server: everything under it can be read, its documents and text files can be written, and its files and folders can be created, uploaded, moved and deleted. |
| `--host HOST` | `127.0.0.1`      | The address to listen on. The default accepts connections from your own computer only. |
| `--port PORT` | `8010`           | The port to listen on. Choose another one if a program already uses it. |
| `--web WEB`   | the one installed with Stilo | The built web editor. Change it only to serve another build of it. |

## Addresses

Every document has one address: its path in the folder. With the server
above, `~/reports/projects/beam.texl` is at:

```text
http://127.0.0.1:8010/projects/beam.texl
```

- In a browser, the address of a document opens it in the editor.
- For a Texl import, the same address gives the file itself. This is how
  one document imports another: `texl.import("../library/steel.texl")`
  in `projects/beam.texl` reads `library/steel.texl` from the server.

The editor's navigation pane shows the whole folder. Add `?root=` to an
address to show only a part of it:

```text
http://127.0.0.1:8010/projects/beam.texl?root=projects
```

## What is served

- Every file is listed in the navigation pane. `.texl` files are
  documents, which the editor opens and saves; text files (Markdown, CSV,
  JSON and the like) open in its [text editor](../editor/files.md#text-files)
  and are saved too. Other files (images, PDFs,
  spreadsheets) can be uploaded, renamed, moved and deleted, and read by an
  import, a link or an image in a document.
- A [packed package](../editor/packages.md#packed-packages) (`.texlz`) is
  shown as a folder that cannot be changed: its documents open read-only,
  and imports reach into it. The file itself can be uploaded, renamed,
  moved, deleted and downloaded.
- Files and folders that Stilo has no permission to change on your computer
  are read-only too: the navigation pane shows them with a lock.
- For an import, the address of a folder or a packed package leads to its
  `index.texl`. Add `?download` to the address of a file to download it.
- Every other file has its own address, and comes as itself, with its real
  type. A file of an unknown type downloads. HTML, XML and SVG files opened by
  their address cannot run scripts, so a file in the folder cannot change your
  documents.
- Hidden files and folders (names starting with `.`) are never served. This
  includes `.trash`, where deleted files go.
- Names starting with `_` are reserved at the top of the folder (the server
  uses `/_api` and `/_app`): files and folders with such names there are
  not served.
- Symbolic links that lead out of the folder are not followed.

- In a folder kept in git (it is the top of a git repository, with a
  `.git` folder), the editor also shows the
  [History and Conflicts panels](../editor/versions.md).

Programmers who want to talk to the server from their own programs find
its protocol in the [Stilo repository](https://github.com/onlabsorg/stilo).

## Edit a packed package

Given a [packed package](../editor/packages.md#packed-packages), a `.texlz`
file, `stilo serve` opens it to be edited, as Word opens a `.docx`:

```sh
stilo serve steel.texlz
```

```text
Stilo: editing /home/ada/steel.texlz at http://127.0.0.1:8010/ (press Ctrl+C here to stop)
```

Every save writes the file again. The references that it lists but does
not hold are found next to it (in a `references/` folder at or above it),
in Stilo itself (the Stilo library), at their web address, or on a
[packages forge](release.md#choose-the-forge): the web forge that the file
names, else the one in `STILO_FORGE`. They stay out of the file;
`stilo serve` names those it cannot find.

A packed package installed as a reference, in a package's `references/`
folder, opens read-only: a reference is changed by its author, and
released again. So does a file that cannot be written. If another program
changes the file meanwhile, the next save is refused.

An edited packed package is a new file: its
[fingerprint](build.md) changes, and it no longer matches its release.

## Serving to other computers

The server has no accounts and no passwords: anybody who can reach it can
read, change, move and delete every document in the folder. `--host 0.0.0.0` makes it
reachable from your network; do that only on a network you trust, or put
the server behind your own access control (a VPN, or a proxy that asks for
a password).

```sh
stilo serve ~/reports --host 0.0.0.0 --port 8080
```
