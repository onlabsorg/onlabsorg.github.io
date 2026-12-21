# Versions

When the folder you serve is kept in [git](https://git-scm.com/), Stilo
keeps its versions. Each **commit** records the changes since the last
one, with a message that says what changed. **Sync** sends your commits to
a shared copy on a server, the **remote**, and brings back those of your
colleagues.

To keep a folder in git, get it with [`stilo clone`](../cli/changes.md#get-a-package),
or run `git init` in it once. Then serve it, from its top:

```sh
stilo serve beam
```

The window then has a **Versions** menu (**Commit…**, **Sync**, **Show
history**), and two more panels in the panel rail: **History**, and
**Conflicts**, for a sync that stopped. The same work can be done on the
command line with [`stilo changes`](../cli/changes.md).

## The History panel

**Show history**, or the History button in the panel rail, opens the
panel. At its top are three buttons: **Save** (the open document),
**Commit…** and **Sync**. Below them are three lists:

| List                                | What it shows                        |
|-------------------------------------|--------------------------------------|
| Changes since the last commit       | The files added, modified or deleted. **undo** next to one brings it back as it was at the last commit. |
| Not synced                          | Your commits that are not on the remote yet. |
| On the remote                       | The commits on the remote; those marked *not here yet* come with the next Sync. |

Click a commit to see the files it changed. **restore** next to one of
them brings the file back as it was in that commit; commit it again to
keep it so.

**Commit…** asks for a message, and records all the changes. If open
documents have unsaved changes, it offers to save them first.

**Sync** takes the remote's commits and sends yours. If there are changes
since the last commit, it asks for a message and commits them first.
Without a remote, it is greyed out: set one with
[`stilo remote set`](../cli/changes.md#get-a-package). After a sync, the
open documents without unsaved changes show the new versions of their
files.

## Marks in the navigation pane

In the navigation pane, a letter after a file says how it changed since the
last commit: **A** added, **M** modified, **D** deleted, and **C** in
conflict.

## Conflicts

When you and a colleague changed the same lines of a file, Sync stops,
sends nothing, and opens the **Conflicts** panel. A file in conflict is
read-only until you resolve it.

For each file in conflict, the panel shows your lines and the remote's,
side by side, place by place. Choose, for each place, **Keep mine**,
**Keep the remote's** or **Keep both**, then **Apply**. Or choose **Edit
the text**, write the right version yourself, and **Use this text**. A
file that cannot be compared place by place, as one deleted on one side,
offers **Keep mine** or **Keep the remote's** for the whole file.

When all conflicts are resolved, **Finish sync** completes the sync and
sends the result. **Abort sync** goes back to before the sync, with your
own versions.
