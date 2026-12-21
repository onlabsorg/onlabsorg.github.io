# stilo pack

```text
stilo pack [path] [-o FILE] [--with-references]
```

Packs a [package](../editor/packages.md) folder into one file, a
[packed package](../editor/packages.md#packed-packages) named `*.texlz`, to
share as one file. It is the same as
[`stilo build --format texlz`](build.md), and as `stilo build` alone.

```sh
stilo pack steel
```

```text
Stilo: packed 3 files into /home/ada/steel.texlz
sha256 646ce439928d7257fd241f1ddb2142f4ff95ca2c5f7f999e04cdac18908cc87f
```

The second line is the file's *fingerprint* (SHA-256): the same files always
give the same packed file and the same fingerprint, and any change inside
gives another one. Compare fingerprints to know whether two people have the
same package.

To use the packed package in another package, add it to that package's
references with [`stilo refs add`](refs.md), and import it by its name:

```texl
<% texl.import "steel" ~> (lib -> bind "steel" lib.data) %>
```

## Arguments and options

| Argument          | Default            | Meaning                                         |
|-------------------|--------------------|-------------------------------------------------|
| `path`            | the package you are in | The package to pack. It must have a `stilo.toml`. Without it, `stilo pack` packs the package around the current folder, from any of its folders. |
| `-o`, `--output FILE` | the package folder's name with `.texlz`, next to the folder | The file to write. An existing file is replaced. |
| `--with-references` |                  | Put the package's references in too. |

## What goes in

Every file of the folder goes in, documents and other files, in their
folders. Left out are:

- the references that `stilo.toml` lists, installed in `references/`.
  Whoever uses the package installs them with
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

If those rules would leave out `stilo.toml`, `stilo pack` refuses, since
the packed file could not be opened. A folder without `stilo.toml` is not
packed, and `stilo pack` exits with status 1.
