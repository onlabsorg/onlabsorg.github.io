# stilo init

`stilo init` makes a folder a [package](../editor/packages.md): a folder of
documents that belong together, with the references they use.

```sh
stilo init beam
```

```text
Stilo: /home/ada/beam is a package: stilo.toml, index.texl, references/
```

It creates the folder if it does not exist, and then:

- writes `stilo.toml`, which marks the folder as a package and lists its
  references;
- writes `index.texl`, the package's main document, with the package's
  name as its title;
- puts the Stilo library into `references/`, as `stilo@0.13.0.texlz` (the
  version of your Stilo), for the
  [data tables](../editor/cell-types.md#data-table-cells) and
  [charts](../editor/cell-types.md#chart-cells) of the package's documents.

Without a folder, it makes the current folder a package:

```sh
cd beam
stilo init
```

## Options

| Option        | What it does                                          |
|---------------|-------------------------------------------------------|
| `folder`      | The folder of the package, created if missing. Default: the current folder. |
| `--name NAME` | The name of the package, written in `stilo.toml` and as the title of `index.texl`. Default: the folder's name. |

## `stilo.toml`

`stilo.toml` holds the package's settings. It is a short text file, which
opens in the editor's text editor:

```toml
# The configuration of a Stilo package. This file marks the package's home
# folder, `~` in an import.

[package]
name = "beam"
stilo_version = "0.13.0"

# The packages this one uses, installed in references/ by `stilo refs`. A
# document imports one by its name, as in "stilo/index.texl".
[references]
stilo = "onlabs/stilo@0.13.0"
```

`stilo_version` is the version of Stilo that made the package.
`[references]` lists the packages it uses, each under the name that
documents import it by: here, the Stilo library, as `stilo`.
[`stilo refs`](refs.md) adds and removes them, and keeps the comments you
write in the file.

`stilo.toml` is not a document. Notes about the package go in its
`index.texl`.

## Running it again

`stilo init` does not overwrite anything. In a folder that is already a
package, it leaves `stilo.toml` and `index.texl` alone, and only adds the
Stilo library if it is missing:

```text
Stilo: /home/ada/beam is already a package, with the Stilo library: nothing to do
```

This is also how you move a package made with an older Stilo to the
current one: see
[Packages made with older versions](../editor/packages.md#packages-made-with-older-versions).
