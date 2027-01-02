---
title: Privacy and models
description: What leaves your computer when Sharedgraph builds and shares a graph.
---

The engine reads code on the computer that builds. With graphify, a model, when the project
names one, reads the documents, papers and images of the project. Each project has a `model`
policy in the store, and nothing goes to a model unless that policy allows it. The default is
`none`.

| `model` | Who reads the files | Needs |
| --- | --- | --- |
| `none` (default) | Nobody: only code is analyzed | Nothing |
| `local` | A model served by [Ollama](https://ollama.com) on the same computer | `graphifyy[ollama]`, and `OLLAMA_MODEL` to choose the model |
| `gemini` | Google Gemini | `graphifyy[gemini]`, `GEMINI_API_KEY` |
| `claude` | Anthropic Claude | `graphifyy[anthropic]`, `ANTHROPIC_API_KEY` |

A model an engine cannot use is refused by name: codebase-memory-mcp only takes `none`.

## Set the policy

```console
sharedgraph add https://github.com/acme/app.git --model gemini
```

Or edit `model` in [`sharedgraph.yml`](../reference/configuration.md#sharedgraph-yml), for the
store or for one project. A new policy takes effect when the branch next moves, or with
`sync --full`.

## Before content leaves the computer

`gemini` and `claude` send content out of the computer and may cost money. `build` and `sync`
list the committed files that may be sent, before the exclude patterns, and send nothing without
`--yes`. `build` also asks when a person is there.

```text
project: github.com/acme/app at d52eb9b774
engine: graphify, model: gemini
committed files: 5 (581 bytes), minus: *.svg, *.lock, package-lock.json, pnpm-lock.yaml, *.min.js, dist/**, build/**
The content of these files may be sent to the gemini model: src/app.js, src/config.js, src/logger.js, src/server.js, test/config.test.js
model.denied: Nothing was sent to the gemini model.
hint: Run it again with --yes to agree without being asked.
```

The [scheduled job](keep-graphs-up-to-date.md#run-it-as-a-scheduled-job) does not pass `--yes`,
so it does not build those projects.

`local` is refused when `OLLAMA_BASE_URL` or `OLLAMA_HOST` points to another computer, or when
`OLLAMA_MODEL` names a model that Ollama runs in its cloud.

## What is built

The graph is built from a clean export of a commit. Uncommitted files never reach a shared
graph, and no filter of the project runs: files kept in Git LFS or git-crypt reach the engine as
their stored pointer or cipher text. A new store excludes SVG files, lock files, minified
JavaScript, `dist/` and `build/`. The `exclude` of a project adds patterns to the default ones.

## What is shared

Publishing pushes `graph.json.gz`, `meta.json` and, when there is one, `report.md` and the
signature to your store. They describe your code, so protect the store as you protect the code.
Before that, a [secret scan](secrets.md) reads the graph and its report.

## What Sharedgraph never does

- It sends no telemetry. It talks to your Git remotes and, for projects that follow their
  [protected branches](protected-branches.md), to the API of their host, and to a model only as
  said above. The [local counts](../reference/configuration.md#local-counts) stay on your
  computer.
- It writes no files, hooks or Git configuration inside a project.
- It does not save or print credentials from a remote address.

More in [Security](../concepts/security.md) and the
[privacy policy](../reference/privacy-policy.md).
