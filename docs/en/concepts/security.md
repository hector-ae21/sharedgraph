---
title: Security
description: What Sharedgraph checks, how it protects the files of your computer and what a store can and cannot do.
---

Sharedgraph treats a project folder and a store as possibly hostile.

## Reading a project

- Programs are started only from `PATH`, or from the absolute path set in `config.yml`. A program
  inside a project is never run. Engine paths in `config.yml` must be absolute.
- Reading a project stays on your computer: it fetches nothing, runs no hook or program of the
  repository and does not rewrite its index, also in partial clones.
- Git filters of a project never run during `build`.
- In a partial clone, queries answer from what the clone holds. `build` needs every file of the
  commit: `git fetch --refetch --no-filter origin` brings them.

## What is checked

| When | Check |
| --- | --- |
| Before publishing | A [secret scan](../guides/secrets.md) of the graph and its report |
| When downloading | File names, sizes, checksums and counts. See [how a store is read](../guides/store-repository.md#how-it-is-read) |
| Before expanding a graph | Its [signature](../guides/signatures.md), when a policy asks for one |
| When reading a graph | A graph with far more values than its size explains, very long source paths or very deep nesting is refused |
| When printing | Text from a graph is quoted and bounded where it could read as an answer, and control and invisible characters are removed |
| On request | `sharedgraph verify` checks a published graph, or every one with `--all` |

## What a store can and cannot do

A store can:

- list projects and groups, and say the engine, model policy and exclusions of each;
- ask for a signature policy, which can only make yours stricter;
- allow a secret finding by its fingerprint.

A store cannot:

- run a program on your computer;
- choose whom you trust: signers are only read from your `config.yml`;
- send content to a model without you: `build` and `sync` need `--yes`, or your answer.

Whoever can write a store can change what it holds, including the policy of models and the
`allow` list. Protect it as you protect the code.

## Files on your computer

The Sharedgraph home folder, with everything in it, is private to your user: mode `0700` on
Linux and macOS; on Windows an access list for you, the system and administrators, which needs no
elevation. A `SHAREDGRAPH_HOME` that holds other files is left as it is, and `doctor` says so.
Backups of agent configuration files under it hold whatever those files held.

## What leaves your computer

There is no telemetry. Sharedgraph talks to your Git remotes and, for projects that follow their
[protected branches](../guides/protected-branches.md), to the API of their host. It sends content
to a [model](../guides/privacy-and-models.md) only when you allow one. On Windows, the MCP server
does not open network folders unless it was started in one. The
[privacy policy](../reference/privacy-policy.md) says what is kept and sent.

Vulnerabilities in Git and in the engines are outside what Sharedgraph covers, and so is who can
write to your store. Report a vulnerability through
[private reporting](https://github.com/hector-ae21/ai_sharedgraph/security/advisories/new).
