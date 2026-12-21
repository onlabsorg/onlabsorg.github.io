# stilo edit

```text
stilo edit [path]
```

Opens Stilo in a window of its own, like any other program: no browser, no
address, no port to choose.

```sh
stilo edit beam
```

The path can be:

- a package or any folder of documents, as for [`stilo serve`](serve.md);
- a [packed package](../editor/packages.md#packed-packages) (`.texlz`), to
  [edit it as one file](serve.md#edit-a-packed-package);
- a document: Stilo opens its package, and the document in it.

Without a path, the window asks what to open. The window is the
[web editor](../editor/index.md), with four more commands in its **File**
menu: **Open folder…**, **Open file (.texlz)…**, **Open in browser** (the
same folder, in your browser) and **Quit**. Opening something else, or
closing the window, with unsaved changes asks first. Your settings, as the
theme, are kept between runs.

## Install

The window needs an extra part of Stilo. Without it, `stilo edit` says how
to get it:

```text
stilo: stilo edit needs the app part of Stilo: pip install 'stilo-cli[app]' (No module named 'webview')
```

With uv, run `uv tool install "stilo-cli[app]"`. On Linux the window uses
Qt, which this installs too.
