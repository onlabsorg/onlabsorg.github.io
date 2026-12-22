# stilo release, forge and login

```text
stilo release <owner>/<name>@<tag> [--package DIR] [--forge FORGE] [--no-tag]
stilo forge [--package DIR] [show | set ADDRESS]
stilo login [forge] [--user NAME] [--forget]
```

A **release** is a package as it was on one day, under a name that says which
one, as a drawing has a revision. It never changes, so others can use it as a
[reference](../editor/packages.md#references) and know what they have.

Releases are kept on a **packages forge**, which is one of two things:

- a **folder**, on your computer or shared with your colleagues. It needs no
  server, no account and no network;
- a **web server** made for it, which also knows who may release and read
  what. OnLabs.org's own is coming soon.

## Choose the forge

`stilo forge set` writes the forge of a package in its `stilo.toml`. Do it
once; `stilo release` and [`stilo refs`](refs.md) then use it. For a folder,
make the folder first, outside the package:

```sh
mkdir releases
cd steel
stilo forge set ../releases
```

```text
Stilo: the forge of /home/ada/steel is ../releases (in stilo.toml)
Stilo: note: a folder on this computer: it works only for who has it at the same place
Stilo: note: it is written in stilo.toml, which goes into every release: who gets one can read it
```

A web forge is set by its address:

```sh
stilo forge set https://forge.example.com
```

`stilo forge` shows the forge in use, and where it is set:

```text
/home/ada/releases (from stilo.toml)
```

The option `--forge` uses another forge for one command. Where neither says
which forge to use, Stilo takes the one in the environment variable
`STILO_FORGE`. There is no default: with none of the three, the command stops
and says how to set one.

## Release a package

```sh
stilo release kci/steel@revA
```

```text
Stilo: released kci/steel@revA (1167 bytes)
sha256 2827454b68a9a049860e4c73adab98e5c9bf494bf7dd6dac1aababd79098eede
at /home/ada/releases/packages/kci/steel/releases/revA
```

`kci` is the **owner**, you or your company; `steel` is the **name** of the
package; `revA` is the **tag**, which says which release it is. Stilo packs
the package, without its references (as [`stilo build`](build.md)), and sends
it to the forge.

A release never changes: sending the same tag again is refused. For a new
revision, use a new tag, as `revB`.

```text
stilo: kci/steel@revA: this release exists already: a release never changes, give a new tag
```

Others then add it to their packages with
[`stilo refs add kci/steel@revA`](refs.md).

If the package is kept in git ([`stilo changes`](changes.md)), it must have
no uncommitted changes. The commit is tagged `steel@revA`, and the tag sent
to the remote, so you can always find what went into the release.
`--no-tag` leaves git out.

## Share a folder of releases

A colleague who can open the folder uses your releases as you do: they set it
as the forge of their package. Keep in mind:

- Stilo never writes over a release, but a folder cannot stop other programs
  or people from changing a file in it, and Stilo does not notice.
- In a folder that a program copies between computers (Google Drive,
  OneDrive, Dropbox), two people can release the same tag before their copies
  meet. Agree on who gives the tags.
- The folder must be there: Stilo does not create it, so a drive that is not
  connected is an error.

A web server that offers the folder's files makes it a forge that others can
read from, by its web address.

## Log in

A web forge may ask who you are. Log in once:

```sh
stilo login https://forge.example.com
```

`stilo login` asks for your user name and a token (a password made for
programs), checks them with the forge, and has git keep them, as it keeps
those of a git host. `stilo refs` and `stilo release` then use them, for that
forge only. `--forget` forgets them. Without an address, it logs in to the
forge of the package you are in.

Stilo never writes your credentials itself: git's credential helper keeps
them. If git has none set, `stilo login` refuses and says how to set one.

A folder needs no login.
