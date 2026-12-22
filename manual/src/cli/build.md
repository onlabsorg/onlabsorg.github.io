# stilo build

```text
stilo build [path] [-o FILE] [--with-references]
```

Packs a [package](../editor/packages.md) folder into one file, a
[packed package](../editor/packages.md#packed-packages) named `*.texlz`, to
share as one file.

```sh
stilo build steel
```

```text
Stilo: packed 3 files into /home/ada/steel.texlz
sha256 f4ba7858eaf85c4bcc5c922dbfddee5dbaab312200c0530e54dd8f1cb7c5376c
```

The second line is the file's *fingerprint* (SHA-256): the same files always
give the same packed file and the same fingerprint, and any change inside
gives another one. Compare fingerprints to know whether two people have the
same package.

To give a package to others for use in their own packages, make a release of
it, with [`stilo release`](release.md): it packs the package too.

## Arguments and options

| Argument          | Default            | Meaning                                         |
|-------------------|--------------------|-------------------------------------------------|
| `path`            | the package you are in | The package to pack. It must have a `stilo.toml`. Without it, `stilo build` packs the package around the current folder, from any of its folders. |
| `-o`, `--output FILE` | the package folder's name with `.texlz`, next to the folder | The file to write. An existing file is replaced. |
| `--with-references` |                  | Put the package's references in too. |

## What goes in

Every file of the folder goes in, documents and other files, in their
folders. Left out are:

- the installed references, in `references/`, and the references that they
  use themselves. Whoever uses the package installs them with
  [`stilo refs install`](refs.md). Add `--with-references` to put them in,
  so that the file works on its own;
- hidden files and folders (their names start with a dot, as `.git` and
  the `.trash` of deleted files), and links;
- the files that git is told to ignore (in `.gitignore` files).

Only the git rules that apply to the package itself count. If the package
folder is in a folder that git ignores as a whole (a `build/` folder, say),
it is still packed in full, minus what the `.gitignore` files inside the
package leave out. Outside a git repository, a `.gitignore` in the package
counts too.

If those rules would leave out `stilo.toml`, `stilo build` refuses, since
the packed file could not be opened. A folder without `stilo.toml` is not
packed, and `stilo build` exits with status 1.

## Web pages and PDF files

Stilo 0.13 could also build web pages and PDF files, with `--format`, and put
a web site online, with `stilo publish`. Both are gone, for now, since
Stilo 0.14. So is `stilo pack`, which did the same as `stilo build`. The old
commands say so:

```text
stilo: --format is gone: stilo build makes a .texlz, with no option; Stilo builds no html for now
```
