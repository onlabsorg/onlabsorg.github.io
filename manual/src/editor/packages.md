# Packages and references

A **package** is a folder of documents that belong together, such as the
calculations for one structure, with the documents of others that they use.
Everything a package needs is inside its folder, so the folder works as a
whole wherever you copy it: to a colleague, to a server, into git.

```text
beam/
├─ stilo.toml                 makes this folder a package; lists its references
├─ index.texl                 the package's main document
├─ references/
│  ├─ onlabs/
│  │  └─ stilo@0.14.0.texlz   the Stilo library
│  └─ kci/
│     └─ steel@revA.texlz     a colleague's steel data, revision A
└─ checks/
   └─ beam-check.texl
```

## Make a package

Run [`stilo init`](../cli/init.md) in the folder:

```sh
cd beam
stilo init
```

It writes `stilo.toml`, which marks the folder as a package, and
`index.texl`, its main document, and puts the Stilo library into
`references/`. The [sample documents](../getting-started.md) already have a
package: `examples/packages/beam`.

`stilo.toml` holds the package's settings: its name, the list of its
references and, if you set one, its
[packages forge](#releases-and-the-packages-forge). It opens in the
editor's [text editor](files.md#text-files).
Notes about the package go in `index.texl`.

## References

The packages that your package uses are its **references**: a library of
steel sections, a colleague's loads, the Stilo library. `stilo.toml` lists
them, each by its **owner** (a person or a company) and its **name**, with
the **tag** of the release in use:

```toml
[references]
"onlabs/stilo" = "0.14.0"
"kci/steel" = "revA"
```

A document imports a reference by its owner and name, from any folder of the
package:

```texl
<% texl.import "kci/steel" ~> (lib -> bind "steel" lib.data) %>
```

This is how the basis of design of the sample beam takes its steel data.
The owner and name alone give the reference's main document, `index.texl`. A
path after them gives another of its documents, as `onlabs/stilo/index.texl`
or `kci/steel/sections.texl`. Two packages with the same name, from two
owners, are never confused.

Each reference is a [packed package](#packed-packages), released by its
author under a tag, as `revA`, that never changes. It is installed in
`references/` as `<owner>/<name>@<tag>.texlz`. A new revision comes with a
new tag, as `revB`: add it, and it takes the place of `revA`. The documents
follow, with no change to their imports, which do not name the tag.

[`stilo refs`](../cli/refs.md) manages the list and the folder:

| Command                          | What it does                            |
|----------------------------------|-----------------------------------------|
| `stilo refs`                     | Lists the references                    |
| `stilo refs add kci/steel@revA`  | Adds that release from the package's forge, or changes to it, and installs it |
| `stilo refs add kci/steel`       | The same, with the latest release       |
| `stilo refs add https://…/steel@revA.texlz` | Adds a reference by the web address of its release |
| `stilo refs remove kci/steel`    | Removes a reference                     |
| `stilo refs install`             | Installs the listed references that are missing |

| Reference                 | What it gives                                       |
|---------------------------|-----------------------------------------------------|
| `onlabs/stilo`            | The functions that Stilo's lines use: the [data table](cell-types.md#data-table-cells) and the [chart](cell-types.md#chart-cells). `stilo init` lists and installs it. |

A reference is found in the package's own `references/`, then in that of the
package around it, if any. A file or folder at the same address next to the
document, as `kci/steel/`, wins over the reference.

### Releases and the packages forge

The author of a package makes its **releases**, with
[`stilo release`](../cli/release.md), and keeps them on a **packages forge**:
a plain folder, on a computer or shared, or a web server. A package names the
forge it uses once, and both its own releases and its references then go
through it:

```sh
stilo forge set ../releases
stilo refs add kci/steel@revA
```

With a folder, two people can use each other's packages with no server and no
account. [Choose the forge](../cli/release.md#choose-the-forge) says more.

### References copied by hand

You can also copy a package folder or a packed package into `references/`
yourself, without listing it. Import it then by its path, from the
package folder, `~`:

```texl
<% texl.import "~/references/steel/" ~> (lib -> bind "steel" lib.data) %>
```

## `~`, the package folder

In an import, `~` stands for the package folder: the nearest folder, at or
above the document, that has a `stilo.toml`. So
`~/references/steel/` above reads the same reference from any document of
the package, however deep in its folders.

A document can move to another folder of the package without a change to its
imports.

Outside a package, `~` means something else: the folder that
[`stilo serve`](../cli/serve.md) serves, in the editor, and your home folder,
for [`stilo render`](../cli/render.md). Make the folder a package, and both
mean the same folder.

A reference has its own `stilo.toml`, so inside it `~` is its own folder,
not yours.

## Packed packages

A **packed package** is a whole package in one file, named `*.texlz`, to share
as you share a Word file. [`stilo build`](../cli/build.md) makes one from a
package folder:

```sh
stilo build steel
```

In a folder, Stilo shows a packed package as a folder that cannot be
changed. In the navigation pane it has its own icon and a lock; unfold it
to see its documents, which open read-only, and use them as any other.
Imports reach into it, also into packed packages inside it.

The file itself is like any other file: you can upload, rename, move, delete
and download it. To change it, open the file itself:
[`stilo serve steel.texlz`](../cli/serve.md#edit-a-packed-package) or
[`stilo edit steel.texlz`](../cli/edit.md) edit it as Word edits a `.docx`,
and every save writes the file again. An installed reference, in
`references/`, stays read-only: its author changes the package, and
releases it again under a new tag.

The same files always give the same packed file, byte for byte, and
`stilo build` prints its *fingerprint* (SHA-256), a code that changes when
anything inside changes. Two people with the same fingerprint have the same
package.

Behind the scenes, a `.texlz` file is a ZIP archive with `stilo.toml` at
its top.

## Update the Stilo library

A package keeps the version of the Stilo library that `stilo init` put in
it, also when you update Stilo: its documents keep working as they were. To
give a package the library of your current Stilo, add it again, without a
tag:

```sh
cd beam
stilo refs add onlabs/stilo
```

```text
Stilo: installed references/onlabs/stilo@0.14.0.texlz
Stilo: changed onlabs/stilo from 0.13.0 to 0.14.0
Stilo: deleted references/onlabs/stilo@0.13.0.texlz
```

### Packages made with older versions

**Stilo 0.13** listed each reference under a name of its own, as
`steel = "kci/steel@revA"`, and documents imported it by that name, `steel`.
Such lists and imports still work, and you need not change them. Only the
installed files have moved: run `stilo refs install` once in the package.
Until then its imports fail.

```text
Stilo: installed references/onlabs/stilo@0.13.0.texlz
Stilo: deleted references/stilo@0.13.0.texlz
```

**Up to Stilo 0.12**, a package was marked by a document, `package.texl`, and
the Stilo library was `references/stilo.texlz`. Stilo no longer reads them.
Move a package over once:

1. Run `stilo init` in the package. It writes `stilo.toml` and
   `index.texl`, and installs the Stilo library.
2. In every document, replace `~/references/stilo.texlz/` with
   `onlabs/stilo/` in the imports. (The editor hides the import line: use
   **Show or hide the hidden cells**, or edit the file in a text editor.)
3. Delete `references/stilo.texlz`. Delete `package.texl` too, unless
   documents import values from it: it is now an ordinary document.
4. Add the packages that you copied into `references/` with
   `stilo refs add`, or keep importing them by their path.

Packed packages made before Stilo 0.13 hold a `package.texl` and no longer
open: pack them again. A copy of the tutorial made by an older Stilo needs
`stilo tutor --reset`, which keeps your old copy aside.

**Up to Stilo 0.5**, a package was called a *project*, marked by
`project.texl`, and its references were in `lib/`: rename `lib/` to
`references/`, replace `~/lib/` with `~/references/` in the imports, and
follow the steps above.

## Good to know

- The editor hides folders named `~`, and does not let you create one: in an
  address, `~` always stands for the package folder.
- Only Stilo, in the editor and in `stilo render`, knows this meaning of `~`,
  references by name and packed packages. Other Texl programs read `~` as
  an ordinary folder name.
