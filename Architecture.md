# Architecture

Diagrams of `creep`, updated at each per-version architecture review ([ADR 0005](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0005-auditor-architecture-review.md)). The source of truth is [docs/architecture.md](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md); if they disagree, the document wins.

## Context

```mermaid
flowchart LR
  dev["Developer or CI<br/>(flags, config, policy)"] --> creep["creep<br/>(one Go binary)"]
  repo[("Local repo<br/>untrusted content")] --> creep
  creep -- "HTTPS, allowlisted, consented" --> models["Model endpoints"]
  creep -- "API (v0.2, sandbox only)" --> docker["Docker / Podman"]
  creep --> out[("Reports SARIF/JSON/MD<br/>run state JSONL<br/>egress.log, payloads/")]
```

## Pipeline

```mermaid
flowchart LR
  cal["1 calibrate<br/>tier S/M/L"] --> plan
  stat["2 static<br/>IDs and enums only"] --> plan["3 planner<br/>hypotheses"]
  plan --> read["4 reader<br/>redacted slices, closed schema"]
  read --> verify["5 sandbox + verify (v0.2)"]
  verify --> fix["6 fix (v3)"]
  read --> report["7 report<br/>SARIF, JSON, Markdown"]
  verify --> report
  subgraph gw["gateway (steps 1, 3, 4)"]
    direction LR
    r["redact.File"] --> f["fragment"] --> c["consent"] --> d["allowlisted dialer"] --> e["egress.log write-ahead"] --> s["send"]
  end
  cal -.-> gw
  plan -.-> gw
  read -.-> gw
```

## Components and layers

Arrows point from a package to what it may import. `planner` and `reader` never import each other.

```mermaid
flowchart BT
  subgraph L0["layer 0"]
    exitcode; buildinfo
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
    report; sandbox; verify
  end
  subgraph L6["layer 6"]
    cli; mcp
  end
  subgraph L7["layer 7"]
    cmd["cmd/creep"]
  end
  config --> exitcode
  gateway --> config & redact & exitcode
  models --> gateway & config
  state --> config
  static --> state & config
  calibrate --> models & state & config
  planner --> models & state & config
  reader --> models & redact & state & config
  report --> state & config & buildinfo
  sandbox --> state & config
  verify --> sandbox & state & config
  mcp --> report & state & config
  cli -->|"any lower layer (*)"| L5 & L4 & L3 & L2 & L1 & L0
  cmd --> cli
```
