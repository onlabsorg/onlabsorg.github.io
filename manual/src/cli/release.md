# stilo release and publish

```text
stilo release <owner>/<name>@<tag> [--package DIR] [--forge URL] [--no-tag]
stilo publish [folder] (--site OWNER/NAME | --branch BRANCH) [--forge URL] [--strict]
stilo login [forge] [--user NAME] [--forget]
```

These commands hand your work to others: a **release** of a package, for
other packages to use as a reference, and a **web site** of its documents,
for people to read.

Releases and sites on a forge need a **packages forge**: a server that
keeps released packages and their sites. Give its address with `--forge`,
or once in the environment variable `STILO_FORGE`. OnLabs.org's own forge
is coming soon. Publishing a site on a branch of a git repository works
without a forge.

## Log in

```sh
stilo login https://forge.example.com
```

Asks for your user name and a token (a password made for programs), checks
them with the forge, and has git keep them, as it keeps those of a git
host. [`stilo refs`](refs.md), `stilo release` and `stilo publish` then use
them. `--forget` forgets them.

Stilo never writes your credentials itself: git's credential helper keeps
them. If git has none set, `stilo login` refuses and says how to set one.

## Release a package

```sh
cd steel
stilo release kci/steel@revA
```

Packs the package, without its references (as [`stilo pack`](pack.md)),
and sends it to the forge as the release `revA` of `kci/steel`. A release
never changes: sending the same tag again is refused. For a new revision,
use a new tag, as `revB`.

Others then add it to their packages with
`stilo refs add kci/steel@revA`.

If the package is kept in git ([`stilo changes`](changes.md)), it must have
no uncommitted changes. The commit is tagged `steel@revA`, and the tag sent
to the remote, so you can always find what went into the release.
`--no-tag` leaves git out.

## Publish a web site

`stilo publish` builds the web site of a folder, as
[`stilo build --format html`](build.md) does, and puts it online:

- `--site OWNER/NAME` publishes it on the forge, as the site `NAME` of
  `OWNER`:

    ```sh
    stilo publish beam --site ada/beam
    ```

- `--branch BRANCH` sends it, as one commit, to a branch of the folder's
  git remote, for example for GitHub Pages:

    ```sh
    stilo publish --branch gh-pages
    ```

    ```text
    Stilo: published 3 pages to the branch gh-pages (c288f6e7)
    ```

    Your files and your current branch are not touched.

A document that cannot be read stops the publishing; with `--strict`, so
does a document that returns an undefined value. Nothing is published
then.
