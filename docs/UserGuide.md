# Stemma user guide

Stemma is a Git client for Linux, macOS and Windows with a graphical interface and built-in support for Git Flow. This guide takes you from the
first start to the everyday work, and then to the settings. If you only want to know what Stemma can do, read [Features](Features.md). For short
answers see the [FAQ](FAQ.md).

The pictures show made-up repositories. Menu names are written in *italics*, buttons in **bold**. On macOS use **⌘** where the guide says **Ctrl**.

## Contents

1. [Getting started](#1-getting-started)
2. [The window](#2-the-window)
3. [The library: your repositories](#3-the-library-your-repositories)
4. [Reading the history](#4-reading-the-history)
5. [Looking at changes](#5-looking-at-changes)
6. [Making a commit](#6-making-a-commit)
7. [Branches and tags](#7-branches-and-tags)
8. [Working with remotes](#8-working-with-remotes)
9. [Combining and rewriting history](#9-combining-and-rewriting-history)
10. [Resolving conflicts](#10-resolving-conflicts)
11. [Stash](#11-stash)
12. [Git Flow](#12-git-flow)
13. [Files, file history and blame](#13-files-file-history-and-blame)
14. [Overview and statistics](#14-overview-and-statistics)
15. [Labels, users and author pictures](#15-labels-users-and-author-pictures)
16. [AI helpers and Cowork](#16-ai-helpers-and-cowork)
17. [Settings](#17-settings)
18. [Repository settings](#18-repository-settings)
19. [Teams and companies](#19-teams-and-companies)
20. [Where Stemma keeps its files](#20-where-stemma-keeps-its-files)
21. [Keyboard shortcuts](#21-keyboard-shortcuts)
22. [When something goes wrong](#22-when-something-goes-wrong)

---

## 1. Getting started

### Install Stemma

Download the archive for your system from the [releases page](https://github.com/jbastgen/stemma/releases), unpack it anywhere and start it. The archives are
called `stemma-<version>-<platform>.zip`:

| System | Platform in the name | Start |
|--------|----------------------|-------|
| macOS with Apple silicon | `mac-aarch64` | `Stemma.app` (the first time see below) |
| Windows | `win` | `Stemma\Stemma.exe` |
| Linux | `linux` | `Stemma/bin/Stemma` |
| Any system with Java 21, also macOS with an Intel processor (`mac`) and Linux on ARM (`linux-aarch64`) | | `bin/stemma` or `bin\stemma.cmd` |

- **No Java needed.** The application has its own Java runtime, so Java does not have to be installed.
- **Portable.** Stemma keeps its settings, the list of repositories and its logs in one folder next to the application and writes nothing to your home
  directory (see [section 20](#20-where-stemma-keeps-its-files)).

### The first start on macOS

Stemma is not notarised by Apple, so macOS blocks the first start and only offers *Done*. Then:

1. Open *System Settings → Privacy & Security* and scroll down to *Security*.
2. Press **Open Anyway** beside Stemma and confirm. The button is there for about an hour after the blocked start.

On macOS 14 and older a right click on `Stemma.app` and *Open* is enough.

> **Learn more:** [Open a Mac app from an unknown developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac) (Apple)

### The welcome screen

At the first start a welcome screen appears:

![The welcome screen](../screenshots/01-welcome.png)

It names the three things worth doing first, none of them required:

1. **Git.** Stemma works at once with its built-in Git. If you prefer the Git that is installed on your computer (version 2.30 or newer), open *Settings → Git*
   and choose *System git installation*. Enter your **name and e-mail address** there too, if your own Git configuration has none.
2. **AI** (optional). Everything that uses an AI service is off until you switch it on in *Settings → AI*; see [section 16](#16-ai-helpers-and-cowork).
3. **Your projects.** Add repositories to the library ([section 3](#3-the-library-your-repositories)).

Press **Start using Stemma** (or Esc). The welcome page can be shown again from *About → Open the welcome page…*.

After the welcome screen Stemma asks, once, whether it may send **anonymous usage data** (see [Anonymous usage data](#anonymous-usage-data)). The two buttons are
equal; closing the window counts as *No*; nothing is sent before you say yes.

### Git in one picture

If you are new to Git, this is all you need to know to begin. A change goes through four places, and the buttons of Stemma move it from one to the next:

![Your files, the staged changes, your history and the remote, with the actions between them](illustrations/git-areas.svg)

| Word | What it means |
|------|---------------|
| **Repository** | a folder whose history Git keeps |
| **Working tree** | the files in that folder, as they are now |
| **Staged** | chosen for the next commit |
| **Commit** | one saved step of the history, with a message, an author and a date |
| **Branch** | a line of commits with a name, such as `main` or `feature/search` |
| **Remote** | a copy of the repository on a server, usually called `origin` |

> **Learn more:** [What is Git?](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F) and the [glossary](https://git-scm.com/docs/gitglossary) of the Git
> project · [Learn Git Branching](https://learngitbranching.js.org/), an interactive course in the browser

## 2. The window

A repository in Stemma has six parts:

![The parts of the window, numbered](../screenshots/61-window-parts.png)

| | Part | What it is for |
|---|------|----------------|
| 1 | **Toolbar** | the actions you need every day, and the filter |
| 2 | **Side panel** | branches, remotes, tags, stashes, submodules and worktrees |
| 3 | **Views** | **History**, **Files**, and **PRs** and **Cowork** when they are available |
| 4 | **History** | the graph with the commits |
| 5 | **Changed files** | of the selected commit, or what you have not committed yet |
| 6 | **Details** | of the selected commit; for the first row, the **commit form** |

The panels can be resized by dragging their edges; Stemma remembers the sizes and the size of the window.

### Tabs and menus

- **Tabs.** At the top are the *Library* and one tab for every open repository. The **+** adds a repository, the two buttons on the right open *About* and
  *Settings*. With many repositories you can show them as a [list at the left](#open-repositories-as-a-list) instead.
- **Menu bar.** Under the tabs (on macOS in the system menu bar): *Stemma* (About, Settings, Quit), *Repository* (New, Clone, Open and the actions of the open
  repository), *View* (themes and Reload) and *Help* (FAQ, the website, updates). What is not needed every day is in the submenus *Remotes*, *History*, *Submodules and
  worktrees* and *Tools* of *Repository*.
- **Icons.** Every entry has the icon its action has in the context menus. The icons are in colour or grey (*Settings → Appearance → Icons in the menus*).

### The toolbar

![The first half of the toolbar: the repository, commit, pull, push, fetch, branch, merge, stash, discard and tag](../screenshots/detail-toolbar-1.png)

![The second half of the toolbar: Git Flow, overview, settings, file manager, terminal and the filter](../screenshots/detail-toolbar-2.png)

At the left are the name of the repository and the branch you are on. A number on **Commit** counts your changed files, one on **Push** the commits that are not on the
remote yet. **Finder** (its name depends on your system) shows the folder in the file manager, **Terminal** opens one there. In a narrow window the buttons that matter
least move into a menu.

### The side panel

![The side panel with branches, remotes, tags, stashes and worktrees](../screenshots/detail-side-panel.png)

- **A click** on a branch selects its latest commit in the history, **a double-click** switches to the branch.
- **A right click** on a branch, a tag or a remote opens a menu that starts with its name and offers what fits: switch, merge, rebase, rename, delete, push, reset, open on
  the web.
- **`↑1`** beside a branch means that one commit is not pushed yet ([ahead and behind](#ahead-and-behind)).
- At the bottom are the views. **PRs** (or **MRs**) is there with a remote on a service with pull requests (GitHub, GitLab, Bitbucket, Azure DevOps, Gitea, Forgejo),
  **Cowork** when the AI is set up.

### Dialogs

All dialogs work alike: the title and a cross at the top, the buttons in the lower right corner. Drag a dialog by its header to see what is under it, and drag its edges or
corners to make it bigger. *Esc* and the cross close it.

## 3. The library: your repositories

The first tab lists every repository you have added.

![The library as cards](../screenshots/02-library-cards-light.png)

A card shows the branch, how many commits you are ahead and behind, the changed files and the last change:

![Two cards of the library](../screenshots/detail-library-card.png)

### Use the library

- **Open.** Click a card or a launcher row to open the repository in a tab. In the list layout a click shows the preview and a double-click opens it.
- **Find.** The search field filters by name and path.
- **Order.** The repository you **used last is at the top**: opening one, or going back to its tab, moves it there.
- **Remove.** Removing a repository from the library does not touch the folder on your disk.

The layout can be changed in *Settings → Appearance → Library*:

| Layout | What it is |
|--------|------------|
| Cards | a tile per repository with the branch, ahead/behind, changed files and last change |
| List | a list on the left and a preview of the selected repository |
| Launcher | the ways to add a repository on the left, and one compact row per repository on the right, to open them quickly |

![The library as a list with a preview](../screenshots/05-library-list-light.png)

![The library as a launcher, in the dark theme](../screenshots/04-library-launcher-dark.png)

### Open a repository

*Repository → Open…* (**Ctrl+O**) chooses a folder. A Git repository is opened, any other folder is [searched for repositories](#open-a-folder-with-many-repositories). You
can also **drag a folder** from the file manager onto the library.

### Create a repository

*Repository → New…* (**Ctrl+Shift+N**) asks for the **name**, the **location**, the **default branch** (`main`) and whether to **use Git Flow** at once, and shows the full
path of the new folder.

![Create a repository](../screenshots/10-create-repository.png)

The buttons **Open**, **Create** and **Clone** at the top right of the library do the same as the menu.

### Clone a repository

*Repository → Clone…* (**Ctrl+Shift+C**) copies a repository from a web or SSH address into a folder you choose.

![The clone dialog with the options for large repositories](../screenshots/detail-clone.png)

For a large repository the dialog has three options:

| Option | What you get | Git calls it |
|--------|--------------|--------------|
| **Only the last commits** | that many commits, without the older history | shallow clone |
| **Download the contents of old files only when they are needed** | all commits; old file contents arrive when you look at them | partial clone |
| **Only these folders** | the named folders and the files at the top level, separated by spaces or commas | sparse checkout |

The last two need the system Git (*Settings → Git*); with the built-in Git the dialog shows only the first.

**Change it later.** *Repository → Tools → Partial copy…* fetches more commits or the whole history of a shallow clone (of the branches that were cloned). With the system
Git it also sets the folders, one per line (empty: all of them). Changed files in a folder that is left out stay where they are, and a mistyped folder is refused.

> **Learn more:** [git clone](https://git-scm.com/docs/git-clone) · [partial clone](https://git-scm.com/docs/partial-clone) ·
> [sparse checkout](https://git-scm.com/docs/git-sparse-checkout)

### Clone several repositories at once

*Repository → Clone list…* (also **Clone list…** in the library) takes a list of addresses, one per line, and the folder they go into. Each repository gets a folder of its
own there.

![A list of addresses, and what will be done with each](../screenshots/detail-clone-list.png)

- Before you start, the window shows for every line where it goes, or why it is left out: not a repository address, listed twice, or the folder exists and is not empty.
- Empty lines and lines that start with `#` are skipped, and a leading `git clone` or list marker is ignored.
- The repositories are cloned one after the other with the full history. A failure does not stop the others, and **Cancel** stops after the current one.
- They are added to the library without opening tabs.

### Open a folder with many repositories

When the folder you choose with *Open…* is not a repository itself, Stemma searches all its subfolders. A small window counts what it finds and has **Cancel**. Then a list
shows every repository by its path below the folder:

1. Tick the ones you want; **All** and **None** tick or untick them all. A repository that is in the library already is marked *already in the library* and not ticked.
2. **Open N repositories** adds the ticked ones to the library and opens a tab for each.

The search does not go into a repository it found, and skips `.git` and `node_modules` folders, folders it cannot read and symbolic links.

**Dropped folders** are searched in the same way. You can drop several at once and get one list. The home folder and the root of a disk are not searched. When no repository
is found, a folder that is not a repository yet is offered for initialisation; with several dropped folders, a plain folder that finds nothing is skipped when the others do
find repositories.

## 4. Reading the history

Open a repository. The first view is **History**. Select a commit to see its changed files and its details below:

![History with a selected commit](../screenshots/23-history-commit-selected.png)

### The graph

Every commit is a dot; lines connect it with its parents. The newest commit is at the top.

![How to read the graph, row by row](illustrations/graph-parts.svg)

In Stemma it looks like this:

![The graph with branches, tags and labels](../screenshots/detail-graph.png)

- **The first row** is the **working tree**: the changes you have not committed yet.
- **Names.** Branches and tags are chips next to the message; the branch you are on is filled.
- **Merged branches.** A merged branch that was deleted is recognised by the message of its merge.
- **Colours.** Every kind of branch has its colour, and a branch keeps its shade. Change the colours, or remove the rules, in *Settings → Appearance → Graph colours*.

| Branch | Colour |
|--------|--------|
| `main`, `master` | red |
| `develop` | black (grey in the dark theme) |
| `feature/…` | shades of blue and green |
| `release/…` | purple |
| `hotfix/…` | yellow |

> **Learn more:** [Branches in a nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell) (Pro Git)

### The details of a commit

![The changed files and the details of a commit](../screenshots/detail-commit-details.png)

On the left are the changed files with the lines they added and removed; click one to see its [diff](#5-looking-at-changes). On the right are the full message, the labels,
the author (with a picture if you switched them on), the id and the parents.

**Several commits.** Select them with **Ctrl-click** (single) and **Shift-click** (range). Stemma then shows all their messages and the **combined changes**.

### The menu of a commit

Right-click a commit for what can be done with it. The menu starts with its short id and subject:

![The context menu of a commit](../screenshots/detail-menu-commit.png)

There is more when it fits: *squash the last commits* and *amend* for the newest ones, *generate a changelog* and the AI entries when the AI is on. The actions are explained in
[section 9](#9-combining-and-rewriting-history).

### Arrange the columns

- **Right-click the column titles** to choose which columns are shown.
- **Drag a title** to another place to move its column. The graph always stays at the left.
- *Reset columns* in the menu goes back to the default.

Your arrangement is remembered, also after a restart, and applies to every repository. The tables on the *Overview* work the same way. The date has the time of the commit
(*Today 13:48*, *Yesterday 09:05*, *Nov 14 17:30*, *Nov 14, 2025 08:00*); a mark in the note column shows the commits with a [Git note](#git-notes).

**How big was a commit?** Two more columns are **off at first**, *Changed files* and *Lines changed*:

![The history with the columns for changed files and changed lines](../screenshots/detail-columns.png)

- **Changed files**: how many files the commit added (green), modified (grey) and deleted (red). The tooltip says it in words.
- **Lines changed**: the lines it added (green) and removed (red).
- A merge is compared with its first parent, as in its details; a renamed file counts as one deleted and one added; a binary file has no lines.
- The numbers are read only while their column is displayed and only for the commits on screen, so they appear a moment after you scroll. In a narrow window these columns are
  left out together with the short id, and nothing is counted.

### Find commits

Type into the filter field of the toolbar. Here only the commits with the label *feature* are left:

![The history filtered by a label](../screenshots/detail-filter.png)

| You type | You find |
|----------|----------|
| `rounding` | commits with this text in the message, the author, the id or the note |
| `label:bugfix` | commits with this [label](#labels) |
| `changes:parseConfig` | commits whose changes added or removed this text (upper and lower case count) |

> **Learn more:** `changes:` is Git's *pickaxe*, the option `-S` of [git log](https://git-scm.com/docs/git-log) ·
> [Viewing the commit history](https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History) (Pro Git)

### Search in files

*Repository → Search in files…* (**Ctrl+Shift+F**) finds a text in the files of the selected commit (or of the newest one), as you type. A double-click opens the file in the
*Files* view.

![Searching for a word in the files of a commit](../screenshots/63-search-in-files.png)

### Git notes

A note is a text attached to a commit without changing the commit: a review remark, a ticket number, a test result. A mark in the history shows the commits that have one; a
click on the mark opens the note.

![The notes panel with the note of a commit](../screenshots/54-notes-panel.png)

**The notes panel** is the narrow strip at the right of the window: click it and the panel slides in, click the arrow or the cross and it slides out again. Drag its left edge
to make it wider.

![The notes panel close up](../screenshots/detail-notes.png)

- **Read.** The panel shows the note of the selected commit. A note that looks like **Markdown** is shown formatted; *Edit* switches to the text.
- **Write.** Change the text and press **Save** (or **Ctrl+S**): the note is committed to the notes of the repository. Saving an empty text removes the note. An unsaved text
  stays with its commit while the repository is open.
- **Namespace** chooses between several kinds of notes (`refs/notes/commits` is the usual one). Type a new name to start another one.
- *Add note…* and *Show note* are also in the menu of a commit.

**Share notes.** Git does not transfer notes by itself. Stemma fetches and merges them with *Fetch* and *Pull* and sends them with *Push*, including notes written earlier with
other tools.

- With **Push the note** ticked, saving also sends the notes to the remote of the branch.
- When two people changed the same note, both texts are kept. A new clone gets the notes with its first fetch.
- Amending, squashing and rebasing take the notes along; cherry-picking and reverting do not.

**Switch notes off** under *Settings → General → Git notes*, or for one repository under *Repository settings → Notes*; the sharing has its own switch in the settings. A note
larger than 1 MiB, or one that is not text, can only be read.

> **Learn more:** [git notes](https://git-scm.com/docs/git-notes)

### Changes from outside

The history follows changes made outside Stemma (a commit in a terminal, a checkout, a pull). With *Settings → General → Refresh when files change* on, you do not have to
press anything.

## 5. Looking at changes

Click a changed file (below the history) to open its **diff**. **History** (top left) goes back.

![A unified diff](../screenshots/25-diff-java-unified.png)

### The bar of the diff

The bar at the top shows the file, the comparison (for example `593c220 → 321e31f`), the number of added and removed lines, and:

- **Unified** or **Split**. Unified shows the old and the new line in one column, Split puts the old text on the left and the new on the right. Each side scrolls on its own
  sideways, and both move together up and down.
- **Context**: the number of unchanged lines around a change: 0, 1, 3 (the default), 5, 10, 25 or all lines. Hunks can be staged with 3 lines of context.
- **Wrap lines** breaks long lines instead of scrolling.
- **Arrows** to the previous and next file.

![The same change side by side](../screenshots/26-diff-java-split.png)

New and deleted files show all their lines as added or removed.

**Syntax colours.** Keywords, strings, comments, numbers and types of the common languages are coloured in both layouts and in the merge tool (*Settings → Appearance → Source
files* switches them off). Each hunk is read on its own, so a comment that started before the hunk is not known. Diffs of more than 20,000 lines and lines of more than 2,000
characters stay plain.

### Compare pictures

A PNG, JPEG, GIF or BMP file shows the picture **before and after** with its size in pixels and bytes:

![A picture before and after the change](../screenshots/28-diff-picture-before-after.png)

The bar above the pictures chooses how they are compared:

| Way | What it does |
|-----|--------------|
| **Side by side** | shows both next to each other; they zoom and move together |
| **Swipe** | puts the new picture over the old one with a line between them: the old picture is at its left, the new one at its right. Drag the line, or move it with the arrow keys |
| **Overlay** | lays the new picture over the old one; the slider between *Before* and *After* sets how much of it is seen |
| **Difference** | marks the changed pixels in pink, on a faint grey picture of what is the same, and says how many there are. A small change of the colour is paler than a large one |

![The old and the new picture with the swipe line between them](../screenshots/58-diff-picture-swipe.png)

![Overlay: both pictures at once](../screenshots/detail-picture-overlay.png)

![Difference: what changed, in pink](../screenshots/detail-picture-difference.png)

**Zoom.** **Fit** shows the whole picture (a small one is not enlarged), **100 %** its own size, and the plus and minus buttons go in steps up to 3200 %, where every pixel stays
a sharp square. Ctrl with the mouse wheel and a pinch on the touchpad zoom as well. Drag the picture to move it, or use the wheel. With the keyboard, once the picture has the
focus: `+` and `-` zoom, `0` fits, `1` is 100 %, the arrow keys move.

**Good to know**

- Pictures of different size are aligned at the top left. An added or deleted picture has only the zoom.
- Your choice is kept for the next picture until you quit Stemma.
- *Difference* is not available for pictures of more than 25 million pixels.
- Pictures larger than 20 MB, and file formats Stemma cannot draw (for example WebP, TIFF and SVG), show a note or the text diff.

### Markdown files

The diff of a `.md` file has the tabs **Text** and **Preview** at the bottom; the preview is the rendered document. A link opens in your browser only when you click it.

![The diff of a Markdown file](../screenshots/32-diff-markdown.png)

### Compare two points

You can compare any two commits, branches or tags. A window opens with the **files that differ** on the left (a click shows the diff of one on the right) and the commits that
**only one side has** (*Only in A*, *Only in B*; a double-click shows the commit in the history).

![Two releases compared](../screenshots/55-compare.png)

**Open it.** Right-click a commit, a branch, a remote branch or a tag and open **Compare**:

- *Pick to compare* remembers it as the first side. The same menu of another commit, branch or tag then offers *Compare with …*.
- *Compare with HEAD…* and *Compare with the working tree…* need no first pick.
- With exactly two commits selected, *Compare the two selected commits…* is in the menu.

**Two ways to compare** when both sides have commits of their own:

![Since they diverged, and the two tips](illustrations/compare.svg)

**Since they diverged** compares from where the two went apart; it is the default for branches and tags. **The two tips** compares the files of one with the files of the other.
The window can be moved and resized and keeps its size.

> **Learn more:** these are the three dots and the two dots of [git diff](https://git-scm.com/docs/git-diff)

### Open a file

Right-click a changed file:

![The context menu of a changed file](../screenshots/detail-menu-file.png)

*Open with system editor* starts the program your system has registered for the type of the file. For a file of an old commit a read-only copy is opened. *Show in file manager* opens its
folder. *Blame* and *Show history
of this file* are explained in [section 13](#13-files-file-history-and-blame).

## 6. Making a commit

Select the first row of the history (**Uncommitted changes**). Below it are the changed files on the left and the **commit form** on the right.

![The working tree and the commit form](../screenshots/24-history-working-tree.png)

### Step by step

![The commit form, filled in: two files are ticked, and the commit will be pushed](../screenshots/detail-commit-form.png)

1. **Choose what goes in.** Tick the files you want to commit, or **Select all**. You can also take [a part of a file](#commit-a-part-of-a-file).
2. **Write the message.** The **Summary** is required and should be one short line; the **Description** is optional.
3. **Labels** (if switched on in *Settings → Labels*) are the chips below: click the ones that describe the change. Stemma proposes labels from the branch name and the files.
4. Press **Commit** (**Commit all 3** when nothing is ticked, which commits everything).

The letter beside a file shows what happened to it:

| Letter | Meaning |
|--------|---------|
| **M** | modified |
| **A** | added |
| **D** | deleted |
| **U** | has conflicts. It is staged one at a time, because staging it marks it as resolved ([section 10](#10-resolving-conflicts)) |

**Help with the message.** If you set a message template in *Settings → Messages* ([Message templates](#message-templates)), an empty form is filled with it. Two buttons are at
the end of the summary:

- The **clock** opens a menu with your last ten different messages in this repository (long ones are shortened there). A click puts one into the form with its description.
- The **sparkle** suggests a message with the AI. It is only there when the AI is on, and turns into a spinner while the AI works. What you had typed comes back with undo.

> **Learn more:** [Recording changes to the repository](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository) (Pro Git) ·
> [How to write a commit message](https://cbea.ms/git-commit/) · [Conventional Commits](https://www.conventionalcommits.org/), a common form for messages

### Commit a part of a file

Open the diff of the file. It has two sections, *Unstaged changes* and *Staged changes*.

- **A whole block:** press **Stage hunk** or **Unstage hunk** on the line starting with `@@`.
- **Single lines:** click or drag in the gutter to select them, then press **Stage lines**, **Unstage lines** or **Discard lines**.

![Two lines are selected and can be staged on their own](../screenshots/detail-stage-lines.png)

This works in both layouts; in **Split**, removed lines are picked on the left and added ones on the right. Each file keeps its picked lines while you look at other files. In the
diff of a commit, picked lines can be copied with **Copy lines**.

| Key | What it does |
|-----|--------------|
| **J** / **K**, or the arrow keys once a line is chosen | move from changed line to changed line |
| **Shift** with them | picks the lines on the way |
| **Space** | picks or unpicks one line |
| **Enter** | stages (or unstages) the picked lines |
| **Esc** | forgets them |

> **Learn more:** [Interactive staging](https://git-scm.com/book/en/v2/Git-Tools-Interactive-Staging) (Pro Git)

### Push right after committing

Above the commit button there is a box **Push to …** for every remote of the repository. Tick the ones the commit should go to; the button then says *… and push*, and Stemma
remembers the choice for this repository.

- The commit is made first, then pushed. If one remote fails, the others still get the commit and the failure is shown.
- A branch that was not published yet then follows `origin` (or the first ticked remote).
- There are no boxes on a detached HEAD or while a rebase, cherry-pick or revert is in progress.

### Sign-off and signature

Two boxes in the commit form:

- **Add Signed-off-by** adds the line `Signed-off-by: name <e-mail>` to the message, which some projects ask for. To add it to every commit, also with the built-in Git, use
  *Settings → Git → Commits*.
- **Sign this commit** adds a cryptographic signature. The box is ticked by itself when `commit.gpgsign` is `true`; unticking it leaves this one commit unsigned.

They are only there with the system Git and when signing is set up: a key is named, its file exists, and for GPG the program is found (or when a signature is asked for by default, so
that you can switch it off).

**Set up signing** in *Repository settings → Git configuration*, or in your global Git configuration:

| Kind of key | Entries |
|-------------|---------|
| SSH | `gpg.format = ssh` and `user.signingkey = ~/.ssh/id_ed25519.pub` |
| GPG | `user.signingkey` with the id of the key |

The passphrase of an SSH key comes from the account with that key file (*Settings → Accounts*). GPG asks in its own window (it needs a `pinentry` that can open one).

**Check signatures.** The details of a signed commit have a line **signed**:

| It says | It means |
|---------|----------|
| *Valid signature* with the signer | everything is in order |
| *not known as trusted*, *expired*, *revoked* | the signature fits, but look at the key |
| **Bad signature** | the commit was changed after signing |
| *not checked* | point at it for the reason and the key |

For SSH signatures Git needs a list of the keys you trust, `gpg.ssh.allowedSignersFile`, with lines such as `ada@example.org ssh-ed25519 AAAA…`. What the boxes start with, and
whether signatures are shown, is in *Settings → Git → Commits*.

> **Learn more:** [Signing your work](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work) (Pro Git) ·
> [Verified commits on GitHub](https://docs.github.com/en/authentication/managing-commit-signature-verification) ·
> [Developer Certificate of Origin](https://developercertificate.org/), what a sign-off usually stands for

### Amend the last commit

Tick **Amend the last commit** (or use the entry in the context menu) to change its message and add the staged changes. If the commit is already published, Stemma warns you first,
because the next push will need a [force push](#a-rejected-push).

### Discard changes

The **Discard** button (or the menu of a file) throws away the changes of the selected files, or of all of them. Stemma asks and says what will be lost; untracked files are deleted
(or moved to the trash, as you set it).

Before a discard that cannot be undone, a **backup** of the working tree is written. The toast has an **Undo** button, and *Repository settings → Backups* lists them.

> **Learn more:** [Undoing things](https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things) (Pro Git)

### Ignore files

The menu of a file has *Ignore …* entries (this file, all files with the extension, the folder) that add a rule to `.gitignore`. For a file that is already tracked, *Stop tracking and
ignore…* removes it from the index first.

> **Learn more:** [the patterns of .gitignore](https://git-scm.com/docs/gitignore)

### Hooks

When the repository has Git hooks (in `.git/hooks` or `core.hooksPath`), the commit form has **Skip the hooks (pre-commit, …)** for one commit (`git commit --no-verify`). What the
hooks printed during a commit is kept: the message after the commit has **Show the hook output**, and a hook that refuses the commit shows its output in the error.

> **Learn more:** [Git hooks](https://git-scm.com/docs/githooks)

## 7. Branches and tags

A branch is a name for a line of commits. It costs nothing to make one, so use one for everything you try.

### Create a branch

**Branch** (toolbar, or *Repository → New branch…*) asks for a name and the starting point and switches to the new branch.

![Create a branch](../screenshots/40-repository-branch.png)

**A branch without history.** Under *History* the same dialog can start a branch whose first commit has no parent, for example for published web pages:

- **keep the files**: they are staged, ready for that first commit, or
- **no files**: tracked files are removed from the folder; this needs a working tree without changes.

Until you commit, a line above the history says that the branch has no commit yet. Switch the choice off under *Settings → Git → History tools*.

### Work with branches

The side panel lists the local branches; folders such as `feature/` group the names. Right-click a branch:

![The context menu of a branch](../screenshots/detail-menu-branch.png)

- **Switch to this branch** (a double-click does the same). Changes that are not committed come along when they do not conflict.
- **Merge into …** and **Rebase … onto this branch…** are explained in [section 9](#9-combining-and-rewriting-history).
- **Rename branch…** (also on the remote, if you want).
- **Delete branch…** (a branch that has not been merged is named in the question).
- A remote-tracking branch can be **checked out** as a local branch.

> **Learn more:** [git switch](https://git-scm.com/docs/git-switch) ·
> [Basic branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) (Pro Git)

### Tags

A tag is a name that stays with one commit, usually a release. **Tag** creates one on the selected commit: lightweight, or annotated when you write a message.

![Create a tag with a message](../screenshots/detail-tag.png)

The menu of a tag in the side panel pushes it to a remote, deletes it (here or on the remote) and resets the branch to it:

![The context menu of a tag](../screenshots/detail-menu-tag.png)

- **Push all tags** is in the menu of the **Push** button.
- *Check which tags are on origin* asks the remote once and marks the tags that exist only on your computer with *local only*.

> **Learn more:** [Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging) (Pro Git) · [Semantic versioning](https://semver.org/), a common way to number releases

### Signed tags

(With the system Git.) When signing is set up as for commits (see [Sign-off and signature](#sign-off-and-signature)), **Create tag**, *Finish release…* and *Finish hotfix…* have the
box **Sign this tag**.

- It is ticked by itself when `tag.gpgsign` is `true` in the Git configuration; unticking it leaves this one tag unsigned.
- A signed tag always has a message: without one it gets its own name.
- The details of a commit then have a line **tag** with the result of the check, in the same words as for a signed commit. **Bad signature** means that the tag was changed after
  signing.

The built-in Git shows that a tag is signed, but can neither sign nor check it.

## 8. Working with remotes

A remote is a copy of the repository on a server. **Fetch** asks what is new there, **Pull** also brings it into your branch, **Push** sends your commits.

### Ahead and behind

The numbers in the library and the arrows in the history (`↑1 ↓2`) show how many commits you are ahead and behind.

![One commit ahead, two behind, and the result of a pull](illustrations/ahead-behind.svg)

> **Learn more:** [Working with remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) and
> [Remote branches](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches) (Pro Git)

### Fetch

**Fetch** downloads what is new on a remote. Your branch and your files stay as they are. The message says what came in per remote: *Fetched origin · 3 new commits, 1 new branch*, or
*Everything is up to date*.

The small arrow on the button opens a menu: **Fetch all remotes**, a single remote, and *Fetch settings…*. The button then repeats what you chose last (its tool tip names it).

In *Settings → Git → Fetch* you can choose

- to **prune** deleted remote branches; the first fetch with this on asks once whether it is wanted;
- to **fetch tags** (all tags of the remote, or none);
- to fetch **automatically** every 15 or 30 minutes or every 1, 2 or 4 hours for the open repositories (off by default; it never asks for a password);
- whether the button repeats the last choice.

### Pull and push

**Pull** fetches and integrates the upstream branch; **Push** sends your commits. On the first push of a branch Stemma sets the upstream.

While **Fetch**, **Pull** or **Push** run, a window shows the step, a progress bar and the list of what was done (branches and tags that moved, what the server said). It closes by itself
after a success and stays after a failure; *Hide* closes it earlier.

> **Learn more:** [git fetch](https://git-scm.com/docs/git-fetch) · [git pull](https://git-scm.com/docs/git-pull) · [git push](https://git-scm.com/docs/git-push)

### A rejected push

If the remote has commits you do not have, Stemma explains it and suggests to pull first.

If you have rewritten commits that are already published (after an amend, a rebase or a squash), it offers **Force push (with lease)**. The *lease* means that the remote branch is
overwritten only if it is still where you last fetched it, so nothing somebody else pushed meanwhile can be lost. The question lists the commits that will be lost.

A plain force push is hidden unless you switch it on in *Settings → Git → Push*, and then needs the branch name typed.

### Sign in to a server

For HTTPS you need a user name and a token or password, for SSH a key. Add them as **accounts** in *Settings → Accounts* ([Accounts](#accounts)), or
[sign in with the browser](#sign-in-with-the-browser). The credentials are kept in an encrypted file with a master password.

Your own credential helpers and the SSH agent keep working. If a push or pull fails because of the sign-in, the message says so.

> **Learn more:** [credential helpers of Git](https://git-scm.com/docs/gitcredentials) ·
> [Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

### Open on the web

*Repository → Remotes → Open remote in browser* and the entries *Open on GitHub* (GitLab, Bitbucket, …) for a commit, a branch or a file open the page of the repository. Right-click a
remote in the side panel for **Copy address**, **Open on …** and **Pull requests on …**. The menu of a branch (local or of a remote) has **New pull request on …**, which opens the page of
the service that starts one.

### Pull requests

A repository with a remote on GitHub (also GitHub Enterprise), GitLab, Bitbucket Cloud, Azure DevOps, Gitea or Forgejo (Codeberg) has a tab **PRs** (GitLab: **MRs**) at the bottom of
the side panel. *Repository → Remotes → Pull requests…* and *List pull requests…* in the menu of a remote lead there too.

![A pull request with its conversation and checks](../screenshots/51-pull-request.png)

**The list** shows the **Open**, **Merged** or **Closed** requests of a remote. The search bar above it narrows it by number, title, author or branch (every word must be found; *Load more*
reads further requests). Choose one to read it:

- **Conversation** shows the description and the comments, **Commits** its commits, **Changes** the changed files with their differences and the comments on the lines.
- The commits are fetched into `refs/stemma/…`, so no branch is made. *Check out as pr/12* makes one and switches to it.

**Checks.** The line under the title sums up the checks of the newest commit (builds, tests). Press it for the list, and a check for its page. When checks have failed, *Merge* says so
before the second press. *Reload* asks again.

![The checks of a pull request](../screenshots/detail-pr-checks.png)

> **Learn more:** [Pull requests on GitHub](https://docs.github.com/en/pull-requests) · [Merge requests on GitLab](https://docs.gitlab.com/user/project/merge_requests/)

### Review and merge

The **+** beside a line of *Changes* writes a comment on it:

![A comment on a line of a pull request](../screenshots/64-pull-request-comment.png)

1. Write your comments. They are kept, *Not sent yet*.
2. Write a summary below, if you like, and press **Comment**, **Approve** or **Request changes**. This sends everything together.

![The buttons to review, merge and close](../screenshots/detail-pr-actions.png)

- *Reply* answers a comment at once.
- When the request has got new commits since you wrote a comment, you send it (it stays on the line you saw) or discard it before you approve.
- Comments not sent yet are lost when you close the repository.
- **Merge** as a merge commit, squashed or rebased (what the project allows), **Close request** and **Reopen** ask for a second press.
- Stemma merges only the commit you saw: when somebody pushed meanwhile, you are told to reload. **Ready for review** ends a draft, which cannot be merged before.

Nothing is sent until you press a button, and the line above the buttons says where it goes.

### Create a pull request

**New pull request** offers the branch you have checked out:

1. Choose the target. Title and description are filled in from the commits; with AI set up, *Suggest with AI* proposes them from the commit messages.
2. Leave the box ticked to push the branch first, and tick *draft* if it is not ready.
3. Create the request.

### Rights for pull requests

Reading a public repository needs no sign-in. To write, and for a private repository, add an account with a token for the host (*Settings → Accounts*):

| Service | What the token needs |
|---------|----------------------|
| GitHub (fine-grained token) | *Pull requests: read and write*; *Contents: write* to merge; *Checks* and *Commit statuses: read* to see the checks |
| GitLab | the scope `api` |
| Gitea, Forgejo | *repository* and *issue: read and write*, and *user: read* |
| Azure DevOps | *Code: read, write*, and *Build: read* |
| Bitbucket | an API token with your Atlassian e-mail address as the user name, or an access token of the repository with the user name `x-token-auth` |

Servers of your own can be added in *Settings → Integration → Remotes* (Bitbucket Data Center is not supported).

**Some things depend on the service:**

- Bitbucket cannot reopen a declined request and does not say whether there are conflicts. Requests from a fork cannot be compared or checked out there.
- On Azure DevOps a request from a fork is created in the browser.
- GitLab shows the conversation only to signed-in people.

The tab is shown or hidden with *Settings → General → Use pull requests*, and for one repository in *Repository settings → Pull requests*.

> **Learn more:** [Personal access tokens on GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) ·
> [on GitLab](https://docs.gitlab.com/user/profile/personal_access_tokens/)

### Housekeeping

*Repository → Tools → Housekeeping…* opens a window with four things:

![The housekeeping window](../screenshots/detail-housekeeping.png)

- **History**: how much room it takes, and **Optimise** (`git gc`), which packs it into few files. Commits that the reflog still knows stay, so *Undo* goes on working.
- **Check** (`git fsck`, system Git) looks at every object and says in words what is missing or damaged. *Objects that nothing refers to* are harmless leftovers, such as the commits of a
  deleted branch. When something is missing, keep the folder, clone the repository again and take over what exists only in the old one.
- **Bundle**: **Export…** writes all branches and tags with their history to one file. **Import…** takes the branches of such a file over in a folder of their own (`laptop/main`), and the
  tags you do not have yet; nothing of yours is overwritten. A bundle can also be cloned: enter its path as the address.
- **Ignored files**: **Show** lists what the ignore rules leave out, with sizes. Nothing is ticked at first, as the list may hold files with passwords (`.env`). The ticked ones are removed
  for good, or go to the trash with *Settings → Git → Move deleted untracked files to the trash*. Repositories inside an ignored folder are never touched. The question before that is switched
  off in *Settings → Git → Confirmations*.

> **Learn more:** [git gc](https://git-scm.com/docs/git-gc) · [git fsck](https://git-scm.com/docs/git-fsck) · [git bundle](https://git-scm.com/docs/git-bundle)

### Submodules

A submodule is another repository inside yours, held at one exact commit. A repository with submodules has a **Submodules** section in the side panel:

![A submodule in the side panel](../screenshots/detail-submodules.png)

It shows each submodule with its commit, or *not cloned*, *other commit* (another commit than the recorded one is checked out) or *conflict*. Its menu clones it or updates it to the
recorded commit, updates all of them, opens it as a repository of its own or in the file manager, and copies its address.

The entries are also in *Repository → Submodules and worktrees*:

| Entry | What it does |
|-------|--------------|
| **Update submodules** | brings all to the recorded commits (`git submodule update --init --recursive`), with a progress window |
| **Update to the newest commit** (all: *Update submodules to the newest commits*) | fetches and checks out the newest commit of the branch the submodule follows; with the system Git |
| **Add submodule…** | asks for the address and a folder (left empty, it gets the name of the repository), clones it and stages the folder and `.gitmodules`: commit them to keep the submodule |
| **Remove submodule…** | takes the folder and its entry in `.gitmodules` out and stages that. Commits made in the submodule stay in `.git/modules` |
| **Empty the folder…** | removes the files only (`git submodule deinit`); *Clone submodule* brings them back |

**About the newest commit.** The branch is the one named as `branch` in `.gitmodules`, else the default branch of its remote. The submodule then shows *other commit*: commit that change to
keep it, or choose *Update to the recorded commit* to go back. Files you changed are kept, and when a submodule has commits that are on no branch, nothing is moved and Stemma names it.

**Good to know**

- An address such as `../library.git` is relative to the one of this repository.
- Removing and emptying refuse when the submodule has changed or new files, unless you tick that they may go.
- The built-in Git cannot add a submodule where an earlier one was removed, nor remove one whose repository lies in its own folder (made by an old Git): it says so, and the system Git can.

> **Learn more:** [Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) (Pro Git) · [git submodule](https://git-scm.com/docs/git-submodule)

### Worktrees

(With the system Git, *Settings → Git*.) A worktree is a second working folder of the same repository with another branch checked out. It is useful when something urgent comes in between:

![One repository, two working folders](illustrations/worktrees.svg)

*Repository → Submodules and worktrees → Add worktree…* (or *Check out in a new worktree…* in the menu of a branch) asks for the branch, new or existing, and the folder, next to the
repository by default. The message offers to open it.

![Add a worktree](../screenshots/detail-worktree.png)

A repository with worktrees has a **Worktrees** section in the side panel: a double-click opens one as a repository of its own, the menu shows it in the file manager or removes it (the
branch stays).

- **Move worktree…** moves the folder with everything in it, also changes that are not committed. The new folder must not exist yet. A worktree with submodules cannot be moved.
- **Lock worktree…** keeps it from being moved, removed or cleaned up, by Stemma and by Git, until **Unlock worktree**; a reason is optional. Good for one on a disk that is not always
  connected.
- **Clean up worktrees…** (also in *Repository → Submodules and worktrees*) names the worktrees whose folder is *gone* and lets Git forget them. Their branches stay; locked ones are kept.

> **Learn more:** [git worktree](https://git-scm.com/docs/git-worktree)

### Git LFS

Git LFS (*Large File Storage*) keeps large files on a server of their own and only a small *pointer* in the history. It needs the system Git and the program `git-lfs`.

![A large file: the pointer goes into the history, the content to the LFS server](illustrations/git-lfs.svg)

*Repository → Tools → Git LFS files…* lists the files Git LFS tracks, whether their content is downloaded or only the pointer is there, and who holds a lock on them. Without `git-lfs` the
entry says what is needed.

![The Git LFS window with patterns, files and locks](../screenshots/59-git-lfs.png)

- **Track** a pattern such as `*.psd` or `video/**`: it is written to `.gitattributes`, and Git LFS is set up in this repository if it is not. The cross on a pattern ends it.
- **Also convert the files that are committed already** stages those files in their new form, for you to commit; files with changes that are not staged are left alone. Older commits stay as
  they are, so the history does not get smaller.
- **Set up Git LFS** is offered when the filters are missing in this repository; without them Git would store the contents itself. A hook of your own is not replaced: Git LFS then says what
  to add to it.
- **Download contents** gets everything that is only a pointer here; *Download the content* in the menu of a file gets that one.
- **Remove old contents** frees room on this computer: contents of older commits go when they are pushed and the server confirms that it still has them.
- **Locks.** A right click **locks** a file on the server, **unlocks** your own lock, or forces someone else's open (when the server allows it).

The built-in Git has no LFS window, but it uses the filters that are set up when it stages or checks out a file. If it cannot find `git-lfs`, staging such a file fails with a message, and
nothing wrong gets into the history.

> **Learn more:** [Git LFS](https://git-lfs.com/), where you can also download the program

## 9. Combining and rewriting history

| You want to | Use |
|-------------|-----|
| bring a finished branch into another one | [Merge](#merge) |
| put your commits on top of the newest state | [Rebase](#rebase) |
| tidy up your commits before you share them | [Interactive rebase](#interactive-rebase) |
| take over a single commit | [Cherry-pick](#cherry-pick-and-revert) |
| undo a commit that others have already | [Revert](#cherry-pick-and-revert) |
| move a branch back | [Reset](#reset) |
| get something back | [Undo and the reflog](#undo-and-the-reflog) |

**One rule:** rebase, squash, amend and reset replace commits by new ones. Do that with commits only you have. For commits that others work with, use merge and revert.

### Merge

Switch to the branch that should receive the changes, press **Merge** and choose the other branch. Stemma makes a fast-forward if it can, else a merge commit; the message can be edited.

![Before a merge, a fast-forward and a merge commit](illustrations/merge.svg)

![Merge a branch](../screenshots/41-repository-merge.png)

A merge that stops on conflicts stays *in progress*: a banner offers **Resolve…**, **Continue** (commit) and **Abort** ([section 10](#10-resolving-conflicts)).

> **Learn more:** [Basic branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) (Pro Git) · [git merge](https://git-scm.com/docs/git-merge)

### Rebase

A rebase replays your commits on top of another branch. The history becomes a straight line, but the commits are new ones:

![The commits of a branch before and after a rebase](illustrations/rebase.svg)

Right-click a branch and choose **Rebase … onto …**. You need a clean working tree. On a conflict, a banner offers **Resolve…**, **Continue**, **Skip commit** and **Abort**.

> **Learn more:** [Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing) (Pro Git), also about when not to · [git rebase](https://git-scm.com/docs/git-rebase)

### Interactive rebase

Right-click the oldest commit you want to change and choose the interactive rebase of the last commits. Choose for each commit what happens to it, move commits with the arrows, and press
**Start rebase**.

![Interactive rebase](../screenshots/48-interactive-rebase.png)

![What pick, reword, squash, fixup and drop do](illustrations/interactive-rebase.svg)

**Only squash?** *Squash the last N commits into one…* in the menu of a commit combines them with a message made from theirs.

> **Learn more:** [Rewriting history](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History) (Pro Git)

### Cherry-pick and revert

Both work on single commits and leave the others alone:

![Cherry-pick copies a commit, revert adds one that undoes another](illustrations/cherry-pick-revert.svg)

**Cherry-pick.** Select one or several commits and choose **Cherry-pick onto …**. They are copied on top of the current branch, oldest first, with author, date and message kept.

![The options of a cherry-pick](../screenshots/detail-cherry-pick.png)

- You can add the line `(cherry picked from commit …)`, **copy the labels**, or apply a single commit to the working tree only.
- A merge commit asks which parent's side to use.
- If a commit does not apply cleanly the series stops. Resolve the conflicts and choose **Continue cherry-pick**, **Skip commit** or **Abort**.

**Revert.** **Revert commit…** (or *Revert N commits…* for a selection) makes a new commit that undoes each selected one, newest first, with the message `Revert "…"`. A conflict is handled
like in a cherry-pick.

> **Learn more:** [git cherry-pick](https://git-scm.com/docs/git-cherry-pick) · [git revert](https://git-scm.com/docs/git-revert)

### Reset

*Reset … to here…* in the menu of a commit moves the branch to it. The dialog says how many commits and files are concerned, and explains the three kinds in plain words:

![The question before a reset](../screenshots/detail-reset.png)

![The three kinds of reset compared](illustrations/reset.svg)

**Throw away all changes** shows how many commits and files are lost and asks once more.

Every reset first makes a backup (*Settings → Git → Confirmations → Keep a backup before a reset or a discard*), and the toast has an **Undo** that brings everything back from it: the
branch where it was, and the files of a hard reset.

> **Learn more:** [Reset demystified](https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified) (Pro Git) · [git reset](https://git-scm.com/docs/git-reset)

### Undo and the reflog

**Undo.** *Repository → Undo last action…* takes back the last commit, amend, merge, pull, rebase, reset, cherry-pick or revert of the current branch: the branch goes back to where it was
before, after a question. Your local changes stay; if one of them would be overwritten, nothing is done (Git's `reset --keep`). It is offered only while the branch is still where that action
left it.

**Reflog.** *Repository → History → Show reflog…* lists every move of HEAD, newest first, with the action in words, the old and new commit and the time:

![The reflog](../screenshots/62-reflog.png)

A double-click shows the commit in the history. The context menu has *New branch here…* and *Reset … to here…*, which bring back a commit that no branch shows any more.

> **Learn more:** [git reflog](https://git-scm.com/docs/git-reflog) · [Revision selection](https://git-scm.com/book/en/v2/Git-Tools-Revision-Selection) (Pro Git)

### What did a rebase change?

(With the system Git.) When a branch was rebased, amended or force-pushed, Stemma compares the two versions commit by commit. You find it

- in the reflog: *Compare this version with the current one…*;
- in the menu of a commit, branch or tag: **Compare → Compare as two versions with HEAD…**;
- in the menu of a remote branch: **What did its last update change?…**;
- as **Compare** next to a backup.

The window marks every commit as *same*, *changed*, *only before* or *only after*, and a selected one is shown before and after, side by side.

- **Commits since** says where the two versions start (the upstream or the main branch is preselected, or their common ancestor).
- **Match loosely** pairs commits that changed a lot, for example one whose conflict you solved.

> **Learn more:** [git range-diff](https://git-scm.com/docs/git-range-diff)

### Remove something from the whole history

(With the system Git.) *Repository → History → Remove from history…* takes files or folders, a password or key, or an author's old name and e-mail address out of **every commit**. It uses
`git filter-repo`, the tool Git recommends, which is not part of Git: install it yourself (`brew install git-filter-repo` or `pip install git-filter-repo`); Stemma never installs it.

1. Choose what to do and press **Preview**: the commits and files concerned are listed.
2. Press **Create the rewritten copy**. Stemma copies the repository into a new folder next to it and rewrites the copy. **Your repository stays as it is.** Labels and notes follow the new
   commits.
3. Look at the copy (**Open the copy**). If you want the server to have the new history, press **Push to …** twice. The window names what is overwritten; a branch that has newer commits on
   the server is left alone.

A password or key that was ever pushed **must still be changed**: other clones, forks and pull requests on the server keep the old commits.

The copy does not have stashes, uncommitted changes, hooks or branches that exist only on a server, and signatures of commits and tags are lost.

> **Learn more:** [git filter-repo](https://github.com/newren/git-filter-repo) ·
> [Removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) (GitHub)

### Bisect: find the commit that broke something

(With the system Git.) Every test halves the commits in question, so even a thousand commits need only about ten tests:

![Three steps of a bisect](illustrations/bisect.svg)

1. Right-click a commit where it still worked and choose **Bisect: … is good, find what broke …**. Stemma checks out a commit halfway.
2. Test it and press **Good** or **Bad** in the banner above the history (**Skip** when it cannot be tested).
3. After a few steps Stemma names the first bad commit. **Stop and show it** goes back to your branch and selects that commit.

![A bisect in progress, with the banner above the history](../screenshots/67-bisect.png)

**Stop** ends the search at any time.

> **Learn more:** [Debugging with Git](https://git-scm.com/book/en/v2/Git-Tools-Debugging-with-Git) (Pro Git) · [git bisect](https://git-scm.com/docs/git-bisect)

### Patches

A patch is a commit as a text file, to send by e-mail for example.

- **Write.** *Save as patch…* in the menu of a commit (or of several selected commits) writes them as one patch file in the format of `git format-patch`, oldest first.
- **Apply.** *Repository → History → Apply patch…* applies a patch file to the working tree. With the system Git it can also apply it **as commits**, with their authors and messages
  (`git am`). A patch that does not fit changes nothing.

> **Learn more:** [git format-patch](https://git-scm.com/docs/git-format-patch) · [git am](https://git-scm.com/docs/git-am)

## 10. Resolving conflicts

### Why there are conflicts

Git compares both sides with their common start. What only one side changed is taken by itself. What both changed differently is a conflict, and you decide:

![Base, ours and theirs, and the result](illustrations/three-way-merge.svg)

A merge, rebase, cherry-pick or revert that cannot be done on its own leaves the files with conflicts marked **U**, and a banner says how many there are:

![A merge that stopped with a conflict](../screenshots/68-conflict.png)

### The merge tool

Open it with **Resolve…** beside the file, in the banner or in the menu of the file.

![The merge tool with one conflict](../screenshots/69-merge-tool.png)

1. **Choose a side** for each conflicting block: yours, theirs, both or the original. What was merged automatically is marked.
2. **Or edit the result** in the lower part.
3. **Mark as resolved** when no conflict is left. The file is staged.

When every file is resolved, press **Continue** in the banner (or **Commit** for a merge). **Abort** goes back to where you were.

- Move the window by its title bar and drag its edges or corners to change the size; Stemma remembers the size.
- **Resolve with AI** (optional) proposes a result; nothing is applied until you accept it.

> **Learn more:** [Advanced merging](https://git-scm.com/book/en/v2/Git-Tools-Advanced-Merging) (Pro Git)

### Your own merge tool

Choose it in *Settings → Merge tool*. The command can use `$BASE`, `$LOCAL`, `$REMOTE` and `$MERGED`. If the tool ends cleanly and no conflict markers are left, the file is marked as
resolved.

![The settings of the merge tool](../screenshots/19-settings-merge-tool.png)

### Solve a conflict once

(With the system Git.) Switch on *Repository settings → Conflicts → Remember how I resolve conflicts*. Git then records your solution and fills it in when the same conflict appears again, for
example in a repeated rebase.

Such a file says **Resolved from memory** and stays unstaged: look at it and press **Accept**. Its menu has *Show the conflict again* and *Forget the remembered resolution*; the settings page
has *Forget all resolutions*.

> **Learn more:** [Rerere](https://git-scm.com/book/en/v2/Git-Tools-Rerere) (Pro Git)

## 11. Stash

A stash puts your uncommitted changes aside, for example to switch branches.

### Put changes aside

**Stash** (toolbar, commit form or *Repository → Stash*) opens a dialog:

![The stash dialog](../screenshots/detail-stash.png)

- a **Message**, so you know later what is in it;
- **Include untracked files** (on by default);
- with the **system Git**: **Keep the staged changes in the index** and **Only the selected files** (the files ticked in the commit panel). The built-in Git cannot do these two and says so.

### Bring them back

Stashes are listed in the side panel with their **age**. A click opens one with its files and changes:

![A stash with its files and changes](../screenshots/66-stash.png)

| Button | What it does |
|--------|--------------|
| **Apply** | brings the changes back and keeps the stash |
| **Apply and remove (pop)** | brings the changes back and removes the stash |
| **Create branch…** | starts a branch with the changes |
| **Drop…** | removes the stash |

They are in the context menu too. If applying conflicts, the stash stays in place.

> **Learn more:** [Stashing and cleaning](https://git-scm.com/book/en/v2/Git-Tools-Stashing-and-Cleaning) (Pro Git) · [git stash](https://git-scm.com/docs/git-stash)

## 12. Git Flow

Git Flow is a branching model with a production branch (`main`), a development branch (`develop`), and short-lived branches for **features**, **releases** and **hotfixes**:

![The branches of Git Flow](illustrations/git-flow.svg)

- **main** holds only what was released. Every release has a tag there.
- **develop** collects what goes into the next release.
- **feature/…** begins at `develop` and goes back there when the feature is done.
- **release/…** begins at `develop`, gets the last corrections, and goes to `main` and `develop`.
- **hotfix/…** begins at `main` for something urgent, and goes to `main` and `develop`.

Git Flow suits software with versions, such as an application people install. For a website that is published many times a day, a single `main` with short feature branches is often
simpler.

> **Learn more:** [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/), the article by Vincent Driessen that started it, with a note on when to choose
> something else · [Gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) (Atlassian)

### Set up Git Flow

The **Git Flow** button opens a menu. In a repository without Git Flow it has one entry, **Set up Git Flow…**, which starts the wizard:

![The Git Flow wizard](../screenshots/47-git-flow-wizard.png)

It asks for the production and the development branch (the latter is created if it does not exist), the prefixes (`feature/`, `release/`, `hotfix/`, `support/`) and the version tag prefix
(`v`), and shows what will be written before you press the button. If a set-up is missing or half done, the wizard offers to complete it. Later, **Change Git Flow set-up…** at the bottom of the menu
opens the wizard again.

Stemma reads and writes the same configuration as the `git flow` command, so you can use both.

### Start and finish

![The Git Flow menu](../screenshots/detail-menu-git-flow.png)

| Action | What Stemma does |
|--------|------------------|
| Start feature | creates `feature/<name>` from `develop` and switches to it |
| Finish feature | merges it into `develop` (`--no-ff`) and deletes it; optionally squashes the commits |
| Start release | creates `release/<version>` from `develop` |
| Finish release | merges into `main`, tags it (`v<version>`), merges back into `develop`, deletes the branch |
| Start / finish hotfix | the same from and to `main`, and a release branch if one is open |
| Start support branch | creates `support/<version>` from a release you choose (a tag on `main`), to keep an older version alive; it is not merged back and has no finish |

If a conflict stops a finish, resolve it and finish again: Stemma resumes where it stopped.

### Defaults and the hint

*Settings → Git → Git Flow* has

- the names a new set-up starts with (development branch, the prefixes of features, releases, hotfixes and support branches, the version-tag prefix);
- whether the *Create repository* dialog sets Git Flow up by default;
- whether Stemma offers the set-up for a repository that has a development branch and `feature/`, `release/` or `hotfix/` branches but no Git Flow configuration. Such a repository shows a hint
  at the top of the side panel with **Set up…** and **Not for this repository** (remembered in the repository).

## 13. Files, file history and blame

### The files view

The tab **Files** in the side panel shows the tree of the repository as it is in the selected commit (or at HEAD). Click a file to see it:

![The file tree with a Java file](../screenshots/34-files-java-file.png)

Source files are shown with **syntax colours** (*Settings → Appearance → Source files*), a picture as a picture and a Markdown file rendered:

![A Markdown file, rendered](../screenshots/35-files-markdown-file.png)

Right-click for *Show history of this file* and *Blame*.

### The history of a file

*Show history of this file* (also for a folder) limits the history to the commits that changed it and **follows renames**. A bar above the list says so and has a button to take the filter away
again.

![The history of one file](../screenshots/38-file-history.png)

**Copy text.** The texts of the rows (subject, author, date, id), of the bar and of the details can be selected with the mouse (drag, or double-click a word) and copied with **Ctrl+C**.

- A click on a row still selects the row, a drag on any row selects text instead.
- A text that is too long for its column ends with “…”, and the copy has all of it.
- A redraw of the list, for example when new commits arrive, takes the selection away.

### Blame

The **Blame** switch above a file shows who changed which block of lines: the short commit id, the author and the date, and a colour bar (the newer, the warmer).

![Blame: lines 16 and 22 are from a later commit](../screenshots/detail-blame.png)

- A click on the gutter selects that commit in the history.
- The menu of a line offers **Blame the parent** (the version before that commit) and **Back**.
- **Ignore white space** leaves out changes of the indentation, and the revisions of `.git-blame-ignore-revs` can be left out too.
- Files over 1 MB or 20,000 lines are not blamed.

> **Learn more:** [git blame](https://git-scm.com/docs/git-blame)

### Moved and copied lines

A line that was moved shows the commit that moved it. The choice above the lines shows the commit that really wrote it instead:

| Choice | What it finds |
|--------|---------------|
| **As changed** | the commit that put the line where it is (the default) |
| **Moved lines** | also lines that were moved or copied within the file |
| **Moved and copied lines** | also lines from other files that were changed in the same commit |
| **Copied from any file (slow)** | also lines from files that did not change, for example when a new file began as a copy of another one. In a large repository this can take minutes; **Cancel** goes back to *As changed* |

- The tool tip at the left of a line says where the line was then: the line number and, if it came from another file, that file. **Blame the version before …** goes on in that file.
- Git does not follow very short lines (fewer than about 20 letters and digits within a file, 40 from another file), because they look alike everywhere.
- The choice holds for all files until Stemma ends. It needs the system Git (*Settings → Git*); with the built-in Git it is grey.

## 14. Overview and statistics

**Overview**, the toolbar button next to *Git Flow*, shows the name, the headline of the README, the location, the logo, the counts (commits, branches, tags, stashes, changed files), and the
branch and the remotes.

![The overview](../screenshots/37-overview.png)

### The statistics

Below are the statistics, for **All time**, **Last year** or **Last 90 days**:

- the **committers** with the number of commits (and their pictures, if you switched them on);
- **lines of code** in total, per file and per developer, and the number of files;
- the **languages and file types** as a table and a donut chart; pointing at a part or at a row highlights both;
- the **most modified files and folders**, and the **files that change together**.

![The languages of a repository](../screenshots/detail-languages.png)

The statistics cover the whole history of the checked-out commit. The **Commits** count at the top covers all branches and tags, so it can be higher. Files in `.stemma` are not counted.

### Export

**Export committers…** and **Export files…** write the tables as CSV, **Save as picture…** the statistics as shown as a PNG picture. The columns of every table can be arranged
[as in the history](#arrange-the-columns).

### Large repositories

The whole page is there from the start. The commits are read in the background, and the tables and charts fill in while that goes on (about every half second), with a counter and a **Cancel**
button above them. When you cancel, the figures so far stay, marked as not complete, with **Calculate again**.

Stemma keeps the statistics of each repository between runs (in the `cache` folder of its configuration), so the next time only the new commits are read; after a rebase the history is read
again.

## 15. Labels, users and author pictures

### Labels

Labels such as *Feature*, *Bugfix*, *Hotfix*, *Documentation*, *Refactoring*, *Test* and *Chore*, and your own, mark what a commit is about. They are shown as coloured chips in the history and in
the details, and you can filter with `label:name`.

![The label settings](../screenshots/17-settings-labels.png)

- **Switch them on** and define your own in *Settings → Labels*. Pick the colour of a label with the colour picker, or type its code `#rrggbb`.
- **Set them** in the commit form or in the details of a commit: click the chips that fit. Stemma proposes labels from the branch name (`bugfix/…`) and the files.

### Share labels with a team

The labels are not written into the commits: they are kept in a shareable **index file**, so a team can use the same labels without changing history. With *Keep a copy of the label index in each
repository* (or per repository under *Repository settings → Shared files*) Stemma also keeps `.stemma/labels.index` in the repository. Your colleagues then get the labels with Git, and nobody has
to deal with the file:

- Stemma stages it in the background when it changes, adds it to every commit and hides it from the lists of changed files.
- It tells Git to merge it line by line. The folder `.stemma` is left out of the statistics.
- Stemma never pushes it by itself.

Switch this off with *Settings → General → Manually commit the label index in the repository*: the file then shows up like any other file. See [label-index.md](label-index.md).

### Users

When one person committed with two e-mail addresses or spellings, the history and the statistics show them as two. Switch on the **user mapping** in *Settings → Users* to show them as one: the page
lists the identities found in the repositories and lets you assign them to a user.

![The user mapping](../screenshots/18-settings-users.png)

- A `.mailmap` can be honoured too.
- A copy of the mapping can be kept in each repository (`.stemma/users.tsv`, `.stemma/.mailmap`; only the people who appear in that repository).
- *Stemma should manage the mailmap file* puts the `.mailmap` into the repository root where Git reads it.

See [user-mapping.md](user-mapping.md).

> **Learn more:** [the format of .mailmap](https://git-scm.com/docs/gitmailmap)

### Author pictures

In *Settings → Appearance → Author pictures* you can show profile pictures from **Gravatar** and from **GitHub**. They are off by default, because they contact those services (Gravatar gets a hash of
the address, GitHub the id of a commit; never the address or the name). The picture and the name then link to the profile page.

## 16. AI helpers and Cowork

All AI features are **off by default**. Nothing is sent anywhere until you switch them on, and only when you press the button of a feature.

### Set up the AI

1. Open *Settings → AI* and switch the master switch on.
2. Choose the **provider**: Anthropic, an OpenAI-compatible service, the GitHub Copilot command line tool, a custom web service, or a **local tool** that you start from the command line and
   that reads the prompt from its standard input.
3. Enter the model and the key. The key goes into the encrypted secret store.
4. Choose which features to use.

![The AI settings](../screenshots/15-settings-ai.png)

### What is sent

- The page says for each feature what is sent.
- Files that match the **privacy patterns** and binary files are never sent.
- Secrets are masked, and a **log** shows every request.
- *Local only* mode accepts only tools and servers on your computer.

### What you can do with it

| Feature | Where |
|---------|-------|
| Describe the selected commit(s): headline, type, summary, files | the details of a commit, **Describe with AI** |
| Suggest the commit message from the changes | **Suggest message**, the button with the sparkle at the end of the summary field of the commit form (only there when the AI is on) |
| Suggest merge, squash and tag messages | **Suggest message** under the message fields of the merge dialog and of the Git Flow finish dialogs (squash message, tag message of a release or hotfix) |
| Estimate the labels of commits, suggest and preselect labels | context menu of commits; commit form |
| Generate the changelog of a release or of selected commits, update `CHANGELOG.md` | context menu of a tag or of commits; *Update the changelog with AI…* in the Git Flow finish dialog |
| Translate commit messages | context menu |
| Resolve a conflict | in the merge tool (**Resolve with AI**), or for a whole merge: **Resolve conflicts with AI** in the merge dialog; the files it resolved are written but not staged, and a summary offers to stage them |

While a request runs, the button that started it is locked and a spinner is shown; the answer can be copied.

![A generated changelog](../screenshots/changelog-dialog.png)

> **Learn more:** [Keep a changelog](https://keepachangelog.com/), what a good changelog has

### Cowork

When the AI is set up, a tab **Cowork** appears in the side panel. There you talk to the AI about your repository.

![Cowork: a question about the repository and its answer](../screenshots/cowork.png)

1. Write a question, or click a **ready-made prompt**: summarize the recent work, release notes, a pull request description, a stand-up, risky commits, the next version number, how to undo
   your last commit, and more. A click copies the prompt into the input field, where you can change it.
2. Press **Send** (Ctrl+Enter). **Stop** cancels.
3. **Copy** the answer as formatted text, or **export it as PDF**.

Each answer says what it was sent with. **Clear Chat** empties the conversation, so that the next question starts afresh.

**Your own prompts.** Save one with **Save as prompt…** and mark favourites with a star. Sending a question closes the panel of favourites.

**Data of the repository.** A prompt can ask for it by name; the contents of files are never sent:

| Placeholder | Stands for |
|-------------|------------|
| `{commits}` | the last 40 commits. `{commits:255}` gives the last 255 (as many as the history shows, at most 1,000) |
| `{changes}` | what has changed |
| `{tags}` | the tags |
| `{committers}` | the people who committed |
| `{branch}`, `{repo}` | the branch and the repository |

### Git commands from the AI

The AI may propose Git commands. Each one is shown as a card with the command and, when a command can throw away changes, change history or push, a warning.

**Nothing runs until you press the button on the card**, and there is no further dialog: read the command and its warnings first.

- **Run** shows the output in the card. The output is folded; click **Output** to read it.
- **Run and send the output to the AI** is the button when the AI needs the result to go on. It also sends the output, with your question and the answer so far, as a new request (secrets are
  masked and changes of files that are never sent are left out).
- **Cancel** discards the command.

**Limits.** Commands run with your system Git in the repository, without a shell, for at most 60 seconds. Pipes, redirections, options such as `-c` or `-C`, commands that start other
programs or an editor, and changes to the Git configuration are refused.

Switch this off with *Settings → AI → the AI may propose Git commands* (`ai.gitCommandsEnabled`, can be set by a company file).

## 17. Settings

*Stemma → Settings…* (**Ctrl+,**) has these pages. **Save** applies them, **Cancel** keeps the old ones.

| Page | What you can set |
|------|------------------|
| **General** | the project folder (where *Clone* and *New* put repositories), reload when the window is used, refresh when files change, log level (Info, Debug, Trace), **pull requests** on or off, **Git notes** (use them, and fetch and push them along), whether you commit the label index yourself, the update check, the *Buy me a coffee* link, the anonymous usage data |
| **Appearance** | language, theme, layouts, icons and colours ([below](#appearance)) |
| **Git** | which Git (built-in or system), your name and e-mail, commits (sign-off, signature), confirmations (discard, amend, hard reset, ignored files) and backups, push (force push, tags), fetch (prune, tags, automatic), the names of a new Git Flow set-up, the ignore file, the editors and history tools, more `git config` |
| **Accounts** | hosts with user name and token or password, or an SSH key ([below](#accounts)) |
| **AI** | the connection and the features ([section 16](#16-ai-helpers-and-cowork)) |
| **Messages** | the templates for commit and merge messages ([below](#message-templates)) |
| **Labels** | switch labels on, propose them in the commit form, the list of labels and their colours, the index file, a copy in each repository |
| **Users** | the user mapping, its file, a copy in each repository, the `.mailmap` |
| **Merge tool** | an external tool for conflicts |
| **Integration** | the terminal, the entry *Open with system editor* in the menu of a file (switch), the file manager, links to GitHub, GitLab and others |
| **Network** | proxy, certificates, SSH host keys |

![The Git settings](../screenshots/13-settings-git.png)

### Appearance

![The appearance settings](../screenshots/12-settings-appearance.png)

| Setting | Choices |
|---------|---------|
| Language | the language of the interface |
| Colour theme | Light, Dark, Automatic |
| Library layout | Cards, List + preview, Launcher ([section 3](#3-the-library-your-repositories)) |
| Open repositories | tabs at the top, or a [list at the left](#open-repositories-as-a-list) |
| Repository layout | details at the bottom, or an inspector on the right |
| Commit graph | curved or angular; the colours of the branches |
| Diff | unified or side by side |
| Icons | of the toolbar and the side panel, and of the menus: each colour or flat grey |
| Author pictures | from Gravatar and GitHub ([section 15](#author-pictures)) |
| Source files | syntax colours |
| Accent colour | from the palette, with the colour picker, or typed as `#rrggbb` |
| Branding | the colours and the logo of a company ([section 19](#branding)) |

![The history in the dark theme](../screenshots/49-history-dark.png)

### Open repositories as a list

*Settings → Appearance → Open repositories* chooses **Tabs at the top** (the default) or **List at the left**, which suits a wide screen with many repositories.

![The open repositories as a list at the left](../screenshots/65-repositories-list.png)

- The column at the left shows the **Library** first, then one row per open repository: its icon, its name, a **dot** when it has uncommitted changes, and a close button that shows when the
  mouse is over the row and on the selected row. It is there on the library page too.
- The tool tip of a row is the path of the repository.
- The **+** row at the bottom (*Open another repository*) goes to the library, like the **+** of the tabs.
- Drag the right edge of the column to change its width; Stemma remembers it. The title bar keeps only the logo and the buttons of the window.

### Message templates

A template fills an empty commit form, or proposes the message of a merge. A preview shows the result while you type.

![The message templates](../screenshots/16-settings-messages.png)

Placeholders are replaced when the template is filled in, and each one is a button under it:

| Placeholder | Gives |
|-------------|-------|
| `{branch}` | the name of the branch, for example `feature/ABC-12-search` |
| `{type}`, `{name}`, `{ticket}` | its parts |
| `{repo}`, `{date}` | the repository and the date |
| `{cursor}` | the place where the cursor waits for you |
| `{select(FEATURE, BUGFIX, HOTFIX)}` | a word to choose |

Functions change a text: `uppercase()`, `lowercase()`, `capitalize()`, `trim()` and `words()`, which makes words of a branch name. An example: `uppercase({type}): words({name})`.

### Accounts

Add an account per host (`github.com`) in one of three ways:

- the user name and a **personal access token** (for GitHub, create it in the account settings of the service);
- the path of an **SSH key**;
- [sign in with the browser](#sign-in-with-the-browser).

![The accounts](../screenshots/14-settings-accounts.png)

Choose in the repository settings which account a repository uses.

**Create an SSH key.** *Create SSH key…* makes a new key on this computer (Ed25519, or RSA for older servers), protected by a passphrase if you give one, adds it as an account and shows the
**public key**: *Copy* it into your account on the service, whose page Stemma opens if you like. *Public key…* beside an account shows it again. A key file is never replaced.

> **Learn more:** [Personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) and
> [SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) on GitHub

### Sign in with the browser

*Sign in with the browser…* needs no access token for **GitHub** and **GitLab**:

![The code for the sign-in with the browser](../screenshots/57-sign-in.png)

1. Stemma shows a short code and opens the page of the service.
2. Sign in there, enter the code and allow the access.
3. The account appears by itself and works for Git and for pull requests.

Stemma never sees your password. It asks for access to all repositories you can reach (GitHub: `repo` and `workflow`; GitLab: `api` and `write_repository`), which you can take back at any
time on the page of the service. Tokens that expire are renewed by themselves; an account that *has to sign in again* says so in the list.

**A server of your own** (GitHub Enterprise, GitLab 17.2 or newer) needs an OAuth application registered there with the *device flow* switched on. Enter its host and its client id, which your
administrator knows.

| Service | Setting of the OAuth application |
|---------|----------------------------------|
| GitHub Enterprise | *Enable Device Flow* |
| GitLab | *Device authorization grant* on and *Confidential* off |

> **Learn more:** [OAuth apps on GitHub](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps) ·
> [OAuth applications on GitLab](https://docs.gitlab.com/integration/oauth_provider/)

### Master password and keychain

The **master password** protects the encrypted secret file, which holds your tokens, passwords and keys.

**Unlock with the keychain of this computer** (below the master password) is **on by default** and saves typing it. As soon as you have set the master password, or typed it once, the key of the
secret file, not the password, is put into the keychain of your system. The secrets themselves stay in the encrypted file.

| System | Where the key is kept |
|--------|-----------------------|
| macOS | the keychain |
| Windows | the data protection of Windows |
| Linux | the Secret Service (GNOME Keyring, KWallet); needs the program `secret-tool` |

- **On a shared computer** think about it: the key is then protected only by your login there, and other programs that run under your user name may be able to read it.
- With the configuration folder on another computer, or after **Lock**, Stemma asks for the master password as before.
- Switching the setting off removes the key, and Stemma remembers your choice; you can also switch it off before you set the master password.
- Keep the master password in a safe place all the same: you need it to change it, after **Lock**, and on another computer.

### Updates

Once a day, a few seconds after the start, Stemma reads one small file of its public repository (`latest.json`) that names the newest version; when it is newer than yours, a message offers
**Update…**. Nothing about you or your computer is sent.

![The offer of a new version](../screenshots/60-update.png)

*Update…* shows what is new since your version, with the **Release page** and **Update now**. Nothing is loaded or installed before you press *Update now*. Then Stemma

1. loads the archive for your system from the release on GitHub, with the progress and *Cancel* (*Hide* lets it go on in the background), and compares it with the checksum of the release;
2. unpacks it beside the installed version, which is not touched, and asks for the restart. *Later* is fine: *Check for updates* and the next start ask again;
3. closes with **Restart now**, puts the new version in place and starts it. The old version is kept until the new one shows its window, and is put back if anything goes wrong.

**What stays.** Your settings, the library, the log files and every file Stemma does not know, also the options for Java you added to the native application.

**When it cannot work**, Stemma refuses and says why: a folder that may not be written, no room on the disk, Stemma open more than once from the same folder, a Git operation that runs, a
development build, the universal jar.

**By hand** always works: unpack the new version and copy the folder `config` of the old one into it.

**Settings.** *Help → Check for updates* looks at once. *Settings → General* switches the daily look off or names another address; *Offer to install a newer version* there switches the update from
inside off, and the message then only leads to the release page. Development builds do not look by themselves.

### Anonymous usage data

Stemma asks once, at the first start (and once after an upgrade from a version that did not ask), whether it may count itself. It is **off until you say yes**. If you do, it sends one small
message once a day:

| Sent | Not sent |
|------|----------|
| a **random installation id** | names |
| the **version** and the **build number** (shown in *About*) | repositories and files |
| | anything about your computer, or about what you do in Stemma |

The server adds the date and the **country**, which it finds from the IP address of your computer. The application does not store the address; the web server's log keeps it for 30 days. The
author uses the data to see how many installations are active, in how many countries and on which versions. Everything is described on the
[privacy page of the website](https://www.bastgen.info/stemma/privacy.html).

*Settings → General → Anonymous usage data* switches it on or off at any time, shows the id, and has **Reset id**, which makes a new random id. The old one stays on the server until it is deleted
after about 13 months, or on request: send the id to the contact address on the privacy page.

**For administrators.** The address of the server can be changed in the settings file (`telemetry.url`), for a server of your own; only `https` addresses are used. A company can switch the data off for
every installation with the system property `-Dstemma.telemetry=off` or the environment variable `STEMMA_TELEMETRY=off`; the check box is then greyed out and the question is not asked.

## 18. Repository settings

The **Settings** button of the toolbar (or *Repository → Repository settings…*) is for one repository.

![Repository settings](../screenshots/42-repository-reposettings.png)

| Page | What you can do |
|------|-----------------|
| **Remotes** | add, edit, rename and remove remotes |
| **Ignore rules** | edit `.gitignore` and `.git/info/exclude` |
| **Attributes** | edit `.gitattributes`, `.git/info/attributes` or your own attributes file for all repositories ([below](#attributes)) |
| **Git configuration** | change the Git configuration of this repository or of all your repositories ([below](#git-configuration)) |
| **Conflicts** | remember how conflicts are resolved, or forget it all ([section 10](#solve-a-conflict-once)) |
| **Author & access** | the name, e-mail address and account used for this repository |
| **Logo** | see the logo Stemma found, **Choose file…**, or **Search automatically** |
| **Shared files** | whether Stemma keeps a copy of the label index (`.stemma/labels.index`) and of the user mapping (`.stemma/users.tsv`, `.stemma/.mailmap`) in this repository, and whether it manages the `.mailmap` in the root |
| **Pull requests** | whether the side panel of this repository has the tab of the pull and merge requests |
| **Notes** | whether the history marks commits with Git notes and offers the notes panel for this repository ([section 4](#git-notes)) |
| **Backups** | the backups made before a reset and a discard: restore or delete them (they are removed after 30 days) |

For *Shared files*, *Pull requests* and *Notes*, **Default** follows the settings of Stemma, **Yes** or **No** decides for this repository.

![Another author and account for one repository](../screenshots/44-repository-settings-author-access.png)

![The backups of a repository](../screenshots/46-repository-settings-backups.png)

### Attributes

Attributes tell Git how to treat files: their line endings, how to compare and merge them, which ones Git LFS keeps.

![The rules of the attributes files](../screenshots/56-repository-settings-attributes.png)

**Choose which file you edit:**

| Choice | File |
|--------|------|
| **Shared** | `.gitattributes`, commit it like any file |
| **This computer** | `.git/info/attributes` |
| **All my repositories** | the file `core.attributesFile` names |

**Each rule is a row** with the pattern and, to pick from, the kind of content (automatic, text, binary), the line endings (LF, CRLF) and *Extras*: do not show a diff, merge by keeping both
sides, leave out of archives, store with Git LFS. A rule with other attributes is shown as it is, with *Edit as text*; **Text** shows the whole file. Comments and lines you do not touch stay
exactly as they were.

- **Try a file** shows which attributes Git gives a path.
- **Apply line endings to committed files** stages the files whose line endings change, for you to check and commit.

> **Learn more:** [gitattributes](https://git-scm.com/docs/gitattributes)

### Git configuration

Choose **This repository** or **All my repositories**.

- **Common** has name, e-mail, line endings, pull, push, fetch, merge and rebase settings, your ignore file and aliases; each says which value is in effect and where it comes from.
- **All entries** is a table of every key, value, scope and file, with a search; click a row to change or remove it. A key with several values takes one value per line. Values from included
  files are shown but not changed.

**Safety.** Keys that make Git run a program need a second press (*Set anyway*). Before the global file is changed, a copy is put into the `backups` folder of Stemma's configuration. Nothing is
written until you press **Save**.

The pages *Attributes* and *Git configuration* can be switched off under *Settings → Git → Editors*. The history tools (branches without history, remembered resolutions, comparing two versions,
removing from the whole history) have their switches under *Settings → Git → History tools*.

> **Learn more:** [git config](https://git-scm.com/docs/git-config) with the list of all keys

## 19. Teams and companies

### Branding

*Settings → Appearance → Branding* sets one to three company colours (typed as `#rrggbb` or chosen with the picker beside each field), the company name and web address, and a logo. They show on
the library page and in the window title; the brand colour becomes the accent.

![The library with the colours and the logo of a company](../screenshots/library-branding.png)

A **branding file** (`branding.json`) in the configuration folder is loaded at every start, so one file can give a whole team the same look. *Import* and *Export* are on the same page. See
[branding-file.md](branding-file.md).

### Shared labels and users

The label index and the user mapping are files; put them on a shared drive and point *Settings → Labels* and *Settings → Users* to them.

### Company settings

An administrator can put a `company.json` in the configuration folder (or name it with `STEMMA_COMPANY_FILE` / `-Dstemma.company.file`). It gives

- **defaults** for the settings, used until the user changes them;
- **locks**: a locked setting shows *Set by your company* and cannot be changed;
- the branding, the labels of the company (as a start or as the only labels) and extra prompts for the Cowork view.

The first page of *Settings* says who manages the settings and how many are locked. Git settings are defaults only, and personal or secret settings and the consent to usage data cannot be set.

**Bring the file in.** The welcome screen offers *Select company file…* when no company file is in use; the chosen file is checked and copied to the configuration folder. A damaged file is reported
once and ignored.

**Write the file.** It may contain `//` and `/* */` comments. [company.template.json](company.template.json) lists every possible entry, all commented out, as a start; see also
[company-settings.md](company-settings.md) and the example [company.example.json](company.example.json).

### Portable settings

Set `STEMMA_CONFIG_DIR` (or `-Dstemma.config.dir=…`) to put the configuration folder elsewhere, for example on a read-only installation or a USB stick.

## 20. Where Stemma keeps its files

Stemma writes only to its own folders:

| Folder | Content |
|--------|---------|
| `config/` (in the application folder; `stemma-config` next to the runnable jar) | `settings.properties`, the library, `branding.json`, the encrypted secrets, the label index, the user mapping, `prompts/`, `avatars/`, `ai-cache/`, `cache/` (statistics), `backups/` (copies of your Git configuration) |
| `logs/` | one file per day, `stemma-YYYY-MM-DD.log`, kept 31 days |

Both can be moved with `STEMMA_CONFIG_DIR` and `STEMMA_LOG_DIR`.

### The About dialog

**About → System** has the version, the Git backend and the folders, to copy into a bug report:

![The version, the Git backend and the folders](../screenshots/07-about-system.png)

**About → Logs** shows the log with a filter and a search, errors in red and warnings in orange:

![The log with its filter](../screenshots/08-about-logs.png)

## 21. Keyboard shortcuts

On macOS it is **Cmd** instead of **Ctrl**.

| Keys | Action |
|------|--------|
| **Ctrl+Shift+P** or **Ctrl+K** | Command palette: find and run anything ([below](#the-command-palette)) |
| **Ctrl+,** | Settings |
| **Ctrl+O** | Open a repository |
| **Ctrl+Shift+N** | New repository |
| **Ctrl+Shift+C** | Clone a repository |
| **Ctrl+Shift+F** | Search in the files of the selected commit |
| **Ctrl+S** | Save the note in the notes panel |
| **Ctrl+R** | Reload |
| **Ctrl+Q** | Quit |
| **Ctrl+Enter** | Send in Cowork |
| **Ctrl+C** | Copy the selection in a file view |
| **Esc** | Close a dialog or the welcome screen |

The keys for picking lines in a diff are in [section 6](#commit-a-part-of-a-file), those for pictures in [section 5](#compare-pictures).

### The command palette

*View → Command palette…* is one field that finds actions, the pages of the repository, Git Flow, branches (Enter switches to the branch), tags (Enter shows the commit), the other repositories of
the library and the pages of the settings.

![The command palette](../screenshots/53-command-palette.png)

- **A few letters are enough:** *new br*, *nwbr* and, in every language of the interface, the English words find *New branch…*.
- The arrow keys choose, **Enter** runs the choice, **Esc** closes. The keys of an action are shown beside it.
- Only what can be done now is listed; the palette does not open over another dialog.

## 22. When something goes wrong

| What you see | What to do |
|--------------|------------|
| A button is disabled or says *Commit or stash your changes first* | Some actions (rebase, switching branches with conflicting changes) need a clean working tree. Commit, or [stash](#11-stash) |
| A push is rejected | Pull first, or use a force push with lease if you rewrote published commits ([section 8](#a-rejected-push)) |
| *Authentication failed* | Check the account in *Settings → Accounts* and, for GitHub, that the token has the right to write to the repository |
| The view is out of date | Press **Ctrl+R**, or switch on *Refresh when files change* |
| Something does not work with the built-in Git | Try the system Git in *Settings → Git*; some functions, such as stashing selected files, need it |
| You lost work after a reset or discard | Look for the **Undo** in the toast, or in *Repository settings → Backups*; commits are also in the [reflog](#undo-and-the-reflog) |

### An entry of a menu is grey

Something it needs is missing. In a context menu, rest the mouse on the entry to read what.

| Entry | Needs |
|-------|-------|
| worktrees, bisect, comparing two versions, Git LFS, removing from the history, the folders of a partial copy | the system Git (*Settings → Git*) |
| *Git LFS files…* | also the program `git-lfs` |
| *Remove from history…* | also `git filter-repo` |

After you have installed a program, use the window of Stemma again: the entry comes back within a minute.

> **Learn more:** [Download Git](https://git-scm.com/downloads/)

### Stemma is slow or uses a lot of memory

Stemma may use up to **half of the memory** of the computer for its data (Java's own default is a quarter), with the collector that pauses least (`-XX:MaxRAMPercentage=50 -XX:+UseG1GC`), and gives
free memory back to the system after a minute without activity. This is plenty for several big repositories at once.

The Overview statistics of a long history are the biggest item. A tab that was not shown for 5 minutes lets go of them (a calculation that is still running is finished first), and they are calculated
again, from the copy on disk, when the tab is shown.

**Change the memory**, for example on a computer shared with other programs. There is no setting in the dialog for it:

- **With the start scripts**, set `STEMMA_OPTS`, e.g. `STEMMA_OPTS="-Xmx3g"` (a limit of 3 GB).
- **The native application** keeps its options in a text file next to its program, section `[JavaOptions]`. Add a line `java-options=-Xmx3g` (a later line wins).

| System | File with the options |
|--------|-----------------------|
| macOS | `Stemma.app/Contents/app/Stemma.cfg` |
| Windows | `Stemma\app\Stemma.cfg` |
| Linux | `Stemma/lib/app/Stemma.cfg` |

Another garbage collector needs `-XX:-UseG1GC` before it (for example `-XX:-UseG1GC -XX:+UseZGC`), otherwise Java stops with "Multiple garbage collectors selected".

### Report a problem

Use *About → System → Copy to clipboard* and the log, and open an issue on [GitHub](https://github.com/jbastgen/stemma/issues). The system page contains no repository names, only the folders of the
configuration and the logs.
