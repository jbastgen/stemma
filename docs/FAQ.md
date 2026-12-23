# Frequently asked questions

## Is Stemma free?

Yes, also at work and in companies. You may pass it on unchanged, but not change or sell it, and the source code is not public. The
[licence](../LICENSE.txt) has the exact terms. The licences of the libraries it uses are listed in `licenses/THIRD-PARTY.txt` of the distribution.

## Do I need to install Git?

No. Stemma has a built-in Git (JGit). If you prefer your own Git, choose it in *Settings → Git*; Stemma finds installations on its own.

## Where does Stemma keep its settings?

In one folder: the `config` folder of the installation (or next to the jar). Nothing is written to your home directory or to system locations, except the
key of the secret store, unless you switch off *Unlock with the keychain of this computer*. Copy the folder to take your setup along.

## Does Stemma send data anywhere?

When you use an AI feature and have switched AI on, exactly what the settings page says, to the service you chose; with *Local only* nothing leaves
your computer, and everything that is sent is written to the AI log (*About → Logs*). Once a day it reads one small file of its public repository to
see whether a newer version is out (switch it off in *Settings → General*). Only when you open that offer and press *Update now* it reads what is new
and loads the new version from GitHub. And **only if you say yes** when it asks, once, it sends anonymous usage
data: a random installation id, the version and the build number. [Details on the privacy page.](https://www.bastgen.info/stemma/privacy.html)

## How do I connect to GitHub or GitLab?

In *Settings → Accounts*: sign in with the browser, or add a user name with an access token, or an SSH key, which Stemma can also create for you. Secrets are kept in an
encrypted file protected by a master password you choose; the keychain of your computer opens it for you, unless you switch that off (*Settings → Accounts*).

## Can I use Git Flow without the git-flow tool?

Yes. Stemma reads and writes the same configuration keys (`gitflow.*`), so both can be used in one repository. *Create repository* can set Git Flow up
for you.

## How do I add an existing folder?

Drop it onto the library window. A Git repository is opened. Any other folder is searched for repositories, and you choose which ones to add; when
there are none, Stemma offers to make the folder a repository.

## Where is the log file?

In the `logs` folder of the installation, one file per day. *About → Logs* shows it, with search, a level filter and a button for the folder.

## I found a bug. What do I do?

Open *About → System*, copy the text, and report it at [GitHub](https://github.com/jbastgen/stemma/issues) together with the relevant lines from the
log.

## Can Stemma follow the dark mode of my system?

Yes: *Settings → Appearance → Colour theme → Automatic* (or *View → Automatic theme*). It works on macOS 10.14 and later, Windows 10 and later, and
Linux desktops that report it (through the desktop portal or GNOME settings). Where the system does not tell, the option is greyed out.

## Can I write the changelog of a release?

With AI switched on: right-click a tag (or a commit that carries one) and choose *Tools → AI: Generate changelog for …*. Stemma takes the commits back
to the previous tag and shows the result in a dialog to edit and copy. Nothing is written to the repository.

## What is the Cowork tab?

With AI switched on and set up (*Settings → AI*), the tab *Cowork* appears at the bottom of the side panel. Open the library of prompts above the
input field and pick one of the ready-made prompts, change it if you like (the Prompt-Favourites panel shows your favourites; *Manage prompts…* opens
a dialog with all prompts, where you star favourites and edit, delete or reorganize prompts and categories; the bookmark button in the input field
saves your own prompt, and the AI suggests a title and a category), and press *Send*; the answer appears above the input. A prompt can ask for data of
the repository by name (`{commits}`, `{changes}`, `{tags}`), never for the content of files, and you see what was sent with each question. Your own
prompts can be saved from the input field. Under each answer you can copy the formatted text (it keeps headings and lists when pasted into a mail or a
document) or export it as a PDF.

## Which languages does Stemma speak?

17, chosen in *Settings → Appearance → Language*. The translations are machine-made and not yet reviewed; text without a translation stays English.

## Can I see who wrote a line?

Yes: open the *Files* tab, choose a file and switch on *Blame*. Each block of lines shows the commit, the author and the age. A click on it selects
the commit in the history, and *Blame the parent* goes one step back in time. *Show history of this file* in the menu of a file lists only the commits
that changed it, also under its old names.

## How do I undo a reset or a discard?

Before every reset and before a discard, Stemma writes a backup of your working tree. The message that follows has an *Undo* button, and *Repository
settings → Backups* lists every backup (they are removed after 30 days). To take back a commit, merge or rebase, use *Repository → Undo last action…*.

## Can I work with pull requests?

Yes, with GitHub (also Enterprise), GitLab, Bitbucket Cloud, Azure DevOps, Gitea and Forgejo. A repository with a remote there has the tab *PRs*
(*MRs* with GitLab) at the bottom of the side panel: read, review, create, merge and close requests. Reading a public repository needs no sign-in; for
the rest, add an account with a token in *Settings → Accounts*.

## Why are some menu entries grey?

Something they need is missing. Worktrees, bisect, Git LFS and a few more need your own Git instead of the built-in one (*Settings → Git*), and Git
LFS needs the program `git-lfs` too. Rest the mouse on an entry of a context menu to read what is missing.

## macOS says that Stemma cannot be opened

Stemma is not notarised by Apple. After the blocked start open *System Settings → Privacy & Security*, scroll down to *Security* and press **Open Anyway** beside
Stemma. On macOS 14 and older a right click on the app and *Open* is enough.

## How do I update Stemma?

Stemma tells you when a newer version is out; *Help → Check for updates* looks at once. **Update now** loads the new version, checks it and puts it in place with a
restart. Your settings stay, and the old version comes back if something goes wrong. If your version does not have the button, or Stemma says that it cannot update itself, do it
by hand: unpack the new version and copy the folder `config` of the old one into it.

## What is a force push with lease?

After an amend, a rebase or a squash your commits differ from the published ones, so a normal push is rejected. A force push with lease overwrites the
remote branch only if it is still where you last fetched it, so what somebody else pushed in the meantime is never lost. A plain force push stays
hidden unless you switch it on in *Settings → Git → Push*.

## Can Stemma show pictures in a diff?

Yes. A PNG, JPEG, GIF or BMP file is shown before and after the change, with its size. SVG files stay a text diff; WebP and TIFF cannot be drawn.

## Where can I read how to use Stemma?

In the [user guide](UserGuide.md), which is in the [wiki](https://github.com/jbastgen/stemma/wiki) and in the folder `docs` of every download. The
[feature list](Features.md) describes what Stemma can do.

## Which platforms are supported?

Linux (x64), macOS with Apple silicon and Windows with a native application that needs nothing else. On macOS with an Intel processor and on Linux on
ARM, Stemma starts with a script and needs Java 21.
