---
title: Privacy policy
description: What data Sharedgraph keeps on your computer, what it sends and to whom.
---

This policy applies to the Sharedgraph command, its MCP server and the VS Code extension. It is
published by Hector Arrechea (hector-ae21). Last updated 2 January 2027.

## Summary

Sharedgraph needs no account and has no telemetry, analytics or advertising. The author runs no
server for Sharedgraph and receives no data from it. Data goes only to services you choose.

## Data kept on your computer

Sharedgraph keeps these in `~/.sharedgraph/`, or in the folder that `SHAREDGRAPH_HOME` names:

- settings (`config.yml`);
- copies of stores and graphs, and what an engine keeps to build them;
- temporary build files, and the project copies that `measure` makes;
- the folders where your projects are checked out, and notes of what `setup` installed and of
  background updates;
- lock files, which hold a process number and the computer name;
- backups of agent configuration files, taken before Sharedgraph changes them;
- local counts in `stats.json`.

The [local counts](configuration.md#local-counts) hold, for each project, its name, the number of
questions by command, when its graph was last used, and the commit, build time and size of that
graph. They also hold the date counting started. They do not hold the text of a question or a
symbol name. `stats: false` in `config.yml` turns them off, and `sharedgraph stats --reset`
deletes them.

The VS Code extension stores only the last commits for which it told you the graph was behind.

## Data sent, and to whom

| Data | Recipient | When |
| --- | --- | --- |
| The graph, its report when there is one, its metadata (project address, branch, commit, dates, engine, model policy, package names) and the optional signature | Your store, the Git repository you choose | `publish` and `sync` |
| Store settings, the README and the scheduled job | The store | Commands that change the store |
| The project path, and the credential Git already has for that host, or `SHAREDGRAPH_READ_TOKEN` when it is set and the project is on the host of the store | The API of the GitHub, GitHub Enterprise or GitLab host of the project, over HTTPS | Only for a project that follows its [protected branches](../guides/protected-branches.md): in `sync`, and in `publish` of a branch other than the listed one |
| Ordinary Git requests, with your own Git credentials | The Git hosts of your projects and stores | Reading or downloading projects and graphs |
| The content of committed documents, papers and images | Google Gemini or Anthropic Claude | Only if the model policy of the project is `gemini` or `claude` and you agree. The default is `none` |
| The questions of your question file, and what Claude Code reads of the project and its graph to answer them | Anthropic, through Claude Code | Only [`measure`](commands.md#sharedgraph-measure), after you agree |

Commits in the store carry the Git author name and email configured on the computer, or
`sharedgraph` and `sharedgraph@localhost` when there are none.

Google and Anthropic handle what they receive under their own policies:
[Google](https://policies.google.com/privacy) and
[Anthropic](https://www.anthropic.com/legal/privacy). With the `local` policy the content stays on
your computer.

## Personal data in a graph

A graph holds names of files, functions and types, and what the engine adds, such as comments. It
has no source code. It can contain personal data if the code does. The
[secret scan](../guides/secrets.md) looks for secrets, not for personal data. Whoever can read
the store can read the graph.

## Your choices

- Keep the `model` [policy](../guides/privacy-and-models.md) at `none` or `local`, or decline the
  question before anything is sent.
- Set `stats: false` to stop the local counts.
- [Remove a project or a graph](../guides/remove-a-project.md) from a store with
  `sharedgraph remove`.
- Delete the Sharedgraph home folder to delete what Sharedgraph holds on your computer.

Copies that others downloaded, or that a Git host or a model provider keeps, are outside the
control of Sharedgraph.

## Retention

Data on your computer stays until you delete it. Data in a store stays until you or whoever
manages the store removes it, and the host of the store may keep copies.

## Other programs

Git, graphify, codebase-memory-mcp, the Git host and your coding agent have their own policies.
What an agent asks the MCP server is answered to that agent, so the answers reach it and the model
it uses.

## Changes

Changes are published on this page. Its history is in the
[repository](https://github.com/hector-ae21/ai_sharedgraph).

## Contact

Write to [support@harrechea.dev](mailto:support@harrechea.dev). To report a security problem, see
[Security](../concepts/security.md).
