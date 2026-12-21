# stilo changes

```text
stilo changes [--dir DIR] [list | commit | diff | sync | log | resolve | restore]
stilo clone URL [FOLDER]
stilo remote [--dir DIR] [show | set URL]
```

Keeps the versions of a folder of documents, and shares them with your
colleagues. Each time you **commit**, the folder's changes are recorded as
a version, with a message. **Sync** sends your versions to a shared copy on
a server, the **remote**, and brings back those of your colleagues.

The versions are kept with [git](https://git-scm.com/), which must be
installed. `stilo changes` covers what a document writer needs of it; the
folder is an ordinary git repository, which any git tool can also use. The
same commands are in the editor, in the
[History panel](../editor/versions.md).

## Get a package

`stilo clone` gets a copy of a package kept in a git repository, on any
git host:

```sh
stilo clone https://github.com/ada/beam.git
```

```text
Stilo: cloned https://github.com/ada/beam.git into /home/ada/beam
```

The copy syncs with the address it came from. To keep a folder of your own
in git, run `git init` in it once, and set its remote with
`stilo remote set`:

```sh
cd beam
git init
stilo remote set https://github.com/ada/beam.git
```

An address can hold a user name and a password or token,
`https://ada:token@host/...`; Stilo never shows them in its messages.

## Commit and sync

`stilo changes` lists the files changed since the last commit:

```sh
stilo changes
```

```text
modified  check.texl
```

`stilo changes commit` records them, with a message that says what
changed:

```sh
stilo changes commit -m "Lighter section"
```

```text
Stilo: committed 49a245e2fa: Lighter section
```

`stilo changes sync` takes the remote's commits and sends yours. With
`-m`, it commits the changes first:

```sh
stilo changes sync -m "Lighter section"
```

```text
Stilo: in sync with the remote
```

## Conflicts

When you and a colleague changed the same lines of a file, the sync stops
at a **conflict**, sends nothing, and lists the files:

```text
stilo: The same lines changed here and on the remote: check.texl. Resolve the conflicts, then finish the sync.
  conflict  check.texl
```

For each file, keep your version or the remote's (`theirs`), or edit the
file and correct it by hand:

```sh
stilo changes resolve check.texl --keep mine
stilo changes sync --continue
```

```text
Stilo: check.texl: kept this copy's version; no conflicts left: stilo changes sync --continue
Stilo: sync finished: the merge is on the remote
```

`stilo changes sync --abort` goes back to before the sync instead. In the
editor, the [Conflicts panel](../editor/versions.md#conflicts) does the
same, and also keeps both versions.

## History

`stilo changes log` lists the commits, newest first, by whom and when;
those not yet sent to the remote are marked:

```text
49a245e2fa  2026-12-21  Ada  Lighter section  (not synced)
d88fa540e7  2026-12-21  Ada  First version
```

`stilo changes diff` shows what changed since the last commit, line by
line. `stilo changes restore` brings a file back as it was at the last
commit, or at an older one:

```sh
stilo changes restore check.texl --from d88fa540e7
```

## Commands

| Command                                  | What it does                          |
|------------------------------------------|---------------------------------------|
| `stilo changes`, `stilo changes list`    | Lists the files added, modified, deleted or in conflict since the last commit, and the commits not synced. |
| `stilo changes commit -m MESSAGE`        | Records every change, with the message. |
| `stilo changes diff [FILE…]`             | Shows the differences since the last commit. With `--remote`, those that a sync would bring. |
| `stilo changes sync [-m MESSAGE]`        | Commits the changes (then `-m` is needed), takes the remote's commits and sends yours. |
| `stilo changes sync --continue`, `--abort` | Finishes a sync whose conflicts are resolved, or goes back to before it. |
| `stilo changes log [-n N] [--files]`     | Lists the commits, newest first; with `--files`, the files each changed. |
| `stilo changes resolve FILE --keep mine\|theirs` | Resolves a conflict with one side. |
| `stilo changes restore FILE [--from COMMIT]` | Brings a file back as at the last commit, or at `COMMIT`. |
| `stilo clone URL [FOLDER]`               | Gets a copy of a git repository, into a new folder named after it. |
| `stilo remote`, `stilo remote set URL`   | Shows or sets the remote that the folder syncs with. |

`--dir DIR` runs `stilo changes` and `stilo remote` on the repository of
another folder than the current one.
