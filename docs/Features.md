# Stemma features

This page lists and describes everything Stemma can do today, grouped by category. For how to use a feature step by step, see the
[User guide](UserGuide.md). What is planned but not built yet is at the end of this page;
every change is in the [changelog](../CHANGELOG.md). Where a feature can be switched on or off, the place in the settings is named in
*italics* (for example *Settings → Git → Push*).

## Index

1. [Repositories and the library](#1-repositories-and-the-library)
2. [History and the commit graph](#2-history-and-the-commit-graph)
3. [Looking at changes: diffs, files, blame](#3-looking-at-changes-diffs-files-blame)
4. [Overview and statistics](#4-overview-and-statistics)
5. [The working copy: stage, commit, discard, stash](#5-the-working-copy-stage-commit-discard-stash)
6. [Branches, tags and remotes](#6-branches-tags-and-remotes)
7. [Combining and rewriting history](#7-combining-and-rewriting-history)
8. [Conflicts and the merge tool](#8-conflicts-and-the-merge-tool)
9. [Git Flow](#9-git-flow)
10. [Labels, users and pictures](#10-labels-users-and-pictures)
11. [AI helpers (optional)](#11-ai-helpers-optional)
12. [Look and feel](#12-look-and-feel)
13. [Companies and teams](#13-companies-and-teams)
14. [Working with your system](#14-working-with-your-system)
15. [Accounts, security and privacy](#15-accounts-security-and-privacy)
16. [Git backends, platforms and files](#16-git-backends-platforms-and-files)
17. [Not built yet](#17-not-built-yet)

---

## 1. Repositories and the library

- **Library of repositories.** Every repository you use is listed in the library, which is the first tab of the window. It shows the
  branch, how many commits you are ahead or behind, how many files have changed and when the last change was made. The library file is kept
  in the configuration folder.
- **Three layouts.** The library can be shown as **cards**, as a **list with a preview** of the selected repository, or as a **launcher**
  (the ways to add a repository, and one row per repository). A search field filters by name and path. The repository used last is at the top.
- **Open, clone, create, drop.** *Open…* adds a folder that is a repository, *Clone…* copies one from a web address (optionally shallow, partial or sparse: only the last commits, file contents when needed, only some folders; *Partial copy…* changes that later), *Clone list…* clones every
  address of a pasted list, one after the other, *New…* creates a repository
  (optionally with Git Flow set up in the same step). A folder dragged from the file manager onto the library window is added too, and a
  folder that is not a repository yet is offered for `git init`.
- **Scan a folder for repositories.** *Open…* and a dropped folder that is not a repository itself are searched, in the background and with *Cancel*,
  for repositories in all subfolders (not inside a repository, not `.git`, `node_modules`, unreadable folders or symbolic links). The repositories
  found are listed with check boxes (*All*, *None*; those in the library already are marked and not ticked), and *Open N repositories* adds the
  ticked ones to the library and opens them in tabs. Several dropped folders give one list (a plain folder that finds nothing is skipped when
  the others do find repositories). The home folder and the root of a disk are not searched.
- **Tabs.** Several repositories can be open at the same time, each in its own tab. Closing a tab does not remove the repository from the library.
- **The open repositories as a list at the left.** *Settings → Appearance → Open repositories* puts them in a column at the left instead of the tabs: the library
  first, then a row per repository with a dot for uncommitted changes, a close button on hover, the path as tool tip and a *+* row at the bottom; the width can be
  dragged. For wide screens with many repositories.
- **Project logo.** Stemma finds the logo of a project in its folder (a file called `logo`, the project name, or in the usual folders such as
  `docs`, `assets`, `img`) and shows it in the toolbar, in the library and in the overview. A file can be chosen per repository in
  *Repository settings → Logo*. PNG, JPEG, GIF and BMP files are shown; SVG is not.
- **Repository settings.** Remotes (add, edit, rename, remove), ignore rules, attributes, the Git configuration, remembered conflicts, author and
  access (which account and which name and e-mail address a repository uses), the logo, the shared files, pull requests, notes, and the backups
  made before dangerous actions.
- **Editors.** Edit `.gitattributes` and the other attributes files as rules or as text, try which attributes a file gets and apply new line
  endings; change the Git configuration of one or of all repositories, with a table of every entry. Comments are kept; keys that run programs
  need a second press.
- **First start.** A **welcome screen** explains what Stemma is good for and the three first steps (Git, optional AI, project folder). It
  can be shown again from *About → Open the welcome page…*.
- **Window size.** Stemma starts at three quarters of the visible screen and, after that, with the size of the last run.

## 2. History and the commit graph

- **Commit graph** of all branches, remotes and tags, with branch labels and tags as coloured chips on the commits. Main, develop,
  feature, release and hotfix branches have their own colours from the start (red, black or grey, blue and green, purple, yellow), which can be
  changed (*Settings → Appearance → Graph colours*); a merged and deleted branch keeps the colour of its kind.
- **Side panel** with the branches (local and remote, grouped by folder such as `feature/`), tags, stashes and remotes. A click on a branch
  selects its latest commit in the history, a double-click checks it out, and a context menu (headed by the name of the branch, tag, remote or stash) offers what can be done with it.
- **Details** of the selected commit: the full message, author with picture, date, the id and the parents, the changed files with the number of
  added and removed lines, and the labels.
- **Selecting several commits** (Ctrl/Cmd-click, Shift-click) shows all their messages and their **combined changes**, and is the basis for
  cherry-picking, reverting, squashing and generating a changelog.
- **Filter** by text, author, id or `label:name`.
- **Columns as you like them.** Right-click the column titles to show or hide columns, drag a title to move its column; the graph stays at the
  left. Also in every table of the overview and the statistics, and remembered after a restart. Two columns of the history are off at first: the
  numbers of **added, modified and deleted files** and of **added and removed lines** of each commit.
- **Working tree row.** The uncommitted changes are the first row of the history, with the number of changed files.
- **File history.** *Show history of this file* (or of a folder) in the menu of a file lists only the commits that changed it and **follows
  renames**; a chip above the list takes the filter away.
- **Live updates.** The view follows changes made on disk or by another tool (a commit in a terminal, a checkout, a pull) without pressing
  anything (*Settings → General → Refresh when files change*), and reloads when the window is used again.
- **Git notes.** A column marks the commits that have a note; a **panel at the right** that slides in and out shows and edits it, formatted when it
  is Markdown, and saves it as a commit of the notes (optionally pushing it). Several namespaces, search by the text of notes, notes fetched and
  pushed with fetch, pull and push (joined when both sides changed one) and carried along by amend, squash and rebase. Switch it off in the
  settings, per repository, or in the company file.
- **Search the changes and the files.** `changes:text` in the filter finds the commits that added or removed a text (pickaxe); *Search in
  files…* finds a text in the files of a commit (grep) and opens the file.

## 3. Looking at changes: diffs, files, blame

- **Syntax colours in the diff and the merge tool**, with the languages of the Files view (both layouts, wrapped or not; off with the same switch).
- **Diff view.** Unified or side by side (two panes of the same width that scroll sideways on their own and together up and down); a choice of
  **0 to all lines of context**; long lines scroll or can be **wrapped**; previous and next file; the change counts at the top.
- **Compare two commits or branches.** *Compare* in the menu of a commit, branch, remote branch or tag: pick one side, then *Compare with …* on
  the other, or compare with HEAD or the working tree, or the two selected commits. A movable window lists the files that differ (with their diff) and
  the commits only one side has; *since they diverged* (from the merge base) or *the two tips*.
- **Pictures.** A PNG, JPEG, GIF or BMP file is shown as a picture **before and after** the change, with its size in pixels and bytes, instead of
  "Binary file". A new or deleted picture shows its one side. Transparent areas are shown on a checkerboard. **Compare** them side by side, with a line to
  swipe, as an overlay, or as their difference with the number of changed pixels; **zoom** up to 3200 % and move both together.
- **Markdown preview.** The diff of a `.md` file has tabs *Text* and *Preview*; the preview shows the rendered Markdown. Links open only on a click and
  only for web addresses.
- **Files view.** The second view of a repository, *Files*, is a tree of all files of the selected commit (or of HEAD). A click shows the file with
  **syntax colours** for the common languages (*Settings → Appearance → Source files*), a Markdown file rendered, and a picture as a picture.
  Folders first, a context menu with *Show history of this file*, *Blame*.
- **Blame.** A switch above a file shows for each block of lines the short commit id, the author and the age as a colour; a click on a block selects the
  commit in the history, and *Blame the parent* walks back in time. Whitespace changes can be ignored, and the revisions listed in
  `.git-blame-ignore-revs` are skipped. **Moved and copied lines** can show the commit that wrote them instead of the one that moved them (system Git). Files above 1 MB or 20,000 lines are refused with a message.
- **Open a file** with *Open with system editor*: the program your system has registered for its type, also for an **old version** of the file, which is
  written as a read-only copy.
- **Open on the web.** Commits, branches and files can be opened on GitHub, GitLab, Bitbucket, Azure DevOps, Gitea and Forgejo, and on servers of your own
  (*Settings → Integration → Remotes*).

## 4. Overview and statistics

- **Overview** (a toolbar button): name, headline of the README, location and project logo; counts of commits, branches, tags, stashes and
  changed files; branch and remotes.
- **Statistics** under it for a period (all time, last year, last 90 days): commits per period, a calendar, **committers** and **most modified files**
  and folders, **files that change together**.
- **Code metrics:** lines of code in total, per file and per developer (lines added, removed and net), the number of files, and the
  **languages and file types** as a table and a donut chart.
- **Export** the committers and the files as CSV.
- **Several identities of one person** are counted as one user when a user mapping is on (see section 10).
- **The whole history.** The statistics have no limit on the number of commits.
- **Fast statistics.** Read in batches with progress and *Cancel*, drawn while they are read, kept per repository between runs (only new commits are read again), exported as
  CSV or as a **picture**.

## 5. The working copy: stage, commit, discard, stash

- **Staging.** Stage and unstage single files, *Select all*, whole **hunks** and single **lines**: in the diff of the working tree, click or drag in the
  gutter to select lines (in the unified and in the side-by-side layout, or with the keyboard: J/K, Shift, Space, Enter, Esc), then *Stage lines*,
  *Unstage lines* or *Discard lines*; each file keeps its selection while others are open, and the lines of a commit's diff can be copied. Files with conflicts are staged one by one on purpose, because staging
  marks them as resolved.
- **Hooks**: skip them for one commit (`--no-verify`), and see what they printed after the commit.
- **Commit.** A summary and a description, a **message template** that fills an empty form (*Settings → Messages*: placeholders, a word to choose, a place for the
  cursor, text functions), your **last ten messages** to use again, and the button *Commit all N* when nothing is staged.
- **Push right after committing:** one box per remote above the commit button, remembered for each repository.
- **Amend the last commit,** with a new message only or with more changes; a warning is shown when the commit is already published
  (*Settings → Git → Confirmations*).
- **Sign-off and signed commits.** Boxes in the commit form add `Signed-off-by`, and sign the commit with a GPG or SSH key (system Git); the details of a
  commit say whether its signature is valid, by whom, and warn when the commit was changed after signing.
- **Discard.** Discard selected files, or all changes, after a clear question that says what will be lost; untracked files are deleted (optionally moved
  to the trash). Hunks and lines can be discarded in the diff. A **backup** of the working tree is written first (kept 30 days) and the message
  has **Undo**, for files as for lines.
- **Ignore.** Add a file, a folder or all files with an extension to `.gitignore` (or `.git/info/exclude`) from the menu of a file; *Stop tracking and
  ignore* for a file that is already tracked.
- **Stash.** A dialog asks for a message and whether to include untracked files; with the system Git it can also stash **only the selected files** and
  **keep the staged changes**. The side panel shows the age of every stash; a stash opens like a commit with its files and changes. *Apply* (keep the
  stash), *Apply and remove (pop)*, *Create branch from stash…* and *Drop…*; a conflict leaves the stash in place and says so.
- **Backups.** Before a reset or a discard that cannot be undone, Stemma stores the whole working tree under `refs/stemma/…`; the toast has an
  *Undo* button and *Repository settings → Backups* lists, restores and deletes them. Backups older than 30 days are removed.

## 6. Branches, tags and remotes

- **Branches.** Create (from the current branch, a commit or another branch), switch, **rename** (also on the remote), merge into the current branch
  and delete; remote-tracking branches can be checked out.
- **Tags.** Create lightweight and annotated tags, delete them, **push** them one by one or all at once (*Push all tags*), delete them on the remote and
  **check which tags exist only locally** (marked *local only*). **Signed tags** (GPG or SSH key, system Git), also when a release or hotfix is finished;
  the details of the commit say whether the signature of its tag is valid.
- **Fetch** from one remote or **from all remotes**, with pruning (*Settings → Git → Fetch*). **Automatic fetch** every 15 minutes to 4 hours for the open
  repositories, quietly and never asking for a password; it is off by default.
- **Pull and push** with the upstream branch set on the first push, and readable explanations when a push is rejected or needs sign-in.
- **Force push with lease.** After an amend, a rebase or a squash the *Push* button offers **Force push (with lease)**, which only overwrites the
  remote branch when it is still where you last fetched it; the question lists the commits that would be lost. A plain force push stays hidden unless
  it is switched on (*Settings → Git → Push*).
- **Git LFS** (system Git with git-lfs): set it up, track and untrack patterns (with converting the committed files), download contents, remove old ones the server
  still has; the tracked files, downloaded or not, and their locks; lock, unlock and force-unlock.
- **Worktrees** (system Git): add one for a new or an existing branch, a side-panel section to open, show, move, lock and remove them, and to clean up those whose folder is gone.
- **Housekeeping**: size of the history and packing it, a check of all objects with the findings in words (system Git), export and import of all branches and tags as
  one file (bundle), and removing ignored files chosen from a list with their sizes.
- **Submodules**: a side-panel section with the state of each (not cloned, other commit, conflict), clone and update one or all, to the recorded commit or to the **newest one of their remote** (system Git), open one
  as a repository of its own; add one, remove it (its commits are kept) or only empty its folder.
- **Pull requests** of GitHub, Bitbucket Cloud, Azure DevOps, Gitea and Forgejo and merge requests of GitLab, in their own view: open, merged and
  closed lists with a search bar; description, conversation, commits and changes; the checks of the continuous integration; mark a draft ready; create (with push, draft and an optional AI suggestion); review with comments on lines, approve and request changes;
  merge, squash or rebase; close and reopen; check out as `pr/<number>`.
- **Remotes** are listed, added, edited, renamed and removed in the repository settings; **Open remote** opens the repository on its web page.

## 7. Combining and rewriting history

- **Merge** (fast-forward or with a merge commit, with a message you can edit), with a banner while a merge is in progress and *Abort merge*.
- **Rebase** the current branch onto another, and **interactive rebase** of the last commits: pick, reword, squash, fixup, drop and reorder, with
  *Continue*, *Skip* and *Abort* after a conflict.
- **Squash the last N commits** into one, with a message built from the squashed commits.
- **Cherry-pick** one or several commits onto the current branch (oldest first), keeping author, date and message, with an option to add
  `(cherry picked from commit …)` and to **copy the labels** to the new commits; a single commit can also be applied to the working tree only. A merge commit
  asks which parent's side to use. A series that stops on a conflict can be continued, skipped or aborted, and survives a restart.
- **Revert** one or several commits with a new commit that undoes each (message `Revert "…"`), with the same choices and the same *Continue*, *Skip* and
  *Abort*.
- **Undo the last action** of the branch (commit, amend, merge, pull, rebase, reset, cherry-pick, revert) safely, keeping local changes, and a **reflog**
  window with every move of HEAD, from which a lost commit can get a new branch or the branch can be reset to it.
- **Patches**: save commits as a patch file (format-patch), apply one to the working tree or, with the system Git, as commits (`git am`).
- **Bisect** (system Git): from a good commit to HEAD, a banner with Good, Bad, Skip and Stop, until the first bad commit is named and selected.
- **Branch without history** (orphan branch) from the branch dialog, keeping the files or starting empty.
- **Remembered conflict resolutions** (rerere, system Git): a repeated conflict is solved from memory, shown as such and accepted by you.
- **Compare two versions of a branch** (range-diff, system Git): after a rebase, amend or force push, which commits are the same, changed, gone or new.
- **Remove from the whole history** (with `git filter-repo`, installed by you): files, a password or an author's address, rewritten in a new copy with a
  preview; labels and notes follow; a push to the server only when you ask.
- **Reset** the current branch to a commit in a dialog that does not use Git's words alone: *Keep all changes*, *Keep changes, unstage them* or *Throw away all
  changes*. A hard reset names the commits and files at stake and asks once more. Every reset first writes a **backup** that *Undo* restores
  (*Settings → Git → Confirmations*).

## 8. Conflicts and the merge tool

- **Own three-way merge tool.** For each conflicting file it shows *base*, *ours*, *theirs* and the result, lets you choose a side for each block, edit
  the result, and mark the file resolved. Binary files and files deleted on one side are decided in Stemma.
- **External merge tool.** Use your own (`$BASE`, `$LOCAL`, `$REMOTE`, `$MERGED`) in *Settings → Merge tool*.
- **Resolve with AI** (optional, see section 11): a proposal for the result that is applied only after you accept it.
- **Merge with AI**: the merge dialog can let the AI resolve every conflict it is sure about; those files are written unstaged, a summary
  tells what was resolved and how confidently, and offers to stage them. The rest stays for the merge tool.
- **Resume.** A conflict during a merge, a Git Flow finish, a rebase, a cherry-pick or a revert is shown with a banner and can be resolved, continued or
  aborted; a stash that conflicts when applied stays in place.

## 9. Git Flow

- **Features, releases and hotfixes:** start and finish with the merge (`--no-ff`), the tag and the back-merge done for you, release-aware hotfixes,
  and the option to **squash** a feature when finishing. A conflict during a finish is resolved and the finish is resumed.
- **Support branches** (`support/1.x`) start at a released version and keep it alive; several can exist side by side.
- **Compatible with `git flow`:** the configuration (`gitflow.*`) is the one of the command line tool, so both can be used on one repository.
- **Set-up wizard** for the production and development branch, the prefixes and the version tag prefix, with a preview of what will be written; it also
  finds a set-up that is missing or half done and offers to complete it.
- **Create a repository with Git Flow** set up in one step.
- **Git Flow button** in the toolbar with a menu for all of this.

## 10. Labels, users and pictures

- **Commit labels** (Feature, Bugfix, Hotfix, Documentation, Refactoring, Test, Chore and your own) are shown as coloured tags in the history and
  details, can be chosen in the commit form, and are **proposed** from the branch name and the changed files. They are kept in a shareable, append-only
  **index file** instead of in the commits, so a team can use the same labels (see [label-index.md](label-index.md)). Labels follow a commit through
  an amend and a cherry-pick.
- **User mapping.** A mapping file shows several identities of one person (another e-mail address or spelling) as one user in the history and in the
  statistics; `.mailmap` can be honoured too. An editor page is in *Settings → Users* (see [user-mapping.md](user-mapping.md)).
- **Author pictures** from **Gravatar** and **GitHub** (off by default; only a hash or a commit id is sent, never an address), with the initials as the
  fallback, and links from the picture and the name to the profile page (*Settings → Appearance → Author pictures*).
- **File type icons** in the statistics tables.

## 11. AI helpers (optional)

Everything here is **off until you switch it on** (*Settings → AI*). A request is only sent when you ask for it, files that match your privacy
patterns and binary files are left out, secrets are masked, there is a *local only* mode, and a log shows everything that was sent.

- **Connection** to the Anthropic API, OpenAI-compatible services (also local servers), the GitHub Copilot command line tool, a custom web service, or a **local
  command line tool** that gets the prompt on its standard input.
- **Describe commits:** a headline, type, summary and files for the selected commit(s), in the language of the interface; answers are cached.
- **Messages:** suggest a commit message from the changes, and merge, squash and tag messages. Written in English unless you choose a language.
- **Labels:** estimate the labels of existing commits from the context menu, suggest labels in the commit form, and preselect them while you stage.
- **Changelog:** generate the changelog of a release (from a tag back to the previous tag, or of selected commits) or update a `CHANGELOG.md`, in a dialog
  that you can edit and copy; nothing is written to the repository.
- **Translate** commit messages.
- **Resolve with AI** in the merge tool, and **Merge with AI** from the merge dialog.
- **Git commands in Cowork:** the AI proposes commands; each runs only when you press **Run** on its card (**Cancel** discards it), shows its output folded, and goes back to the AI only when it asks and you agree.
- **Cowork:** a tab in the side panel to talk to the AI about the repository. It has a **library of ready-made prompts** (summarize recent work,
  release notes, pull request description, stand-up, risky commits, the next version number, undo my last commit, …) that you can change before sending,
  favourites, your own prompts (saved with a title and a category the AI can suggest), **Clear Chat**, folded output of Git commands, placeholders such as `{commits}` (or `{commits:255}`), `{changes}`, `{tags}` and
  `{committers}` that insert data of the repository (never the contents of files), formatted answers that can be copied or **exported as PDF**, and a line
  that says what each question was sent with.
- **Busy indicator.** While a request runs, the control that started it is locked and a spinner is shown.

## 12. Look and feel

- **Themes:** light, dark, or **Automatic**, which follows the operating system (macOS, Windows and Linux desktops that report it).
- **Accent colour** (a palette or your own, with a colour picker), graph colours, and coloured or grey icons in the toolbar, the side panel and the menus (*Settings → Appearance*).
- **17 languages** for the interface (machine-translated and not yet reviewed by native speakers): English, French, German, Luxembourgish, Polish,
  Portuguese, Spanish, Dutch, Danish, Swedish, Swiss German, Hindi, Chinese (Simplified), Cantonese, Norwegian, Thai and Italian.
- **Command palette** (Ctrl/Cmd+Shift+P or Ctrl/Cmd+K): find and run any action, switch to a branch or repository, jump to a tag or a settings page by a few letters.
- **Toolbar** that makes room in a narrow window, resizable panels whose widths are remembered, a menu bar (Stemma, Repository, View, Help; native on
  macOS), and the window title with the repository name.
- **Dialogs** that all look alike and can be moved and resized; notifications that are also written to the log.
- **Welcome** and **About** dialogs with the system information (to add to a bug report) and a log viewer.

## 13. Companies and teams

- **Company branding:** one to three colours, the company name and web address, and a logo, shown on the library page and in the window title
  (*Settings → Appearance → Branding*). The brand colour becomes the accent.
- **Company file on the welcome screen:** choose it there, when none is in use yet; it is copied to the configuration folder. A commented template lists every entry.
- **Company settings** (`company.json`): defaults and locks for the settings, the branding, the labels and extra Cowork prompts, rolled out from one file; a locked control
  shows *Set by your company*. Git settings are defaults only; personal and secret settings and the consent to usage data cannot be set.
- **Branding file** (`branding.json`) that is loaded at the start, to roll out one look to a team; import and export from the settings.
- **Shared label index and user mapping file,** which can live on a shared drive.
- **Copies in the repository:** `.stemma/labels.index`, `.stemma/users.tsv` and `.stemma/.mailmap` can be kept in each repository (only that repository's labels and people), chosen per repository or as a default, and the `.mailmap` can be managed in the root where Git reads it. The labels go along with your commits by themselves, unless you prefer to commit them yourself; the
  user mapping is committed like any other file. Stemma never pushes any of them on its own.
- **Portable:** the settings, the library and the logs are in one folder; nothing is written to the home directory. Copy the folder to take everything
  along, or point `STEMMA_CONFIG_DIR` to a shared or read-only location.

## 14. Working with your system

- **Show in the file manager** (Finder, Explorer, Files) and **open a terminal** in the repository (the terminal and the command can be chosen).
- **Export as Zip:** the repository as it is committed (the selected commit, or HEAD) as a Zip file with only the committed files and no `.git` folder; a window shows the files written and has **Cancel** (nothing half-written stays).
- **Proxy and certificates:** an HTTP proxy, the certificates of HTTPS servers (also additional certificate authorities), and the SSH host keys.
- **Keyboard:** ⌘/Ctrl + , for settings, ⌘/Ctrl + O, ⇧⌘/Ctrl + N and ⇧⌘/Ctrl + C to open, create and clone, ⇧⌘/Ctrl + F to search in files, ⇧⌘/Ctrl + P
  for the command palette, ⌘/Ctrl + R to reload.

## 15. Accounts, security and privacy

- **Create SSH keys** (Ed25519 or RSA, with a passphrase) without a command line, copy the public key and open the page of the service for it.
- **Sign in with the browser** to GitHub and GitLab, with a code instead of an access token made by hand; expiring tokens are renewed by themselves.
- **Accounts** per host with a user name and a token or password for HTTPS, or an SSH key, chosen per repository, kept in an **encrypted secret store**
  with a master password, and opened by the **keychain of the computer** (macOS, Windows, Linux) unless you switch that off. Existing credential helpers and the SSH agent keep working. A rejected login is explained.
- **Nothing is sent by default.** Stemma contacts the web only for what you switch on: an AI service, the pictures of authors, and the Git remotes you use; and for one small
  file of its public repository, once a day, that names the newest version (the update check, which can be switched off). The website of the project sets no cookies and loads nothing from other servers.
- **Anonymous usage data, only if you say yes.** Stemma asks once. If you agree it sends, once a day, a random installation id, the version and the build number; the server adds the date and the
  country. Nothing else. It is switched off and on in *Settings → General*, the id can be reset, and a company can switch it off for every installation. See the
  [privacy page](https://www.bastgen.info/stemma/privacy.html).
- **No shell, no prompts.** Git runs without a shell, with timeouts and without ever waiting for a password on a hidden prompt.
- **Logs.** One log file per day (kept 31 days) with a viewer and a level filter in *About → Logs*; every action on a repository and every failure is
  logged. The log level is set in *Settings → General*.

## 16. Git backends, platforms and files

- **Two Git backends.** The **built-in Git** (Eclipse JGit) needs nothing installed; the **system Git** (2.30 or newer) is found automatically or chosen by
  directory or executable. Both are tested with the same suite, so they give the same results; some features (stashing selected files, `--keep-index`,
  commit signing) need the system Git.
- **Platforms:** Linux, macOS and Windows, with a **native application** that has its own Java runtime (`Stemma.app`, `Stemma.exe`, `Stemma/bin/Stemma`), or
  start scripts and a runnable jar for Java 21.
- **Everything is files** you can read: `settings.properties`, the library, the label index, the user mapping, `branding.json`, the prompts and the logs, in
  one folder.
- **Update check**: once a day, one GET of the file `latest.json` in the public repository (nothing about you is sent), and *Help → Check for updates*.
- **Update from inside Stemma**: shows what is new, and with *Update now* loads the archive from the release, compares its checksum, and puts it in place with a restart. The old version
  is kept until the new one runs and comes back if anything fails; settings, logs and your own files stay. Can be switched off, also for a company.

## 17. Not built yet

Planned, not yet in Stemma:

- A Git terminal.
