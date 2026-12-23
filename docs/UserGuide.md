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

**Install.** Download the archive for your system from the [releases page](https://github.com/jbastgen/stemma/releases) (`stemma-<version>-<platform>.zip`
with `linux`, `linux-aarch64`, `mac`, `mac-aarch64` for Apple silicon, or `win`), unpack it anywhere and start:

| System | Start |
|--------|-------|
| macOS | `Stemma.app` (the first time see below) |
| Windows | `Stemma\Stemma.exe` |
| Linux | `Stemma/bin/Stemma` |
| Any system with Java 21 | `bin/stemma` or `bin\stemma.cmd` |

**The first start on macOS.** Stemma is not notarised by Apple, so macOS blocks the first start and only offers *Done*. Then open *System Settings → Privacy & Security*, scroll
down to *Security*, press **Open Anyway** beside Stemma and confirm. The button is there for about an hour after the blocked start. On macOS 14 and older a
right click on `Stemma.app` and *Open* is enough.

The application has its own Java runtime, so Java does not have to be installed. Stemma is **portable**: it keeps its settings, the list of repositories
and its logs in one folder next to the application and writes nothing to your home directory (see [section 20](#20-where-stemma-keeps-its-files)).

**First start.** A welcome screen appears:

![The welcome screen](../screenshots/01-welcome.png)

It names the three things worth doing first, none of them required:

1. **Git.** Stemma works at once with its built-in Git. If you prefer the Git that is installed on your computer (version 2.30 or newer), open *Settings → Git*
   and choose *System git installation*. Enter your **name and e-mail address** there too, if your own Git configuration has none.
2. **AI** (optional). Everything that uses an AI service is off until you switch it on in *Settings → AI*; see [section 16](#16-ai-helpers-and-cowork).
3. **Your projects.** Add repositories to the library ([section 3](#3-the-library-your-repositories)).

Press **Start using Stemma** (or Esc). The welcome page can be shown again from *About → Open the welcome page…*.

**One question.** After the welcome screen Stemma asks, once, whether it may send **anonymous usage data** (see [section 17](#17-settings)). The two buttons are
equal; closing the window counts as *No*; nothing is sent before you say yes.

## 2. The window

At the top are the **tabs**: *Library* and one tab for every open repository; the **+** adds a repository, the two buttons on the right open *About* and
*Settings*. With many repositories you can show them as a **list at the left** instead (*Settings → Appearance → Open repositories → List at the left*, see below).
Under it is the **menu bar** (on macOS the system menu bar): *Stemma* (About, Settings, Quit), *Repository* (New, Clone, Open and the actions of
the open repository; what is not needed every day is in the submenus *Remotes*, *History*, *Submodules and worktrees* and *Tools*), *View* (themes and Reload) and *Help* (FAQ, the website, updates). Every entry has the icon its action has in the context menus;
the icons are in colour or grey (*Settings → Appearance → Icons in the menus*).

All **dialogs** work alike: the title and a cross at the top, the buttons in the lower right corner. Drag a dialog by its header to see what is under it, and
drag its edges or corners to make it bigger. *Esc* and the cross close it.

A repository has:

![A repository: toolbar, side panel, history and the commit form](../screenshots/22-history-light.png)

- the **toolbar** with the name and the branch, and the buttons **Commit, Pull, Push, Fetch, Branch, Merge, Stash, Discard, Tag, Git Flow, Overview, Settings**, **Finder**
  (shows the folder in the file manager), **Terminal** and a **filter** field. In a narrow window the buttons that matter least move into a menu;
- the **side panel** on the left with *Branches*, *Remotes*, *Tags* and *Stashes*, and at its bottom the tabs **History** and **Files**, plus **PRs** (or **MRs**) with a
  remote on a service with pull requests (GitHub, GitLab, Bitbucket, Azure DevOps, Gitea, Forgejo) and **Cowork** when the AI is set up;
- the **history** in the middle: the graph with the commits;
- below it, the **changed files** and the **details** of the selected commit, or, for the first row, the **commit form**.

The panels can be resized by dragging their edges; Stemma remembers the sizes and the size of the window.

## 3. The library: your repositories

The first tab lists every repository you have added.

![The library as cards](../screenshots/02-library-cards-light.png)

**Add a repository**

- *Repository → Open…* (**Ctrl+O**) chooses a folder: a Git repository is opened, any other folder is searched for repositories (see below).
- *Repository → Clone…* (**Ctrl+Shift+C**) copies a repository from a web or SSH address into a folder you choose. For a large repository the
  dialog has three options: **Only the last commits** (a number, for a *shallow* clone without the older history), **Download the contents of old
  files only when they are needed** (a *partial* clone: all commits, but old file contents arrive when you look at them) and **Only these
  folders** (a *sparse checkout*: the named folders and the files at the top level, separated by spaces or commas). The last two need the
  system Git (Settings → Git); with JGit the dialog shows only the first. What such a copy contains can be changed later: *Repository → Tools → Partial copy…* fetches more
  commits or the whole history of a shallow clone (of the branches that were cloned), and with the system Git sets the folders, one per line (empty: all of them).
  Changed files in a folder that is left out stay where they are, and a mistyped folder is refused.
- *Repository → Clone list…* (also **Clone list…** in the library) clones several repositories at once. Paste their addresses, one per line,
  and choose the folder they go into; each repository gets a folder of its own there. Before you start, the window shows for every line where
  it goes, or why it is left out (not a repository address, listed twice, or the folder exists and is not empty). Empty lines and lines that
  start with `#` are skipped, and a leading `git clone` or list marker is ignored. The repositories are cloned one after the other with the
  full history; a failure does not stop the others, and **Cancel** stops after the current one. They are added to the library without opening tabs.
- **Open a folder with many repositories.** When the folder you choose with *Open…* is not a repository itself, Stemma searches all its subfolders
  for repositories. A small window counts what it finds and has **Cancel**. Then a list shows every repository by its path below the folder, with a
  check box each; **All** and **None** tick or untick them all, and a repository that is in the library already is marked *already in the library*
  and not ticked. **Open N repositories** adds the ticked ones to the library and opens a tab for each. The search does not go into a repository it
  found, and skips `.git` and `node_modules` folders, folders it cannot read and symbolic links. When it finds nothing, the folder is handled as before.
- *Repository → New…* (**Ctrl+Shift+N**) creates a repository. The dialog asks for the **name**, the **location**, the **default branch** (`main`) and whether to
  **use Git Flow** at once, and shows the full path of the new folder. The buttons **Open**, **Create** and **Clone** at the top right of the library do the same.
- **Drag a folder** from the file manager onto the library. A folder that is a repository is opened. Any other folder is searched for repositories
  like in *Open…* above; you can drop several folders at once and get one list. The home folder and the root of a disk are not searched. When no
  repository is found, a folder that is not a repository yet is offered for initialisation. With several dropped folders, a plain folder that finds
  nothing is skipped when the other folders do find repositories.

![Create a repository](../screenshots/10-create-repository.png)

**Use the library.** Click a card or a launcher row to open the repository in a tab; in the list layout a click shows the preview and a double-click opens it. The search
field filters by name and path. The repository you **used last is at the top**: opening one, or going back to its tab, moves it there. The layout can be changed
in *Settings → Appearance → Library*:

| Layout | What it is |
|--------|------------|
| Cards | a tile per repository with the branch, ahead/behind, changed files and last change |
| List | a list on the left and a preview of the selected repository |
| Launcher | the ways to add a repository on the left, and one compact row per repository on the right, to open them quickly |

![The library as a list with a preview](../screenshots/05-library-list-light.png)

Removing a repository from the library does not touch the folder on your disk.

## 4. Reading the history

Open a repository. The first view is **History**.

![History with a selected commit](../screenshots/23-history-commit-selected.png)

- **The graph.** Every commit is a dot; lines connect it with its parents. Branch names and tags are chips next to the message (the branch you are on is
  filled). Every kind of branch has its colour: **main** and **master** red, **develop** black (grey in the dark
  theme), **feature/** branches shades of blue and green, **release/** purple and **hotfix/** yellow; a branch keeps its shade. A merged branch that was
  deleted is recognised by the message of its merge. Change the colours, or remove the rules, in *Settings → Appearance → Graph colours*.
- **The first row** is the **working tree**: the changes you have not committed yet.
- **Arranging the columns.** **Right-click the column titles** to choose which columns are shown, and **drag a title** to another place to move its
  column. The graph always stays at the left. *Reset columns* in that menu goes back to the default. Your arrangement is remembered, also after a
  restart, and applies to every repository. The tables on the *Overview* work the same way.
- **How big was a commit?** Two more columns are **off at first**; switch them on with a right-click on the column titles. **Changed files** shows how
  many files the commit added in green, modified in grey and deleted in red (*+2 / 5 / −1*; the tooltip says it in words), **Lines changed** the lines it added in green and removed in
  red (*+172 / −29*). A merge is compared with its first parent, as in its details; a renamed file counts as one deleted and one added; a binary file has no lines. The numbers
  are read only while their column is displayed and only for the commits on screen, so they appear a moment after you scroll. In a narrow window these columns
  are left out together with the short id, and nothing is counted.
- **The note column** marks the commits that have a Git note (see *Git notes* below).
- **The columns** show the author, the **date with the time** of the commit (*Today 13:48*, *Yesterday 09:05*, *Nov 14 17:30*, *Nov 14, 2025 08:00*) and the short id.
- **Select a commit** to see its changed files and its details below: the full message, the author (with picture if you switched them on), the id, the
  parents and the labels. Click a file to see its diff ([section 5](#5-looking-at-changes)).
- **Select several commits** with **Ctrl-click** (single) and **Shift-click** (range). Stemma then shows all their messages and the **combined changes**.
- **Filter.** Type into the filter field of the toolbar to find commits by text, author or id; `label:bugfix` finds a label ([section 15](#15-labels-users-and-author-pictures)).
  `changes:parseConfig` finds the commits whose changes added or removed that text (Git's pickaxe, `git log -S`; the case counts).
- **Search in files.** *Repository → Search in files…* (Shift+Ctrl/Cmd+F) finds a text in the files of the selected commit (or HEAD), as you type;
  a double click opens the file in the *Files* view.
- **Side panel.** A click on a branch selects its latest commit in the history, a double-click **checks the branch out**; the context menu of a branch, a tag or a
  remote starts with its name and offers what fits: switch, merge, rebase, rename, delete, push, reset, open on the web.
- **Right-click a commit** (its menu starts with the short id and the subject of the commit) for what can be done with it: cherry-pick, revert, reset the branch to it, squash the last commits, amend the last one, open on the
  web, generate a changelog, and the AI entries.

**Git notes.** A note is a text attached to a commit without changing the commit: a review remark, a ticket number, a test result. A column
of the history marks the commits that have one; a click on the mark opens the note. The **notes panel** is the narrow strip at the right of the
window: click it and the panel slides in from the right, click the arrow or the cross and it slides out again. Drag its left edge to make it
wider.

![The notes panel with the note of a commit](../screenshots/54-notes-panel.png)

- The panel shows the note of the selected commit. A note that looks like **Markdown** is shown formatted; *Edit* switches to the text.
- Write or change the text and press **Save** (or **Ctrl+S** / **⌘S**): the note is committed to the notes of the repository. Saving an empty
  text removes the note. With **Push the note** ticked, saving also sends the notes to the remote of the branch.
- **Namespace** chooses between several kinds of notes (`refs/notes/commits` is the usual one). Type a new name to start another one.
- An unsaved text stays with its commit while the repository is open.
- *Add note…* and *Show note* are in the menu of a commit, and the filter field finds commits by the text of their notes too.
- **Sharing.** Git does not transfer notes by itself. Stemma fetches and merges them with *Fetch* and *Pull* and sends them with *Push*, including
  notes written earlier with other tools; when two people changed the same note, both texts are kept. A new clone gets them with its first fetch.
  Amending, squashing and rebasing take the notes along; cherry-picking and reverting do not.
- Switch notes off under *Settings → General → Git notes*, or for one repository under *Repository settings → Notes*; the sharing has its own
  switch in the settings. A note larger than 1 MiB, or one that is not text, can only be read.

The history follows changes made outside Stemma (a commit in a terminal, a checkout, a pull). With *Settings → General → Refresh when files change* on, you
do not have to press anything.

## 5. Looking at changes

Click a changed file (below the history) to open its **diff**. A bar at the top shows the file, the comparison (for example `593c220 → 321e31f`), the number of
added and removed lines, **Wrap lines**, the amount of **context**, **Unified** or **Split**, and arrows to the previous and next file. **History** (top left)
goes back.

![A unified diff](../screenshots/25-diff-java-unified.png)

![The same change side by side](../screenshots/26-diff-java-split.png)

- **Unified** shows the old and the new line in one column, **Split** puts the old text on the left and the new on the right. Each side scrolls on its own
  sideways, and both move together up and down.
- **Context** is the number of unchanged lines around a change: 0, 1, 3 (the default), 5, 10, 25 or all lines. Hunks can be staged with 3 lines of context.
- **Wrap lines** breaks long lines instead of scrolling.
- **New and deleted files** show all their lines as added or removed.
- **Syntax colours.** Keywords, strings, comments, numbers and types of the common languages are coloured in both layouts and in the merge tool, as in the
  *Files* view (*Settings → Appearance → Source files* switches them off). Each hunk is read on its own, so a comment that started before the hunk is
  not known; diffs of more than 20,000 lines and lines of more than 2,000 characters stay plain.

![A picture before and after the change](../screenshots/28-diff-picture-before-after.png)

**Pictures.** A PNG, JPEG, GIF or BMP file shows the picture **before and after** with its size in pixels and bytes. Pictures larger than 20 MB, and file
formats Stemma cannot draw (for example WebP, TIFF and SVG), show a note or the text diff. The bar above the pictures chooses how they are compared:

- **Side by side** shows both next to each other; they zoom and move together.
- **Swipe** puts the new picture over the old one, with a line between them: the old picture is at its left, the new one at its right. Drag the line, or
  move it with the arrow keys.
- **Overlay** lays the new picture over the old one; the slider between *Before* and *After* sets how much of it is seen.
- **Difference** marks the changed pixels in pink, on a faint grey picture of what is the same, and says how many there are. A small change of the colour is
  paler than a large one. It is not available for pictures of more than 25 million pixels.

![The old and the new picture with the swipe line between them](../screenshots/58-diff-picture-swipe.png)

Pictures of different size are aligned at the top left. Your choice is kept for the next picture until you quit Stemma; an added or deleted picture has
only the zoom.

**Fit** shows the whole picture (a small one is not enlarged), **100 %** its own size, and the plus and minus buttons go in steps up to 3200 %, where every
pixel stays a sharp square. Ctrl with the mouse wheel and a pinch on the touchpad zoom as well. Drag the picture to move it, or use the wheel. With the
keyboard, once the picture has the focus: `+` and `-` zoom, `0` fits, `1` is 100 %, the arrow keys move.

**Markdown.** The diff of a `.md` file has the tabs **Text** and **Preview** at the bottom; the preview is the rendered document. A link opens in your
browser only when you click it.

**Compare two points.** Right-click a commit, a branch, a remote branch or a tag and open **Compare**: *Pick to compare* remembers it as the first
side; the same menu of another commit, branch or tag then offers *Compare with …*. *Compare with HEAD…* and *Compare with the working tree…* need no
first pick, and with exactly two commits selected *Compare the two selected commits…* is in the menu. A window opens with the **files that differ**
on the left (a click shows the diff of one on the right) and the commits that **only one side has** (*Only in A*, *Only in B*; a double click shows the
commit in the history). **Since they diverged** compares from where the two went apart (what the second side did on its own; the default for branches
and tags), **The two tips** compares the files of one with the files of the other. The window can be moved and resized and keeps its size.

![Two releases compared](../screenshots/55-compare.png)

**Open a file.** Right-click a file for *Open with system editor* (the program your system has registered for the type of the file), *Show in file manager*, *Show history of
this file* and *Blame*. For a file of an old commit a read-only copy is opened.

## 6. Making a commit

Select the first row of the history (**Uncommitted changes**). Below it are the changed files on the left and the **commit form** on the right.

![The working tree and the commit form](../screenshots/24-history-working-tree.png)

1. **Choose what goes in.** Tick the files you want to commit, or **Select all**. A letter shows what happened to a file: **M** modified, **A** added,
   **D** deleted, **U** has conflicts. A file with conflicts is staged one at a time, because staging it marks it as resolved ([section 10](#10-resolving-conflicts)).
2. **Part of a file.** Open the diff of the file; it has two sections, *Unstaged changes* and *Staged changes*. Press **Stage hunk** or **Unstage hunk** on the
   line starting with `@@`, or click or drag in the gutter to select single lines and press **Stage lines**, **Unstage lines** or **Discard lines**.
   This works in both layouts (in **Split**, removed lines are picked on the left and added ones on the right) and with the keyboard: **J** / **K** (or the
   arrow keys once a line is chosen) move from changed line to changed line, **Shift** picks the lines on the way, **Space** picks or unpicks one, **Enter**
   stages (or unstages) the picked lines and **Esc** forgets them. Each file keeps its picked lines while you look at other files. In the diff of a
   commit, picked lines can be copied with **Copy lines**.

   ![Hunks of the working tree](../screenshots/29-diff-working-tree-hunks.png)
3. **Write the message.** The **Summary** is required and should be one short line; the **Description** is optional. If you set a message template in *Settings →
   Messages* ([section 17](#17-settings)), an empty form is filled with it. Two buttons are at the end of the summary: the **clock** opens a menu with your last ten different
   messages in this repository (long ones are shortened there), and a click puts one into the form with its description; the **sparkle** suggests a message
   with the AI (it is only there when the AI is on, and turns into a spinner while the AI works). What you had typed comes back with undo.
4. **Labels** (if switched on in *Settings → Labels*) are the chips below: click the ones that describe the change. Stemma proposes labels from the branch name and the
   files.
5. Press **Commit** (**Commit all 3** when nothing is ticked, which commits everything).

**Push right after committing.** Above the commit button there is a box **Push to <remote>** for every remote of the repository. Tick the ones
the commit should go to; the button then says *… and push*, and Stemma remembers the choice for this repository. The commit is made first, then
pushed. If one remote fails, the others still get the commit and the failure is shown. A branch that was not published yet then follows `origin`
(or the first ticked remote). There are no boxes on a detached HEAD or while a rebase, cherry-pick or revert is in progress.

**Sign-off and signature.** Two boxes in the commit form. They are only there with the system Git and when signing is set up: a key is named, its file exists, and
for GPG the program is found (or when a signature is asked for by default, so that you can switch it off):

- **Add Signed-off-by** adds the line `Signed-off-by: name <e-mail>` to the message, which some projects ask for. To add it to every commit, also with the built-in Git, use *Settings → Git → Commits*.
- **Sign this commit** adds a cryptographic signature. It needs the system Git and a key named in the Git configuration (*Repository settings → Git configuration*, or your
  global one): for an SSH key `gpg.format = ssh` and `user.signingkey = ~/.ssh/id_ed25519.pub`, for GPG `user.signingkey` with the id of the key. The passphrase of an
  SSH key comes from the account with that key file (*Settings → Accounts*); GPG asks in its own window (it needs a `pinentry` that can open one).
  The box is ticked by itself when `commit.gpgsign` is `true`; unticking it leaves this one commit unsigned.

The details of a signed commit have a line **signed**: *Valid signature* with the signer, *not known as trusted*, *expired*, *revoked*, **Bad signature** (the commit was changed after signing)
or *not checked* (point at it for the reason and the key). For SSH signatures Git needs a list of the keys you trust, `gpg.ssh.allowedSignersFile`, with lines such as
`ada@example.org ssh-ed25519 AAAA…`. What the boxes start with, and whether signatures are shown, is in *Settings → Git → Commits*.

**Amend the last commit.** Tick **Amend the last commit** (or use the entry in the context menu) to change its message and add the staged changes. If the
commit is already published, Stemma warns you first, because the next push will need a force push ([section 8](#8-working-with-remotes)).

**Discard changes.** The **Discard** button (or the menu of a file) throws away the changes of the selected files, or of all of them. Stemma asks and says what
will be lost; untracked files are deleted (or moved to the trash, as you set it). Before a discard that cannot be undone, a **backup** of the working tree is
written; the toast has an **Undo** button, and *Repository settings → Backups* lists them.

**Ignore.** The menu of a file has *Ignore …* entries (this file, all files with the extension, the folder) that add a rule to `.gitignore`. For a file that is
already tracked, *Stop tracking and ignore…* removes it from the index first.

**Hooks.** When the repository has Git hooks (in `.git/hooks` or `core.hooksPath`), the commit form has **Skip the hooks (pre-commit, …)** for one
commit (`git commit --no-verify`). What the hooks printed during a commit is kept: the message after the commit has **Show the hook output**, and a
hook that refuses the commit shows its output in the error.

## 7. Branches and tags

**Create a branch.** **Branch** (toolbar, or *Repository → New branch…*) asks for a name and the starting point and switches to the new branch.

![Create a branch](../screenshots/40-repository-branch.png)

**A branch without history.** Under *History* the same dialog can start a branch whose first commit has no parent, for example for published web
pages: **keep the files** (they are staged, ready for that first commit) or **no files** (tracked files are removed from the folder; this needs a
working tree without changes). Until you commit, a line above the history says that the branch has no commit yet. Switch the choice off under
*Settings → Git → History tools*.

**Work with branches.** The side panel lists the local branches (folders such as `feature/` group the names). Right-click a branch; the menu starts with the name of the branch, so its entries do not repeat it:

- **Switch to this branch** (a double-click does the same). Changes that are not committed come along when they do not conflict.
- **Merge … into …** ([section 9](#9-combining-and-rewriting-history)).
- **Rebase … onto …**.
- **Rename branch…** (also on the remote, if you want).
- **Delete branch…** (a branch that has not been merged is named in the question).
- A remote-tracking branch can be **checked out** as a local branch.

**Tags.** **Tag** creates a tag on the selected commit: lightweight, or annotated with a message. In the side panel a tag's menu can **push** it to a remote, **delete**
it (also on the remote) and **reset** the branch to it. **Push all tags** is in the menu of the **Push** button. *Check which tags are on origin* asks the remote once
and marks the tags that exist only on your computer with *local only*.

**Signed tags** (with the system Git). When signing is set up as for commits (see *Sign-off and signature* above), **Create tag**, *Finish release…* and *Finish hotfix…* have
the box **Sign this tag**. It is ticked by itself when `tag.gpgsign` is `true` in the Git configuration; unticking it leaves this one tag unsigned. A signed tag always
has a message: without one it gets its own name. The details of a commit then have a line **tag** with the result of the check, in the same words as for a signed
commit; **Bad signature** means that the tag was changed after signing. The built-in Git shows that a tag is signed, but can neither sign nor check it.

## 8. Working with remotes

**Fetch** downloads what is new on a remote. The small arrow on the button opens a menu: **Fetch all remotes**, a single remote, and *Fetch settings…*.
The button then repeats what you chose last (its tool tip names it), and the message says what came in per remote: *Fetched origin · 3 new commits,
1 new branch*, or *Everything is up to date*. *Settings → Git → Fetch* also has **Fetch tags** (all tags of the remote, or none) and the switch for the
repeated choice; the first fetch with **prune** on asks once whether that is wanted.
*Settings → Git → Fetch* can **prune** deleted remote branches and can fetch **automatically** every 15 or 30 minutes or every 1, 2 or 4 hours for the open repositories (off by default; it
never asks for a password).

While **Fetch**, **Pull** or **Push** run, a window shows the step, a progress bar and the list of what was done (branches and tags that moved, what the server said). It closes by itself after a success and stays after a failure; *Hide* closes it earlier.

**Pull** fetches and integrates the upstream branch; **Push** sends your commits. On the first push of a branch Stemma sets the upstream. The numbers in the
library and the arrows in the history (`↑1 ↓2`) show how many commits you are ahead and behind.

**A rejected push.** If the remote has commits you do not have, Stemma explains it and suggests to pull first. If you have rewritten commits that are already
published (after an amend, a rebase or a squash), it offers **Force push (with lease)**. The *lease* means that the remote branch is overwritten only if it
is still where you last fetched it, so nothing somebody else pushed meanwhile can be lost. The question lists the commits that will be lost. A plain force
push is hidden unless you switch it on in *Settings → Git → Push*, and then needs the branch name typed.

**Sign in.** For HTTPS you need a user name and a token or password, for SSH a key. Add them as **accounts** in *Settings → Accounts* ([section 17](#17-settings)). The
credentials are kept in an encrypted file with a master password. Your own credential helpers and the SSH agent keep working. If a push or pull fails
because of the sign-in, the message says so.

**Open on the web.** *Repository → Remotes → Open remote in browser* and the entries *Open on GitHub* (GitLab, Bitbucket, …) for a commit, a branch or a file open the
page of the repository. Right-click a remote in the side panel for **Copy address**, **Open on …** and **Pull requests on …**; the menu of a branch (local or of a
remote) has **New pull request on …**, which opens the page of the service that starts one.

**Pull requests.** A repository with a remote on GitHub (also GitHub Enterprise), GitLab, Bitbucket Cloud, Azure DevOps, Gitea or Forgejo
(Codeberg) has a tab **PRs** (GitLab: **MRs**) at the bottom of the side panel; *Repository → Remotes → Pull requests…* and *List pull requests…* in the menu of a remote lead there too. The list shows the **Open**,
**Merged** or **Closed** requests of a remote, and the search bar above it narrows it by number, title, author or branch (every word must be
found; *Load more* reads further requests). Choose one to read it:

![A pull request with its conversation and checks](../screenshots/51-pull-request.png)

- **Conversation** shows the description and the comments, **Commits** its commits, **Changes** the changed files with their differences and the
  comments on the lines. The commits are fetched into `refs/stemma/…`, so no branch is made. *Check out as pr/12* makes one and switches to it.
- **Checks:** the line under the title sums up the checks of the newest commit (builds, tests), for example *Checks: 1 of 5 failed*. Press it for
  the list, and a check for its page. When checks have failed, *Merge* says so before the second press. *Reload* asks again.
- **Review:** the **+** beside a line writes a comment on it. It is kept, *Not sent yet*, until you press **Comment**, **Approve** or **Request
  changes** below; the text there is the summary of the review. *Reply* answers a comment at once. When the request has got new commits since you
  wrote a comment, you send it (it stays on the line you saw) or discard it before you approve. Comments not sent yet are lost when you close the
  repository.

  ![The changes of a pull request](../screenshots/52-pull-request-changes.png)
- **Merge** as a merge commit, squashed or rebased (what the project allows), **Close request** and **Reopen** ask for a second press. Stemma merges
  only the commit you saw: when somebody pushed meanwhile, you are told to reload. **Ready for review** ends a draft, which cannot be merged before.

**New pull request** offers the branch you have checked out: choose the target, and title and description are filled in from the commits (with AI
set up, *Suggest with AI* proposes them from the commit messages). The branch is pushed first if you leave that ticked, and the request can be
opened as a draft.

Nothing is sent until you press a button, and the line above the buttons says where it goes. Reading a public repository needs no sign-in; to write,
and for a private repository, add an account with a token for the host (*Settings → Accounts*). On GitHub a fine-grained token needs *Pull requests:
read and write* (and *Contents: write* to merge; *Checks* and *Commit statuses: read* to see the checks), on GitLab the scope `api`, on Gitea and
Forgejo *repository* and *issue: read and write* (and *user: read*), on Azure DevOps *Code: read, write* (and *Build: read*). On Bitbucket use an API
token with your Atlassian e-mail address as the user name, or an access token of the repository with the user name `x-token-auth`. Servers of your own can be added in *Settings → Integration →
Remotes* (Bitbucket Data Center is not supported). Some things depend on the service: Bitbucket cannot reopen a declined request and does not say
whether there are conflicts; requests from a fork cannot be compared or checked out there; on Azure DevOps a request from a fork is created in the
browser; GitLab shows the conversation only to signed-in people. The tab is shown or hidden with *Settings → General → Use pull requests*, and for one repository in *Repository settings → Pull requests*.

**Housekeeping.** *Repository → Tools → Housekeeping…* opens a window with four things:

- **History**: how much room it takes, and **Optimise** (`git gc`), which packs it into few files. Commits that the reflog still knows stay, so *Undo* goes on working.
- **Check** (`git fsck`, system Git) looks at every object and says in words what is missing or damaged. *Objects that nothing refers to* are harmless leftovers, such
  as the commits of a deleted branch. When something is missing, keep the folder, clone the repository again and take over what exists only in the old one.
- **Bundle**: **Export…** writes all branches and tags with their history to one file. **Import…** takes the branches of such a file over in a folder of their own
  (`laptop/main`), and the tags you do not have yet; nothing of yours is overwritten. A bundle can also be cloned: enter its path as the address.
- **Ignored files**: **Show** lists what the ignore rules leave out, with sizes. Nothing is ticked at first, as the list may hold files with passwords (`.env`). The ticked
  ones are removed for good, or go to the trash with *Settings → Git → Move deleted untracked files to the trash*. Repositories inside an ignored folder are never touched.
  The question before that is switched off in *Settings → Git → Confirmations*.

**Submodules.** A repository with submodules has a **Submodules** section in the side panel: each submodule with its commit, or *not cloned*,
*other commit* (another commit than the recorded one is checked out) or *conflict*. Its menu clones it or updates it to the recorded commit,
updates all of them, opens it as a repository of its own or in the file manager, and copies its address. *Repository → Submodules and worktrees → Update submodules* does
`git submodule update --init --recursive` with a progress window.

- **Update to the newest commit** (menu of a submodule, or *Update submodules to the newest commits* in *Repository → Submodules and worktrees* for all; with the
  system Git) fetches the submodule and checks out the newest commit of the branch it follows: the one named as `branch` in `.gitmodules`, else the default branch of its
  remote. The submodule then shows *other commit*: commit that change to keep it, or choose *Update to the recorded commit* to go back. Files you changed are kept, and
  when a submodule has commits that are on no branch, nothing is moved and Stemma names it.
- **Add submodule…** (*Repository → Submodules and worktrees*, or the menu of a submodule) asks for the address and a folder (left empty, it gets the name of the repository), clones it and
  stages the folder and `.gitmodules`: commit them to keep the submodule. An address such as `../library.git` is relative to the one of this repository.
- **Remove submodule…** takes the folder and its entry in `.gitmodules` out and stages that. Commits made in the submodule stay in `.git/modules`.
- **Empty the folder…** (`git submodule deinit`) removes the files only; *Clone submodule* brings them back.

Removing and emptying refuse when the submodule has changed or new files, unless you tick that they may go. The built-in Git cannot add a submodule where an
earlier one was removed, nor remove one whose repository lies in its own folder (made by an old Git): it says so, and the system Git can.

**Worktrees** (with the system Git, *Settings → Git*). A worktree is a second working folder of the same repository with another branch
checked out. *Repository → Submodules and worktrees → Add worktree…* (or *Check out in a new worktree…* in the menu of a branch) asks for the branch, new or existing, and the
folder, next to the repository by default; the message offers to open it. A repository with worktrees has a **Worktrees** section in the side
panel: a double click opens one as a repository of its own, the menu shows it in the file manager or removes it (the branch stays).

- **Move worktree…** moves the folder with everything in it, also changes that are not committed. The new folder must not exist yet. A worktree with submodules cannot be moved.
- **Lock worktree…** keeps it from being moved, removed or cleaned up, by Stemma and by Git, until **Unlock worktree**; a reason is optional. Good for one on a disk that is not always connected.
- **Clean up worktrees…** (also in *Repository → Submodules and worktrees*) names the worktrees whose folder is *gone* and lets Git forget them. Their branches stay; locked ones are kept.

**Git LFS** (with the system Git and the `git-lfs` program) keeps large files on a server of their own and only a small *pointer* in the history.
*Repository → Tools → Git LFS files…* lists the files Git LFS tracks, whether their content is downloaded or only the pointer is there, and who holds a
lock on them. Without `git-lfs` the entry says what is needed.

![The Git LFS window with patterns, files and locks](../screenshots/59-git-lfs.png)

- **Track** a pattern such as `*.psd` or `video/**`: it is written to `.gitattributes`, and Git LFS is set up in this repository if it is not. With *Also convert the files that are committed already* those files are staged in their new form, for you to commit; files with changes that are not staged are left alone. Older commits stay as they are, so the history does not get smaller. The cross on a pattern ends it.
- **Set up Git LFS** is offered when the filters are missing in this repository; without them Git would store the contents itself. A hook of your own is not replaced: Git LFS then says what to add to it.
- **Download contents** gets everything that is only a pointer here; *Download the content* in the menu of a file gets that one.
- **Remove old contents** frees room on this computer: contents of older commits go when they are pushed and the server confirms that it still has them.
- A right click **locks** a file on the server, **unlocks** your own lock, or forces someone else's open (when the server allows it).

The built-in Git has no LFS window, but it uses the filters that are set up when it stages or checks out a file. If it cannot find `git-lfs`, staging such a file fails with a
message, and nothing wrong gets into the history.

## 9. Combining and rewriting history

**Merge.** Switch to the branch that should receive the changes, press **Merge** and choose the other branch. Stemma makes a fast-forward if it can, else a merge
commit; the message can be edited. A merge that stops on conflicts stays *in progress*: a banner offers **Resolve…**, **Continue** (commit) and **Abort**.

![Merge a branch](../screenshots/41-repository-merge.png)

**Rebase.** Right-click a branch and choose **Rebase … onto …** to replay your commits on top of another branch. You need a clean working tree. On a conflict, a banner offers
**Resolve…**, **Continue**, **Skip commit** and **Abort**.

**Interactive rebase.** Right-click the oldest commit you want to change and choose the interactive rebase of the last commits. Choose for each commit
**Pick**, **Reword**, **Squash**, **Fixup** or **Drop**, move commits with the arrows, and press **Start rebase**.

![Interactive rebase](../screenshots/48-interactive-rebase.png)

**Squash.** *Squash the last N commits into one…* in the menu of a commit combines them with a message made from theirs.

**Cherry-pick.** Select one or several commits and choose **Cherry-pick onto *branch*…**. They are copied on top of the current branch, oldest first, with author, date and
message kept. Options: add the line `(cherry picked from commit …)`, **copy the labels**, or apply a single commit to the working tree only. A merge commit asks
which parent's side to use. If a commit does not apply cleanly the series stops; resolve the conflicts and choose **Continue cherry-pick**, **Skip commit** or **Abort**.

**Revert.** **Revert commit…** (or *Revert N commits…* for a selection) makes a new commit that undoes each selected one, newest first, with the message `Revert "…"`. A
conflict is handled like in a cherry-pick.

**Reset.** *Reset *branch* to here…* in the menu of a commit moves the branch to it. The dialog explains the three kinds in plain words:

| Choice | What happens |
|--------|--------------|
| Keep all changes | the commits after it become staged changes |
| Keep changes, unstage them | the default: the changes stay in your files, not staged |
| Throw away all changes | also your files go back; Stemma shows how many commits and files are lost, asks once more and first makes a backup |

Every reset first makes a backup (*Settings → Git → Confirmations → Keep a backup before a reset or a discard*), and the toast has an **Undo**
that brings everything back from it: the branch where it was, and the files of a hard reset.

**Undo and the reflog.** *Repository → Undo last action…* takes back the last commit, amend, merge, pull, rebase, reset, cherry-pick or revert of the
current branch: the branch goes back to where it was before, after a question. Your local changes stay; if one of them would be overwritten, nothing is done
(Git's `reset --keep`). It is offered only while the branch is still where that action left it. *Repository → History → Show reflog…* lists every move of HEAD, newest
first, with the action in words, the old and new commit and the time; a double click shows the commit in the history, and the context menu has *New branch
here…* and *Reset … to here…*, which bring back a commit that no branch shows any more.

**What did a rebase change?** (with the system Git) When a branch was rebased, amended or force-pushed, Stemma compares the two versions commit by
commit: in the reflog, *Compare this version with the current one…*; in the menu of a commit, branch or tag, **Compare → Compare as two versions
with HEAD…**; in the menu of a remote branch, **What did its last update change?…**; and **Compare** next to a backup. The window marks every commit as
*same*, *changed*, *only before* or *only after*, and a selected one is shown before and after, side by side. **Commits since** says where the two
versions start (the upstream or the main branch is preselected, or their common ancestor). **Match loosely** pairs commits that changed a lot, for
example one whose conflict you solved.

**Remove something from the whole history** (with the system Git). *Repository → History → Remove from history…* takes files or folders, a password or key, or
an author's old name and e-mail address out of **every commit**. It uses `git filter-repo`, the tool Git recommends, which is not part of Git: install
it yourself (`brew install git-filter-repo` or `pip install git-filter-repo`); Stemma never installs it.

1. Choose what to do and press **Preview**: the commits and files concerned are listed.
2. Press **Create the rewritten copy**. Stemma copies the repository into a new folder next to it and rewrites the copy. **Your repository stays as it
   is.** Labels and notes follow the new commits.
3. Look at the copy (**Open the copy**). If you want the server to have the new history, press **Push to …** twice. The window names what is
   overwritten; a branch that has newer commits on the server is left alone.

A password or key that was ever pushed **must still be changed**: other clones, forks and pull requests on the server keep the old commits. The copy
does not have stashes, uncommitted changes, hooks or branches that exist only on a server, and signatures of commits and tags are lost.

**Bisect** (with the system Git): to find the commit that broke something, right-click a commit where it still worked and choose **Bisect: …
is good, find what broke …**. Stemma checks out a commit halfway; test it and press **Good** or **Bad** in the banner above the history (**Skip**
when it cannot be tested). After a few steps it names the first bad commit; **Stop and show it** goes back to your branch and selects that commit.
**Stop** ends the search at any time.

**Patches.** *Save as patch…* in the menu of a commit (or of several selected commits) writes them as one patch file in the format of
`git format-patch`, oldest first. *Repository → History → Apply patch…* applies a patch file to the working tree; with the system Git it can also apply it
**as commits**, with their authors and messages (`git am`). A patch that does not fit changes nothing.

## 10. Resolving conflicts

A merge, rebase, cherry-pick or revert that cannot be done on its own leaves the files with conflicts marked **U**. Open the merge tool with **Resolve…** in the banner
or from the menu of the file.

- Stemma's own **three-way merge tool** shows *base*, *ours*, *theirs* and the result. Choose a side for each conflicting block, or edit the result, then mark the file
  as resolved and stage it. Move the window by its title bar and drag its edges or corners to change the size; Stemma remembers the size.
- You can use your own tool instead, in *Settings → Merge tool* (`$BASE`, `$LOCAL`, `$REMOTE`, `$MERGED`). If the tool ends cleanly and no conflict markers are left, the
  file is marked as resolved.
- **Resolve with AI** (optional) proposes a result; nothing is applied until you accept it.

When every file is resolved, press **Continue** in the banner (or **Commit** for a merge). **Abort** goes back to where you were.

**Solve a conflict once** (with the system Git). Switch on *Repository settings → Conflicts → Remember how I resolve conflicts*. Git then records your
solution and fills it in when the same conflict appears again, for example in a repeated rebase. Such a file says **Resolved from memory** and stays
unstaged: look at it and press **Accept**. Its menu has *Show the conflict again* and *Forget the remembered resolution*; the settings page has
*Forget all resolutions*.

## 11. Stash

A stash puts your uncommitted changes aside, for example to switch branches. **Stash** (toolbar, commit form or *Repository → Stash*) opens a dialog:

- a **Message**, so you know later what is in it;
- **Include untracked files** (on by default);
- with the **system Git**: **Keep the staged changes in the index** and **Only the selected files** (the files ticked in the commit panel). The built-in Git cannot do these two
  and says so.

Stashes are listed in the side panel with their **age**. A click opens one with its files and changes. The buttons **Apply** (keep the stash), **Apply and remove (pop)**,
**Create branch…** and **Drop…** are there and in the context menu. If applying conflicts, the stash stays in place.

## 12. Git Flow

Git Flow is a branching model with a production branch (`main`), a development branch (`develop`), and short-lived branches for **features**, **releases** and **hotfixes**.
Stemma reads and writes the same configuration as the `git flow` command, so you can use both.

**Set up.** The **Git Flow** button opens a menu. In a repository without Git Flow it has one entry, **Set up Git Flow…**, which starts the wizard; afterwards the entry
**Change Git Flow set-up…** (at the bottom of the menu) opens it again:

![The Git Flow wizard](../screenshots/47-git-flow-wizard.png)

It asks for the production and the development branch (the latter is created if it does not exist), the prefixes (`feature/`, `release/`, `hotfix/`, `support/`) and
the version tag prefix (`v`), and shows what will be written before you press the button. If a set-up is missing or half done, the wizard offers to complete it.

**Use it.** The menu has the entries **Start feature…**, **Finish feature…**, **Start release…**, **Finish release…**, **Start hotfix…**, **Finish hotfix…** and
**Start support branch…**.

| Action | What Stemma does |
|--------|------------------|
| Start feature | creates `feature/<name>` from `develop` and switches to it |
| Finish feature | merges it into `develop` (`--no-ff`) and deletes it; optionally squashes the commits |
| Start release | creates `release/<version>` from `develop` |
| Finish release | merges into `main`, tags it (`v<version>`), merges back into `develop`, deletes the branch |
| Start / finish hotfix | the same from and to `main`, and a release branch if one is open |
| Start support branch | creates `support/<version>` from a release you choose (a tag on `main`), to keep an older version alive; it is not merged back and has no finish |

If a conflict stops a finish, resolve it and finish again: Stemma resumes where it stopped.

**Defaults and the hint.** *Settings → Git → Git Flow* has the names a new set-up starts with (development branch, the prefixes of features,
releases, hotfixes and support branches, the version-tag prefix), whether the *Create repository* dialog sets Git Flow up by default, and whether
Stemma offers the set-up for a repository that has a development branch and `feature/`, `release/` or `hotfix/` branches but no Git Flow
configuration: such a repository shows a hint at the top of the side panel with **Set up…** and **Not for this repository** (remembered in the
repository).

## 13. Files, file history and blame

**Files.** The tab **Files** in the side panel shows the tree of the repository as it is in the selected commit (or at HEAD).

![The file tree with a Java file](../screenshots/34-files-java-file.png)

Click a file to see it. Source files are shown with **syntax colours** (*Settings → Appearance → Source files*), a Markdown file rendered and a picture as a picture.
Right-click for *Show history of this file* and *Blame*.

**File history.** *Show history of this file* (also for a folder) limits the history to the commits that changed it and **follows renames**. A bar above the list says
so and has a button to take the filter away again. The texts of the rows (subject, author, date, id), of the bar and of the details can be selected with the mouse (drag, or double-click a word) and copied with Ctrl/⌘ + C; a click on a row still selects the row, a drag on any row selects text instead (a text that is too long for its column ends with “…”, and the copy has all of it). A redraw of the list, for example when new commits arrive, takes the selection away.

![The history of one file](../screenshots/38-file-history.png)

**Blame.** The **Blame** switch above a file shows who changed which block of lines: the short commit id, the author and the date, and a colour bar (the newer, the warmer).

![Blame](../screenshots/39-blame.png)

A click on the gutter selects that commit in the history. The menu of a line offers **Blame the parent** (the version before that commit) and **Back**. Options:
**Ignore white space** and the revisions of `.git-blame-ignore-revs`. Files over 1 MB or 20,000 lines are not blamed.

**Moved and copied lines.** A line that was moved shows the commit that moved it. The choice above the lines shows the commit that really wrote it instead:

- **As changed**: the commit that put the line where it is (the default).
- **Moved lines**: also finds lines that were moved or copied within the file.
- **Moved and copied lines**: also finds lines from other files that were changed in the same commit.
- **Copied from any file (slow)**: also finds lines from files that did not change, for example when a new file began as a copy of another one. In a large
  repository this can take minutes; **Cancel** goes back to *As changed*.

The tool tip at the left of a line says where the line was then: the line number and, if it came from another file, that file. **Blame the version before …** goes on
in that file. Git does not follow very short lines (fewer than about 20 letters and digits within a file, 40 from another file), because they look alike everywhere.
The choice holds for all files until Stemma ends. It needs the system Git (*Settings → Git*); with the built-in Git it is grey.

## 14. Overview and statistics

**Overview**, the toolbar button next to *Git Flow*, shows the name, the headline of the README, the location, the logo, the counts (commits, branches, tags, stashes, changed files), and the branch
and the remotes. Below are the **statistics**, for **All time**, **Last year** or **Last 90 days**:

![The overview](../screenshots/37-overview.png)

- the **committers** with the number of commits (and their pictures, if you switched them on);
- **lines of code** in total, per file and per developer, the number of files, and the **languages and file types** as a table and a donut chart (pointing at a part or at a row highlights both); files in `.stemma` are not counted;
- the **most modified files and folders**, and the **files that change together**.

**Export committers…** and **Export files…** write the tables as CSV, **Save as picture…** the statistics as shown as a PNG picture.

The statistics cover the whole history of the checked-out commit. The **Commits** count at the top covers all branches and tags, so it can be
higher.

The whole page is there from the start; the commits are read in the background and the tables and charts of the statistics fill in while that goes on (about every half second), with a counter and a **Cancel** button above them. When you cancel, the figures so far stay, marked as not complete, with **Calculate again**. Stemma keeps the statistics of each repository between runs (in the
`cache` folder of its configuration), so the next time only the new commits are read; after a rebase the history is read again.

The columns of every table here can be arranged: right-click a column title to show or hide columns, drag a title to move its column
([as in the history](#4-reading-the-history)).

## 15. Labels, users and author pictures

**Labels.** Labels such as *Feature*, *Bugfix*, *Hotfix*, *Documentation*, *Refactoring*, *Test* and *Chore*, and your own, mark what a commit is about. They are
shown as coloured chips in the history and in the details, and you can filter with `label:name`. Switch them on and define your own in *Settings → Labels* (pick the colour of a label with the colour picker, or type its code `#rrggbb`).
In the commit form click the chips that fit; Stemma proposes labels from the branch name (`bugfix/…`) and the files. The labels are not written into the commits:
they are kept in a shareable **index file**, so a team can use the same labels without changing history. With *Keep a copy of the label index in each repository*
(or per repository under *Repository settings → Shared files*) Stemma also keeps `.stemma/labels.index` in the repository. Stemma stages it in the background when
it changes, adds it to every commit, hides it from the lists of changed files and tells Git to merge it line by line, so your colleagues get the labels with Git and
nobody has to deal with it. Switch this off with *Settings → General → Manually commit the label index in the repository*: the file then shows up like any other file.
Stemma never pushes it. The folder `.stemma` is left out of the statistics. See [label-index.md](label-index.md).

**Users.** When one person committed with two e-mail addresses or spellings, the history and the statistics show them as two. Switch on the **user mapping** in
*Settings → Users* to show them as one: the page lists the identities found in the repositories and lets you assign them to a user. A `.mailmap` can be honoured
too. A copy of the mapping can be kept in each repository (`.stemma/users.tsv`, `.stemma/.mailmap`; only the people who appear in that repository), and *Stemma
should manage the mailmap file* puts the `.mailmap` into the repository root where Git reads it. See [user-mapping.md](user-mapping.md).

**Author pictures.** In *Settings → Appearance → Author pictures* you can show profile pictures from **Gravatar** and from **GitHub**. They are off by default,
because they contact those services (Gravatar gets a hash of the address, GitHub the id of a commit; never the address or the name). The picture and the name then
link to the profile page.

## 16. AI helpers and Cowork

All AI features are **off by default**. Nothing is sent anywhere until you switch them on, and only when you press the button of a feature.

**Set up.** *Settings → AI*: switch the master switch on, choose the **provider** (Anthropic, an OpenAI-compatible service, the GitHub Copilot command line tool, a custom web
service, or a **local tool** that you start from the command line and that reads the prompt from its standard input), the model and the key (the key goes into the
encrypted secret store). Choose which features to use. *Local only* mode accepts only tools and servers on your computer. The page says for each feature what
is sent; files that match the **privacy patterns** and binary files are never sent, secrets are masked, and a **log** shows every request.

![The AI settings](../screenshots/15-settings-ai.png)

**What you can do**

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

**Cowork.** When the AI is set up, a tab **Cowork** appears in the side panel. Talk to the AI about your repository: write a question, or click a **ready-made
prompt** (summarize the recent work, release notes, a pull request description, a stand-up, risky commits, the next version number, how to undo your last commit,
…). A click copies the prompt into the input field, where you can change it before **Send** (Ctrl+Enter). **Stop** cancels. A prompt can ask for data of the repository by
name: `{commits}`, `{changes}`, `{tags}`, `{committers}`, `{branch}`, `{repo}`; never the contents of files. `{commits}` stands for the last 40 commits; write `{commits:255}`
for the last 255 (as many as the history shows, at most 1,000). Each answer says what it was sent with. Save your own
prompts with **Save as prompt…**, mark favourites with a star, and **copy** an answer as formatted text or **export it as PDF**. Sending a question closes the panel of
favourites. **Clear Chat** empties the conversation, so that the next question starts afresh.

**Git commands from the AI.** The AI may propose Git commands; each one is shown as a card with the command and, when a command can throw away changes, change history
or push, a warning. Nothing runs until you press the button on the card, and there is no further dialog: read the command and its warnings first. **Run** shows the
output in the card. When the AI needs the result to go on, the button is **Run and send the output to the AI**: it also sends the output, with your question and the
answer so far, as a new request (secrets are masked and changes of files that are never sent are left out). **Cancel** discards the command. The output is folded;
click **Output** to read it.
Commands run with your system Git in the repository, without a shell: pipes, redirections,
options such as `-c` or `-C`, commands that start other programs or an editor, and changes to the Git configuration are refused. A time limit of 60 seconds applies.
Switch this off with *Settings → AI → the AI may propose Git commands* (`ai.gitCommandsEnabled`, can be set by a company file).

## 17. Settings

*Stemma → Settings…* (**Ctrl+,**) has these pages. **Save** applies them, **Cancel** keeps the old ones.

| Page | What you can set |
|------|------------------|
| **General** | the project folder (where *Clone* and *New* put repositories), reload when the window is used, refresh when files change, log level (Info, Debug, Trace), **pull requests** on or off, **Git notes** (use them, and fetch and push them along), whether you commit the label index yourself, the update check, the *Buy me a coffee* link, the anonymous usage data |
| **Appearance** | the language of the interface, the colour theme (Light, Dark, Automatic), the library layout (Cards, List + preview, Launcher), the open repositories (tabs at the top or a list at the left), the repository layout (details at the bottom or an inspector on the right), the commit graph (curved or angular), the diff (unified or side by side), icons of the toolbar and the side panel, and icons of the menus (each colour or flat grey), author pictures, syntax colours for source files, the accent colour (from the palette, with the colour picker or typed as `#rrggbb`), graph colours, company branding |
| **Git** | which Git (built-in or system), your name and e-mail, commits (sign-off, signature), confirmations (discard, amend, hard reset, ignored files) and backups, push (force push, tags), fetch (prune, tags, automatic), the names of a new Git Flow set-up, the ignore file, the editors and history tools, more `git config` |
| **Accounts** | hosts with user name and token or password, or an SSH key |
| **AI** | the connection and the features ([section 16](#16-ai-helpers-and-cowork)) |
| **Messages** | the templates for commit and merge messages (see below) |
| **Labels** | switch labels on, propose them in the commit form, the list of labels and their colours, the index file, a copy in each repository |
| **Users** | the user mapping, its file, a copy in each repository, the `.mailmap` |
| **Merge tool** | an external tool for conflicts |
| **Integration** | the terminal, the entry *Open with system editor* in the menu of a file (switch), the file manager, links to GitHub, GitLab and others |
| **Network** | proxy, certificates, SSH host keys |

![The Git settings](../screenshots/13-settings-git.png)

**Appearance.** *Open repositories* chooses where the open repositories are shown: **Tabs at the top** (the default) or **List at the left**, which suits a wide
screen with many repositories. With the list, the title bar keeps only the logo and the buttons of the window, and a column at the left (left of the side
panel of a repository, and on the library page too) shows the **Library** first, then one row per open repository: its icon, its name, a **dot** when it
has uncommitted changes, and a close button that shows when the mouse is over the row and on the selected row. The tool tip of a row is the path of the
repository. The selected row is highlighted. The **+** row at the bottom (*Open another repository*) goes to the library, like the **+** of the tabs. Drag the
right edge of the column to change its width; Stemma remembers it.

![The appearance settings](../screenshots/12-settings-appearance.png)

**Messages.** A template fills an empty commit form, or proposes the message of a merge. Placeholders are replaced when it is filled in, and each one is a button under the
template: `{branch}`, `{type}`, `{name}` and `{ticket}` come from the name of the branch (`feature/ABC-12-search`), `{repo}` and `{date}` speak for themselves. `{cursor}` says where
the cursor waits for you, and `{select(FEATURE, BUGFIX, HOTFIX)}` offers a word to choose. Functions change a text: `uppercase()`, `lowercase()`, `capitalize()`, `trim()` and
`words()`, which makes words of a branch name. An example: `uppercase({type}): words({name})`. A preview shows the result while you type.

![The message templates](../screenshots/16-settings-messages.png)

**Accounts.** Add an account per host (`github.com`): the user name and a **personal access token** (for GitHub, create it in the account settings of the service) or the
path of an SSH key, or sign in with the browser (below). *Create SSH key…* makes a new key on this computer (Ed25519, or RSA for older servers), protected by a
passphrase if you give one, adds it as an account and shows the **public key**: *Copy* it into your account on the service, whose page Stemma opens
if you like. *Public key…* beside an account shows it again. A key file is never replaced. Choose in the repository settings which account a repository uses. The master password protects the encrypted secret file.

**Sign in with the browser…** needs no access token for **GitHub** and **GitLab**: Stemma shows a short code and opens the page of the service; sign in there, enter the
code and allow the access. The account appears by itself and works for Git and for pull requests. Stemma never sees your password. It asks for access to all repositories
you can reach (GitHub: `repo` and `workflow`; GitLab: `api` and `write_repository`), which you can take back at any time on the page of the service. Tokens that expire are renewed
by themselves; an account that *has to sign in again* says so in the list. A **server of your own** (GitHub Enterprise, GitLab 17.2 or newer) needs an OAuth application registered there with the
*device flow* switched on (GitHub: *Enable Device Flow*; GitLab: *Device authorization grant* on and *Confidential* off): enter its host and its client id, which your administrator knows.

**Unlock with the keychain of this computer** (below the master password) is **on by default** and saves typing the master password: as soon as you have set it, or typed it once, the key of the secret file, not the
password, is put into the keychain of macOS, the data protection of Windows or the Secret Service of Linux (GNOME Keyring, KWallet; needs the program `secret-tool`). The
secrets themselves stay in the encrypted file. Think about it on a shared computer: the key is then protected only by your login there, and other programs that run
under your user name may be able to read it. With the configuration folder on another computer, or after **Lock**, Stemma asks for the master password as before.
Switching the setting off removes the key, and Stemma remembers your choice; you can also switch it off before you set the master password. Keep the master password
in a safe place all the same: you need it to change it, after **Lock**, and on another computer.

**Updates.** Once a day, a few seconds after the start, Stemma reads one small file of its public repository (`latest.json`) that names the newest version;
when it is newer than yours, a message offers **Update…**. Nothing about you or your computer is sent. *Settings → General* switches this off or
names another address; *Help → Check for updates* looks at once. Development builds do not look by themselves.

![The offer of a new version](../screenshots/60-update.png)

*Update…* shows what is new since your version, with the **Release page** and **Update now**. Nothing is loaded or installed before you press *Update now*. Then Stemma

1. loads the archive for your system from the release on GitHub, with the progress and *Cancel* (*Hide* lets it go on in the background), and compares it with the checksum of the release;
2. unpacks it beside the installed version, which is not touched, and asks for the restart. *Later* is fine: *Check for updates* and the next start ask again;
3. closes with **Restart now**, puts the new version in place and starts it. The old version is kept until the new one shows its window, and is put back if anything goes wrong.

Your settings, the library, the log files and every file Stemma does not know stay as they are, also the options for Java you added to the native application. Stemma
refuses and says why when it cannot work: a folder that may not be written, no room on the disk, Stemma open more than once from the same folder, a Git operation that runs, a
development build, the universal jar. The way by hand always works: unpack the new version and copy the folder `config` of the old one into it. *Settings → General → Offer to install
a newer version* switches the update from inside off; the message then only leads to the release page.

**Anonymous usage data.** Stemma asks once, at the first start (and once after an upgrade from a version that did not ask), whether it may count itself. It is **off until you say
yes**. If you do, then once a day it sends one small message: a **random installation id**, the **version** and the **build number** (shown in *About*). The server adds the date and
the **country**, which it finds from the IP address of your computer. The application does not store the address; the web server's log keeps it for 30 days. Nothing else is sent: no names,
no repositories, no files, nothing about your computer, and nothing about what you do in Stemma. The author uses it to see how many installations are active, in how many countries and on which
versions. Everything is described on the [privacy page of the website](https://www.bastgen.info/stemma/privacy.html).

*Settings → General → Anonymous usage data* switches it on or off at any time, shows the id, and has **Reset id**, which makes a new random id (the old one stays on the server until it is
deleted after about 13 months, or on request: send the id to the contact address on the privacy page). The address of the server can be changed in the settings file (`telemetry.url`), for a server of your own;
only `https` addresses are used. A company can switch it off for every installation with the system property `-Dstemma.telemetry=off` or the
environment variable `STEMMA_TELEMETRY=off`; the check box is then greyed out and the question is not asked.

## 18. Repository settings

The **Settings** button of the toolbar (or *Repository → Repository settings…*) is for one repository.

![Repository settings](../screenshots/42-repository-reposettings.png)

| Page | What you can do |
|------|-----------------|
| **Remotes** | add, edit, rename and remove remotes |
| **Ignore rules** | edit `.gitignore` and `.git/info/exclude` |
| **Attributes** | edit `.gitattributes`, `.git/info/attributes` or your own attributes file for all repositories (see below) |
| **Git configuration** | change the Git configuration of this repository or of all your repositories (see below) |
| **Conflicts** | remember how conflicts are resolved, or forget it all ([section 10](#10-resolving-conflicts)) |
| **Author & access** | the name, e-mail address and account used for this repository |
| **Logo** | see the logo Stemma found, **Choose file…**, or **Search automatically** |
| **Shared files** | whether Stemma keeps a copy of the label index (`.stemma/labels.index`) and of the user mapping (`.stemma/users.tsv`, `.stemma/.mailmap`) in this repository, and whether it manages the `.mailmap` in the root: *Default* follows *Settings*, *Yes* or *No* decides for this repository |
| **Pull requests** | whether the side panel of this repository has the tab of the pull and merge requests: *Default* follows *Settings → General*, *Yes* or *No* decides here |
| **Notes** | whether the history marks commits with Git notes and offers the notes panel for this repository: *Default* follows *Settings → General*, *Yes* or *No* decides here ([section 4](#4-reading-the-history)) |
| **Backups** | the backups made before a reset and a discard: restore or delete them (they are removed after 30 days) |

![The rules of the attributes files](../screenshots/56-repository-settings-attributes.png)

**Attributes.** Choose which file you edit: **Shared** (`.gitattributes`, commit it like any file), **This computer**
(`.git/info/attributes`) or **All my repositories** (the file `core.attributesFile` names). Each rule is a row with the pattern and, to pick from,
the kind of content (automatic, text, binary), the line endings (LF, CRLF) and *Extras*: do not show a diff, merge by keeping both sides,
leave out of archives, store with Git LFS. A rule with other attributes is shown as it is, with *Edit as text*; **Text** shows the whole
file. Comments and lines you do not touch stay exactly as they were. **Try a file** shows which attributes Git gives a path. **Apply line
endings to committed files** stages the files whose line endings change, for you to check and commit.

**Git configuration.** Choose **This repository** or **All my repositories**. **Common** has name, e-mail, line endings, pull, push, fetch,
merge and rebase settings, your ignore file and aliases; each says which value is in effect and where it comes from. **All entries** is a
table of every key, value, scope and file, with a search; click a row to change or remove it. A key with several values takes one value per
line. Values from included files are shown but not changed. Keys that make Git run a program need a second press (*Set anyway*). Before the
global file is changed, a copy is put into the `backups` folder of Stemma's configuration. Nothing is written until you press **Save**.

Both pages can be switched off under *Settings → Git → Editors*. The history tools (branches without history, remembered resolutions, comparing
two versions, removing from the whole history) have their switches under *Settings → Git → History tools*.

## 19. Teams and companies

- **Branding.** *Settings → Appearance → Branding* sets one to three company colours (typed as `#rrggbb` or chosen with the picker beside each field), the company name and web address, and a logo. They show on the library page and
  in the window title; the brand colour becomes the accent. A **branding file** (`branding.json`) in the configuration folder is loaded at every start, so one file can
  give a whole team the same look. *Import* and *Export* are on the same page. See [branding-file.md](branding-file.md).
- **Shared labels and users.** The label index and the user mapping are files; put them on a shared drive and point *Settings → Labels* and *Settings → Users* to them.
- **Company settings.** An administrator can put a `company.json` in the configuration folder (or name it with `STEMMA_COMPANY_FILE` / `-Dstemma.company.file`).
  It gives **defaults** for the settings (used until the user changes them), **locks** (a locked setting shows *Set by your company* and cannot be changed),
  the branding, the labels of the company (as a start or as the only labels) and extra prompts for the Cowork view. The first page of *Settings* says who manages
  the settings and how many are locked; Git settings are defaults only, and personal or secret settings and the consent to usage data cannot be set. A damaged
  file is reported once and ignored. The welcome screen offers *Select company file…* when no company file is in use; the chosen file is checked and copied to the configuration folder. The file may contain `//` and `/* */` comments. [company.template.json](company.template.json) lists every possible entry, all commented out, as a start; see also [company-settings.md](company-settings.md) and the example [company.example.json](company.example.json).
- **Portable settings.** Set `STEMMA_CONFIG_DIR` (or `-Dstemma.config.dir=…`) to put the configuration folder elsewhere, for example on a read-only installation or a USB stick.

## 20. Where Stemma keeps its files

Stemma writes only to its own folders:

| Folder | Content |
|--------|---------|
| `config/` (in the application folder; `stemma-config` next to the runnable jar) | `settings.properties`, the library, `branding.json`, the encrypted secrets, the label index, the user mapping, `prompts/`, `avatars/`, `ai-cache/`, `cache/` (statistics), `backups/` (copies of your Git configuration) |
| `logs/` | one file per day, `stemma-YYYY-MM-DD.log`, kept 31 days |

Both can be moved with `STEMMA_CONFIG_DIR` and `STEMMA_LOG_DIR`. **About → Logs** shows the log with a filter and a search, errors in red and warnings in orange; **About → System** has the version, the Git
backend and the folders, to copy into a bug report.

![The About dialog](../screenshots/06-about.png)

## 21. Keyboard shortcuts

| Keys | Action |
|------|--------|
| **Ctrl+Shift+P** or **Ctrl+K** | Command palette: find and run anything (below) |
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

On macOS it is **Cmd** instead of **Ctrl**.

**The command palette** (*View → Command palette…*) is one field that finds actions, the pages of the repository, Git Flow, branches (Enter switches to the branch),
tags (Enter shows the commit), the other repositories of the library and the pages of the settings. A few letters are enough: *new br*, *nwbr* and, in every
language of the interface, the English words find *New branch…*. The arrow keys choose, **Enter** runs the choice, **Esc** closes. The keys of an action are shown
beside it. Only what can be done now is listed; the palette does not open over another dialog.

![The command palette](../screenshots/53-command-palette.png)

## 22. When something goes wrong

- **A button is disabled or says "Commit or stash your changes first".** Some actions (rebase, switching branches with conflicting changes) need a clean working
  tree. Commit, or stash.
- **A push is rejected.** See [section 8](#8-working-with-remotes): pull first, or use a force push with lease if you rewrote published commits.
- **"Authentication failed".** Check the account in *Settings → Accounts* and, for GitHub, that the token has the right to write to the repository.
- **The view is out of date.** Press **Ctrl+R**, or switch on *Refresh when files change*.
- **An entry of a menu is grey.** Something it needs is missing. With the built-in Git these entries need the system Git (*Settings → Git*): worktrees, bisect,
  comparing two versions, Git LFS, removing from the history, and the folders of a partial copy. With the system Git, *Git LFS files…* needs the program
  `git-lfs` and *Remove from history…* needs `git filter-repo`. In a context menu, rest the mouse on the entry to read what is missing. After you have
  installed a program, use the window of Stemma again: the entry comes back within a minute.
- **Something does not work with the built-in Git.** Try the system Git in *Settings → Git* (some functions, such as stashing selected files, need it).
- **You lost work after a reset or discard.** Look for the **Undo** in the toast, or in *Repository settings → Backups*.
- **Memory: Stemma is slow or uses a lot with several big repositories.** Stemma may use up to **half of the memory** of the computer for its data (Java's own
  default is a quarter), with the collector that pauses least (`-XX:MaxRAMPercentage=50 -XX:+UseG1GC`), and gives free memory back to the system after a minute
  without activity. This is plenty for several big repositories at once. The Overview statistics of a long history are the biggest item: a tab that was not shown for
  5 minutes lets go of them (a calculation that is still running is finished first), and they are calculated again, from the copy on disk, when the tab is shown. To
  change the memory, for example on a computer shared with other programs: with the start scripts, set `STEMMA_OPTS`, e.g. `STEMMA_OPTS="-Xmx3g"` (a limit of 3 GB);
  the native application keeps its options in a text file next to its program, section `[JavaOptions]` (`Stemma.app/Contents/app/Stemma.cfg` on macOS,
  `Stemma\app\Stemma.cfg` on Windows, `Stemma/lib/app/Stemma.cfg` on Linux): add a line `java-options=-Xmx3g` (a later line wins). Another garbage collector needs
  `-XX:-UseG1GC` before it (for example `-XX:-UseG1GC -XX:+UseZGC`), otherwise Java stops with "Multiple garbage collectors selected". There is no setting in the
  dialog for it.
- **Report a problem.** Use *About → System → Copy to clipboard* and the log, and open an issue on [GitHub](https://github.com/jbastgen/stemma/issues). The system page contains
  no repository names, only the folders of the configuration and the logs.
