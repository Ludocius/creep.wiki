# creep wiki

`creep` is a model-agnostic CLI, written in Go as a single binary (Apache-2.0), that finds vulnerabilities in your own local source code with whatever model you have, small or large, local or cloud. It calibrates your model per vulnerability class, reports what it did **not** check (exit 4 for an incomplete run), redacts secrets before any model call and logs every call in `egress.log`.

New here? Start with the [Quickstart](Quickstart). [docs/architecture.md](https://github.com/Ludocius/creep/blob/main/docs/architecture.md) and the [ADRs](Decisions) are the source of truth; this wiki summarizes and links to them.

**Status (2026-12-20):** [`v0.12.0`](https://github.com/Ludocius/creep/releases/tag/v0.12.0) is the latest release. `v0.13.0` is being released: [what changes](v0.13-Progress). All versions: [Release history](Release-History).

## Start here

Tutorials: from nothing to a first verified result.

| Page | What it covers |
|---|---|
| [Quickstart](Quickstart) | install, configure the model outside the repository, scan, verify |
| [Install and verify](Install-and-verify) | Go, Homebrew, Scoop or a release archive; signature, checksums and provenance |
| [FAQ](FAQ) | short answers to common questions |

<a id="contributor-guides-v03"></a>

## How-to guides

Steps for one task.

| Page | What it covers |
|---|---|
| [CI with the Action](CI-with-the-Action) | `action.yml`, `--mode pr\|nightly`, `--changed`, `--baseline`, minimal permissions |
| [Nightly scan](Nightly-scan) | a scheduled workflow that verifies findings |
| [Sandbox](Sandbox) | turn on the sandbox, isolation levels, Podman for enterprises |
| [Using creep from an agent (MCP)](Using-creep-from-an-agent) | register `creep mcp` in Claude Code or any MCP client |
| [Writing recipes](Writing-recipes) | write, lint, test and install a recipe pinned with `creep.lock` |
| [Sharing model results](Sharing-model-results) | run `creep bench` or copy your calibration table; what is safe to share |

## Reference

Facts to look up.

| Page | What it covers |
|---|---|
| [Commands and flags](Commands-and-flags) | every command and flag; incremental scans |
| [Configuration](Configuration) | layers, what the repository's `creep.yaml` cannot do, scan deadline, optional scanners |
| [Output and exit codes](Output-and-exit-codes) | report files, exit codes 0 to 4, baselines and accepted risks |
| [Verification statuses](Verification-statuses) | what each finding status means; `creep reproduce` |
| [Models and presets](Models-and-presets) | `claude-code`, `gemini`, `codex`, `ollama`, the HTTP contract, your own model CLI |
| [Local models](Local-models) | Ollama setup and what a small local model does today |
| [Languages](Languages) | what is read, what is not, and the language limits |

## Explanation

How creep works and why.

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | context, pipeline, components and layers diagrams; principles and fitness functions |
| [Guarantees and limits](Guarantees-and-limits) | the fixed guarantees, classes not looked for, redaction, vendor and link limits |
| [Calibration](Calibration) | tiers, cost, cache and the unfit-model floor |
| [Decisions](Decisions) | Architecture Decision Records |

## Project

Plans, releases and how the project is run.

| Page | What it covers |
|---|---|
| [Roadmap](Roadmap) | every version and its scope |
| [Release history](Release-History) | every release, its date and its progress page |
| [Development workflow](Development-Workflow) | agent loop, branch, commit and PR conventions, `make check` |
| [Release process](Release) | how a release runs (maintainers) |
| [State history](State-History) | AGENTS.md's full Current state before it was capped (archive) |
