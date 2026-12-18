# Changelog

Changes to the `prelint` CLI that a user, a script, or an agent can see. Newest first.

## Unreleased

## 0.4.0 (2026-12-18)

### Added

- The install command, Homebrew, and `prelint update` work on Linux with arm64 chips.
- `login --no-localhost` signs in with a browser on another computer, for example over SSH or in a container. The CLI prints a link, and you paste the address that the browser shows.
- `connect gitlab --group <path> --token-stdin` connects a GitLab group with a group access token. Only an organization admin can run it. `--instance-url <url>` names a self-managed GitLab.
- `init` offers to connect the GitLab group when Prelint does not list a GitLab repository.

### Changed

- `login` gets the sign-in code on the computer that runs the CLI. Approve the sign-in in a browser on that computer.
- A `login` that fails keeps the earlier login. Before, it could delete the token file.
- A `login` that stops, or that refuses an answer from the browser, says why. A stopped login also prints the command to try again.
- The exit code of a stopped `login` names the cause: 3 for a rejected sign-in, 4 for a network failure, 6 for a rate limit, 7 for a server error, and 10 for an outdated CLI.
- The `login` help says that the login page also creates an account if you have none.
- A printed command keeps `--env` when you work in another environment, for example staging.
- `init` stops before it changes a GitLab repository that it cannot match to the checkout. The error names `init --repository-id <ID>`.
- `init` shows the messages of Claude Code or Codex while the `prelint-setup` skill runs, so a long run no longer looks stuck. To get the new skill text, run `prelint skill install --replace`.
- When the release has no file for your platform, the install command names the missing file.
- `ingestions delete` now says that Prelint archives the statements that have no other source.

## 0.3.0 (2026-12-01)

### Added

- `statement review` shows one pending statement at a time, and `contradictions review` one pair that needs a decision. One key accepts, rejects, resolves, or skips the item. Both run only on a terminal. Scripts and agents keep `list`, `accept`, `reject`, and `resolve`.
- Exit 10 when the server no longer supports the CLI version (HTTP 426). The message names `prelint update`. Local commands keep working.
- `doctor --repo` counts the unresolved contradictions that have a statement from the repository's documents (`knowledge.contradictions`). It also counts the pairs whose two statements are accepted or pending, so they still need a decision, and shows the newest of those. The other statement of a pair can come from another repository, so the prose and the JSON show only ids and statuses.
- `contradictions list --needs-decision` lists the pairs whose two statements are accepted or pending. `--repository-id` keeps the pairs where either statement comes from the repository's documents.
- On a terminal, `init`, `doctor`, `doctor --repo`, and `skill install` color their output. Blue is a question. Green is a change the run made, or a check that passed. Yellow is something the user must do or check. Red is an error. A block head is bold with no color. Every command prints its `prelint: error:` line in red and the login question in blue. `NO_COLOR` turns color off. JSON output stays plain.
- `init` offers to install the Prelint GitHub App when no connection holds the checkout's github.com repository. It opens the browser and waits up to 10 minutes for the repository, then goes on to the project step. If the repository is in a project after the install, `init` names that project and does not ask for one. A browser in another Prelint organization connects nothing, and the page offers to switch to the CLI's organization. A browser account that cannot manage sources sees why the page connects nothing. A member who is not an admin sees only the repositories their GitHub account can access. During the wait `init` syncs that access, and with no linked GitHub account it stops early and names `/settings/projects`. After the limit it exits 1 and writes nothing. A project error, such as a `--project-id` this account cannot see, stops the run before the browser opens. `--install-app` starts the install with no question, and `--no-install-app` skips it. Without a terminal, `init` asks nothing. Table output then prints the install URL, and the `not_connected` item names a rerun command that keeps the project choice.
- Every JSON envelope of `init` carries `github_app_install`: `null`, or the `status`, `url`, `command`, and `error` of the install step. The `status` names are stable: `connected`, `declined`, `not_asked`, `timed_out`, `failed`, and `unavailable`.
- A written `init` envelope carries `created_project_id`, the id of a project the run created. It stays when the dashboard project replaces that project.
- For a github.com repository, the `not_connected` checklist item names `prelint init --install-app` when the server gives an install URL.
- `init --trigger-mode`, `--include-author`, and `--exclude-author` write `trigger_mode` and the author lists. A flag replaces its list and prints the old value. `--defaults` keeps all three keys. A value the server would reject stops `init` before any server call. The JSON envelope says in `sources` where each value came from and in `replaced` what the write replaced.
- `login` prints the organization it signed into. A member of several organizations picks one in the browser, and `login --organization <slug>` picks it from the terminal. `org list` lists your organizations. `doctor` shows `organization`.

### Fixed

- The login's `Running:` line quotes each argument for the shell, so a pasted copy passes `docs/**/*.md` or `$(id)` as typed.
- When the dashboard sets a project while the `init` project picker is open, `init` writes the dashboard project to `prelint.json` and names the project it replaced.
- A step that fails after `init` writes `prelint.json` still prints the envelope. Its checklist compares the file on disk with the dashboard.
- For a `prelint.json` that `init` cannot read, the envelope's `project_id` and the checklist name the project in the file, not the picked or dashboard project. `project_id` is `null` when the file names none.

### Changed

- After a finished skill run, `init` lists the ignore patterns the run added (20 at most) and its doubts. It no longer prints the agent's own report. A run that does not finish still prints that report. The JSON envelope keeps `skill_run.message`.
- The lines that report a change are green in every command: `login`, `logout`, `update`, `config set`, and a decision in `statement review` or `contradictions review`. `config set` prints `Set key = value`.
- In table output, `init` starts with a greeting that names the repository and says what the command and the skill do.
- The `reviews_disabled` and `documents_disabled` checklist items name the `init` flag first, and the dashboard page on a line of its own.
- The `init` saved line no longer prints the path of `prelint.json`. From a folder below the root, it says that the file is at the repository root. The JSON envelope keeps `path`.
- On a terminal, `init` offers to replace a copy of the `prelint-setup` skill in the home folder that differs from the version in the CLI. The agent can read that copy before the copy in the repository. Enter replaces it. With `--run-skill`, or when the copy or one of its folders is a symlink, `init` asks nothing and names the file to delete.
- New layout and wording for the terminal output of `init`, `doctor`, `doctor --repo`, `skill install`, `login`, and `status`. Blank lines separate the blocks, and the values of a block start in one column. A command to copy has its own line. Long sentences wrap to the terminal width. The JSON envelopes keep their keys. A checklist `message` has new text, and a detail line in it starts with `- `, a command line with two spaces.
- `doctor` prints aligned rows, not a table, also with `--format table`. The `Login` row says the login state in words, and the last line says if the CLI is ready for API calls. It says ready when only the access token expired, because the next command refreshes it. The JSON `ok` stays `false` in that state.
- `doctor --repo` shows the repository's project, reviews switch, and documents switch above the checklist.
- After the `init` skill run finishes, `init` no longer prints how to run the skill by hand.
- `init` no longer prints the `Repository:` and `prelint.json on <branch>:` lines above the checklist. The checklist already has an item for a file that is not on the default branch. `doctor --repo` keeps both facts as rows under a `Repository on Prelint` heading, and says `not found` where it said `missing`. The JSON output does not change.
- A failure before the `init` write also prints the `not_saved` envelope when the install step ran. The envelope carries `github_app_install`. With no open item, its `checklist` is `null`.
- `contradictions resolve --help` says what each `--resolution` value does to the source and the target statement. The source is the statement with the lower id. `contradictions review` labels it Older.
- `doctor --repo` names `prelint statement review` on the statements line when a statement is pending, and `prelint contradictions review` when a pair needs a decision. The `statements_pending` reason no longer names a command. The JSON output does not change.
- Tables and the `doctor --repo` prose drop control characters from document text and paths, so a document cannot send terminal escape sequences. JSON output keeps the raw text.
- `init` and `doctor --repo` read the Git host of a repository from the server field `provider`. The server renamed it from `platform`. An older CLI finds no repository on the server when the remote is on github.com or a GitLab host. The `platform` key in the JSON output of `doctor --repo` does not change.
- The setup skill lists `.mdx` and `.markdown` files with `.md` files, because the server now reads all three. It says that a pattern for one suffix does not drop the other two.
- The setup skill now adds prompts, slash commands, agent definitions, and skills to `ignore_patterns`. It keeps rule files for agents, such as `AGENTS.md` and `CLAUDE.md`. It adds a folder pattern only when no file in that folder should be read. To get the new skill, run `prelint skill install --replace`.
- The Homebrew hints print the full name: `brew upgrade prelint/tap/prelint`.
- `init` and `skill install` write the skill through a symlink that resolves inside the checkout and outside `.git`, such as `.claude/skills -> ../.agent/skills`. A symlink at `SKILL.md` itself must end at a file named `SKILL.md`. `init` then offers Claude Code in a checkout that shares one skills folder between agents. The report names the file the write lands on. The JSON report lists it under `through_symlink`.
- If the Claude Code copy sits behind a refused symlink, the hint gives a `mkdir -p` and `cp` command that adds the copy. It names where the copy lands. `skill install` gives the hint also when it writes nothing. A file there counts as the Claude Code copy only when it holds the shipped text. If it differs, the hint names it.
- If Git checked a skills folder symlink out as a plain file, as on Windows with `core.symlinks=false`, `init` and `skill install` leave that copy alone. Before, they stopped with an error.
- If a symlink puts the skill in a folder that the server does not drop by default, the report asks to add that file to `ignore_patterns`.
- If a skill run does not finish, the line that says how to finish also names each other agent on `PATH` that can run the skill.
- On a terminal, a list with nothing selected says to pick with the arrow keys or a typed name. Enter alone does nothing there.

## 0.2.0 (2026-11-04)

### Added

- `prelint.json` accepts `include_authors`, `exclude_authors`, and `trigger_mode`. `init` and `doctor --repo` check them with the server rules.
- `init` asks to turn on documents and reviews. Enter means yes. `--enable-documents` and `--enable-reviews` skip the questions.
- `doctor --repo` shows whether the documents became knowledge: the last scan, the status of each file, and the statement counts. With no accepted statement, `knowledge.reason` says why and `knowledge.wait` says if waiting helps.
- `statement list --repository-id` lists the statements from one repository.
- The daily update check installs a newer release in the background. The next run on a terminal prints what changed. `prelint config set auto_update false` or `PRELINT_NO_AUTO_UPDATE=1` turns this off.
- `install.sh` with `PRELINT_VERSION` turns off automatic updates, so that version stays installed.
- A Homebrew install updates in the background only when allowed. `init` asks once. The answer goes to the `homebrew_auto_update` config key.
- `update` on Homebrew reports `not_yet` when the tap does not have the newest release yet.
- `prelint changelog` prints the release notes built into the CLI. `--version` shows one release.
- `doctor` shows `auto_update`, `auto_update_source`, `auto_update_hint`, and `update_error`.

### Changed

- `init` does not stop at an invalid `prelint.json`. It finishes the setup and shows each problem as a `local_*` checklist item.
- A switch error does not stop `init`. It shows as a `*_enable_refused` or `*_enable_failed` item.
- `doctor --repo` exits 8 while a `local_*` item or `documents_disabled` is left.
- If a server call fails, `init` and `doctor --repo` show the local items first, then exit with the error code.
- The setup skill fixes an invalid `prelint.json` first and lists it under `Doubts:`. It does not change the author lists or the trigger mode. An installed copy stays until `prelint skill install --replace`.
- A `--run-skill` run that leaves a `local_*` item exits 9.
- On a Homebrew install, `update` runs `brew upgrade prelint` instead of printing it.

### Security

- The CLI no longer trusts a certificate authority whose keys leaked. Update with `prelint update` or `brew upgrade prelint`.

## 0.1.0 (2026-10-21)

### Added

- `init` sets up a repository. It puts the repository in a project, writes `prelint.json` at the checkout root, and prints a setup checklist.
- `doctor --repo` prints the checklist without a write. Exit 8 means an item is left.
- `init` installs the `prelint-setup` agent skill and can run it in Claude Code or Codex (`--run-skill`). Exit 9 means the run did not finish. Codex can change other files and commit, and `init` reports it. `skill install` installs the skill alone.
- `update` installs the newest release. A Homebrew install prints `brew upgrade prelint` instead. A daily notice on a terminal says when one exists. `PRELINT_NO_UPDATE_CHECK` or `CI` turns it off.
- `statement confirm`, `statement provenance`, `statement location`, `ingestions delete`, `contradictions resolve`, `glossary events`, and `topic events`.
- `--page` and `--page-size` on every paginated list.
- Install with `brew install prelint/tap/prelint` or `curl -fsSL https://install.prelint.com | sh`.

### Changed

- Breaking: commands read `prelint.json` at the checkout root, not `.prelint.json`. Run `prelint init` to create the new file.
- `login` shows its version and environment, and its progress while it waits.

## 0.1.0-rc1 (2026-05-19)

First release.

- Browser login, or `PRELINT_API_TOKEN` without a browser.
- `init`, `project list`, `statement`, `ingest`, `ingestions`, `topic list`, `glossary list`, `contradictions list`, and `doctor`.
- JSON output with `schema_version` "1".
- Exit codes 0 to 7.
