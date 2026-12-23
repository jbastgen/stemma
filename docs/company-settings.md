# Company settings

A company can give every installation of Stemma the same start: one file, `company.json`, with **defaults** (used until the
user changes that setting) and **locks** (used whatever the user's own settings say; the control shows *Set by your company*
and cannot be changed). The same file can carry the branding, the labels and extra prompts for the Cowork view. A change in
the file reaches every installation at its next start. An example is in [company.example.json](company.example.json).

The file is a convenience, not a security boundary: it is read from a path, it is not signed, and everybody can read it, so
it never holds secrets. A user with write access to their configuration folder can remove it.

## Where the file is

The first that exists is used:

1. the system property `-Dstemma.company.file` or the environment variable `STEMMA_COMPANY_FILE` (a path, for example on a network share);
2. `company.json` in the configuration folder (it travels with a portable installation).

A file that is empty, larger than 3 MB, no valid JSON or no object is reported once (a note in *Settings*, and the log) and
ignored; Stemma starts as if there were no file.

## The file

```json
{ "version": 1, "name": "Acme IT",
  "defaults": { "git.fetchPrune": true },
  "locked": { "ai.enabled": false },
  "branding": { "brandColors": ["#0b5fff", "#00a389"], "company": { "name": "Acme Ltd" } },
  "labels": { "mode": "locked", "list": [ { "id": "feature", "name": "Feature", "color": "#2f9e44" } ] },
  "prompts": [ { "category": "Acme", "title": "Release notes", "text": "Write release notes in our style" } ] }
```

* `name`: shown in *Settings* (*Managed by Acme IT (company.json): 3 settings are locked.*).
* `defaults`, `locked`: the **keys Stemma writes to its settings file** (the table below); the values are JSON booleans, numbers
  or strings (a string may hold line breaks). A key in both is locked. A key that does not exist, or a value that does not
  fit the type (`"maybe"` for a yes/no, text for a number), is ignored with a note; the other keys still apply.
* `branding`: the content of a [branding file](branding-file.md). It acts as a managed branding file and wins over a
  `branding.json` in the configuration folder.
* `labels`: the labels of the company. `mode` *default*: a new label index starts with these instead of the built-in ones.
  `mode` *locked*: these are the only labels, the label page is read-only and other labels are not offered or shown.
* `prompts`: extra prompts for the Cowork view, shown after the built-in ones; the user cannot change them. The category is
  *Company* when none is given.
* Unknown top-level keys are ignored, so files of newer versions load.

## How the settings are put together

From bottom to top: the built-in value, the company **default**, the user's own value, the company **lock**.

When a company file is in use, Stemma stores **only what the user changed**: a value equal to the built-in value or to the
company default is not written, so a default the company changes later reaches everybody who left the setting alone. A
settings file without `settings.format=2` holds every setting; it is read once so that a value equal to the built-in value
counts as not chosen. Without a company file nothing about the settings file changes.

A lock never changes the user's file: the user's own value stays in it and applies again if the lock is removed.

## What can be set

| Group | Rule |
|---|---|
| **Free** | a default or a lock |
| **Git** | a **default only**: the user can always change it (a lock in the file is read as a default and noted in the log) |
| **Safe false** | `telemetry.enabled` only with the value `false`; the consent to send usage data is the user's own |
| **Never** | personal, secret or the user's own consent: the user name and e-mail, window and layout (`ui.*`), the first-start mark, the project folder, account ids and custom AI headers, the telemetry id, question and address |

The three choices *Keep a copy … in each repository* and *Stemma should manage the mailmap file* (`labels.inRepository`,
`users.inRepository`, `users.manageMailmap`) can be defaults or locks; a lock also decides for every repository, whatever its
*Shared files* page says.

A company that distributes new versions itself locks `general.installUpdates` with `false`: Stemma then never replaces itself, and the
message about a new version only leads to its page. With `general.checkUpdates` locked too it does not look by itself, and
`general.updateUrl` can name a version file of your own.

## All keys

| Key | Type | Group | Built-in value |
|---|---|---|---|
| `ai.changelogEnabled` | yes/no | free | `true` |
| `ai.copilotCommand` | text | free | `copilot -p $PROMPT` |
| `ai.coworkEnabled` | yes/no | free | `true` |
| `ai.customAnswerPath` | text | free | `choices.0.message.content` |
| `ai.customBody` | text | free | `{"model": $MODEL, "messages": [{"role…` |
| `ai.enabled` | yes/no | free | `false` |
| `ai.endpoint` | text | free | (empty) |
| `ai.excludePatterns` | text | free | `*.pem, *.key, *.p12, *.pfx, .env*, id…` |
| `ai.gitCommandsEnabled` | yes/no | free | `true` |
| `ai.labelPreselect` | yes/no | free | `false` |
| `ai.labelsEnabled` | yes/no | free | `true` |
| `ai.localOnly` | yes/no | free | `false` |
| `ai.logEnabled` | yes/no | free | `true` |
| `ai.maxPromptChars` | number | free | `60000` |
| `ai.maxTokens` | number | free | `1024` |
| `ai.mergeEnabled` | yes/no | free | `true` |
| `ai.messageLanguage` | text | free | `English` |
| `ai.messagesEnabled` | yes/no | free | `true` |
| `ai.model` | text | free | (empty) |
| `ai.provider` | text | free | `anthropic` |
| `ai.redactSecrets` | yes/no | free | `true` |
| `ai.retries` | number | free | `1` |
| `ai.summaryEnabled` | yes/no | free | `true` |
| `ai.timeoutSeconds` | number | free | `60` |
| `ai.toolCommand` | text | free | (empty) |
| `ai.toolWorkDir` | text | free | (empty) |
| `ai.translateEnabled` | yes/no | free | `true` |
| `ai.translateLanguage` | text | free | `English` |
| `ai.translateSkip` | text | free | `English` |
| `appearance.githubPictures` | yes/no | free | `false` |
| `appearance.gravatar` | yes/no | free | `false` |
| `appearance.syntaxHighlighting` | yes/no | free | `true` |
| `general.checkUpdates` | yes/no | free | `true` |
| `general.installUpdates` | yes/no | free | `true` |
| `general.logLevel` | text | free | `info` |
| `general.refreshOnChange` | yes/no | free | `true` |
| `general.reloadOnFocus` | yes/no | free | `true` |
| `general.showSupportLink` | yes/no | free | `true` |
| `general.updateUrl` | text | free | `https://raw.githubusercontent.com/jba…` |
| `git.allowPlainForce` | yes/no | git (default only) | `false` |
| `git.autoFetch` | yes/no | git (default only) | `false` |
| `git.autoFetchBackground` | yes/no | git (default only) | `false` |
| `git.autoFetchMinutes` | number | git (default only) | `15` |
| `git.backend` | text | free | `builtin` |
| `git.confirmAmendPublished` | yes/no | free | `true` |
| `git.confirmClean` | yes/no | free | `true` |
| `git.confirmDiscard` | yes/no | free | `true` |
| `git.confirmReset` | yes/no | free | `true` |
| `git.discardToTrash` | yes/no | free | `false` |
| `git.editors` | yes/no | free | `true` |
| `git.extraConfig` | text | git (default only) | (empty) |
| `git.fetchPrune` | yes/no | git (default only) | `false` |
| `git.fetchRepeatChoice` | yes/no | git (default only) | `true` |
| `git.fetchTags` | yes/no | git (default only) | `true` |
| `git.historyRewrite` | yes/no | free | `true` |
| `git.ignoreTarget` | text | git (default only) | `gitignore` |
| `git.offerForcePush` | yes/no | git (default only) | `true` |
| `git.orphanBranches` | yes/no | free | `true` |
| `git.pushTagsWithBranch` | yes/no | git (default only) | `false` |
| `git.rangeDiff` | yes/no | free | `true` |
| `git.rerere` | yes/no | free | `true` |
| `git.resetBackup` | yes/no | free | `true` |
| `git.showSignatures` | yes/no | free | `true` |
| `git.signCommits` | yes/no | free | `false` |
| `git.signOffCommits` | yes/no | free | `false` |
| `git.syncNotes` | yes/no | git (default only) | `true` |
| `gitflow.development` | text | free | `develop` |
| `gitflow.featurePrefix` | text | free | `feature/` |
| `gitflow.hotfixPrefix` | text | free | `hotfix/` |
| `gitflow.inNewRepositories` | yes/no | free | `false` |
| `gitflow.offerSetUp` | yes/no | free | `true` |
| `gitflow.releasePrefix` | text | free | `release/` |
| `gitflow.supportPrefix` | text | free | `support/` |
| `gitflow.versionTagPrefix` | text | free | `v` |
| `integration.fileManagerCommand` | text | free | (empty) |
| `integration.fileManagerEnabled` | yes/no | free | `true` |
| `integration.openFileEnabled` | yes/no | free | `true` |
| `integration.pullRequestsEnabled` | yes/no | free | `true` |
| `integration.remoteHosts` | text | free | (empty) |
| `integration.remoteLinksEnabled` | yes/no | free | `true` |
| `integration.terminalCommand` | text | free | (empty) |
| `integration.terminalEnabled` | yes/no | free | `true` |
| `integration.terminalProgram` | text | free | `auto` |
| `labels.commitManually` | yes/no | free | `false` |
| `labels.enabled` | yes/no | free | `true` |
| `labels.hints` | yes/no | free | `true` |
| `labels.inRepository` | yes/no | free | `false` |
| `labels.indexFile` | text | free | (empty) |
| `merge.externalCommand` | text | git (default only) | (empty) |
| `merge.tool` | text | git (default only) | `internal` |
| `messages.commitTemplate` | text | free | (empty) |
| `messages.mergeTemplate` | text | free | (empty) |
| `messages.prefillCommit` | yes/no | free | `true` |
| `network.caBundle` | text | git (default only) | (empty) |
| `network.noProxy` | text | git (default only) | (empty) |
| `network.proxyMode` | text | git (default only) | `SYSTEM` |
| `network.proxyUrl` | text | git (default only) | (empty) |
| `network.sshAcceptNew` | yes/no | git (default only) | `false` |
| `network.verifySsl` | yes/no | git (default only) | `true` |
| `notes.enabled` | yes/no | free | `true` |
| `telemetry.enabled` | yes/no | false only | `false` |
| `users.enabled` | yes/no | free | `true` |
| `users.file` | text | free | (empty) |
| `users.inRepository` | yes/no | free | `false` |
| `users.manageMailmap` | yes/no | free | `false` |
