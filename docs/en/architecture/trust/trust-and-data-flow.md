---
title: Trust and data flow
description: What Sharedgraph 1.x trusts, what it treats as data and what leaves the computer.
---

![The user, config.yml and the home folder are trusted; a clone and a store are not; only the engine can reach a model](../../../_assets/diagrams/trust-and-data-flow.svg)

[Open the PlantUML source](../../../_assets/diagrams/sources/trust-and-data-flow.puml)

## Trusted

| Element | Why |
| --- | --- |
| The user, and `config.yml` | It says which stores, signers and engines apply. Only the user writes it |
| The home folder | Private to the user. `doctor` says so when it is not |
| Programs on `PATH` | Git, `ssh-keygen` and the engines. A program inside a project is never one of them |

## Not trusted

| Element | What protects the user |
| --- | --- |
| A clone | It is read without running a hook, a filter or a helper that it configures, and without fetching what is missing |
| `sharedgraph.yml` | Unknown keys and unsafe values are refused. It can make a policy stricter, and never looser |
| A published graph | Known names, sizes, checksums, counts and, when a policy asks, a signature |
| Text in a graph | Cleaned and bounded before it is printed |
| Roots that an MCP client sends | Only local folders are opened |

The [security](../../concepts/security.md) page lists the checks. Here you see where
they stand.

## What a writer of the store can do

Whoever can push to a store can replace its graphs, its list and its settings. So they
can:

- give wrong answers to those who do not require signatures;
- name a model for a project, which still needs the agreement of whoever builds;
- allow a finding of the secret scan of the kinds that can be allowed.

They cannot start a program on another computer, choose the signers of a reader, or make
a reader accept an unsigned graph when the policy of that reader is `require`.

## What leaves the computer

| Data | Where to | When |
| --- | --- | --- |
| The graph, its report and its metadata | The store | `publish` and `sync` |
| `sharedgraph.yml`, the README and the job | The store | Commands that change the list |
| The path of a project and a credential for its host | The API of that host | `sync` and `publish`, for a project that follows its [protected branches](../../guides/protected-branches.md) |
| Documents, papers and images of a project | The model that the project names | `build` and `sync`, after agreement |
| Names of a store | A folder that you choose | `site` |

A graph holds names of files, functions and types, and what the engine adds, such as
comments. It has no source code. Whoever reads a store can read those names.

There is no telemetry. The local counts stay in the home folder.

## Credentials

Sharedgraph does not store tokens. Git signs in with what the user has set up, and is
never allowed to ask in the middle of a command. A password in an address is dropped,
and it is not printed. A signing key is given to `ssh-keygen` by its path, and
Sharedgraph does not read it.

## Evidence

- [`src/core/exec.ts`](https://github.com/hector-ae21/ai_sharedgraph/blob/v1.x/src/core/exec.ts),
  [`src/core/executable.ts`](https://github.com/hector-ae21/ai_sharedgraph/blob/v1.x/src/core/executable.ts),
  [`src/core/private.ts`](https://github.com/hector-ae21/ai_sharedgraph/blob/v1.x/src/core/private.ts),
  [`src/core/text.ts`](https://github.com/hector-ae21/ai_sharedgraph/blob/v1.x/src/core/text.ts)
- [`programs.test.ts`](https://github.com/hector-ae21/ai_sharedgraph/blob/v1.x/test/security/programs.test.ts):
  "a program in the project folder is never started in place of git or graphify"
- [`hardening.test.ts`](https://github.com/hector-ae21/ai_sharedgraph/blob/v1.x/test/security/hardening.test.ts):
  "reading a project leaves its index alone and runs no hook"
- [`hardening.test.ts`](https://github.com/hector-ae21/ai_sharedgraph/blob/v1.x/test/security/hardening.test.ts):
  "reading a project never fetches a missing object through what its configuration names"
- [`private.test.ts`](https://github.com/hector-ae21/ai_sharedgraph/blob/v1.x/test/security/private.test.ts):
  "the home folder and what it holds are private to their user"
- [`project.test.ts`](https://github.com/hector-ae21/ai_sharedgraph/blob/v1.x/test/core/project.test.ts):
  "credentials never reach the identity or the message"
