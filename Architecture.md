# Architecture

Diagrams of `creep`, updated at each per-version architecture review ([ADR 0005](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0005-auditor-architecture-review.md)). Last update: 2026-11-19, v0.2 in progress (layers renumbered for `internal/sandbox`, [#252](https://github.com/sneakercreepers/creep/pull/252)); previous: 2026-11-16, v0.1 complete. The source of truth is [docs/architecture.md](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md); if they disagree, the document wins. How the build differs from the original design: [docs/design.md](https://github.com/sneakercreepers/creep/blob/main/docs/design.md#changes-since-the-original-design).

## Context

```mermaid
flowchart LR
  dev["Developer or CI<br/>(flags, config, policy)"] --> creep["creep<br/>(one Go binary)"]
  repo[("Local repo<br/>untrusted content")] --> creep
  creep -- "HTTPS, allowlisted, consented" --> models["Model endpoints"]
  creep -- "stdin/stdout, through the gateway" --> cli["Model CLI<br/>(claude, gemini, codex, ollama)"]
  creep -- "fixed args, offline" --> scanners["gitleaks, osv-scanner<br/>(optional)"]
  creep -- "CLI via os/exec, local endpoint only (sandbox)" --> docker["Docker / Podman"]
  creep --> out[("Reports SARIF/JSON/MD<br/>run state JSONL<br/>egress.log, payloads/")]
```

## Pipeline

```mermaid
flowchart LR
  cal["1 calibrate<br/>tier S/M/L"] --> plan
  stat["2 static<br/>IDs and enums only"] --> plan["3 planner<br/>hypotheses, no model call"]
  plan --> read["4 reader<br/>redacted slices, closed schema"]
  read --> verify["5 sandbox + verify (v0.2)"]
  verify --> fix["6 fix (v3)"]
  read --> report["7 report<br/>SARIF, JSON, Markdown<br/>exit 4 if incomplete"]
  scan["scanrun<br/>gitleaks, osv-scanner"] --> report
  stat -.-> scan
  verify --> report
  subgraph gw["gateway (calibrate and reader calls)"]
    direction LR
    r["redact.File"] --> f["fragment"] --> c["consent"] --> b["token budget, AIMD"] --> e["egress.log write-ahead"]
    e --> s["send: allowlisted dialer (HTTP)"]
    e --> x["run: EgressLog.Exec (command, ADR 0014)"]
  end
  cal -.-> gw
  read -.-> gw
```

A command model passes the tool canary at `creep doctor` and at every scan start; a reply that leaves files in the CLI's empty working directory is dropped. Each call runs in a private `<user cache>/creep/model/run-*` directory (never the system temp directory): every ancestor up to home must be a real directory others cannot write to, and empty `.env`, `.gemini/.env` and `.git` stop files end the CLIs' upward searches there (#229, ADR 0014 amended).

## Components and layers

Arrows point from a package to what it may import. `planner` and `reader` never import each other. Only `gateway` reaches the network; only `gateway` (model CLIs), `scanrun` (scanners) and `sandbox` (docker or podman CLI, ADR 0016) may import `os/exec`.

```mermaid
flowchart BT
  subgraph L0["layer 0"]
    exitcode; buildinfo; presets
  end
  subgraph L1["layer 1"]
    config; redact
  end
  subgraph L2["layer 2"]
    gateway
  end
  subgraph L3["layer 3"]
    models; state
  end
  subgraph L4["layer 4"]
    static; calibrate; planner; reader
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
  gateway --> config & redact & exitcode
  models --> gateway & config
  state --> config
  static --> state & config
  calibrate --> models & gateway & redact & state & config
  planner --> models & state & config
  reader --> models & gateway & redact & state & config
  sandbox --> static
  report --> state & config & buildinfo
  verify --> sandbox & state & config
  scanrun --> static
  mcp --> report & state & config
  cli -->|"any lower layer (*)"| L6 & L5 & L4 & L3 & L2 & L1 & L0
  cmd --> cli
```

`sandbox` is built (#21): runtime detection (rootless, then Docker Desktop `vm`, then rootful with a warning), a local endpoint only (`unix://` or `npipe://` pinned with `--host`, no remote Podman), and one hardened `run` builder (`--network=none`, `--cap-drop=ALL`, `no-new-privileges`, read-only root, user 65534, pids, memory and CPU limits, `--log-driver=none`, every proxy variable empty, `--pull=never`, digest-pinned images, no image that declares a `VOLUME`). Containers carry per-run labels; `creep clean` removes them. Not built yet: `verify` (v0.2) and `mcp` (v0.3).

## Trust rules after the v0.1 pentest

The release pentest fixes ([#231](https://github.com/sneakercreepers/creep/pull/231)) tightened four boundaries; v0.2 fixes (#239, #245, #246, #251, #253, #257) added the rules marked with their issue. The diagrams above are unchanged; these rules sit on the "untrusted repository" edge of the context diagram and on the release pipeline.

```mermaid
flowchart LR
  proj[("./creep.yaml<br/>untrusted")] -->|"tighten only"| config
  user["policy · user file · --config · flags"] --> config
  config -->|"model.contract/run/env/preset/name/tier,<br/>sandbox.*, egress.allow, scanners.enabled,<br/>report.formats, output.format:<br/>refused from project"| x1(("exit 2"))
  config -->|"budget, timeout, output cap,<br/>calibration age: lower only"| ok["effective config"]
```

- **Project file only tightens.** `./creep.yaml` cannot set `model.contract`, `model.endpoint`, `model.run`, `model.env`, `model.preset`, `model.name`, `egress.allow`, `sandbox.enabled`, `sandbox.runtime`, `scanners.enabled` (#62, ADR 0013 amended), `model.tier`, `report.formats` or `output.format` (#250); it may only make gates stricter than the built-in gate, the policy limit and the inherited gate from the user file or policy defaults (#249), and only lower `budget.max_tokens`, `budget.max_calls`, `model.timeout_seconds`, `model.max_output_bytes` and `calibration.cache_days`. A violation is a config error (exit 2) that names both sources. A lowered budget, model timeout or output cap cannot hide work: a budget skip, refused call or cut reply makes the run incomplete (exit 4). `CREEP_POLICY` must be absolute and `./creep.yaml` opens without following links (#63).
- **Skips need evidence.** A vendor path is listed unread only when its package manager's mark exists (`node_modules/<pkg>/package.json`, `venv/pyvenv.cfg`, `vendor/modules.txt`, `composer.json`), with exact case; a generated header or minified shape (whole-file density, never a `.min.js` name) is believed only for a file that parses cleanly and holds no route. Every other file is read. Planted marks remain a residual (#213).
- **No route is not clean.** When static extracts no route, the run is incomplete with reason `no_routes` (exit 4), every class is `not_evaluated` and the planner and reader are not called (the tool canary and, on a cold cache, calibration still are); text and Markdown name the recognised frameworks and never say `0 not evaluated` or `Every file was evaluated` (#207, #248, ADR 0009 amended). Residual: routes of an unrecognised framework next to a recognised one (#247).
- **`.creep` is cleaned.** Every `.creep/report.*` is removed before a run (a link is removed, not followed; an unremovable name stops with exit 2 before any model call), and `.creep/.gitignore` is written when missing. The scan cache key includes the endpoint.
- **Release guard is main-only.** The release workflow builds a `v*` tag only if its commit is an ancestor of `origin/main`; a `release/*` branch is refused until it has its own ruleset.
- **Presets close what their flags can.** `gemini` adds `--skip-trust` and blocks MCP servers, and is API-key only (`GEMINI_API_KEY`); `codex` adds `--ignore-user-config`, the shell and image tools off and `project_root_markers=[]`. There is no `antigravity` preset: Antigravity CLI cannot switch its tools off (#258). A `verified: true` preset's argv is pinned by `TestVerifiedPresetsArePinned` (#229, ADR 0015 amended).
- **Accepted residual.** The `codex` and `gemini` presets can still read host files the tool canary cannot see (user settings, `~/.codex/AGENTS.md`), so both stay `host_reads: unbounded` (ADR 0015, threat model C6); creep warns at `doctor` and every scan.

## Engineering principles

[docs/architecture.md §8](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md#8-engineering-principles): defaults the developer follows and the auditor checks on every PR (patterns only for real duplication, deep modules, tests on edge cases and failure paths, bounded work, Go-style SOLID, plain functions first).

## Fitness functions

[docs/architecture.md §9](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md#9-fitness-functions): automated checks that guard architectural properties. Among them: network only through `gateway`, `os/exec` only in `gateway`, `scanrun` and `sandbox`, every container hardened and cleaned, the layer table, no dependency without an ADR, the 400-line file cap, redaction leak and linearity tests, and no text in planner input. The fixed protections each have a test with a broken fixture, run by the required CI job `protections` (`make protections`, #17).

## Evolutionary architecture

[docs/architecture.md §10](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md#10-evolutionary-architecture): which ideas from *Building Evolutionary Architectures* creep adopts for a single-binary CLI (fitness functions, incremental change, anticorruption layer, data over code) and which it skips on purpose.
