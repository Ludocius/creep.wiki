# Architecture

Diagrams of `creep`, updated at each per-version architecture review ([ADR 0005](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0005-auditor-architecture-review.md)). Last update: 2026-11-19, v0.2 in progress at `9ff3074` (language-agnostic analysis, [ADR 0017](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0017-language-agnostic-analysis.md): `internal/discover` [#268](https://github.com/sneakercreepers/creep/pull/268), wired in and `internal/static` removed [#270](https://github.com/sneakercreepers/creep/pull/270); installed-tree vendor rule with `internal/gitindex` [#267](https://github.com/sneakercreepers/creep/pull/267); scan deadline [#269](https://github.com/sneakercreepers/creep/pull/269); sandbox network, database and canary [#264](https://github.com/sneakercreepers/creep/pull/264); state lock [#263](https://github.com/sneakercreepers/creep/pull/263)); previous: 2026-11-16, v0.1 complete. The source of truth is [docs/architecture.md](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md); if they disagree, the document wins. How the build differs from the original design: [docs/design.md](https://github.com/sneakercreepers/creep/blob/main/docs/design.md#changes-since-the-original-design).

## Context

```mermaid
flowchart LR
  dev["Developer or CI<br/>(flags, config, policy)"] --> creep["creep<br/>(one Go binary)"]
  repo[("Local repo<br/>untrusted content")] --> creep
  creep -- "HTTPS, allowlisted, consented" --> models["Model endpoints"]
  creep -- "stdin/stdout, through the gateway" --> cli["Model CLI<br/>(claude, gemini, codex, ollama)"]
  creep -- "fixed args, offline" --> scanners["gitleaks, osv-scanner<br/>(optional)"]
  creep -- "CLI via os/exec, local endpoint only (sandbox)" --> docker["Docker / Podman<br/>(internal run network, images pulled by the operator)"]
  creep --> out[("Reports SARIF/JSON/MD<br/>run state JSONL, .creep/lock<br/>egress.log, payloads/")]
```

## Pipeline

```mermaid
flowchart LR
  cal["1 calibrate<br/>tier S/M/L"] --> plan
  subgraph disc["2 discover (language-agnostic, ADR 0017)"]
    direction TB
    inv["inventory<br/>languages, manifests, containers<br/>by file name and bytes"] --> trip["tripwire<br/>sink signatures on redacted bytes"]
    inv --> mdl["model discovery<br/>whole redacted files, canary per batch,<br/>closed schema of spans and enums"]
  end
  trip -->|"union, worst-case flags"| plan["3 planner<br/>IDs, enums, booleans, bounded numbers; no model call"]
  mdl -->|"union, worst-case flags"| plan
  plan --> read["4 reader<br/>redacted slices, closed schema"]
  read --> verify["5 sandbox + verify (v0.2)"]
  verify --> fix["6 fix (v3)"]
  read --> report["7 report<br/>SARIF, JSON, Markdown<br/>exit 4 if incomplete"]
  scan["scanrun<br/>gitleaks, osv-scanner"] --> report
  verify --> report
  subgraph gw["gateway (calibrate, discovery and reader calls)"]
    direction LR
    r["redact.File"] --> f["fragment"] --> c["consent"] --> b["token budget, AIMD"] --> e["egress.log write-ahead"]
    e --> s["send: allowlisted dialer (HTTP)"]
    e --> x["run: EgressLog.Exec (command, ADR 0014)"]
  end
  cal -.-> gw
  mdl -.-> gw
  read -.-> gw
```

Step 2 has no per-language code ([#265](https://github.com/sneakercreepers/creep/issues/265), built in #268 and #270). The **inventory** classifies every file by name and bytes (`internal/discover/inventory.txt`); the **tripwire** matches one cross-language table of sink signatures on the redacted bytes, with no parser; **model discovery** sends whole redacted source files through the gateway, up to 8 per batch with one synthetic canary file, and the model proposes entry points, sinks and auth as line spans and enums that creep validates against the file, gives its own IDs and caps per file. The two are combined by union only: model output can add a candidate, never remove one, and every candidate reaches the planner with worst-case flags (`DynamicArg`, not `Parameterized`, `Authenticated` or `Indirect`, every method). A batch whose reply misses the canary or is invalid is `parse_failed`. Before the first model call, `scan` prints on stderr the endpoint and how many whole files discovery may send (ADR 0017 D1). v0.1's `internal/static` (tree-sitter in wazero, Flask, FastAPI and Express) is removed; its language-neutral rules live in `internal/repofile`, and `go.mod`'s only direct dependency is `go.yaml.in/yaml/v3`.

A command model passes the tool canary at `creep doctor` and at every scan start; a reply that leaves files in the CLI's empty working directory is dropped. Each call runs in a private `<user cache>/creep/model/run-*` directory (never the system temp directory): every ancestor up to home must be a real directory others cannot write to, and empty `.env`, `.gemini/.env` and `.git` stop files end the CLIs' upward searches there (#229, ADR 0014 amended).

## Components and layers

Arrows point from a package to what it may import. `planner` and `reader` never import each other. Only `gateway` reaches the network; only `gateway` (model CLIs), `scanrun` (scanners) and `sandbox` (docker or podman CLI, ADR 0016) may import `os/exec`.

```mermaid
flowchart BT
  subgraph L0["layer 0"]
    exitcode; buildinfo; presets; gitindextest["gitindex/gitindextest"]
  end
  subgraph L1["layer 1"]
    config; redact; gitindex; repofile
  end
  subgraph L2["layer 2"]
    gateway; gatewaytest["gateway/gatewaytest"]
  end
  subgraph L3["layer 3"]
    models; state
  end
  subgraph L4["layer 4"]
    calibrate; planner; reader; discover
  end
  subgraph L5["layer 5"]
    report; scanrun; sandbox
  end
  subgraph L6["layer 6"]
    verify; mcp
  end
  subgraph L7["layer 7"]
    cli
  end
  subgraph L8["layer 8"]
    cmd["cmd/creep"]
  end
  config --> exitcode & presets
  gitindex --> gitindextest
  gateway --> config & redact & exitcode
  models --> gateway & config
  state --> config
  calibrate --> models & gateway & redact & state & config
  planner --> models & state & config
  reader --> models & gateway & redact & state & config & repofile
  discover --> models & gateway & redact & state & config & repofile
  report --> state & config & buildinfo
  scanrun --> repofile
  sandbox --> repofile
  verify --> sandbox & state & config
  mcp --> report & state & config
  cli -->|"any lower layer (*)"| L6 & L5 & L4 & L3 & L2 & L1 & L0
  cmd --> cli
```

`repofile` (layer 1, no internal imports) holds the language-neutral file rules moved out of `static` (#265 step C): vendor, generated and minified marks, vendor evidence, optional-scanner lookup with final-path refusal, and the line escaping shared by the reader and discovery. `gitindex` reads the paths a git index tracks without running git, so the CLI can prove an installed vendor tree (#213). `discover` is never imported by `planner`; the CLI copies only its IDs, enums and flags into `planner.Input`.

`sandbox` is built (#21): runtime detection (rootless, then Docker Desktop `vm`, then rootful with a warning), a local endpoint only (`unix://` or `npipe://` pinned with `--host`, no remote Podman), and one hardened `run` builder (`--network=none`, `--cap-drop=ALL`, `no-new-privileges`, read-only root, user 65534, pids, memory and CPU limits, `--log-driver=none`, every proxy variable empty, `--pull=never`, digest-pinned images, an image `VOLUME` only when one of the package's own tmpfs mounts covers it). Containers carry per-run labels; `creep clean` removes containers first, then networks. Built in #22 (ADR 0016 amendment, accepted):

- **Run network.** One bridge network per run, `creep-<run>`, created `--internal` with IPv6 off; on Docker also `inhibit_ipv4`, so the host cannot reach containers on it. Rootful Podman keeps a host-side address and gets no network (`ErrHostReachable`). No port is published and no host network is built. Only PoC batches and the database attach to it; plain `Run` stays `--network=none`.
- **Synthetic database.** PostgreSQL 17.12 (Alpine), pinned by digest, seeded only with the repository's migrations (one read-only seed file from the 0700 work directory), data and socket on tmpfs, user 65534, a fresh synthetic password, alias `db`.
- **Network canary.** Pinned BusyBox on the run network before every PoC batch and before the database: two controls must succeed (its own alias, TCP to itself) and four outside probes must fail. A probe that gets through (`ErrNetworkLeak`) or any other canary failure (`ErrCanary`) aborts the run for good.
- **Images.** creep never pulls; `creep doctor` lists the two pinned images and prints the exact `docker pull` line for a missing one. Residuals: threat model X10–X12.

`state` takes an exclusive, non-blocking lock on `.creep/lock` in `NewRun` and `Resume`, held until `Run.Close` (`flock` on Unix, an unshared handle on Windows, standard library only; other platforms fail closed). A second run fails at once with `state.ErrLocked` (exit 2); the OS drops the lock when a process dies. `creep scan` takes the lock before it removes old reports (#160).

Not built yet: `verify` (v0.2) and `mcp` (v0.3).

## Trust rules after the v0.1 pentest

The release pentest fixes ([#231](https://github.com/sneakercreepers/creep/pull/231)) tightened four boundaries; v0.2 fixes (#239, #245, #253, #257, #263, #267, #269, #270) added the rules marked with their issue. The diagrams above are unchanged; these rules sit on the "untrusted repository" edge of the context diagram and on the release pipeline.

```mermaid
flowchart LR
  proj[("./creep.yaml<br/>untrusted")] -->|"tighten only"| config
  user["policy · user file · --config · flags"] --> config
  config -->|"model.contract/run/env/preset/name/tier,<br/>sandbox.*, egress.allow, scanners.enabled,<br/>report.formats, output.format:<br/>refused from project"| x1(("exit 2"))
  config -->|"budget, timeout, output cap,<br/>calibration age: lower only"| ok["effective config"]
```

- **Project file only tightens.** `./creep.yaml` cannot set `model.contract`, `model.endpoint`, `model.run`, `model.env`, `model.preset`, `model.name`, `egress.allow`, `sandbox.enabled`, `sandbox.runtime`, `scanners.enabled` (#62, ADR 0013 amended), `model.tier`, `report.formats` or `output.format` (#250); it may only make gates stricter than the built-in gate, the policy limit and the inherited gate from the user file or policy defaults (#249), and only lower `budget.max_tokens`, `budget.max_calls`, `model.timeout_seconds`, `model.max_output_bytes` and `calibration.cache_days`. A violation is a config error (exit 2) that names both sources. A lowered budget, model timeout or output cap cannot hide work: a budget skip, refused call or cut reply makes the run incomplete (exit 4). `CREEP_POLICY` must be absolute and `./creep.yaml` opens without following links (#63).
- **Skips need evidence.** A vendor tree is listed unread only when it is installed: its package manager's mark is a regular file with exact case (`node_modules/<pkg>/package.json`, `venv/pyvenv.cfg`, `.venv/pyvenv.cfg`) **and** the root git index tracks nothing inside it or above it, judged by file identity so NTFS short names, case or Unicode aliases count (`internal/gitindex`, #267). Go and PHP marks vouch for nothing; with no git index creep can read whole, every vendor file is read. Any other declared skip (unproven vendor path, generator header, minified shape) is believed only for a file discovery read in full with no candidate. A complete run prints how many files it left out by design (vendor, generated, minified) in text, Markdown and SARIF (ADR 0009 amendment #213). Residual: a `.git` that came with the scanned tree (an archive) is trusted.
- **Exit 0 needs a full read** (ADR 0017 D2, ADR 0009 note for #265). A run exits 0 only when every inventoried source file not left out by design was read in full by discovery, every discovery canary was found and every tripwire candidate was evaluated, on top of ADR 0009's rules (early stops, skipped sinks, partial slices, failed scanners). A missed canary or invalid reply makes its batch `parse_failed`; a file that fits no discovery call is `too_large`, never split; a repository read in full with no candidate exits 0 with its readable classes covered. `no_routes`, `unsupported_language` and `syntax_error` are no longer emitted (still valid in report v1, which does not change). Residuals: a file whose extension the inventory lacks (plain HTML, shell, SQL, config) is neither read nor listed; a sink with no tripwire signature that an injected file hides from the model is missed (threat model R9, R19).
- **Scan deadline.** `budget.max_seconds` (default 7200, project file may only lower it) bounds discovery, redaction, the reader and the scanners after calibration; past it nothing more is read, every file and hypothesis left is `budget`, reports are written and the run exits 4 (#269, ADR 0009 amendment #260). `creep estimate` is bounded the same way (`PARTIAL ESTIMATE`).
- **Planted state fails closed.** A planted `.creep` file or link, or a `lock` that is a directory, link or FIFO, stops the scan with exit 2 before anything is scanned. A malformed or non-regular cache entry is a miss in live mode (never served) and fails closed in replay (exit 4). Production opens state only with `state.OpenUser`; `state.OpenWithSecret` (the public fixture key) works only in a `go test` binary, and a `state.key` with a fixed pattern is refused (#160, threat model R18).
- **`.creep` is cleaned.** Every `.creep/report.*` is removed before a run (a link is removed, not followed; an unremovable name stops with exit 2 before any model call), and `.creep/.gitignore` is written when missing. The scan cache key includes the endpoint.
- **Release guard is main-only.** The release workflow builds a `v*` tag only if its commit is an ancestor of `origin/main`; a `release/*` branch is refused until it has its own ruleset.
- **Presets close what their flags can.** `gemini` adds `--skip-trust` and blocks MCP servers, and is API-key only (`GEMINI_API_KEY`); `codex` adds `--ignore-user-config`, the shell and image tools off and `project_root_markers=[]`. There is no `antigravity` preset: Antigravity CLI cannot switch its tools off (#258). A `verified: true` preset's argv is pinned by `TestVerifiedPresetsArePinned` (#229, ADR 0015 amended).
- **Accepted residual.** The `codex` and `gemini` presets can still read host files the tool canary cannot see (user settings, `~/.codex/AGENTS.md`), so both stay `host_reads: unbounded` (ADR 0015, threat model C6); creep warns at `doctor` and every scan.

## Engineering principles

[docs/architecture.md §8](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md#8-engineering-principles): defaults the developer follows and the auditor checks on every PR (patterns only for real duplication, deep modules, tests on edge cases and failure paths, bounded work, Go-style SOLID, plain functions first).

## Fitness functions

[docs/architecture.md §9](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md#9-fitness-functions): automated checks that guard architectural properties. Among them: network only through `gateway`, `os/exec` only in `gateway`, `scanrun` and `sandbox`, every container hardened and cleaned, the layer table, no dependency without an ADR, the 400-line file cap, redaction leak and linearity tests, and no text in planner input, and the tripwire's recall on the testdata apps (`TestTripwireRecall`). The fixed protections each have a test with a broken fixture, run by the required CI job `protections` (`make protections`, #17).

## Evolutionary architecture

[docs/architecture.md §10](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md#10-evolutionary-architecture): which ideas from *Building Evolutionary Architectures* creep adopts for a single-binary CLI (fitness functions, incremental change, anticorruption layer, data over code) and which it skips on purpose.
