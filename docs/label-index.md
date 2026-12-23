# The label index

Stemma can give commits **labels** such as *Feature*, *Bugfix*, *Documentation*, *Refactoring* or *Hotfix*. A label belongs to a commit, shows up as a small coloured tag in the history and in the commit's details, can be chosen while committing, and can be searched for (`label:bugfix` in the filter box).

Labels are **not stored in the repository** (a commit's id would change if they were). They live in one small text file, the **label index**. This page describes the file, how several people or computers can share it, and how to look after it.

- [Where the file is](#where-the-file-is) · [Turning labels off](#turning-labels-off) · [The format](#the-format) · [How conflicts are settled](#how-conflicts-are-settled) · [Sharing the file](#sharing-the-file) · [Looking after the file](#looking-after-the-file) · [Privacy](#privacy) · [Limits](#limits)

## Where the file is

By default `labels.tsv` in Stemma's configuration folder, so a portable installation takes its labels along. To use another file, set **Settings → Labels → Location** (and save). A path beginning with `~/` means your home folder. The file is created when the first label is defined or given; a new index starts with the labels Feature, Bugfix, Hotfix, Documentation, Refactoring, Test and Chore, which you can rename, recolour, remove and extend under **Settings → Labels**.

## Turning labels off

**Settings → Labels → Use labels** switches the whole feature off: no tags, no chips in the commit form or in a commit's details, and the file is neither read nor written. Turning it on again shows the labels as they were. (The file is never deleted by Stemma.)

## The format

UTF-8 text, one event per line, fields separated by a **tab**. Lines that start with `#` are comments; the first line of a file Stemma creates is `#stemma-labels<TAB>1` (the format version). The file is **append-only**: changing something adds a line, nothing is edited in place. The last field of every event is the time it happened, in UTC (`2026-11-17T10:24:31.123Z`), and the user who did it.

| Event | Fields | Meaning |
|-------|--------|---------|
| `DEF` | `id`, `name`, `color`, time, user | The label *id* exists, is shown as *name* (any text without tabs or line breaks) in the colour `#rrggbb` (empty = grey). A later `DEF` with the same id renames or recolours it. |
| `UNDEF` | `id`, time, user | The label *id* no longer exists. Its assignments are ignored. |
| `SET` | `repo`, `commit`, `label`, time, user | The commit *commit* of the repository *repo* has the label *label*. |
| `UNSET` | `repo`, `commit`, `label`, time, user | It no longer has that label. |

`id` is lower case letters, digits and hyphens (`needs-review`). `commit` is the full 40-character commit id. `repo` identifies the repository **across computers**: it is the id of the repository's first commit (the smallest id if there are several roots), which is the same in every clone. A repository without commits cannot have labels yet.

An example:

```
#stemma-labels	1
DEF	feature	Feature	#2f9e44	2026-11-17T10:00:00.000Z	ada
DEF	bugfix	Bugfix	#e03131	2026-11-17T10:00:00.000Z	ada
SET	8a1c0d9e5b7f3a2c4d6e8f0a1b2c3d4e5f607182	3f1b2c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b	bugfix	2026-11-17T10:24:31.123Z	grace
SET	8a1c0d9e5b7f3a2c4d6e8f0a1b2c3d4e5f607182	3f1b2c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b	feature	2026-11-17T10:25:02.511Z	grace
UNSET	8a1c0d9e5b7f3a2c4d6e8f0a1b2c3d4e5f607182	3f1b2c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b	feature	2026-11-17T10:26:40.007Z	grace
```

(Fields are separated by tabs; they are shown here as spaces where the line would otherwise be too long.)

**Reading is tolerant.** Stemma skips lines it does not understand (a damaged line, an event type from a newer version, an empty field) instead of refusing the file, so a half-synchronised file or a newer colleague's version never stops anybody from working. You can edit the file in a text editor, as long as every line stays an event and the fields stay separated by tabs.

## How conflicts are settled

Everything is decided **per label and per (repository, commit, label)** by the newest event: the one with the latest time wins; if two have exactly the same time the one that comes later in the file wins. So:

- Two people give the same commit different labels: the commit has both.
- One person adds a label and another removes it: the later action wins.
- Two people rename a label: the later name wins.
- Lines may arrive in any order (a sync tool may deliver an older line after a newer one) and the result is the same.

This works as long as the computers' clocks are roughly right. A clock that is minutes off can make an old action win over a newer one from a computer whose clock is right; that is the price of having no server.

## Sharing the file

Put **one** index file where everyone can reach it and enter the same path (Settings → Labels → Location) on every computer. Each computer needs write access.

- **A network share** (SMB/NFS): the simplest. Stemma appends a whole line with one write and takes a file lock where the share supports it (without locks appending still works; two writers at the very same moment are very unlikely to interleave, and a damaged line would be skipped).
- **A folder kept in step by a sync tool** (Syncthing, Nextcloud, OneDrive, Dropbox, …): works, but when two computers change the file at the same time the tool may keep **two copies** (`labels (conflicted copy).tsv`, `labels.sync-conflict-….tsv`). Nothing is lost: open **Settings → Labels → Merge labels from a file…** and choose the extra copy. Stemma adds the events the main file does not have; because every event carries its time, the order does not matter. Afterwards delete the copy.
- **A file in a shared Git repository**: possible (commit and push the file like any other), and Git merges two appended tails as a conflict. Tell Git to keep both with a `.gitattributes` line `labels.tsv merge=union`. Remember that every clone then has to be *updated* (pull) to see the others' labels.
- **Each person on their own**: nothing to do, the default file in the configuration folder is private.

All people who share an index should also share the same **label definitions** (they are in the file, so they do).

## A copy in the repository

Besides the file above, Stemma can keep a copy of the labels of **one repository** in that repository: `.stemma/labels.index`. It is a normal
file of the repository that goes along with your commits, and your colleagues get the labels with `git pull`. Switch it on for all repositories in
**Settings → Labels** or for one in **Repository settings → Shared files** (*Default*, *Yes* or *No*).

- The copy has the same format as the index, one line per event, **sorted** and written as a whole, so two people who label different commits
  produce changes that Git merges without a conflict. Stemma reads the copies of the repositories it has open and adds what is new to its own index.
- It only holds the labels of this repository (the commits are found by their root commit) and the label definitions they use. A label that names
  someone who does not appear in the history is shown as `unknown`.
- By default Stemma stages the file in the background whenever it changes, adds it to every commit (also an amend) when it has unstaged changes, and
  hides it from the commit details, the lists of changed files and the working tree. It never pushes it. With *Settings → General → Manually commit the
  label index in the repository* (`labels.commitManually`) none of this happens and the file shows up as a changed file that you commit yourself.
- Stemma writes the rule `/.stemma/labels.index merge=union` to the repository's `.git/info/attributes` (not committed), so Git keeps the lines of both
  sides when two people changed labels, also on neighbouring lines; a leftover conflict marker is ignored when the file is read. The folder `.stemma` is not
  part of the statistics. A file whose text would not change is not written again, and the
  folder `.stemma` is never created for a repository without commits. A `.stemma` folder that is ignored by `.gitignore` makes no trouble.
- Stemma always keeps its own file in the configuration folder too.

## Looking after the file

- The file grows by a line per action. Thousands of lines are no problem for reading (it is only read again when it changed), but you can **compact** it: *Settings → Labels → Compact the index* rewrites it with one line per label and per current assignment and no history. Do it when nobody else is writing, because it replaces the file; a change that someone makes at that very moment could be lost.
- **Back it up** like any file you care about. If it is lost, the labels are lost (the commits are not affected).
- To move to another file: copy it, then change the location. To combine two indexes: *Merge labels from a file…*.
- The file holds no commit contents and no secrets: only ids, label names, times and user names.

## Privacy

Each event records **who** did it (the name in Settings → Git → Commit author, or else the operating system's user name) and **when**. If you share the file, others see that. Leave the author field empty if you do not want your name in it (the operating system's user name is then used).

## Limits

- Labels are tied to the **commit id**, and rewriting history creates new commits. Stemma gives the labels to the new commit when you **amend**, when you **cherry-pick** (a box in the dialog) and when you **remove something from the whole history**. After a rebase or a squash the new commits have no labels; the old ones keep theirs but are not shown any more.
- Two repositories with the same first commit (a fork that was not rewritten) share their labels, which is usually what you want.
- Labels are not pushed or fetched; sharing is the file's job.
