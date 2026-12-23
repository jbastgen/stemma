<p align="center">
  <img src="docs/stemma-mark.svg" alt="Stemma logo" width="112" height="112">
</p>

<h1 align="center">Stemma</h1>

<p align="center"><strong>Every change has a lineage.</strong><br>
A fast Git client with a graphical interface for Linux, macOS and Windows, with Git Flow built in.</p>

---

![The history of a repository with the commit graph](screenshots/22-history-light.png)

> **Stemma is in beta.** It is used for daily work, but keep a backup of repositories you cannot lose.

## Download

Take the archive for your system from the [releases page](https://github.com/jbastgen/stemma/releases), unpack it anywhere and start it:

| You have | Archive | Start |
|----------|---------|-------|
| macOS with Apple silicon | `stemma-<version>-mac-aarch64.zip` | `Stemma.app` |
| Windows | `stemma-<version>-win.zip` | `Stemma\Stemma.exe` |
| Linux (x64) | `stemma-<version>-linux.zip` | `Stemma/bin/Stemma` |
| macOS with an Intel processor | `stemma-<version>-mac.zip` | `bin/stemma` (needs Java 21) |
| Linux on ARM | `stemma-<version>-linux-aarch64.zip` | `bin/stemma` (needs Java 21) |

- **Nothing to install.** The first three archives bring their own Java runtime. Stemma keeps its settings and logs in its own folder.
- **The first start.** The application is not signed by a registered developer. On macOS choose *Open* from the context menu of `Stemma.app`;
  on Windows choose *More info* and then *Run anyway*. `INSTALL.txt` in the archive says more.
- **Check the download.** `SHA256SUMS.txt` on the releases page has the checksum of every archive.

## What it does

- **History** with a commit graph, search, labels, blame and the history of a single file
- **Everyday work:** stage files, hunks or lines, commit, amend, stash, branch, tag, fetch, pull and push
- **Combining work:** merge with a merge tool for conflicts, rebase (also interactive), squash, cherry-pick
- **Git Flow:** features, releases, hotfixes and support branches, compatible with the `git flow` configuration
- **Pull and merge requests:** create, read, review and merge them without leaving Stemma
- **Your choice of Git:** the built-in one (JGit) or the Git on your computer
- **17 languages,** a light and a dark theme, and settings a company can give to all its installations

[All features](docs/Features.md) · [User guide](docs/UserGuide.md) · [Changelog](CHANGELOG.md)

## Privacy

Stemma sends nothing about you unless you say yes. Once a day it reads one small file of this repository, `latest.json`, to see whether a newer
version is out; you can switch that off. Anonymous usage data is only sent if you agree when Stemma asks.

## Report a problem

Open an [issue](https://github.com/jbastgen/stemma/issues). The text of *About → System → Copy to clipboard* helps; remove anything private from
log files before you attach them.

## Licence

Stemma is **free to use, also at work**. It may be passed on unchanged, but not changed or sold; the source code is not public. The exact terms are
in [LICENSE.txt](LICENSE.txt). The libraries inside have their own licences, listed in the folder `licenses` of every archive.
