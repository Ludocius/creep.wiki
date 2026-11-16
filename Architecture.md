# Architecture

Diagrams of `creep`, updated at each per-version architecture review ([ADR 0005](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0005-auditor-architecture-review.md)). Last update: 2026-11-16, v0.1 features complete. The source of truth is [docs/architecture.md](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md); if they disagree, the document wins. How the build differs from the original design: [docs/design.md](https://github.com/sneakercreepers/creep/blob/main/docs/design.md#changes-since-the-original-design).

## Context

```mermaid
flowchart LR
  dev["Developer or CI<br/>(flags, config, policy)"] --> creep["creep<br/>(one Go binary)"]
  repo[("Local repo<br/>untrusted content")] --> creep
  creep -- "HTTPS, allowlisted, consented" --> models["Model endpoints"]
  creep -- "stdin/stdout, through the gateway" --> cli["Model CLI<br/>(claude, gemini, codex, ollama)"]
  creep -- "fixed args, offline" --> scanners["gitleaks, osv-scanner<br/>(optional)"]
  creep -- "API (v0.2, sandbox only)" --> docker["Docker / Podman"]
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

A command model passes the tool canary at `creep doctor` and at every scan start; a reply that leaves files in the CLI's empty working directory is dropped.

## Components and layers

Arrows point from a package to what it may import. `planner` and `reader` never import each other. Only `gateway` reaches the network; only `gateway` (model CLIs) and `scanrun` (scanners) may import `os/exec`.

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
    static; calibrate; planner; reader; sandbox
  end
  subgraph L5["layer 5"]
    report; verify; scanrun
  end
  subgraph L6["layer 6"]
    cli; mcp
  end
  subgraph L7["layer 7"]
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
  sandbox --> state & config
  report --> state & config & buildinfo
  verify --> sandbox & state & config
  scanrun --> static
  mcp --> report & state & config
  cli -->|"any lower layer (*)"| L5 & L4 & L3 & L2 & L1 & L0
  cmd --> cli
```

Not built yet: `sandbox`, `verify` (v0.2) and `mcp` (v0.3).

## Engineering principles

[docs/architecture.md §8](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md#8-engineering-principles): defaults the developer follows and the auditor checks on every PR (patterns only for real duplication, deep modules, tests on edge cases and failure paths, bounded work, Go-style SOLID, plain functions first).

## Fitness functions

[docs/architecture.md §9](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md#9-fitness-functions): automated checks that guard architectural properties. Among them: network only through `gateway`, `os/exec` only in `gateway` and `scanrun`, the layer table, no dependency without an ADR, the 400-line file cap, redaction leak and linearity tests, and no text in planner input. The fixed protections each have a test with a broken fixture, run by the required CI job `protections` (`make protections`, #17).

## Evolutionary architecture

[docs/architecture.md §10](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md#10-evolutionary-architecture): which ideas from *Building Evolutionary Architectures* creep adopts for a single-binary CLI (fitness functions, incremental change, anticorruption layer, data over code) and which it skips on purpose.
