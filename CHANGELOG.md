# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the
project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- A [privacy policy](https://docs.harrechea.dev/sharedgraph/reference/privacy-policy/).

## [1.3.1] - 2026-12-29

### Added

- Sharedgraph can be installed with [Chocolatey](https://community.chocolatey.org/packages/sharedgraph).

### Changed

- The documentation moved to <https://docs.harrechea.dev/sharedgraph/>, in English and Spanish. The links of
  the package point there.

## [1.3.0] - 2026-12-29

### Added

- A single executable for Linux, macOS and Windows, on x64 and arm64, attached to each GitHub
  release. It needs no Node.js.
- A container image, `ghcr.io/hector-ae21/sharedgraph` and `hectorarrechea/sharedgraph` on Docker
  Hub, to query graphs and serve them over MCP.
- The MCP server is listed in the MCP registry as `io.github.hector-ae21/sharedgraph`.

### Changed

- `directory/sharedgraph` only holds the queries: publishing and checking a store are left to the
  full edition.

### Fixed

- A reader that closes the pipe early, as `head` does, no longer ends the command with an
  `EPIPE` stack trace.

## [1.2.0] - 2026-12-29

### Changed

- A branch with nothing to analyze, other than the main one, no longer makes `sync` fail. It has the
  state `empty`, also in `--json`, and a graph it had from an earlier commit is removed.

## [1.1.0] - 2026-12-29

A store can keep every graph in one branch, and a graph for each protected branch of a project.
Stores made by earlier versions keep working as they are until you move them with `migrate`;
[Migrating](docs/en/guides/move-to-one-branch.md) says how.

A store with `layout: folders` cannot be used by 1.0.x, which refuses it with `config.invalid`:
`sharedgraph.yml: unknown key "layout"`. Update every computer and write every scheduled job again
before you move a store.

### Added

- `layout: folders` in `sharedgraph.yml`: every graph in the branch `graphs`, one folder for each
  project and branch. A publish replaces only its folder, and reading one project does not download
  the others when the server allows partial clone.
- `migrate`: moves a store to that layout without building or signing again.
- `branches` and `maxBranches` in `sharedgraph.yml`: a graph for each protected branch, or for the
  branches named by name or pattern.
- `add --branches`, `sync --keep-removed`, `pull --branch` and `remove --branch`. `--json` answers
  name the branch, and `sync` has the states `removed` and `removable`.
- Queries use the graph of the current branch, or of the published branch nearest to it, and say
  which one.
- `directory/sharedgraph`: the plugin with the skill only, without the session hook, for plugin
  directories that do not accept hooks.

### Changed

- `init` creates new stores with `layout: folders` and `branches: protected`. In them, the `README.md`
  of the store lists the projects and links to their folders, without commits or counts.
- `sync` writes the `README.md` of a store once for each run instead of once for each project.

### Fixed

- A push that a server rejects with "unable to migrate objects to permanent storage" is tried
  again instead of failing.

## [1.0.1] - 2026-12-28

### Fixed

- `signing.key` in `config.yml` takes a path that starts with `~/`, as the documentation says.

## [1.0.0] - 2026-12-28

The first stable version. Stores, graphs, configuration files, agent setups and scheduled jobs of
every earlier version keep working. [Migrating to 1.0](docs/en/guides/update-from-0x.md) says what a person may
have to do.

### Added

- [Compatibility](docs/en/reference/compatibility.md): what a 1.x version keeps, how formats move and which
  versions of Node.js, Git and the engines are supported.

### Changed

- Git 2.38 or newer is required. Older Git does not have `safe.bareRepository`, with which
  Sharedgraph refuses a bare repository it finds inside a folder.
  `doctor` says when Git is older, and the commands that need it fail with the version found.
- With `--json`, a failure is also written to standard output as `{ "error": { code, message,
  hint } }`. Standard error and exit codes are as before; a script that took an empty output for a
  failure should read the exit code.
- `--json` answers name a project with the key `project`: in `add`, `remove` and `publish` it
  was `name`, and in `site` it was `projects[].name`.
- `site --json` gives `projects[].engine` as `{ id, version }`, as the other answers do, instead
  of one string.
- `setup --json` and `uninstall --json` give Claude Code the id `claude`, the value `--agent`
  takes, instead of `claude-code`.
- `sync` takes the store with `--store`, as `site` does. The URL as an argument is still
  accepted; two different values are a usage error.
- The option of `sync` that picks projects is `--project`, as in `site`. `--only` is still
  accepted.
- `sync` and `site` answer a project the store does not list with `project.unknown` and exit
  code 1, as `remove` and `group add` do, instead of `usage.invalid` and 2. Check for the new
  code.
- `pull --dry-run` fails as `pull` does: with `graph.missing` and exit code 3 without a store
  or a published graph, instead of `store.missing` and 1, and it no longer refuses a project the
  store does not list when a graph of its name is there.
- The package exports only what reads and writes a store: `parseStoreConfig`,
  `formatStoreConfig`, `parseRemote`, `SharedgraphError`, `MODEL_POLICIES`,
  `DEFAULT_EXCLUDE` and the types they use and of `meta.json` and graphs. `readUserConfig`,
  `writeUserConfig`, `home`, `graphDir`, `currentProject`, `knownRoots`, `rememberRoot`
  and the other types are gone; [Migrating](docs/en/guides/update-from-0x.md) says what to use.

### Security

- Reading a project stays on your computer: it fetches nothing, runs no hook or program of the
  repository and does not rewrite its index, also in partial clones.
- `build` in a partial clone that lacks files of the commit fails and says how to fetch them.
- Under `require`, a copy whose signature was not verified when it was fetched, or whose signer
  is no longer trusted, is not used until it is pulled again.
- The signature of a graph is checked before the graph is expanded.
- A graph with far more values than its size explains, very long source paths or very deep
  nesting is refused.
- A store with more than 2000 graph branches, or one that sends more than its branches may hold,
  is refused.
- Queries on graphs with tangled type hierarchies end within their time budget.
- Text from graphs is quoted and bounded where it could read as an answer, and invisible
  characters are removed.
- The signing key is an absolute path, or starts with `~/`, and its value is never printed.
- Engines do not receive the tokens or the signing key of a scheduled job, and the jobs `init --ci`
  writes unset them once used.
- `verify --all` reports every graph when one of them is hostile.
- The home folder stays private when the engine or the Claude Code plugin has written in it.
- On Windows, the MCP server does not open network folders unless it was started in one.
- A background refresh that dies counts as failed.

### Fixed

- An `exclude` pattern that starts with `-` reaches graphify as a pattern, not as an option.
- A build no longer lets graphify update the skill it installed for coding agents.

## [0.7.0] - 2026-12-28

Stores and graphs of earlier versions stay valid.

### Added

- `site`, which writes a static web page of a store: its projects and groups, and for each graph an
  overview, a search and the neighbors of each symbol. The page opens from disk or from any web
  server, loads nothing from other servers and holds no source code.

## [0.6.0] - 2026-12-28

Stores and graphs of earlier versions stay valid, and earlier versions can read and query graphs
made by the new engine. They cannot build or sync a project whose `engine` is
`codebase-memory-mcp`: it fails with `engine.missing`. Run `init --ci` again when a store starts
using it.

### Added

- The engine `codebase-memory-mcp` 0.13.0, chosen with `engine` in `sharedgraph.yml`. It uses no
  model and writes no report.
- A contract suite every engine passes, and a guide to add one.

### Changed

- `doctor` checks the engine of the current project, not always graphify.
- `init --ci` writes a job that installs the engines the store names.

## [0.5.0] - 2026-12-28

A store that has `groups` needs Sharedgraph 0.5.0 on every computer that reads it: earlier versions
refuse the file. Run `init --ci` again to update a scheduled job. A `config.yml` with `stats` is
also refused by earlier versions.

### Added

- Groups of projects in `sharedgraph.yml`, with `group list`, `group add` and `group remove`.
- `impact`, which shows who is affected by changing a function or a type: callers by distance, tests
  apart, and with `--group` what the graphs of the other projects say. Also an MCP tool.
- `stats`, local counts of the questions asked and the graphs used. `stats: false` in `config.yml`
  turns them off.
- `packages` in `meta.json`, the package names a project declares. Run `sync --full` to add it to
  graphs published before.

### Changed

- Commands that edit `sharedgraph.yml` keep its comments and the order of its keys.
- `remove` also takes the project out of its groups, and drops a group left empty.

## [0.4.0] - 2026-12-28

`setup` now installs into every supported agent it finds, not only Claude Code. Use `--agent` to
pick.

### Added

- `mcp`, a read-only MCP server on standard input and output with the tools `callers`, `calls`,
  `path` and `status`.
- `setup --agent claude|codex|cursor|gemini|copilot`. For Codex, Cursor, Gemini CLI and GitHub
  Copilot CLI it adds the MCP server to the user configuration, keeps the rest of the file and a
  copy of it, and `uninstall` takes out what it added.

### Changed

- `setup` and `uninstall` report an agent that fails, go on with the others and exit with 1.

## [0.3.0] - 2026-12-28

A store that uses `signatures`, `allow`, signed graphs or the models `local` and `claude` needs
Sharedgraph 0.3.0 on every computer that reads it. Run `init --ci` again to update a scheduled job.

### Added

- `verify`, which checks the format, checksums, counts, signature and secrets of published graphs.
- A secret scan before `publish` and `sync`, with `allow` in `sharedgraph.yml` for false alarms.
- Signatures of graphs with SSH keys: `signing` in `config.yml`, `signatures` in
  `sharedgraph.yml`, and detection of graphs copied to another project or put back.
- The model policies `local` (Ollama on the same computer) and `claude`.

### Changed

- `build` and `sync` list the files a model outside the computer may receive.
- The scheduled job signs the graphs when it is given a signing key.

### Security

- The Sharedgraph home folder is made private to its user, on Windows too.

## [0.2.0] - 2026-12-28

### Added

- `sync`, which publishes the graph of every listed project whose branch moved, or of every one
  with `--full`.
- `remove`, which takes a project off its store and deletes its graph.
- `init --ci github|gitlab|gitea`, which writes a scheduled `sync` job in the store.
- `--within <folder>` for `callers`, `calls` and `path`.

### Changed

- The background refresh waits an hour after a failure or a missing graph, and then a day.

### Fixed

- File names written as GNU long names are no longer cut at 100 characters.
- A store configuration that was not read first is no longer written over.
- A graph built on this computer is no longer fetched again when the published one is the same.
- A damaged note of a measured build no longer stops `measure`.
- `status` reports a damaged `config.yml` as a store it cannot read instead of failing.

## [0.1.0] - 2026-12-27

### Added

- Stores: a Git repository that lists projects in `sharedgraph.yml` and keeps one graph for
  each, created with `init` and filled with `add`.
- `build`, `publish` and `pull`, with the graphify engine. A graph can be queried as soon as it
  is built.
- `callers`, `calls` and `path`, which join the graph with a text search of the project.
- `status`, `doctor`, `setup`, `uninstall` and `measure`.
- `-C <folder>` for every command, and `pull --under <folder>` for all the projects below a
  folder.
- A Claude Code plugin with a session start hook and a skill.
- JSON Schemas for `sharedgraph.yml` and `meta.json`.
- Projects and stores are treated as untrusted: their content runs no program and cannot pass
  for output of the tool.
