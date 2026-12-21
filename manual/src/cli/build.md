# stilo build

```text
stilo build [path] [--format FORMAT] [-o OUTPUT] [--strict] [--with-references]
```

Turns a document, a folder or a package into something to hand out: web
pages, PDF files or a packed package.

```sh
stilo build beam-check.texl --format html
```

```text
Stilo: built /home/ada/beam/beam-check.html
```

`beam-check.html` is one web page that opens in any browser, with no
Stilo: the document as the editor shows it, with its tables, equations,
charts and links, but without line numbers, hidden lines or comments.

## Formats

| Format    | Given a document         | Given a folder                      |
|-----------|--------------------------|-------------------------------------|
| `html`    | One web page, `<document>.html`, next to the document | A web site, `<folder>-html/`: a page for each document, links between documents kept, other files (images, drawings) copied |
| `pdf`     | One PDF, `<document>.pdf`, on A4 with numbered pages | A PDF for each document, in `<folder>-pdf/` |
| `texlz`   | —                        | A [packed package](../editor/packages.md#packed-packages), as [`stilo pack`](pack.md) makes |

`--format` (or `-f`) chooses the format. Without it, `stilo build` packs
the package into a `.texlz` file. Without a path, it builds the package you
are in, from any of its folders.

```sh
cd beam
stilo build -f html
```

```text
Stilo: built 3 pages into /home/ada/beam-html
```

Open `beam-html/index.html` in a browser, or put the folder on any web
server. [`stilo publish`](release.md#publish-a-web-site) does both steps
in one.

PDF files need an extra part of Stilo. Without it, `stilo build` says how
to get it:

```text
stilo: stilo build --format pdf needs WeasyPrint: pip install 'stilo-cli[pdf]' (No module named 'weasyprint')
```

With uv, run `uv tool install "stilo-cli[pdf]"`.

## Arguments and options

| Argument            | Meaning                                              |
|---------------------|------------------------------------------------------|
| `path`              | The document, folder or package to build. Default: the package you are in. |
| `-f`, `--format FORMAT` | `html`, `pdf` or `texlz`. Default: `texlz`.      |
| `-o`, `--output OUTPUT` | Where to write. Default: next to the path, named after it. |
| `--strict`          | `html` and `pdf` only: fails, with exit status 1, if a document returns an undefined value. |
| `--with-references` | `texlz` only: puts the package's references in too.  |

An option that the format does not have is an error, and nothing is built:

```text
stilo: --strict is not an option of the format texlz (only of html, pdf)
```

## Errors

As with [`stilo render`](render.md#errors), a formula that cannot be
computed shows as `[[Undefined]]`, marked as in the editor, and the rest
builds. Standard error says how many there are; `--strict` makes them fail
the build. A document that cannot be read is reported, and the others are
built.
