# The stilo command

`stilo` is Stilo's command line. Its subcommands:

| Command                       | What it does                                   |
|-------------------------------|------------------------------------------------|
| [`stilo serve`](serve.md)     | Serves a folder of documents with the web editor, in your browser |
| [`stilo edit`](edit.md)       | Opens Stilo in a window of its own             |
| [`stilo render`](render.md)   | Renders a document to the terminal or a file   |
| [`stilo tutor`](tutor.md)     | Opens the tutorial, which teaches Stilo by doing |
| [`stilo init`](init.md)       | Makes a folder a package, with the Stilo library |
| [`stilo refs`](refs.md)       | Lists, adds, removes and installs the references of a package |
| [`stilo build`](build.md)     | Builds web pages, PDF files or a packed package |
| [`stilo pack`](pack.md)       | Packs a package into one file: `stilo build --format texlz` |
| [`stilo changes`](changes.md) | Keeps versions with git: commit, sync, history |
| [`stilo clone`](changes.md#get-a-package), [`stilo remote`](changes.md#get-a-package) | Gets a package from a git host; sets where it syncs |
| [`stilo release`](release.md#release-a-package) | Sends a package to a packages forge, as a release |
| [`stilo publish`](release.md#publish-a-web-site) | Puts the web site of a folder online |
| [`stilo login`](release.md#log-in) | Keeps your credentials for a packages forge |

```sh
stilo serve ~/reports
stilo render ~/reports/beam-check.texl -o beam-check.md
```

Every command takes `-h` (or `--help`) and prints its options:

```sh
stilo serve --help
```

[Getting started](../getting-started.md) installs the command.
`python -m stilo` works too, in an environment where Stilo is installed.

## Exit status

`stilo` exits with status 0 when the command succeeds, 1 when it fails
(for example, a file that cannot be read, or an undefined value with
[`stilo render --strict`](render.md#errors)), and 2 when the command line is
wrong (an unknown command or option). Errors are printed to standard error,
starting with `stilo:`.

```sh
stilo render missing.texl
```

```text
stilo: missing.texl: could not be loaded: FileNotFoundError: [Errno 2] No such file or directory: '/home/ada/missing.texl'
```
