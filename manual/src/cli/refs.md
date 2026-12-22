# stilo refs

```text
stilo refs [--package DIR] [--forge FORGE] [list | add | remove | install]
```

Lists, adds, removes and installs the
[references](../editor/packages.md#references) of a package: the other
packages its documents use. They are listed in the package's `stilo.toml`
and installed in its `references/` folder.

```sh
cd beam
stilo refs
```

```text
onlabs/stilo  onlabs/stilo@0.14.0  references/onlabs/stilo@0.14.0.texlz
kci/steel  kci/steel@revB  references/kci/steel@revB.texlz  (not installed: stilo refs install)
```

Each line gives the owner and name that documents import the reference by,
its release, and its installed file.

## Commands

| Command                          | What it does                                  |
|----------------------------------|-----------------------------------------------|
| `stilo refs`, `stilo refs list`  | Lists the references, and says which are not installed. |
| `stilo refs add <owner>/<name>@<tag>` | Adds a release and installs it, with the references it uses itself. It takes the place of another release of the same package. |
| `stilo refs add <owner>/<name>`  | The same, with the latest release.            |
| `stilo refs add <address>`       | The same, with a release given by its web address. |
| `stilo refs remove <owner>/<name>` | Removes a reference from the list, and deletes its files that nothing else uses. |
| `stilo refs install`             | Installs the listed references that are missing, as after a copy of the package without them. |

If something cannot be fetched, nothing changes.

## Where a reference comes from

A reference is a [release](release.md) of a package, which never changes. It
comes from the **packages forge** of your package, a folder or a web server
that keeps releases. Set it once with
[`stilo forge set`](release.md#choose-the-forge):

```sh
stilo forge set ../releases
stilo refs add kci/steel@revA
```

```text
Stilo: installed references/kci/steel@revA.texlz
Stilo: added kci/steel@revA: import it as kci/steel/…
```

Then import it by its owner and name, in any document of the package:

```texl
<% texl.import "kci/steel" ~> (lib -> bind "steel" lib.data) %>
```

`--forge` fetches from another forge, this time only: Stilo does not
remember it, and a later `stilo refs install` looks on the package's own
forge. If a forge asks who you are, use [`stilo login`](release.md#log-in)
first.

A release can also come from any web server, by the address of its file,
named `<name>@<tag>.texlz`. Its owner is then the server's name:

```sh
stilo refs add https://example.com/releases/steel@revA.texlz
```

```text
Stilo: installed references/example.com/steel@revA.texlz
Stilo: added https://example.com/releases/steel@revA.texlz: import it as example.com/steel/…
```

The Stilo library, `onlabs/stilo`, needs neither: it comes with Stilo.

## Move to a newer release

Without a tag, `stilo refs add` takes the latest release:

```sh
stilo refs add kci/steel
```

```text
Stilo: installed references/kci/steel@revB.texlz
Stilo: changed kci/steel from revA to revB
Stilo: deleted references/kci/steel@revA.texlz
```

The documents follow, with no change to their imports, which do not name the
tag. `stilo.toml` lists the exact tag, `revB`, so a release that comes later
changes nothing until you add it. To go back, add the old tag again.

## Options

| Option            | Default            | Meaning                                         |
|-------------------|--------------------|-------------------------------------------------|
| `--package DIR`   | the current folder | A folder in the package.                        |
| `--forge FORGE`   | the package's forge, else `$STILO_FORGE` | The packages forge to fetch from, a web address or a folder. |

Write the options before the command: `stilo refs --forge ../releases add
kci/steel`.
