# The user mapping file

The user mapping tells Stemma which identities (e-mail addresses and names) are **one person**, so the history shows one user. It
changes only the display: commits, authors and the repository's `.mailmap` are never rewritten.

Location: `users.tsv` in the configuration folder, or the file named in *Settings → Users* (it can be on a network share or in a
synchronised folder). *Settings → Users* edits it; every change is written at once, *Reload* reads what somebody else changed.

## Format

Plain text, UTF-8, one fact per line: `kind`, a TAB, the user id, a TAB, the value. Lines that start with `#` and blank lines are
ignored; lines that cannot be read are skipped and counted on the settings page.

| kind    | value                                                            |
|---------|------------------------------------------------------------------|
| `name`  | the display name                                                 |
| `short` | a short name for narrow columns (optional)                       |
| `bot`   | `true` for a bot account (optional)                              |
| `email` | an e-mail address of the user (compared without regard to case)  |
| `alias` | a name of the user, used when no e-mail address matches          |

The newest line wins: an e-mail address or alias that appears for two users belongs to the one whose line is later. Because the
file only grows by appended lines until Stemma rewrites it, several people can add to a shared file.

## Where it is used

The author column and the details of a commit (the original identity is in the tool tip), the filter (a user's name or any of
their addresses finds all their commits), and the number of authors of a selection of commits.

## A copy in the repository

Stemma can keep a copy of the mapping in the repository: `.stemma/users.tsv` (what Stemma reads) and `.stemma/.mailmap` (the same people in the
format of Git). Switch it on in **Settings → Users** or per repository in **Repository settings → Shared files**.

- **Only people of the repository:** the copy holds only the users and addresses that appear among the authors and committers of **this**
  repository's history. Addresses of people from other repositories are never written into it.
- The files are sorted and are only rewritten when the text changes. Stemma never stages, commits or pushes them.
- Your colleagues' copy is read as well: people who are only in the copy are shown, and are not erased from the copy when you save.
- **A `.mailmap` that Git picks up:** Git reads only a `.mailmap` in the root of the repository. With *Stemma should manage the mailmap file* the
  mailmap is `.mailmap` in the root instead of `.stemma/.mailmap`; the first line says `# managed by Stemma: change the user mapping in Stemma`.
  Stemma never overwrites a `.mailmap` it did not write without asking, and never deletes one.
- Stemma always keeps its own file in the configuration folder too.

## .mailmap

*Import .mailmap…* reads the lines `Proper Name <proper@mail> Commit Name <commit@mail>` of a `.mailmap`; *Export as .mailmap…*
writes the mapping so that plain Git shows the same grouping (the first address of a user is the proper one).
