# Sharedgraph

Build a code graph of a project once, share it through Git, and ask it who calls what.

A store is an ordinary Git repository. It lists your projects and keeps the latest graph of
each one, or of each of its protected branches. Everyone who can read the store can query those graphs, from a terminal or from a
coding agent, without building them again.

- **Nothing is written inside your projects.** No files, hooks or Git configuration.
- **Nothing is sent to a model unless the project allows it.** The default is local analysis.
- **Graphs are checked before they are shared.** A graph that holds what looks like a secret is
  not published, and graphs can be signed.
- **No telemetry.** Sharedgraph talks to your Git remotes and, for projects that follow their
  [protected branches](docs/en/guides/protected-branches.md), to the API of their host. The counts
  of [`stats`](#local-counts) stay on your computer.

## Requirements

- Node.js 24 or newer, for the npm package; the [other ways to run it](#without-nodejs) bring
  their own
- Git 2.38 or newer
- An [engine](#engines), only on the computers that build graphs:
  [graphify](https://pypi.org/project/graphifyy/) by default

## Quick start

```bash
npm install --global sharedgraph
sharedgraph setup
```

`setup` installs into the [coding agents](#coding-agents) it finds: the plugin into Claude Code,
and the MCP server into Codex, Cursor, Gemini CLI and GitHub Copilot CLI. To install the plugin
yourself, type this in Claude Code:

```text
/plugin install sharedgraph --marketplace hector-ae21/ai_sharedgraph
```

### Without Node.js

Each [release](https://github.com/hector-ae21/ai_sharedgraph/releases) has one archive for every
system (`linux`, `macos`, `windows`) and processor (`x64`, `arm64`), and a `SHA256SUMS` file to
check it against. Unpack it, put `sharedgraph` in a folder of your `PATH` and run
`sharedgraph setup`. The Windows and macOS executables are not signed with a paid certificate, so
the system may show a warning. The Linux ones need glibc: on Alpine, use the image. The
executables ignore `NODE_OPTIONS`.

The executable still needs Git, and an engine to build graphs. The hook of the Claude Code plugin
is a script that runs with `node`, so without Node.js on `PATH` Claude Code is not told about the
graph when a session starts.

The container image is for querying graphs, from a terminal or over MCP:

```bash
docker run --rm -v "$PWD:/work:ro" -v sharedgraph:/home/node/.sharedgraph \
  ghcr.io/hector-ae21/sharedgraph pull
docker run --rm -v "$PWD:/work:ro" -v sharedgraph:/home/node/.sharedgraph \
  ghcr.io/hector-ae21/sharedgraph callers parseConfig
```

For an MCP client, the command is `docker run -i --rm`, with the same volumes, and the argument
`mcp`. The same image is on Docker Hub as `hectorarrechea/sharedgraph`.

- It holds Git and `ssh-keygen`, which checks signed graphs, but no engine: it does not build,
  and so neither publishes a build nor runs `sync`.
- It has no SSH client, so it reaches stores over HTTPS. For a private one, give Git a
  credential helper through its `GIT_CONFIG_COUNT` variables.
- `setup`, `uninstall`, `hook` and `measure` work on the coding agents of a computer, which the
  container does not have.
- It runs as user 1000 and keeps its copies of the graphs in `/home/node/.sharedgraph`; mount a
  volume there to keep them. Git in the image trusts every mounted folder, whoever owns it.

Create an empty repository named `graphs` next to your projects, then:

```bash
sharedgraph init https://github.com/acme/graphs.git
sharedgraph add https://github.com/acme/app.git
```

From a clone of the project, build its graph and publish it. The graph can be queried as soon
as it is built, with or without a store. `publish` takes the branch that the store lists, unless
you add `--force`:

```bash
sharedgraph build
sharedgraph publish
```

No filter of the project runs during `build`: files kept in Git LFS or git-crypt reach the engine as
their stored pointer or cipher text.

On any other computer:

```bash
sharedgraph pull
sharedgraph callers parseConfig
sharedgraph calls main@src/app.js --deep
sharedgraph path main parseConfig
sharedgraph impact parseConfig
```

Every answer says which commit the graph is from and how far behind it is.

If you keep many repositories in one folder and open your agent there, fetch them all at once
and name the one you ask about:

```bash
sharedgraph pull --under ~/code
sharedgraph -C ~/code/app callers parseConfig
```

## Keeping graphs up to date

`sync` publishes the graph of every listed project whose branch is no longer at the commit of
its published graph. Each one is built from a shallow copy in the Sharedgraph home folder, two
at a time unless you give `--max`. A project that fails does not stop the others: the command
lists what happened to each and exits with 1. The store follows the branch, also when the branch
is moved back.

A new engine version, model or exclusion takes effect when the branch next moves. To publish it
right away, run `sync --full`, which builds and publishes every selected project whether its
branch moved or not.

```bash
sharedgraph sync                                   # the store of the current project
sharedgraph sync --store git@github.com:acme/graphs.git  # any store
sharedgraph sync --project app --project web --dry-run
sharedgraph sync --full --project app              # after changing how app is built
sharedgraph remove old-app                         # off the list, its graphs deleted
```

`--store` names the store, as in `site`. `sync <store-url>` does the same, and scheduled jobs use
that form.

A project whose model is `gemini` or `claude` is only built by `sync --yes`.

In a partial clone, queries answer from what the clone holds and fetch nothing. `build` needs
every file of the commit: `git fetch --refetch --no-filter origin` brings them.

Every build is a full build. The incremental modes of graphify 0.9.134 keep or lose edges
compared with a full build after files change, so Sharedgraph does not use them.

### Protected branches

A store can keep a graph of more than the branch a project is listed with. `branches` in
`sharedgraph.yml`, for the whole store or for one project, says which others:

```yaml
branches: protected                # as GitHub or GitLab marks them
projects:
  app:
    url: https://github.com/acme/app.git
    branch: main                   # always kept
    branches: ['release/*', MOODLE_405_STABLE]
    maxBranches: 30                # 20 when not given, at most 100
```

`init` writes `branches: protected` in a new store, and `add --branches` sets it for a project.
With no `branches` anywhere, only the main branch has a graph.

`sync` builds the branches whose tip differs from their graph, once when two are at the same
commit, and removes the graph of a branch that is gone or no longer selected. It removes nothing
when it cannot read the whole list: the host does not answer, refuses, or names no protected branch
at all. `sync --dry-run` lists what would be built and removed, and `--keep-removed` removes
nothing. The main branch keeps its graph even if the repository loses the branch. Above the limit,
the main branch and the most recently committed ones are taken, with a warning.

A branch with nothing to analyze, such as one that holds only a `README.md`, is reported as
`empty` and does not make `sync` fail; a graph it had is removed as for a branch that is no longer
selected. On the main branch it is a failure.

The protected branches are asked to the API of GitHub, GitHub Enterprise or GitLab over HTTPS, with
the credential Git already has for that host, or `SHAREDGRAPH_READ_TOKEN` in a scheduled job. A
GitHub fine-grained token needs read access to contents; a GitLab token needs `read_api` and
`read_repository`. On other hosts, list the branches by name or pattern.

`pull` brings every published branch (`--branch` for one). A query uses the graph you built of the
current commit, or the graph of the current branch, or else the published branch with the nearest
merge base with `HEAD`, the main one on a tie, and says which branch and commit it used. `build`
keeps a graph of a branch the store does not select on your computer; it is not published, and it
goes when the branch is deleted. Links between projects use the same branch name in the other
project when it is published there, and its main branch otherwise.

### Store layout

A store created by 1.1 or later keeps every graph in one branch, `graphs`, with a folder for each
project and, inside it, one for each branch. The branch has no history: each publish replaces its
single commit, and only replaces the folder it publishes, so computers publishing at the same time
do not undo each other. Reading or publishing one project does not download the graphs of the
others, when the server allows partial clone.

A store created by 1.0 keeps a branch `graph/<project>` for each graph and works as before.
`sharedgraph migrate <store-url>` moves it to one branch without building or signing anything
again. See [Move a store to one branch](docs/en/guides/move-to-one-branch.md). Versions 1.0.x cannot read a store with `layout: folders`.

### Scheduled job

`init --ci github`, `gitlab` or `gitea` commits a job to the store repository that runs `sync`:

```bash
sharedgraph init https://github.com/acme/graphs.git --ci github
```

The job installs Node.js, the [engines](#engines) the store names and the version of Sharedgraph
that wrote it. It builds nothing when no branch moved. Running `init --ci` again replaces the
file, as you have to after changing an engine; a file it did not write is left alone. GitHub only accepts a workflow from a token with the `workflow` scope.

The job holds no token, only the names of the variables that do:

| Variable | What it is | Where to set it |
| --- | --- | --- |
| `SHAREDGRAPH_READ_TOKEN` | Reads the private projects | Repository secret or CI/CD variable |
| `SHAREDGRAPH_STORE_TOKEN` | Writes to the store (GitLab only) | CI/CD variable |
| `SHAREDGRAPH_SIGNING_KEY` | Signs the graphs, when set | Repository secret, or CI/CD variable of type File |

GitHub and Gitea write to the store with the token of the run. To read other private
repositories, give `SHAREDGRAPH_READ_TOKEN` a token that can only read the contents of those
repositories, such as a fine-grained personal access token. On GitHub you can use a GitHub App
instead: give it read access to contents, install it on the projects, and create its
installation token in a step of the workflow, as `actions/create-github-app-token` does.

Both tokens are only offered to the server that holds the store, so projects on other servers
must be public. Projects listed with an SSH address on that server are read over HTTPS. On
GitLab, also create a pipeline schedule under Build > Pipeline schedules.

## Impact and groups

`impact` shows who is affected by changing a function or a type: every caller, nearest first, with
those in tests listed apart. It follows five steps (`--depth`) and prints at most 30 entries of each
list (`--limit`), saying how many it left out.

A group names projects of a store that work together:

```bash
sharedgraph group add shop core app
sharedgraph impact parseConfig --group shop
```

With `--group`, the graphs of the other projects are fetched as the one of your project is, under the
same signature policy. A project whose graph is missing or refused is named and the rest goes on.
`--within` only limits the callers in your own project.

**Graphs hold little about links between projects, so an answer with none does not mean nothing is
affected.** graphify 0.9.134 records no call into another package. What the answer can say:

- **Proven links**: the other graph writes the full name of what it uses. This covers PHP classes
  under a PSR-4 prefix of your project (`use`, `extends`, `implements`, parameter types), Java
  classes (`import`, `extends`) and Rust `use` paths of your crates. Such a use is followed to its
  callers in that project. It shows that the name is used there, not that it is called.
- **Name only**: something there uses a name the other project does not define, and the graph does
  not say where it is from. These are listed apart and not followed.
- **Imports**: files that import a package of yours, without the names they use. This is all a graph
  records for JavaScript and TypeScript, and for Python and Go only imports of the root package are
  counted.

Package names come from `package.json`, `composer.json`, `pyproject.toml`, `Cargo.toml` and
`go.mod` when the graph is built; run `sync --full` for graphs published before 0.5.0.

## Static page of a store

`site` writes a web page of a store: its projects, with their state, commit, build date and size,
its groups, and for each graph an overview, a search and the neighbors of each symbol.

```bash
sharedgraph site --out ~/graphs-page                          # the store of the current project
sharedgraph site --store git@github.com:acme/graphs.git --out public
sharedgraph site --out ~/graphs-page --project app --project web  # only these
```

The page is one folder with `index.html`, `assets` and `data`. Without `--out` it is
`sharedgraph-site` in the current folder, and the command stops if that is inside a Git working
tree: it only writes in a project when you name a folder there. Open `index.html` in a browser, or serve the folder from a web
server at any path. The page loads nothing from other servers.

**Anyone who can open the page can read the names it holds**: projects, branches, files and
symbols, how they relate, repository addresses and commits. It holds no source code, and the
comments that graphify keeps in a graph are left out. Sharedgraph cannot tell whether a store is
private, so it says this every time. The page asks search engines not to index it, which does not
limit who can open it.

`--out` must be a folder that is new, empty or holds an earlier page. Only the files of the page
are replaced or removed, so other files there stay. Graphs are read with the same checks and
[signature policy](#signatures) as `pull`. A project whose graph cannot be read is listed as such,
and the command then exits with 1.

To publish the page, copy the folder to any static web hosting you control. With GitHub Pages,
check who will be able to see the site before you publish it: a site built from a private
repository may be public.

## Commands

| Command | What it does |
| --- | --- |
| `setup`, `uninstall` | Install into the coding agents of this computer (`--agent`), or remove |
| `init <store-url>` | Create a store in an empty repository, or start using one (`--ci`) |
| `add <repo-url>` | List a project in its store (`--branch`, `--branches`, `--model`, `--exclude`) |
| `build [path]` | Build the graph of the current commit (`--yes` to allow a model) |
| `publish [path]` | Publish the graph built on this computer (`--force` over a newer one) |
| `sync` | Publish every project whose branch moved (`--store`, `--project`, `--full`, `--keep-removed`, `--max`, `--yes`) |
| `remove <project>` | Take a project off the store and delete its graphs (`--branch`, `--keep-graph`) |
| `migrate [<store-url>]` | Move a store to one branch (`--branches`, `--keep-branches`) |
| `group list` | List the groups of the store |
| `group add <group> <project>...` | Put projects in a group, which is made when new |
| `group remove <group> [<project>...]` | Take projects out of a group, or delete the group |
| `pull [path]` | Fetch the published graphs (`--branch`, `--under <folder>` for all projects below it) |
| `status` | Say which graph this project has and how old it is |
| `verify [path]` | Check a published graph, or every one of the store (`--all`) |
| `doctor` | Check what Sharedgraph needs |
| `site` | Write a static web page of a store (`--out`, `--project`, `--store`) |
| `mcp` | Serve the queries to coding agents over MCP |
| `callers <name[@file]>` | Who calls a function (`--deep`, `--tests`, `--limit`, `--within`) |
| `calls <name[@file]>` | What a function calls (`--deep`, `--tests`, `--limit`, `--within`) |
| `path <from> <to>` | How one function reaches another (`--within`) |
| `impact <name[@file]>` | Who is affected by a change (`--group`, `--depth`, `--limit`, `--within`) |
| `stats` | Local counts of questions and graphs (`--reset`) |
| `measure <questions.yml>` | Compare answers with and without the graph (`--held-out`) |

`--within <folder>` limits an answer to one folder of the project: the callers or callees
listed, and every step of a path, have to be in it. The function you ask about can be anywhere
for `callers` and `calls`. The folder is relative to where the command runs.

Every command accepts `--json`, `--help` and `-C <folder>`, which runs it as if started there. The
output of `mcp` is the protocol, so `--json` changes nothing there. Commands that change something accept `--dry-run`.

| Exit code | Meaning |
| --- | --- |
| 0 | Done |
| 1 | Failed |
| 2 | Wrong usage |
| 3 | The graph is outdated or missing |

A failure prints its code and what to do on standard error. With `--json` it is also written to
standard output as `{ "error": { "code", "message", "hint" } }`. Commands, options, exit codes,
error codes, `--json` answers and file formats are [stable within a major version](docs/en/reference/compatibility.md);
the text output is not.

## Configuration

A store holds `sharedgraph.yml` ([schema](schemas/sharedgraph.schema.json)):

```yaml
version: 1
defaults:
  engine: graphify
  model: none
  exclude: ['*.svg', '*.lock', 'dist/**']
projects:
  app:
    url: https://github.com/acme/app.git
    branch: main
```

`model` says which model may read the files of a project. See [Models](#models). A store may also
hold groups of its projects; a group may only name projects the store lists:

```yaml
groups:
  shop: [core, app]
```

Each computer keeps its own data in `~/.sharedgraph`, or in `SHAREDGRAPH_HOME`. The store of a
project is the repository `graphs` of its owner, looked up from its group to the top group.
To use another one, add it to `config.yml` in that folder:

```yaml
version: 1
stores:
  github.com/acme: https://github.com/acme/code-graphs.git
engines:
  graphify: /opt/graphify/bin/graphify
```

The path of an engine must be absolute. Do not put passwords or tokens in a URL: use a Git
credential helper or SSH.

### Local counts

`sharedgraph stats` shows how many questions were asked of each project, by command, and the size
and age of the graph last used. The counts are kept in `stats.json` in the Sharedgraph home folder
and are never sent anywhere. They hold project names, but no question and no symbol name.
`stats --reset` deletes them, and this in `config.yml` turns them off:

```yaml
version: 1
stats: false
```

## Engines

The engine reads the sources and makes the graph. `graphify` is the default. Name another one for
a store or for one project in `sharedgraph.yml`, and run `sync --full` to publish again:

```yaml
defaults:
  engine: graphify
projects:
  app:
    url: https://github.com/acme/app.git
    branch: main
    engine: codebase-memory-mcp
```

| | graphify | [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) |
| --- | --- | --- |
| Supported versions | 0.9.134 and later 0.9.x | 0.13.0 |
| License | Apache-2.0 | MIT |
| [Models](#models) | `none`, `local`, `gemini`, `claude` | `none` |
| Report next to the graph | Yes | No |
| Links to other packages for `impact --group` | [Some](#impact-and-groups) | None |

Measured on the TypeScript sources of this project, in a Linux x86_64 container, against the calls
the TypeScript compiler resolves (876 pairs of a calling file and a called function; calls to members
of interfaces are not counted):

| | graphify 0.9.134 | codebase-memory-mcp 0.13.0 |
| --- | --- | --- |
| Calls of the compiler found | 75.6% | 97.0% |
| Calls in the graph that the compiler confirms | 100% | 98.5% |
| Build time, three runs | 1.9 to 2.0 s | 2.8 to 6.0 s |

This is one small project in one language, and it measures the graphs, not the answers: the
queries also read the text of the checkout. The [measurements](#measurements) below were made with
graphify.

With `codebase-memory-mcp`:

- Put it on `PATH`, or name it under `engines` in `config.yml`. Only Linux x86_64 has been tried;
  macOS and Windows have not.
- It keeps its index in the Sharedgraph home folder, so your own indexes and settings are not
  used. It allows one cache folder per account at a time: while a session of yours runs it, such as
  one of a coding agent, `build` fails and says so.
- It skips the folders it takes for dependencies or build output, such as `node_modules`, `dist`
  and `vendor`, also when they are committed. A `.cbmignore` of the project is honored.
- A function that is passed as a value, and not called, is not recorded.

To add an engine, see [Adding an engine](docs/en/project/contributing.md#add-an-engine).

## Models

The engine reads code on the computer that builds. With graphify, a model, when the project names
one, reads the documents, papers and images of the project.

| `model` | Who reads the files | Needs |
| --- | --- | --- |
| `none` (default) | Nobody: only code is analyzed | Nothing |
| `local` | A model served by [Ollama](https://ollama.com) on the same computer | `graphifyy[ollama]`, and `OLLAMA_MODEL` to choose the model |
| `gemini` | Google Gemini | `graphifyy[gemini]`, `GEMINI_API_KEY` |
| `claude` | Anthropic Claude | `graphifyy[anthropic]`, `ANTHROPIC_API_KEY` |

`gemini` and `claude` send content out of the computer, and may cost money. `build` and `sync`
list the committed files that may be sent, before the exclude patterns, and send nothing without
`--yes` (`build` also asks when a person is there). This holds in CI too: the scheduled job does
not pass `--yes`, so it does not build those projects.

`local` is refused when `OLLAMA_BASE_URL` or `OLLAMA_HOST` points to another computer, or when
`OLLAMA_MODEL` names a model that Ollama runs in its cloud. A model an engine cannot use is
refused by name.

## Security

### Secrets

`publish` and `sync` read the graph and its report before sharing them. They look for private
keys, the keys and tokens of common services, passwords in URLs, and random-looking values given
to names such as `password`, `token` or `secret`. A graph with a finding is not published, also
with `--force`. The message names the file and the kind, never the value.

Private keys and known tokens cannot be allowed: remove them from the project and revoke them.
A false alarm of the other kinds is allowed by its fingerprint in `sharedgraph.yml`:

```yaml
allow:
  - sg1-0123456789abcdef0123456789abcdef
```

The fingerprint is made of the place (project, file, kind, name and the text around the value)
and of nothing of the value, so it cannot be used to guess it. It also means that a new value in
the same place stays allowed. The scan is a safety net, not a proof that a graph holds no secret.

### Signatures

A signature says who published a graph. It is made with `ssh-keygen` over `meta.json`, which
holds the project, the commit and the checksum of every file. In `config.yml`:

```yaml
version: 1
stores: {}
signing:
  key: /home/me/.ssh/id_ed25519      # signs what this computer publishes
  policy: require                    # off (default), warn or require
  policies:
    github.com/acme: warn            # for the projects of one owner
  signers:                           # the keys you trust
    alice: ssh-ed25519 AAAAC3Nza...
```

`SHAREDGRAPH_SIGNING_KEY` names the key instead of `signing.key`. Both take the absolute path of
a key file, or one that starts with `~/`, never the key itself. A key with a passphrase has to be
in the SSH agent. It needs OpenSSH 8.3 or later.

Trusted signers are only read from `config.yml`, never from a store: whoever can write a store
must not choose who is trusted. A store can ask for a policy with `signatures: require` in
`sharedgraph.yml`; the stricter of its policy and yours applies, and a store that requires
signatures receives no unsigned graph.

With `require`, `pull` leaves the copy you have when the published graph is not signed by a
trusted key; with `warn` it takes it and says so. Queries only use a copy whose signature was
verified when it was fetched, by a signer you still trust: after turning `require` on, run
`pull`. Graphs you build yourself are not checked.

The signed `meta.json` names its project, so a graph copied to another project is refused. An
older signed graph that is put back is noticed by the computers that saw a newer one: they refuse
a graph built before the newest they accepted. A computer that never saw it cannot tell. To accept
an older graph on purpose, publish a new build, or delete `signed.json` in the folder of the
project under `graphs` in the Sharedgraph home.

### Checking a store

```bash
sharedgraph verify           # the graph of the current project
sharedgraph verify --all     # every graph of its store
```

`verify` checks format, checksums, counts, the project each graph belongs to, its signature and
the secret scan. It exits with 1 on any problem. `--json` gives each one a code: `graph.format`,
`graph.checksum`, `graph.counts`, `graph.version`, `graph.project`, `signature.missing`,
`signature.invalid`, `signature.untrusted`, `signature.replayed`, `signature.unavailable` or
`secrets.found`.

### Files on your computer

The Sharedgraph home folder, with everything in it, is private to your user: mode `0700` on Linux
and macOS; on Windows an access list for you, the system and administrators, which needs no
elevation. A `SHAREDGRAPH_HOME` that holds other files is left as it is, and `doctor` says so.

A store may hold 5000 projects and 20,000 graphs. A fetch of a store with one branch may bring 1 GB,
which only matters when the server does not allow partial clone and the whole store is downloaded.
A store with a branch for each graph may hold 2000 of them, and a fetch of it may bring 64 MB for
each branch it asks for and 2 GB in all. A graph may expand to 256 MB.

## Coding agents

```bash
sharedgraph setup --dry-run                      # what would change
sharedgraph setup --agent codex --agent cursor   # only these
sharedgraph uninstall
```

Without `--agent`, `setup` installs into every agent it finds: Claude Code by its `claude` command,
the others by their command or their configuration folder. Only the configuration of your user is
changed, never one of a project.

| Agent | `--agent` | What `setup` changes |
| --- | --- | --- |
| Claude Code | `claude` | Installs the [plugin](#claude-code) |
| [Codex](https://learn.chatgpt.com/docs/extend/mcp) | `codex` | `config.toml` in `CODEX_HOME` or `~/.codex` |
| [Cursor](https://cursor.com/docs/mcp) | `cursor` | `~/.cursor/mcp.json` |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md) | `gemini` | `.gemini/settings.json` in `GEMINI_CLI_HOME` or your home folder |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers) | `copilot` | `mcp-config.json` in `COPILOT_HOME` or `~/.copilot` |

In a configuration file, `setup` adds one entry named `sharedgraph` and leaves the rest of the text
as it is, comments included. It keeps a copy of the file under `backups` in the Sharedgraph home
folder; such a copy holds whatever the file held, keys included. A file that cannot be read, or that
already has another server with that name, is not changed. `uninstall` takes out what `setup`
added, and leaves an entry that was changed afterwards.

The entry names Node.js and Sharedgraph by their absolute paths. Run `setup` again after moving or
reinstalling either of them, and do not run it through `npx`. An agent that does not pass your
environment on to its servers needs `SHAREDGRAPH_HOME` added to the entry by hand when you use it.

GitHub Copilot in Visual Studio Code keeps its servers elsewhere and is not configured.

### MCP server

`sharedgraph mcp` speaks the [Model Context Protocol](https://modelcontextprotocol.io) on standard
input and output, in the 2026-07-28 revision and in the 2025-06-18 and 2025-11-25 ones. It can be
added by hand to any client that starts such servers.

| Tool | Arguments |
| --- | --- |
| `callers`, `calls` | `name`, `deep`, `tests`, `limit` (at most 200), `within`, `cwd` |
| `path` | `from`, `to`, `within`, `cwd` |
| `impact` | `name`, `group`, `depth` (at most 20), `limit` (at most 200), `within`, `cwd` |
| `status` | `cwd` |

The tools answer with the same text as the commands, cut at 40,000 characters, and change nothing in
a project or a store. Like the commands, they may fetch a graph into the Sharedgraph home folder,
under the same [signature policy](#signatures). The project is the folder in `cwd`, otherwise the
root the client gives, otherwise the folder the server started in.

## Claude Code

The repository is also a Claude Code plugin. At the start of a session it says which graph the
project has and how old it is, and it gives the agent a skill to query it. It never stops a
session: when something fails it says nothing. It also updates the local copy in the background.
After a failure or a missing graph it waits an hour before trying that project again, and then a
day between attempts.

## Measurements

<!-- measurements:start -->

The same questions about public projects, asked to Claude Code without a graph, with the
graph used directly through graphify, and with Sharedgraph. A token count includes input,
cache reads, cache writes and output.

| Questions and model | Mode | Fully correct | Mean tokens | Mean cost (USD) | Tool calls |
| --- | --- | --- | --- | --- | --- |
| Small projects, Haiku | No graph | 174/180 | 51.7k | 0.0017 | 2.5 |
| Small projects, Haiku | graphify | 174/180 | 49.8k | 0.0019 | 2.4 |
| Small projects, Haiku | Sharedgraph | 177/180 | 43.1k | 0.0013 | 2.2 |
| Large projects, Haiku | No graph | 86/90 | 62.8k | 0.0023 | 4.0 |
| Large projects, Haiku | graphify | 87/90 | 75.4k | 0.0029 | 4.2 |
| Large projects, Haiku | Sharedgraph | 86/90 | 42.8k | 0.0015 | 2.0 |
| Large projects, Sonnet | No graph | 88/90 | 49.9k | 0.0197 | 2.7 |
| Large projects, Sonnet | graphify | 87/90 | 50.3k | 0.0240 | 2.4 |
| Large projects, Sonnet | Sharedgraph | 89/90 | 31.2k | 0.0101 | 1.2 |

Sharedgraph compared with no graph, with 95% intervals over the questions:

| Questions and model | Tokens | Cost per question (USD) | Tool calls | Fully correct (points) |
| --- | --- | --- | --- | --- |
| Small projects, Haiku | -17% (-28% to -4%) | -0.0003 (-0.0006 to -0.0000) | -0.3 (-0.9 to +0.2) | +2 (-1 to +4) |
| Large projects, Haiku | -32% (-42% to -19%) | -0.0008 (-0.0012 to -0.0004) | -2.0 (-3.1 to -1.0) | 0 (-7 to +7) |
| Large projects, Sonnet | -38% (-48% to -24%) | -0.0096 (-0.0137 to -0.0055) | -1.5 (-2.2 to -0.9) | +1 (-2 to +4) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="benchmark/charts/tokens-haiku-dark.svg">
  <img alt="Mean tokens per question by question type, large projects, Haiku" src="benchmark/charts/tokens-haiku-light.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="benchmark/charts/tokens-sonnet-dark.svg">
  <img alt="Mean tokens per question by question type, large projects, Sonnet" src="benchmark/charts/tokens-sonnet-light.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="benchmark/charts/correct-haiku-dark.svg">
  <img alt="Fully correct answers by project, Haiku" src="benchmark/charts/correct-haiku-light.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="benchmark/charts/correct-sonnet-dark.svg">
  <img alt="Fully correct answers by project, Sonnet" src="benchmark/charts/correct-sonnet-light.svg">
</picture>

In the Sharedgraph mode the agent decides whether to call the `sharedgraph` command; the other
runs only searched and read files. A shell command is the only way to call it, and the runs
that tried one, denied commands included, are 91 of 180 (Small projects, Haiku), 60 of 90 (Large projects, Haiku), 60 of 90 (Large projects, Sonnet).

Where it does not help:

- Questions that locate a file or ask for something that does not exist: change in mean tokens of +2% (Small projects, Haiku), 0% (Large projects, Haiku), -1% (Large projects, Sonnet).
- Small projects gain less: total tokens change -17% with Haiku on the small projects and -32% with Haiku and -38% with Sonnet on the large ones.
- Fully correct answers: express with Haiku had 27/30 with Sharedgraph and 28/30 without a graph.
- Fully correct answers: hugo with Haiku had 26/30 with Sharedgraph and 29/30 without a graph.
- The Hugo answers with Haiku were reviewed one by one. `hugo-01` missed the same caller, `OpenFilesForWriting`, in 3 of 5 rounds, and `hugo-03` ended with an empty answer in 1 of 5 rounds.

Method, raw runs, every table and the limits are in [benchmark](benchmark/README.md).

<!-- measurements:end -->

## Documentation

- [Documentation](https://docs.harrechea.dev/sharedgraph/)
- [Compatibility](docs/en/reference/compatibility.md)
- [Move a store to one branch](docs/en/guides/move-to-one-branch.md)
- [Update from 0.x](docs/en/guides/update-from-0x.md)
- [Add an engine](docs/en/project/contributing.md#add-an-engine)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)
- [Security](.github/SECURITY.md)

## Support

If this project is useful to you, you can support its maintenance on [Ko-fi](https://ko-fi.com/hectorae21).

## License

[Apache-2.0](LICENSE)
