# stilo refs

```text
stilo refs [--package DIR] [--forge URL] [list | add | remove | install]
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
stilo  onlabs/stilo@0.13.0  references/stilo@0.13.0.texlz
steel  kci/steel@revA  references/steel@revA.texlz
bars  kci/bars@rev1  references/bars@rev1.texlz  (not installed: stilo refs install)
```

Each line gives the name that documents import the reference by, where it
comes from, and its installed file.

## Commands

| Command                          | What it does                                  |
|----------------------------------|-----------------------------------------------|
| `stilo refs`, `stilo refs list`  | Lists the references, and says which are not installed. |
| `stilo refs add <reference>`     | Adds a reference and installs it, with the references it uses itself. Adding one that is listed already, with another tag, changes to that tag. `--as NAME` imports it under another name. |
| `stilo refs remove <name>`       | Removes a reference from the list, and deletes its files that nothing else uses. |
| `stilo refs install`             | Installs the listed references that are missing, as after a copy of the package without them. |

## Where a reference comes from

A reference is a [packed package](../editor/packages.md#packed-packages)
released by its author under a **tag**, as `revA`, which never changes.
You add it in one of two ways:

- From a **packages forge**, a server that keeps released packages, by
  `<owner>/<name>@<tag>`:

    ```sh
    stilo refs add kci/steel@revA --forge https://forge.example.com
    ```

    Instead of `--forge` every time, set the environment variable
    `STILO_FORGE` to the forge's address. For a private package, keep your
    credentials first with [`stilo login`](release.md#log-in).

- By the web address of the release, a file named `<name>@<tag>.texlz`:

    ```sh
    stilo refs add https://example.com/releases/steel@revA.texlz
    ```

    ```text
    Stilo: installed references/steel@revA.texlz (https://example.com/releases/steel@revA.texlz)
    Stilo: added steel (https://example.com/releases/steel@revA.texlz): import it as steel/…
    ```

The Stilo library of your own Stilo, `onlabs/stilo@0.13.0`, needs neither:
it comes with Stilo.

Then import the reference by its name, in any document of the package:

```texl
<% texl.import "steel" ~> (lib -> bind "steel" lib.data) %>
```

## Options

| Option            | Default            | Meaning                                         |
|-------------------|--------------------|-------------------------------------------------|
| `--package DIR`   | the current folder | A folder in the package.                        |
| `--forge URL`     | `$STILO_FORGE`     | The packages forge to fetch from.               |
