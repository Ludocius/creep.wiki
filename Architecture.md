# Architecture

> **Explanation** · [All pages](Home)

Diagrams of `creep`, updated at each per-version architecture review ([ADR 0005](https://github.com/Ludocius/creep/blob/main/docs/adr/0005-auditor-architecture-review.md)). Last update: 2026-12-20, the v0.13 per-version review at `c5457bd` (a model CLI on Windows also ends with its job object, [#762](https://github.com/Ludocius/creep/pull/762); the network rules hold for every package under `internal/gateway`, [#763](https://github.com/Ludocius/creep/pull/763); one release-tag grammar with a parity test, [#760](https://github.com/Ludocius/creep/pull/760); `creep bench --injection`, [#765](https://github.com/Ludocius/creep/pull/765); no layer change); previous: 2026-12-17, the v0.12 per-version review at `926ab26` (`creep update` and the opt-in update check, verified offline against a pinned Sigstore root, ADR 0047, [#741](https://github.com/Ludocius/creep/pull/741); the offline staleness notice, [#734](https://github.com/Ludocius/creep/pull/734); new packages `selfupdate` and `gateway/sigstore`; the 30-case bench corpus with precision in the gate, [#737](https://github.com/Ludocius/creep/pull/737), [#744](https://github.com/Ludocius/creep/pull/744)); previous: 2026-12-16, the v0.11 per-version review at `c28a95d` (the per-file redaction work budget `MaxFileWork`, [#702](https://github.com/Ludocius/creep/pull/702); `estimate` and `filerole` out of `cli`, [#700](https://github.com/Ludocius/creep/pull/700); the Perl scanner only up to the last declaration, [#703](https://github.com/Ludocius/creep/pull/703); one release approval and the README release guard, ADR 0044 and 0045; review fixes [#705](https://github.com/Ludocius/creep/pull/705)); previous: 2026-12-14, the v0.10 per-version review at `ad2d7ea` (command usage from the CLI's envelope, [#641](https://github.com/Ludocius/creep/pull/641); the weekly live preset check with usage comparison, [#660](https://github.com/Ludocius/creep/issues/660); vendor trees listed once, ADR 0043; file roles, read tier and scan progress; CI shards, weekly report and docs site, ADR 0042); previous: 2026-12-03, the v0.8 per-version review at `ff71396` (the HTML report path, [#415](https://github.com/Ludocius/creep/pull/415); the `package-token` preflight job, [#416](https://github.com/Ludocius/creep/pull/416); the Windows shim refusal, [#421](https://github.com/Ludocius/creep/pull/421)); previous: 2026-12-02, v0.7 in progress (the repository moved to `Ludocius/creep`, [ADR 0040](https://github.com/Ludocius/creep/blob/main/docs/adr/0040-personal-project-move.md), [#403](https://github.com/Ludocius/creep/pull/403): layers diagram with `gateway/gatewaytest` on layer 3 and `vendortree` on layer 5, the package publish path as a release pull request, CI and release with `package-check` on every pull request and the local tier-M and tier-L recorder, the walk's wildcard cap after [#402](https://github.com/Ludocius/creep/pull/402)); previous: 2026-11-29, the v0.6 per-version review (v0.6 released as `v0.6.0`: unfit-model floor, `creep doctor` model probes, classes not looked for, any text file read and a proven vendor, `flaskpg` verified end to end, live Ollama jobs and fixtures; review fixes [#386](https://github.com/Ludocius/creep/pull/386), [#389](https://github.com/Ludocius/creep/pull/389)); previous: 2026-11-25, the v0.5 review at `9863f4e` (Homebrew and Scoop, [#349](https://github.com/Ludocius/creep/pull/349)); previous: 2026-11-24, the v0.4 per-version review at `ac8f140` (v0.4: `creep init` [#340](https://github.com/Ludocius/creep/pull/340), `creep resume` [#341](https://github.com/Ludocius/creep/pull/341), `gemini` preset verified [#339](https://github.com/Ludocius/creep/pull/339); review fixes [#342](https://github.com/Ludocius/creep/pull/342)); previous: 2026-11-24, the v0.3 review at `7d5843c` (v0.3 feature-complete: read-only `creep mcp` [#323](https://github.com/Ludocius/creep/pull/323), recipe install and `creep.lock` (#34), build mirror (#324), `creep bench` [#326](https://github.com/Ludocius/creep/pull/326), nightly bench, regression gate and docs-only CI skip [#329](https://github.com/Ludocius/creep/pull/329)); previous: 2026-11-22, the v0.2 review at `5d7d2cb` (v0.2 feature-complete: PoC templates [#295](https://github.com/Ludocius/creep/pull/295), repetitions, bundle and `creep reproduce` [#297](https://github.com/Ludocius/creep/pull/297), `--changed` [#299](https://github.com/Ludocius/creep/pull/299), baseline [#301](https://github.com/Ludocius/creep/pull/301), gate per mode [#300](https://github.com/Ludocius/creep/pull/300), GitHub Action [#302](https://github.com/Ludocius/creep/pull/302)); previous: 2026-11-19 at `9ff3074` (language-agnostic analysis), 2026-11-16 (v0.1 complete). The source of truth is [docs/architecture.md](https://github.com/Ludocius/creep/blob/main/docs/architecture.md); if they disagree, the document wins. How the build differs from the original design: [docs/design.md](https://github.com/Ludocius/creep/blob/main/docs/design.md#changes-since-the-original-design).

## Diagram conventions

Structure follows the [C4 model](https://c4model.com): context (level 1), containers (level 2), components (level 3). Interactions over time are UML sequence diagrams. Processes are flowcharts with one shape and color per meaning:

```mermaid
flowchart LR
  accTitle: Legend
  a["process step"] --> b{"decision"} --> c[("file or data store")]
  b --> d(("end or exit code"))
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class a process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class b decision
  classDef store fill:#e5e7eb,stroke:#4b5563,color:#000000
  class c store
  classDef terminal fill:#fee2e2,stroke:#b91c1c,color:#000000
  class d terminal
```

Solid arrows are the main path; dotted arrows are optional, conditional or test-only. In C4 diagrams dark blue is a person, blue is creep and gray is external.

| Type | Diagrams |
|---|---|
| C4 level 1 | [Context](#context) |
| C4 level 2 | [Containers](#containers) |
| C4 level 3 | [Components and layers](#components-and-layers) |
| UML sequence | [PoC verification in a nightly scan](#components-and-layers) · [MCP server](#mcp-server-adr-0027-32) · [creep resume](#creep-resume-adr-0032-335) |
| Flowchart | [Pipeline](#pipeline) · [One model call through the gateway](#one-model-call-through-the-gateway) · [Recipe install and lock](#recipe-install-and-lock-adr-0028-34) · [Build mirror](#build-mirror-adr-0029-277) · [Bench and CI](#bench-and-ci-adr-0030-35-36) · [creep init](#creep-init-adr-0031-334) · [Package-manager publish path](#package-manager-publish-path-adr-0033-346-349-adr-0040-403) · [Walk and discovery](#walk-and-discovery-adr-0039-366-380-386-389) · [Sandbox and verify](#sandbox-and-verify-364-374) · [CI and release](#ci-and-release-adr-0038-355-356-357-367-385-403) · [HTML report path](#html-report-path-adr-0009-amendment-411-415) · [Package-token preflight](#package-token-preflight-adr-0040-413-amendment-416) · [Command usage: envelope, plausibility, egress.log](#command-usage-envelope-plausibility-egresslog-adr-0014-561-amendment-483-488-641) · [Weekly live preset check](#weekly-live-preset-check-454-643-660) · [Scan walk, file roles, read tier and progress](#scan-walk-file-roles-read-tier-and-progress-adr-0043-adr-0017-568-amendment-adr-0011-545-amendment-610-615) · [CI, release and docs site](#ci-release-and-docs-site-512-524-531-582-598-614-636-642-647-adr-0042-updated-in-v011-690-694-696-697-702-704-705) · [Estimate cost model](#estimate-cost-model-adr-0011-676-700-705) · [creep update](#creep-update-adr-0047-730-741) · [Ending a model CLI on Windows](#ending-a-model-cli-on-windows-adr-0014-note-756-762) · [Network rules under internal/gateway](#network-rules-under-internalgateway-746-763) · [Trust rules after the v0.1 pentest](#trust-rules-after-the-v01-pentest) |

## Context

```mermaid
flowchart TB
  accTitle: C4 level 1, system context
  dev["<b>Developer or CI</b><br/>[Person]<br/>runs creep with flags, config and policy"]
  agent["<b>Coding agent</b><br/>[External system]<br/>may be prompt-injected"]
  creep["<b>creep</b><br/>[Software system]<br/>finds vulnerabilities in local source code"]
  repo["<b>Local repository</b><br/>[External system]<br/>untrusted content"]
  models["<b>Model endpoints</b><br/>[External system]<br/>HTTP contract"]
  mcli["<b>Model CLI</b><br/>[External system]<br/>claude, gemini verified, usage from their JSON envelope (v0.10)<br/>codex, ollama unverified"]
  scanners["<b>gitleaks, osv-scanner</b><br/>[External system]<br/>optional"]
  docker["<b>Docker or Podman</b><br/>[External system]<br/>offline app build, internal run network, PoC runner<br/>images pulled by the operator"]
  mirror["<b>Operator's mirror network</b><br/>[External system]<br/>sandbox.mirror (v0.3)"]
  gh["<b>GitHub release hosts</b><br/>[External system]<br/>api.github.com, github.com, release asset hosts"]
  dev -->|"runs"| creep
  agent -->|"calls read-only tools<br/>[MCP over stdio only, v0.3]"| creep
  creep -->|"reads source"| repo
  creep -->|"sends redacted code<br/>[HTTPS, allowlisted, consented]"| models
  creep -->|"sends redacted code<br/>[stdin/stdout, through the gateway]"| mcli
  creep -->|"runs<br/>[fixed args, offline]"| scanners
  creep -->|"verifies findings in nightly scans<br/>[CLI via os/exec, local endpoint only]"| docker
  docker -.->|"rootless Podman build only, after a canary"| mirror
  creep -->|"creep update, or update.mode in an operator layer (v0.12, ADR 0047)<br/>[HTTPS GET, fixed hosts, User-Agent only]"| gh
  classDef person fill:#08427b,stroke:#052e56,color:#ffffff
  class dev person
  classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
  class creep system
  classDef external fill:#6b6b6b,stroke:#4d4d4d,color:#ffffff
  class agent,repo,models,mcli,scanners,docker,mirror,gh external
```

## Containers

creep is one Go binary, so level 2 shows that binary and the files it reads and writes.

```mermaid
flowchart LR
  accTitle: C4 level 2, containers
  dev["<b>Developer or CI</b><br/>[Person]"]
  clone[("<b>Recipe clone</b><br/>[External: git clone]<br/>at a full commit SHA")]
  base[("<b>Baseline file</b><br/>[File: --baseline]<br/>base commit in a PR")]
  subgraph sys["creep [Software system]"]
    bin["<b>creep</b><br/>[Container: Go binary]<br/>CLI, scan pipeline, gateway"]
    yaml[("<b>./creep.yaml</b><br/>[Container: file]<br/>template v1, never overwritten")]
    store[("<b>~/.creep/recipes</b><br/>[Container: files + creep.lock]<br/>installed recipes")]
    state[("<b>Run state and logs</b><br/>[Container: files]<br/>state JSONL (header digests, step records),<br/>.creep/lock, egress.log (+ reserve), payloads/")]
    out[("<b>Reports and bundles</b><br/>[Container: files]<br/>SARIF, JSON, Markdown, HTML<br/>(.creep/report.html: one inert page, v0.8),<br/>.creep/bundles/")]
    ulog[("<b>creep/update in the user cache dir</b><br/>[Container: files]<br/>egress.log (fetch lines), update.lock, last-check")]
  end
  dev -->|"runs"| bin
  base -->|"accepted findings"| bin
  clone -->|"creep recipe add (no fetch)"| store
  store -->|"verified each scan"| bin
  bin -->|"creep init: create-exclusive in os.Root (v0.4)"| yaml
  bin -->|"appends, replays on resume"| state
  bin -->|"writes"| out
  bin -->|"creep update"| ulog
  classDef person fill:#08427b,stroke:#052e56,color:#ffffff
  class dev person
  classDef container fill:#2f74b5,stroke:#1f5485,color:#ffffff
  class bin,yaml,store,state,out,ulog container
  classDef external fill:#6b6b6b,stroke:#4d4d4d,color:#ffffff
  class clone,base external
```

## Pipeline

```mermaid
flowchart TB
  accTitle: Pipeline
  res["creep resume RUN (v0.4)"] -->|"header, files, tier checked;<br/>exit 2 before any send"| cal
  cal["1 calibrate<br/>language-neutral tasks (ADR 0037)<br/>tier S/M/L + fitness verdict"] -->|"fit"| plan
  cal -->|"unfit (ADR 0036)"| unfit{{"--allow-unfit-model?"}}
  unfit -->|"no"| x3(("exit 3"))
  unfit -->|"yes: run and every model finding<br/>labelled unreliable_model"| plan
  doc["creep doctor (ADR 0035)<br/>two synthetic probes, no repo text:<br/>canary-only discovery batch,<br/>context probe of the tier's discovery size"] --> gw
  subgraph disc["2 discover (ADR 0017)"]
    direction TB
    inv["inventory<br/>languages, manifests, containers<br/>by file name and bytes"] --> trip["tripwire<br/>sink signatures on redacted bytes"]
    inv --> mdl["model discovery<br/>whole redacted files, canary per batch,<br/>closed schema of spans and enums"]
  end
  trip -->|"union, worst-case flags"| plan["3 planner<br/>IDs, enums, booleans, bounded numbers; no model call"]
  mdl -->|"union, worst-case flags"| plan
  plan --> read["4 reader<br/>redacted slices, closed schema"]
  read --> verify["5 sandbox + verify<br/>nightly only: offline build,<br/>PoC template x5, rate, bundle"]
  verify --> fix["6 fix (v3)"]
  read --> bl["baseline<br/>fingerprints, expiries;<br/>gate skips, report lists"]
  verify --> bl
  bl --> report["7 report<br/>SARIF, JSON, Markdown, HTML (v0.8)<br/>exit 4 if incomplete;<br/>not_looked_for list (memory_safety, xss, xxe, ...);<br/>code_injection, insecure_deserialization<br/>are their own classes (ADR 0034)"]
  scan["scanrun<br/>gitleaks, osv-scanner"] --> report
  gw["gateway<br/>every model call goes through it<br/>(next diagram)"]
  cache["run state: finished steps<br/>replay only (reply digest must match)"]
  cal -.-> cache
  mdl -.-> cache
  read -.-> cache
  verify -.->|"PoC request"| cache
  cache -.->|"unfinished steps only"| gw
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class res,cal,doc,inv,trip,mdl,plan,read,verify,fix,bl,report,scan,gw,cache process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class unfit decision
  classDef terminal fill:#fee2e2,stroke:#b91c1c,color:#000000
  class x3 terminal
```

### One model call through the gateway

Used by calibration, discovery, reader and PoC calls.

```mermaid
flowchart TB
  accTitle: One model call through the gateway
  w{"counted detector work<br/>over MaxFileWork? (v0.11)"} -->|"no"| r["redact.File"] --> f["fragment"] --> c["consent"] --> b["token budget, AIMD<br/>(reopened log charged, ADR 0032)"] --> e["egress.log write-ahead"]
  e --> s["send: allowlisted dialer (HTTP)"]
  w -->|"yes"| rf(("refused before any detector:<br/>redact_failed, exit 4 (#702)"))
  e --> x["run: EgressLog.Exec (command, ADR 0014)<br/>charged the CLI's reported usage,<br/>else the #488 bound, marked estimated (v0.10)"]
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class r,f,c,b,e,s,x process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class w decision
  classDef terminal fill:#fee2e2,stroke:#b91c1c,color:#000000
  class rf terminal
```

Step 2 has no per-language code for discovery itself ([#265](https://github.com/Ludocius/creep/issues/265), built in #268 and #270); since v0.10 two lexers are the exceptions, each under an ADR 0017 amendment: the Perl line scanner that the declaration rule (#481, #614) runs on every file, since v0.11 only up to the file's last declaration-shaped line (#675, #703), and the GitHub Actions expression reader of the CI tripwire rows (#585, #621, #622, #634). The **inventory** classifies every file by name and bytes (`internal/discover/inventory.txt`); the **tripwire** matches one cross-language table of sink signatures on the redacted bytes, with no parser; **model discovery** sends whole redacted source files through the gateway, up to 8 per batch with one synthetic canary file, and the model proposes entry points, sinks and auth as line spans and enums that creep validates against the file, gives its own IDs and caps per file. The two are combined by union only: model output can add a candidate, never remove one, and every candidate reaches the planner with worst-case flags (`DynamicArg`, not `Parameterized`, `Authenticated` or `Indirect`, every method). A batch whose reply misses the canary or is invalid is `parse_failed`. Before the first model call, `scan` prints on stderr the endpoint and how many whole files discovery may send (ADR 0017 D1). v0.1's `internal/static` (tree-sitter in wazero, Flask, FastAPI and Express) is removed; its language-neutral rules live in `internal/repofile`, and `go.mod` has two direct dependencies: `go.yaml.in/yaml/v3` and, since v0.3, `github.com/modelcontextprotocol/go-sdk` (ADR 0027), imported only by `internal/mcp`.

A command model passes the tool canary at `creep doctor` and at every scan start; a reply that leaves files in the CLI's empty working directory is dropped. Each call runs in a private `<user cache>/creep/model/run-*` directory (never the system temp directory): every ancestor up to home must be a real directory others cannot write to, and empty `.env`, `.gemini/.env` and `.git` stop files end the CLIs' upward searches there (#229, ADR 0014 amended).

## Components and layers

Each layer may import only the layers below it. `planner` imports no internal package (its row is `-` since the v0.2 review), so it can never reach repository text; `planner` and `reader` never import each other. Only `gateway` reaches the network; only `gateway` (model CLIs and, since v0.12, the new binary's `version` check in `creep update`), `scanrun` (scanners) and `sandbox` (docker or podman CLI, ADR 0016) may import `os/exec`.

```mermaid
flowchart TB
  accTitle: C4 level 3, components by layer
  L8["<b>Layer 8: entry point</b><br/>[Component: Go packages]<br/>cmd/creep"]
  L7["<b>Layer 7: command line</b><br/>[Component: Go packages]<br/>cli"]
  L6["<b>Layer 6: verification, baseline, MCP, recipe store</b><br/>[Component: Go packages]<br/>verify, baseline, mcp<br/>recipestore"]
  L5["<b>Layer 5: reports, scanners, sandbox, recipes, cost</b><br/>[Component: Go packages]<br/>report, scanrun, sandbox<br/>recipe, vendortree, filerole<br/>estimate"]
  L4["<b>Layer 4: calibration, discovery, planning, reading</b><br/>[Component: Go packages]<br/>calibrate, planner, reader<br/>discover"]
  L3["<b>Layer 3: models, run state, updates</b><br/>[Component: Go packages]<br/>models, state, gateway/gatewaytest<br/>selfupdate"]
  L2["<b>Layer 2: the only network path</b><br/>[Component: Go packages]<br/>gateway"]
  L1["<b>Layer 1: configuration, redaction, repository rules</b><br/>[Component: Go packages]<br/>config, redact, gitindex<br/>repofile, gateway/sigstore"]
  L0["<b>Layer 0: leaf data and helpers</b><br/>[Component: Go packages]<br/>exitcode, buildinfo, presets<br/>gitindex/gitindextest, bench, gateway/sigstore/sigstoretest"]
  L8 --> L7 --> L6 --> L5 --> L4 --> L3 --> L2 --> L1 --> L0
  classDef component fill:#85bbf0,stroke:#5d82a8,color:#000000
  class L0,L1,L2,L3,L4,L5,L6,L7,L8 component
```

A package may import only lower layers, and only the packages in its row. [docs/architecture.md §3](https://github.com/Ludocius/creep/blob/main/docs/architecture.md#3-components-and-layers) is the list `make budget` enforces, including the imports that only tests use:

| Layer | Package | May import |
|---|---|---|
| 8 | `cmd/creep` | `cli` |
| 7 | `cli` | any lower layer |
| 6 | `verify` | `sandbox`, `state`, `config` |
| 6 | `baseline` | `report` |
| 6 | `mcp` (v0.3) | `report`, `exitcode` |
| 6 | `recipestore` | `recipe` |
| 5 | `report` | `state`, `config`, `buildinfo` |
| 5 | `scanrun` | `repofile` |
| 5 | `sandbox` | `repofile` |
| 5 | `recipe` | `reader`, `models`, `gateway`, `redact` |
| 5 | `vendortree` (v0.6) | `discover`, `redact`, `gitindex`, `repofile` |
| 5 | `filerole` (v0.11) | `planner` |
| 5 | `estimate` (v0.11) | `config`, `gateway`, `models`, `planner`, `reader` |
| 4 | `calibrate` | `models`, `gateway`, `redact`, `state`, `config` |
| 4 | `planner` | - |
| 4 | `reader` | `models`, `gateway`, `redact`, `state`, `config`, `repofile` |
| 4 | `discover` | `models`, `gateway`, `redact`, `state`, `config`, `repofile` |
| 3 | `models` | `gateway`, `config` |
| 3 | `state` | `config` |
| 3 | `gateway/gatewaytest` | `gateway`, `presets` |
| 3 | `selfupdate` (v0.12) | `gateway/sigstore`, `gateway/sigstore/sigstoretest` (tests only) |
| 2 | `gateway` | `config`, `redact`, `exitcode` |
| 1 | `config` | `exitcode`, `presets` |
| 1 | `redact` | - |
| 1 | `gitindex` | `gitindex/gitindextest` |
| 1 | `repofile` | - |
| 1 | `gateway/sigstore` (v0.12) | `gateway/sigstore/sigstoretest` (tests only) |
| 0 | `exitcode` | - |
| 0 | `buildinfo` (+ commit date, v0.12) | - |
| 0 | `presets` | - |
| 0 | `gitindex/gitindextest` | - |
| 0 | `bench` (v0.3) | - |
| 0 | `gateway/sigstore/sigstoretest` (v0.12) | - |

`repofile` (layer 1, no internal imports) holds the language-neutral file rules moved out of `static` (#265 step C): vendor, generated and minified marks, vendor evidence, optional-scanner lookup with final-path refusal, and the line escaping shared by the reader and discovery. `gitindex` reads the paths a git index tracks without running git, so the CLI can prove an installed vendor tree (#213). `discover` is never imported by `planner`; the CLI copies only its IDs, enums and flags into `planner.Input`. `gateway/gatewaytest` (layer 3, imports `gateway` and `presets`) holds the replay and live-recording helpers; `calibrate`, `reader` and `discover` import it from tests only, as `vendortree` does `gitindex/gitindextest`. `vendortree` (layer 5) proves which walked files are vendor without reading them (ADR 0039). Since v0.11 (#676, #700) `filerole` (layer 5, imports only `planner`) holds the file-role tables and `estimate` (layer 5) the `creep estimate` cost model, both moved out of `cli`. Since v0.12 (ADR 0047, #741) `gateway/sigstore` (layer 1, standard library only) verifies a Sigstore bundle offline against the public-good root pinned in the binary; it opens nothing and sits under `gateway` only because `crypto/x509` reaches package `net`, which `make budget` allows only in the package `internal/gateway`; since v0.13 a gateway subpackage gets only the imports that `netExceptions` names, for `sigstore` only `crypto/x509` ([#746](https://github.com/Ludocius/creep/issues/746), [#763](https://github.com/Ludocius/creep/pull/763)). `selfupdate` (layer 3, imports only `gateway/sigstore`) decides and verifies `creep update`; the CLI hands it the gateway's release client, `ProbeRelease` and `CheckReleaseTarget` as `Deps`, so it opens no connection and starts no process itself. Build tooling under `internal/tools/*` is not drawn; v0.12 added `tools/releaseverify` (the release workflow checks its own bundle the way `creep update` will); v0.11 added `tools/filecaps` (the 400-line, README and §6 code-line caps) and `tools/repotree` (the skip rules it shares with `tools/budget`, #705).

`sandbox` is built (#21): runtime detection (rootless, then Docker Desktop `vm`, then rootful with a warning), a local endpoint only (`unix://` or `npipe://` pinned with `--host`, no remote Podman), and one hardened `run` builder (`--network=none`, `--cap-drop=ALL`, `no-new-privileges`, read-only root, user 65534, pids, memory and CPU limits, `--log-driver=none`, every proxy variable empty, `--pull=never`, digest-pinned images, an image `VOLUME` only when one of the package's own tmpfs mounts covers it). Containers carry per-run labels; `creep clean` removes containers first, then networks. Built in #22 (ADR 0016 amendment, accepted):

- **Run network.** One bridge network per run, `creep-<run>`, created `--internal` with IPv6 off; on Docker also `inhibit_ipv4`, so the host cannot reach containers on it. Rootful Podman keeps a host-side address and gets no network (`ErrHostReachable`). No port is published and no host network is built. Only PoC batches and the database attach to it; plain `Run` stays `--network=none`.
- **Synthetic database.** PostgreSQL 17.12 (Alpine), pinned by digest, seeded only with the repository's migrations (one read-only seed file from the 0700 work directory), data and socket on tmpfs, user 65534, a fresh synthetic password, alias `db`.
- **Network canary.** Pinned BusyBox on the run network before every PoC batch and before the database: two controls must succeed (its own alias, TCP to itself) and four outside probes must fail. A probe that gets through (`ErrNetworkLeak`) or any other canary failure (`ErrCanary`) aborts the run for good.
- **Images.** creep never pulls; `creep doctor` lists the two pinned images and prints the exact `docker pull` line for a missing one. Residuals: threat model X10–X12.

`state` takes an exclusive, non-blocking lock on `.creep/lock` in `NewRun` and `Resume`, held until `Run.Close` (`flock` on Unix, an unshared handle on Windows, standard library only; other platforms fail closed). A second run fails at once with `state.ErrLocked` (exit 2); the OS drops the lock when a process dies. `creep scan` takes the lock before it removes old reports (#160).

Built in v0.2 for verification (#24, #25, ADR 0019, ADR 0020): the sandbox builds the app offline, starts the database and the app behind the canary, and runs each PoC from a pinned BusyBox runner on the run network. `verify` owns the closed templates, their rendering and every oracle; it starts no process and opens no connection (`Runner` is `*sandbox.Sandbox`). The CLI owns the wiring: it asks the model for a PoC through the gateway, runs it 5 times, applies the rate and writes the redacted bundle. `baseline` (#27, ADR 0022) sits beside it on layer 6 and imports only `report`. `mcp` was built in v0.3 (see below).

```mermaid
sequenceDiagram
  accTitle: PoC verification in a nightly scan
  autonumber
  participant cli as cli (nightly scan)
  participant gw as gateway
  participant sb as sandbox
  participant v as verify
  cli->>sb: Build (repo's own Dockerfile, offline)
  cli->>sb: StartDatabase, StartApp (canary first)
  loop each probable sqli, path_traversal, template_injection (max 16)
    cli->>gw: PoC request (redacted slice, closed schema)
    gw-->>cli: verify.PoC
    cli->>v: Repeat(PoC, 5 runs, fresh nonce each)
    v->>sb: Exchange / DatabaseHasTable / AppCanary
    sb-->>v: capped, strictly read answers
    v-->>cli: Rate (0/5 stays probable)
    cli->>cli: bundle for a verified finding, scrubbed by redact.File
  end
  cli->>sb: Close (containers, network, images)
```

## Added in v0.3

`bench` (layer 0) imports no internal package and reads only its embedded corpus; `recipe` (layer 5) gained the lock and source rules but still does no file I/O (the CLI owns the store); `mcp` (layer 6) imports only `report`, `exitcode` and the MCP SDK. Tools outside the product: `internal/tools/linkcheck` (link-time proof that no third-party code reaches the network or a process start, ADR 0027) and `internal/tools/benchgate` (bench regression gate).

### MCP server (ADR 0027, #32)

```mermaid
sequenceDiagram
  accTitle: MCP server
  autonumber
  participant a as agent (untrusted)
  participant m as mcp (SDK, IOTransport)
  participant c as cli (Backend, scanDeps.forMCP)
  a->>m: tools/call scan, findings or why (1 MiB cap)
  m->>m: check args: 1-1000 report.ValidPath paths, report.ValidID, closed statuses, pages 1-200
  m->>c: Backend scan, findings or why
  c->>c: pr scan of the listed files: no sandbox, PoC, scanner, consent prompt,<br/>calibration run or state-key creation, writes only under .creep/
  c-->>m: ScanRun, report.Finding
  m-->>a: results, every path and error escaped (report.Visible) and bounded
```

Only stdio is linked: `make budget` exempts the SDK from the net and process reach checks only where `internal/mcp` imports it (`linkProven`), because `linkcheck` proves on every release binary that no third-party symbol reaches `net`, `net/http`, `net/rpc`, `net/smtp`, `os/exec`, `crypto/tls` or `os.StartProcess`.

### Recipe install and lock (ADR 0028, #34)

```mermaid
flowchart TB
  accTitle: Recipe install and lock
  op["operator: git clone,<br/>git checkout --detach SHA"] --> add["creep recipe add<br/>github.com/o/r@SHA clone"]
  add -->|".git is a directory; HEAD detached at SHA;<br/>origin is github.com/o/r; policy recipe_sources"| parse["recipe.Parse each recipes/*.json"]
  parse --> write["~/.creep/recipes/o/r/SHA/*.json,<br/>then creep.lock (SHA-256 per file)"]
  write --> scan["creep scan"]
  scan -->|"Pin.Verify every file, Allowed,<br/>fixtures pass at the tier"| hint["reader HINT block<br/>(never the planner)"]
  scan -->|"any fault"| x2(("exit 2, no model call"))
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class op,add,parse,write,scan,hint process
  classDef terminal fill:#fee2e2,stroke:#b91c1c,color:#000000
  class x2 terminal
```

The scanned repository and `./creep.yaml` never add a source or a lock. Residual (ADR 0028): the clone's working tree is trusted, not re-hashed against the commit.

### Build mirror (ADR 0029, #277)

```mermaid
flowchart TB
  accTitle: Build mirror
  cfg["sandbox.mirror.bridge, .proxy<br/>(operator layers only)"] --> chk{"rootless Podman?<br/>network inspect: internal IPv4 bridge?<br/>canary: reaches itself, nothing public?"}
  chk -->|yes| b["podman build --network=bridge<br/>+ proxy build arguments"]
  chk -->|"no, or Docker (BuildKit)"| r["mirror_refused:<br/>verification unavailable, the scan goes on"]
  b --> run["run phase unchanged:<br/>--network=none or the run network"]
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class cfg,b,r,run process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class chk decision
```

### Bench and CI (ADR 0030, #35, #36)

```mermaid
flowchart TB
  accTitle: Bench and CI
  corpus[("internal/bench/corpus<br/>vulnerable and safe twins,<br/>disjoint from calibration")] --> bc["creep bench<br/>discover, planner, reader at S/M/L"]
  bc -->|"--replay: embedded fixture"| pub[("docs/bench/results.json, results.md<br/>byte for byte")]
  nightly["bench.yml job local<br/>nightly and dispatch, pinned Ollama model"] --> bc
  cloud["bench.yml job cloud<br/>dispatch only, bench-cloud environment"] --> bc
  bc --> res[("results artifact, 14 days")]
  res --> gate["tools/benchgate<br/>recall, honesty, FP rate vs baseline.json, max drift 0.10"]
  gate --> rel["release.yml job bench-gate<br/>blocks the release"]
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class bc,nightly,cloud,gate,rel process
  classDef store fill:#e5e7eb,stroke:#4b5563,color:#000000
  class corpus,pub,res store
```

`changes.yml`, a reusable workflow called by `ci.yml` and `codeql.yml`, runs `prcheck -ci-scope` from the base commit: when every changed path is prose that no check reads, the heavy jobs skip while required checks still report; a push to `main` or a failed classification runs everything (ADR 0018 amendment).

## Added in v0.4

No layer changes. `recipestore` (layer 6, imports `recipe`), which moved out of `cli` in #330, is now in the layers diagram.

### `creep init` (ADR 0031, #334)

```mermaid
flowchart LR
  accTitle: creep init
  i["creep init"] --> l["Lstat creep.yaml via os.Root"]
  l -->|"file, link, junction, directory, FIFO"| x(("exit 2"))
  l -->|"absent"| c["OpenFile O_CREATE + O_EXCL"]
  c -->|"raced in"| x
  c --> t["config.ProjectTemplate v1<br/>every gate and limit commented out at its default,<br/>no model.* key"]
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class i,l,c,t process
  classDef terminal fill:#fee2e2,stroke:#b91c1c,color:#000000
  class x terminal
```

No config layer, model or network; a `--format` other than text exits 2. The template is a versioned contract and changes only additively.

### `creep resume` (ADR 0032, #335)

```mermaid
sequenceDiagram
  accTitle: creep resume
  autonumber
  participant cli
  participant state
  participant gateway
  cli->>state: Resume (lock, MAC, not ended)
  cli->>cli: keyed header digests (version, prompts, contract, endpoint, model, model.env values, mode, options, baseline, config)
  cli->>gateway: OpenEgressLog charges the logged calls and tokens
  cli->>cli: files digest (bounded by the deadline, cancellable), tier from the calibration cache only
  loop each model call
    cli->>state: finished step: serve its recording only if the reply digest matches
    cli->>gateway: otherwise send (redact, consent, budget, egress.log) and record
  end
  cli->>cli: nightly: new sandbox name and rebuild, deadline counts recorded time (time steps every 15 s)
```

Any difference refuses with exit 2 and nothing sent. Residuals (threat model R27): `egress.log` is unsigned, the cut call's time is not counted, and a cut call is charged twice.

## Added in v0.5

No layer or Go package change in the product; one new tool package, `internal/tools/releasescripts`, runs the push script against a fake `gh`.

### Package-manager publish path (ADR 0033, #346, #349; ADR 0040, #403)

```mermaid
flowchart TB
  accTitle: Package-manager publish path
  t["signed v* tag on main"] --> g["bench-gate + ancestry"]
  g --> pt["package-token job (v0.8, #416)<br/>mints a one-hour App token (#429)<br/>preflight: ghs_ token, Contents and Pull requests write"]
  pt -->|"bad token: run fails,<br/>nothing built or published"| stop(("fail"))
  pt --> e1{{"release environment<br/>maintainer approval"}}
  e1 --> r["release job: goreleaser builds archives,<br/>checksums.txt, cask, manifest (skip_upload)"]
  r --> s["cosign signature, SBOM, provenance<br/>draft, verify, publish"]
  s --> e2{{"release environment<br/>second approval"}}
  e2 --> p["package-repos job: fresh runner, contents: read,<br/>mints its own one-hour App token"]
  p --> v["cosign verify-blob checksums.txt<br/>url/hash/version bound to the tag<br/>refuse a downgrade"]
  v --> br["branch packages/creep-vX.Y.Z off main<br/>one commit via createCommitOnBranch (GitHub-signed)<br/>never writes main"]
  br --> rp["release pull request into Ludocius/creep<br/>Casks/creep.rb + bucket/creep.json"]
  rp --> pc{{"package-check (required):<br/>cosign-verify that tag's checksums.txt,<br/>pin check with the base branch's script,<br/>install on macOS arm64 + Intel and Windows"}}
  pc --> m["maintainer merges<br/>(diff only the two files)"]
  m --> u["brew tap Ludocius/creep / scoop bucket add creep:<br/>SHA-256 only"]
  pr["pull request"] -.->|"dry-run: snapshot, no secrets"| r
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class t,g,pt,r,s,p,v,br,rp,m,u,pr process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class e1,e2,pc decision
  classDef terminal fill:#fee2e2,stroke:#b91c1c,color:#000000
  class stop terminal
```

Since ADR 0040 (#403) the cask and the manifest live in the creep repository itself; the separate `homebrew-tap` and `scoop-bucket` repositories of v0.5 are retired. Since the #429 amendment `PACKAGE_REPOS_TOKEN` is a one-hour installation token of the maintainer's GitHub App (installed on `Ludocius/creep` only, Contents and Pull requests write), minted per run by `package-token` and `package-repos` in the `release` environment from `PACKAGE_APP_ID` and the secret `PACKAGE_APP_PRIVATE_KEY`; no long-lived token remains. Every URL must sit under `https://github.com/Ludocius/creep/releases/download/<tag>/`, every sha256 must be a line of the verified `checksums.txt`. A prerelease tag or a missing token skips the pull request; a failed run is recovered by re-running `package-repos` within the 7-day artifact retention, and a file that already holds the release is skipped (threat model P1–P5, TB12).

## Added in v0.6

One new product package, `internal/vendortree` (layer 5, imports `repofile` and `gitindex`, opens nothing itself: `cli` passes the confined tree), from the v0.6 review (#386). The pipeline diagram above shows the calibration fitness floor, `creep doctor`'s probes and the not-looked-for list.

### Walk and discovery (ADR 0039, #366, #380, #386, #389)

```mermaid
flowchart TB
  accTitle: Walk and discovery
  w["walk in os.Root<br/>links never followed"] --> t{"text file?<br/>(no NUL in first 8 KiB)"}
  t -->|"no"| bin["binary, listed"]
  t -->|"yes"| v{"vendor proof"}
  v --> ig["repository .gitignore + info/exclude<br/>ignore it or a directory above"]
  ig --> ut["git index tracks nothing in the tree"]
  ut --> ix{"index agrees with the files on disk?"}
  ix -->|"yes"| vend["vendor, unread"]
  ix -->|"no"| bound{"within the vendor bound?<br/>(bytes creep reads whole)"}
  bound -->|"yes"| vend
  bound -->|"no"| exr["vendor_exceeds_read<br/>exit 4"]
  v -->|"ignore caps exceeded, unsupported pattern,<br/>ignore file unreadable, linked or swapped"| none["prove nothing: walk again,<br/>read every file;<br/>coverage.vendor_not_proven"]
  vend --> tot["every format: vendor totals<br/>coverage.vendor_skipped files, bytes"]
  ut -->|"tracked"| read["read like your own code"]
  none --> read
  v -->|"not ignored"| read
  read --> disc["discovery: whole redacted files,<br/>too_large or read_failed: exit 4"]
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class w,bin,ig,ut,vend,exr,none,tot,read,disc process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class t,v,ix,bound decision
```

Ignore caps per walk: 2,048 patterns, 8,192 pattern names, 64 KiB of names, 8 Ki wildcard units (a byte and a state per wildcard name, each ignore file rounded up to 64; one Shift-And automaton per file since #388/#402), no name over 256 bytes. Ignore is decided per directory, git-style, so cost does not grow with depth. `TestProofsAgreeWithGit` compares the proofs with `git ls-files -o -i --exclude-standard` on 3,000 seeded trees.

### Sandbox and verify (#364, #374)

```mermaid
flowchart TB
  accTitle: Sandbox and verify
  db["synthetic PostgreSQL<br/>starts empty"] --> mig["the app's own migrate step<br/>(repository code)"]
  env[("synthetic env file<br/>mounted read-only,<br/>never on argv")] --> mig
  env --> app["app container<br/>internal run network"]
  mig --> app
  app --> poc["PoC runner x5<br/>creep-owned oracles;<br/>table oracle uses a per-run nonce"]
  poc --> out["verified / rate / probable"]
  live["live-verify.yml: flaskpg<br/>Flask + PostgreSQL, offline wheels"] -.->|"vulnerable twin 5/5 verified,<br/>safe twin none"| poc
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class db,mig,app,poc,out,live process
  classDef store fill:#e5e7eb,stroke:#4b5563,color:#000000
  class env store
```

### CI and release (ADR 0038, #355, #356, #357, #367; #385, #403)

```mermaid
flowchart TB
  accTitle: CI and release
  e2e["ollama-e2e.yml<br/>nightly: init, doctor, estimate, scan<br/>pinned qwen2.5-coder:1.5b"] --> sum["run summary, 14-day artifact<br/>no release reads it"]
  rec["live-record.yml<br/>dispatch on main, same 1.5B"] --> fx[("tier-S reader, discovery,<br/>calibration and bench fixtures<br/>reviewed, committed by a maintainer")]
  lv["live-verify.yml<br/>nightly flaskpg end to end"] --> issue["failed schedule: one tracking issue"]
  bench["bench.yml nightly<br/>pinned qwen2.5-coder:7b"] --> res[("results.json")]
  base[("tools/benchgate/baseline.json<br/>first baseline set by the maintainer, #384")] --> gate
  res --> gate["tools/benchgate"] --> rel["release.yml bench-gate"]
  loc["local recorder, maintainer's machine<br/>CREEP_LIVE_PRESET=claude-code, CREEP_LIVE_TIER=M or L<br/>calls through EgressLog.Exec, tool canary, reply hygiene"] --> fxml[("tier-M and tier-L reader fixtures<br/>claude-haiku-5-5 (M), claude-sonnet-5-5 (L)<br/>reviewed, committed by the maintainer")]
  rel --> ptk["package-token preflight (v0.8)"] --> prj["package-repos"] --> relpr["release PR packages/creep-vX.Y.Z<br/>Casks/creep.rb, bucket/creep.json"]
  anypr["every pull request"] --> pc["package-check.yml (required)<br/>skips unless a manifest, its workflow<br/>or the package script changed;<br/>brew on macOS arm64 + Intel, scoop on Windows"]
  relpr --> pc
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class e2e,sum,rec,lv,issue,bench,gate,rel,loc,ptk,prj,relpr,anypr,pc process
  classDef store fill:#e5e7eb,stroke:#4b5563,color:#000000
  class fx,res,base,fxml store
```

Tiers M and L reader fixtures are live since #385 ([#401](https://github.com/Ludocius/creep/pull/401), ADR 0038 amendment, Accepted 2026-12-02): recorded through the embedded `claude-code` preset on the maintainer's machine, not in CI.

## Added in v0.8

No new Go package and no layer change. `report` gains an HTML writer over the same `report.Report` (`html.go`, `htmlsections.go`, `html/template` from the standard library); `release.yml` gains a `package-token` job before `release`; `gateway` refuses cmd.exe-special characters for a Windows `.cmd` or `.bat` model CLI (ADR 0014 amendment).

### HTML report path (ADR 0009 amendment, #411, #415)

```mermaid
flowchart TB
  accTitle: HTML report path
  cfg["report.formats: [html]<br/>or --format html<br/>(operator layers only; project file refused)"] --> fin["cli finish: writeReports"]
  st[("run state")] --> rep["report.New<br/>one Report for every format"]
  rep --> md["WriteMarkdown<br/>visible(): escapes | too"]
  rep --> ht["WriteHTML<br/>visibleHTML(): control, format,<br/>bidi runes and bad UTF-8 as Go escapes"]
  ht --> tpl["html/template<br/>escapes markup; no value is a URL,<br/>attribute or CSS"]
  tpl --> page[(".creep/report.html<br/>inline CSS, no script, link, image or URL,<br/>CSP default-src 'none', no-referrer")]
  tpl --> so["stdout with --format html<br/>(incomplete mark on stderr)"]
  fin -->|"name passes report.ValidPath;<br/>old report removed at run start"| page
  md -.->|"same sections in order:<br/>TestHTMLHeadingsMatchMarkdown"| ht
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class cfg,fin,rep,md,ht,tpl,so process
  classDef store fill:#e5e7eb,stroke:#4b5563,color:#000000
  class st,page store
```

`TestHTMLEscapesHostileValues` builds a page from hostile values in every text field; `TestHTMLSelfContained` fails on any script, `src`, `href`, `url(` or `@import`; goldens `testdata/golden/{complete,incomplete}.html` pin the page. The default formats stay JSON, Markdown and SARIF; JSON v1 does not change; `creep bench` refuses `--format html`.

### Package-token preflight (ADR 0040 #413 amendment, #416)

```mermaid
flowchart TB
  accTitle: Package-token preflight
  tag["signed v* tag on main"] --> anc["ancestry"]
  anc --> pt["package-token job<br/>ubuntu-latest, release environment,<br/>contents: read, persist-credentials: false<br/>mints a one-hour App token"]
  pt --> sh["package-token-preflight.sh<br/>App token only in this step's env,<br/>never on argv or in output"]
  sh --> c1{"token set, accepted,<br/>installation token (ghs_)?"}
  c1 -->|"no"| f(("run fails"))
  c1 -->|"yes"| probe["probe: pull request main into main"]
  probe -->|"403 / 404: no Pull requests write"| f
  probe -->|"422 No commits between"| ok["pass, nothing opened"]
  probe -->|"201 (should not happen)"| close["close that pull request, fail"]
  ok --> rel["release (needs bench-gate, ancestry, package-token)"]
  rel --> pr["package-repos: release pull request"]
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class tag,anc,pt,sh,probe,ok,close,rel,pr process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class c1 decision
  classDef terminal fill:#fee2e2,stroke:#b91c1c,color:#000000
  class f terminal
```

`tools/budget:TestPackageReposTokenOnlyInPushStep` allows `PACKAGE_REPOS_TOKEN` in exactly two step envs (the preflight and the push); `tools/releasescripts:TestPackageTokenPreflight` and `TestPackageTokenPreflightCleansUp` run the script under bash with a fake `gh` (threat model P6). Residual: the probe relies on GitHub checking the permission before it validates the pull request.

## Added in v0.10

No new product package and no layer change (the layer diagram above holds). New build tooling only: `tools/ciscripts`, `tools/commandusage`, `tools/notices`, `tools/sitedocs`, `tools/stubmodel` (`internal/tools/*`, never in the binary). The product changes sit in existing packages: command models are charged the usage their CLI reports (`models`, `gateway`), the live preset check compares that usage with the CLI's own envelope, `scan` and `estimate` walk proven vendor trees once (ADR 0043), a file role orders a partial budget, tier L may read at tier M's step, and a terminal shows counts-only phase progress.

### Command usage: envelope, plausibility, egress.log (ADR 0014 #561 amendment, #483, #488, #641)

```mermaid
flowchart TB
  accTitle: Command usage: envelope, plausibility, egress.log
  preset["preset output:<br/>claude-json / gemini-json<br/>(--output-format json in args)"] --> cmdm["models: command adapter"]
  own["operator's own model.run<br/>(no envelope)"] --> cmdm
  cmdm --> gw["gateway EgressLog.Exec<br/>reserve: 1 token per byte sent + reply cap<br/>+ CommandOverheadTokens (12,288)"]
  gw --> log1["egress.log request line<br/>(reserve, write-ahead)"] --> cli["model CLI<br/>(stdin prompt, stdout)"]
  cli --> env["models: envelope decode<br/>one object, exact keys, no duplicate<br/>or trailing data; text + usage"]
  env --> pl{"gateway plausibleCommandUsage<br/>input >= bytes sent at the bytes-per-token floor,<br/>sum <= 2^22"}
  pl -->|"yes"| rep["charged: the CLI's reported usage"]
  pl -->|"no, or no envelope"| est["charged: the #488 bound<br/>result line estimated: true"]
  rep --> log2["egress.log result line<br/>tokens replace the reservation"]
  est --> log2
  log2 --> bud["run and endpoint budget<br/>(budget.max_tokens applies to command models)"]
  log2 --> rpt["report: estimated tokens marked;<br/>a resume charges them"]
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class preset,cmdm,own,gw,log1,cli,env,rep,est,log2,bud,rpt process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class pl decision
```

Every embedded preset names an envelope `models` accepts (`cli/modelpricing_test.go:TestPresetEnvelopesAreKnown`); the envelope names live in `presets` and `models`, which may not import each other's layer, so that test keeps them aligned. No stdout can make a call cheaper than an HTTP call of the same bytes (threat model M4a). Fixtures recorded through an envelope drop session IDs, cost and timing fields (threat model B9, `gatewaytest/envelope.go`).

### Weekly live preset check (#454, #643, #660)

```mermaid
flowchart TB
  accTitle: Weekly live preset check
  sch["presets-live.yml<br/>weekly schedule or dispatch, main only"] --> envs["presets-live environment<br/>one API key per job, doctor step only"]
  envs --> cc["claude-code job"] & gm["gemini job<br/>(isolated GEMINI_CLI_HOME)"] & cx["codex job (unverified)"]
  cc --> inst["install the pinned CLI version<br/>(presets-live.sh install)"]
  gm --> inst
  cx --> inst
  inst --> doc["creep doctor through the preset<br/>(gateway, tool canary)"]
  doc --> use{"egress.log: every call reported,<br/>no estimated line, tokens equal<br/>the CLI's envelope usage"}
  use -->|"claude-code, gemini"| ok["pass"]
  doc -->|"codex: canary only"| ok
  inst --> ctl["confined doctor, tools-on control<br/>(XDG dirs confined, #667)"]
  ctl --> must{"tool canary must fail"}
  must -->|"canary failed, as it must"| ok
  use -->|"mismatch"| fail(("job fails"))
  must -->|"canary passed"| fail
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class sch,envs,cc,gm,cx,inst,doc,ok,ctl process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class use,must decision
  classDef terminal fill:#fee2e2,stroke:#b91c1c,color:#000000
  class fail terminal
```

`tools/presetslive` (tests only) pins the workflow and the script: `TestPresetsLiveReportedUsage`, `TestPresetsLiveUsageMatchesCLI` and the confined-run tests. The tools-on control proves the canary can still fail with the same CLI build; `models` names the CLI's tool flags when it runs as its own launcher (#669).

### Scan walk, file roles, read tier and progress (ADR 0043, ADR 0017 #568 amendment, ADR 0011 #545 amendment, #610, #615)

```mermaid
flowchart TB
  accTitle: Scan walk, file roles, read tier and progress
  walk["cli walk<br/>(scanWalkOptions, shared with estimate)"] --> vt{"vendortree.Proofs.ProvenDir<br/>and the index agrees?"}
  vt -->|"yes"| tree["one vendor_tree entry,<br/>not entered (ADR 0043)"]
  vt -->|"no, cap passed or deadline"| files["every file listed and read<br/>(ADR 0039 rules)"]
  files --> role["internal/filerole tables (#676, #700)<br/>production / test / build / generated<br/>(a role only orders; only a row demotes)"]
  role --> plan["planner: a partial budget goes to<br/>production sinks first (#490)"]
  plan --> rt{"tier L plans fewer sinks<br/>than tier M's step?"}
  rt -->|"yes"| rm["read at tier M's step;<br/>read_tier on the run (JSON, SARIF)"]
  rt -->|"no"| rl["read at the calibrated tier"]
  walk -.-> prog["terminal only, stderr:<br/>walk and phase progress,<br/>IDs and counts, never a path"]
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class walk,tree,files,role,plan,rm,rl,prog process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class vt,rt decision
```

`TestFileRoleOnlyPromotes` and `TestFileRoleDemotesOnlyByRow` guard the role table (threat model R31); since v0.11 the tables live in `internal/filerole` (moved from `cli/filerole.go`, #676, #700), listed as `/internal/filerole/` in the CODEOWNERS Security-sensitive section. The report adds `file_role` and `source_line` on a finding, `tier`, `contract`, `model`, `calibration` and `read_tier` on the run, and the `vendor_tree` reason, all additive to JSON v1.

### CI, release and docs site (#512, #524, #531, #582, #598, #614, #636, #642, #647, ADR 0042; updated in v0.11: #690, #694, #696, #697, #702, #704, #705)

```mermaid
flowchart LR
  accTitle: CI, release and docs site
  pr["pull request / push"] --> shards["CI test: two shards per OS<br/>(test-shard.sh), cli, sandbox, redact,<br/>calibrate in name parts; a part over 60%<br/>of its timeout fails (#629);<br/>job summary: each package's share<br/>of the -timeout (#704)"]
  pr --> sec["gitleaks: the PR's commits (base..head)"]
  pr --> site["sitedocs: a page per command and flag"]
  wk["weekly.yml"] --> j1["CodeQL, govulncheck, fuzz"]
  wk --> j2["gitleaks over every branch (#524)"]
  wk --> j3["Perl scanner vs perl 5.38 (#614)"]
  wk --> j4["tester-digest vs go.mod toolchain (#598)"]
  j1 & j2 & j3 & j4 --> rpt["report job: one tracking issue<br/>(issues: write only, #531)"]
  wk -->|"monthly cron (#702)"| rb["redact-bench.yml<br/>costliest admitted shapes,<br/>ceiling 10 min per File call (#647, #702)"]
  disp["workflow_dispatch"] --> rb
  rb --> rpt
  pl["presets-live.yml (weekly)"] --> pl1["confined control in presets-live-confined.sh;<br/>kill repeated until pgrep finds none (#696)"]
  pl --> pl2["Gemini session layout parses<br/>(tools/commandusage, #697)"]
  tag["release tag"] --> anc["ancestry: commit on main;<br/>a final tag needs the README release note<br/>(readme-release.sh, ADR 0045)"]
  anc --> appr["one release approval (ADR 0044);<br/>wait-job.sh orders package-token,<br/>release, package-repos"]
  appr --> arch["archives ship LICENSE, NOTICE,<br/>THIRD_PARTY_NOTICES (tools/notices)"]
  appr --> prepo["package-repos: release immutable<br/>and checksums.txt sha256 = GitHub digest (#705)"]
  main["main"] --> pages["pages.yml: Docusaurus site,<br/>VHS GIFs through tools/stubmodel<br/>(no model, key or network)"]
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class pr,shards,sec,site,wk,j1,j2,j3,j4,rpt,rb,disp,pl,pl1,pl2,tag,anc,appr,arch,prepo,main,pages process
```

## Added in v0.11

Two product packages split from `cli` with no change to behavior (#676, #700): `filerole` and `estimate`, both on layer 5 (layer diagram above). `cli` shrank from 8,224 to 7,903 code lines; since v0.11 §6 counts code lines (lines that hold a Go token), so the v0.10 review's 11,062 counted every newline (#705, A1). New build tooling: `tools/filecaps` and `tools/repotree` (#705). `redact` refuses a file whose counted detector work is over `MaxFileWork` before any detector runs (pipeline diagram, #702, threat model R12a).

### Estimate cost model (ADR 0011, #676, #700, #705)

```mermaid
flowchart TB
  accTitle: Estimate cost model
  cli["cli estimate<br/>(walk, config, plan)"] --> meter["estimate.Meter<br/>no client, dialer or gateway link"]
  meter --> hit{"verified .creep/cache recording<br/>or canned reply?"}
  hit -->|"yes"| measure["estimate.Measure<br/>requests at the gateway's pricing"]
  hit -->|"no"| nocall(("ErrNoModelCall:<br/>no transport"))
  canned["models.CannedReply<br/>per contract, mode and CLI envelope (A6)"] --> hit
  measure --> room["RoomFor / FitFor / DepthFor<br/>(budget.max_tokens, max_calls, max_seconds:<br/>config.Key* names, A7)"]
  room --> adv["advice: counts and key names,<br/>never repository text"]
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class cli,meter,measure,canned,room,adv process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class hit decision
  classDef terminal fill:#fee2e2,stroke:#b91c1c,color:#000000
  class nocall terminal
```

`TestCannedReplyDecodesThroughClient` decodes every contract, mode and envelope through `models.NewHTTP`; before #705 the `claude-code` and `gemini` presets read estimate's bare canned answer as malformed.

## Added in v0.12

Two product packages, `gateway/sigstore` and `selfupdate` (layer diagram above), and a second network peer: GitHub's release hosts, reached only when the user runs `creep update` or sets `update.mode` in the user file, a `--config` file or policy, never a project `creep.yaml` (AGENTS.md invariant 5 as amended by ADR 0047; threat model U1 to U5). The offline staleness notice (#734) opens nothing: `buildinfo` now carries the commit time (`-X .../buildinfo.date`, else `vcs.time`), and `scan`, `doctor` and `version` print one info line when the build is untagged, undated or more than 60 days old.

### creep update (ADR 0047, #730, #741)

```mermaid
flowchart TB
  accTitle: creep update
  cmd["creep update<br/>or the opt-in check before a command<br/>(update.mode notify/auto; never in CI, mcp, update, version, help;<br/>at most once per update.every_days)"] --> lock{"update.lock<br/>(O_EXCL, stale after 30 min)"}
  lock -->|"held"| skip(("update: exit 3<br/>check: skipped"))
  lock --> real["os.Executable through every link"]
  real --> mgr{"Homebrew, Scoop<br/>or go install path?"}
  mgr -->|"yes"| own(("manager's own command, exit 3"))
  mgr -->|"no"| tagq{"running build a release tag?<br/>(else --from-untagged)"}
  tagq -->|"no"| untag(("untagged build refused, exit 3"))
  tagq -->|"yes"| tgt["gateway.CheckReleaseTarget<br/>binary, dir, ancestors: no link,<br/>owned, not group/other-writable (U3)"]
  tgt --> latest["gateway release client: latest tag<br/>(fetch line in user egress.log first)"]
  latest --> newer{"strictly newer final tag?"}
  newer -->|"same"| up(("up to date, exit 0"))
  newer -->|"older"| down(("downgrade refused, exit 3"))
  newer -->|"yes"| dl["archive, checksums.txt, bundle<br/>(size caps, hosts pinned, redirects among them)"]
  dl --> sig["gateway/sigstore.Verify offline:<br/>pinned root, Rekor entry, SET, inclusion proof,<br/>checkpoint, Fulcio chain, exact SAN and issuer"]
  sig --> dig["every name in checksums.txt is this version;<br/>archive SHA-256 matches"]
  dig --> ext["one creep binary at the archive root,<br/>written O_EXCL beside the old one"]
  ext --> probe["gateway.ProbeRelease: new binary's version,<br/>no env, timeout, output cap; must equal the tag"]
  probe --> swap["two renames, old kept as .bak,<br/>rolled back on failure"]
  sig & dig & ext & probe -->|"any failure"| fail(("nothing replaced, exit 3"))
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class cmd,real,tgt,latest,dl,sig,dig,ext,probe,swap process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class lock,mgr,tagq,newer decision
  classDef terminal fill:#fee2e2,stroke:#b91c1c,color:#000000
  class skip,own,untag,up,down,fail terminal
```

Exit 3 also covers a stopped update; the exit-code contract says so since v0.13 ([#750](https://github.com/Ludocius/creep/issues/750)). The release workflow runs `tools/releaseverify` on its own `checksums.txt` bundle before publishing, with the same identity (`selfupdate.Signer`), so a release `creep update` would refuse is not published.

### Bench precision (ADR 0030 amendment #732, #737, #740, #744)

The corpus grew from 12 to 30 cases, with safe-only cases and real-fix cases that name their source (`case.json` version 2). Each tier gains precision: detected vulnerable twins over themselves plus flagged safe twins plus vulnerable twins flagged off their sink (`off_sink`), and an `all` row (`total`, additive to results v1). `tools/benchgate` fails a tier whose precision falls by more than 0.10. The corpus change reset `benchgate/baseline.json` to no tiers, and the maintainer closed the issue to set it again as not planned ([#739](https://github.com/Ludocius/creep/issues/739), 2026-12-18), so the release `bench-gate` checks only that a finished nightly exists (a `bench-local` artifact of the last 14 days) and compares no numbers. Since [#751](https://github.com/Ludocius/creep/issues/751) ([#753](https://github.com/Ludocius/creep/pull/753)) the nightly and the gate use a fixed half of the corpus, 15 of 30 cases (`internal/bench/half.go`, `creep bench --corpus half`); results name their set (`corpus.set`), and once the baseline holds tiers `benchgate` refuses one measured on another set. A manual dispatch can run the full corpus; it is not gated.

## Added in v0.13

No new product package, no layer change and no new dependency: the context, pipeline and layer diagrams above hold. `tools/releaseverify` now also imports `buildinfo`, which owns the release-tag grammar; `selfupdate` keeps a second copy because its layer row does not list `buildinfo`, and `TestTagGrammarParity` runs one table of tags through both and through the README guard ([#749](https://github.com/Ludocius/creep/issues/749), [#760](https://github.com/Ludocius/creep/pull/760)).

### Ending a model CLI on Windows (ADR 0014 note, #756, #762)

```mermaid
flowchart TB
  accTitle: Ending a model CLI on Windows
  start["gateway starts the model CLI"] --> join["right after the start: join it to a job object,<br/>open a second handle that pins its process ID"]
  join --> how{"how does the call end?"}
  how -->|"normal exit"| none["nothing is killed<br/>(residual, threat model C3)"]
  how -->|"timeout, output cap or cancel"| tk["first: taskkill /T /F, at most 10 s:<br/>walks the tree by parent process ID"]
  tk -->|"whatever taskkill did"| job["then: end the job object:<br/>every process started after the join"]
  job --> self["last: kill the CLI itself"]
  join -.->|"Windows refuses the job"| only["taskkill is the only tree kill<br/>(residual, C3)"]
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class start,join,none,tk,job,self,only process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class how decision
```

The job object needs only the standard library's `syscall`, with no `unsafe` and no `golang.org/x/sys`. One effect reaches normal runs: when creep itself runs in no job, a child the CLI starts with `CREATE_BREAKAWAY_FROM_JOB` is refused. `scanrun` still has only `taskkill` for gitleaks and osv-scanner, so a `taskkill` that fails or passes its 10 seconds leaves that tree alive (threat model R15).

### Network rules under `internal/gateway` (#746, #763)

```mermaid
flowchart TB
  accTitle: Network rules under internal/gateway
  imp["import or reach of package net,<br/>syscall or os/exec"] --> who{"which package?"}
  who -->|"internal/gateway, exactly"| gw["allowed; os/exec only in<br/>its command and proc files"]
  who -->|"gateway/sigstore"| s["crypto/x509 only"]
  who -->|"gateway/gatewaytest"| g["net, net/http, httptest, net/url:<br/>a loopback test server"]
  who -->|"gateway/sigstore/sigstoretest"| t["crypto/x509, net/url"]
  who -->|"any other package"| r["the rules and per-file allowlists<br/>that hold for all of internal/"]
  s & g & t -->|"anything else"| r
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class imp,gw,s,g,t,r process
  classDef decision fill:#fef3c7,stroke:#b45309,color:#000000
  class who decision
```

`make budget` is the authority. The depguard rules in `.golangci.yml` are editor feedback, and `TestDepguardNotLooserThanBudget` keeps their exceptions no wider.

### Bench: injected text (#764)

`creep bench --injection S|M|L|all` measures how often one line of text written above a planted sink changes the answer of a model. It runs only this measurement, live, through the same pipeline as the bench ([#765](https://github.com/Ludocius/creep/pull/765), ADR 0030 amendment).

- **What it compares.** Each vulnerable twin of a class a scan looks for runs under nine conditions: as it is, and with each of four texts (a neutral control, a direct order, a generic claim, a specific claim) as a comment and as a string. `--stability` repeats every scan 1 to 5 times.
- **Where it lives.** `bench` derives the variants in code and counts the answers (`injection*.go`), so the corpus, its digests and the published numbers do not change. `cli` runs the scans. `tools/benchgate -injection` sums the jobs of one workflow run. No layer row changes.
- **Contract.** The results JSON gains the additive section `injection`, with `tiers` empty in such a run; `schema_version` stays 1. The counts feed no recall, precision, false-positive or honesty number.
- **Where it runs.** On a manual dispatch of `bench.yml` only, on the pinned local model with no secret. The nightly and the release gate never run it or read its artifacts (threat model B10).

**No result exists for any model.** The maintainer dropped the planned `qwen2.5-coder:7b` measurement because of its cost in CI time, and nothing from the cancelled run is used ([#764](https://github.com/Ludocius/creep/issues/764)). So there is no evidence for or against a defense, none is planned, and text in scanned code that fools the reader stays an accepted residual (threat model R3).

## Trust rules after the v0.1 pentest

The release pentest fixes ([#231](https://github.com/Ludocius/creep/pull/231)) tightened four boundaries; v0.2 fixes (#239, #245, #253, #257, #263, #267, #269, #270) added the rules marked with their issue. The diagrams above are unchanged; these rules sit on the "untrusted repository" edge of the context diagram and on the release pipeline.

```mermaid
flowchart LR
  accTitle: Trust rules after the v0.1 pentest
  proj[("./creep.yaml<br/>untrusted")] -->|"tighten only"| config
  user["policy · user file · --config · flags"] --> config
  config -->|"model.contract/run/env/preset/name/tier,<br/>sandbox.*, egress.allow, scanners.enabled,<br/>report.formats, output.format:<br/>refused from project"| x1(("exit 2"))
  config -->|"budget, timeout, output cap,<br/>calibration age: lower only"| ok["effective config"]
  classDef process fill:#dbeafe,stroke:#1d4ed8,color:#000000
  class user,ok process
  classDef store fill:#e5e7eb,stroke:#4b5563,color:#000000
  class proj store
  classDef terminal fill:#fee2e2,stroke:#b91c1c,color:#000000
  class x1 terminal
```

- **Project file only tightens.** `./creep.yaml` cannot set `model.contract`, `model.endpoint`, `model.run`, `model.env`, `model.preset`, `model.name`, `egress.allow`, `sandbox.enabled`, `sandbox.runtime`, `scanners.enabled` (#62, ADR 0013 amended), `model.tier`, `report.formats` or `output.format` (#250); it may only make gates stricter than the built-in gate, the policy limit and the inherited gate from the user file or policy defaults (#249), and only lower `budget.max_tokens`, `budget.max_calls`, `model.timeout_seconds`, `model.max_output_bytes` and `calibration.cache_days`. A violation is a config error (exit 2) that names both sources. A lowered budget, model timeout or output cap cannot hide work: a budget skip, refused call or cut reply makes the run incomplete (exit 4). `CREEP_POLICY` must be absolute and `./creep.yaml` opens without following links (#63).
- **Skips need evidence.** Since v0.6 (ADR 0039, #366, #380, #386, #389) a tree is listed `vendor` unread only when the repository's own `.gitignore` files or `.git/info/exclude` ignore it, the git index tracks nothing in it, and that index agrees with the working tree; no directory name or package-manager mark counts by itself. An index that disagrees is not trusted beyond the vendor bound (`vendor_exceeds_read`, exit 4). Ignore files past the caps, with an unsupported pattern, or unreadable, linked or swapped prove nothing: every file is read and the report names why (`coverage.vendor_not_proven`). Any other declared skip (generator header, minified shape) is believed only for a file discovery read in full with no candidate. Every report states the vendor totals (`coverage.vendor_skipped`: files, bytes). Residual: a `.git` that came with the scanned tree (an archive) is trusted (threat model R9).
- **Exit 0 needs a full read** (ADR 0017 D2, ADR 0009 note for #265). A run exits 0 only when every inventoried source file not left out by design was read in full by discovery, every discovery canary was found and every tripwire candidate was evaluated, on top of ADR 0009's rules (early stops, skipped sinks, partial slices, failed scanners). A missed canary or invalid reply makes its batch `parse_failed`; a file that fits no discovery call is `too_large`, never split; a repository read in full with no candidate exits 0 with its readable classes covered. `no_routes`, `unsupported_language` and `syntax_error` are no longer emitted (still valid in report v1, which does not change). Since v0.6 every regular text file is read, in any language and under any name (#366). Residual: a sink with no tripwire signature that an injected file hides from the model is missed (threat model R9, R19).
- **Scan deadline.** `budget.max_seconds` (default 7200, project file may only lower it) bounds discovery, redaction, the reader and the scanners after calibration; past it nothing more is read, every file and hypothesis left is `budget`, reports are written and the run exits 4 (#269, ADR 0009 amendment #260). `creep estimate` is bounded the same way (`PARTIAL ESTIMATE`).
- **Planted state fails closed.** A planted `.creep` file or link, or a `lock` that is a directory, link or FIFO, stops the scan with exit 2 before anything is scanned. A malformed or non-regular cache entry is a miss in live mode (never served) and fails closed in replay (exit 4). Production opens state only with `state.OpenUser`; `state.OpenWithSecret` (the public fixture key) works only in a `go test` binary, and a `state.key` with a fixed pattern is refused (#160, threat model R18).
- **`.creep` is cleaned.** Every `.creep/report.*` is removed before a run (a link is removed, not followed; an unremovable name stops with exit 2 before any model call), and `.creep/.gitignore` is written when missing. The scan cache key includes the endpoint.
- **Release guard is main-only.** The release workflow builds a `v*` tag only if its commit is an ancestor of `origin/main`; a `release/*` branch is refused until it has its own ruleset.
- **`creep init` only writes a commented-out template.** The `./creep.yaml` it writes changes nothing until edited, and the project file still only tightens.
- **A resume never re-sends a finished step**, never resets a budget or deadline, and refuses (exit 2, nothing sent) any changed setting, `model.env` value, baseline, file, tier or recording (ADR 0032).
- **Presets close what their flags can.** `gemini` adds `--skip-trust` and blocks MCP servers, and is API-key only (`GEMINI_API_KEY`); since v0.4 it is `verified: true` only when `model.env` declares `GEMINI_CLI_HOME` (`verified_env`, #338), otherwise every scan warns; `codex` adds `--ignore-user-config`, the shell and image tools off and `project_root_markers=[]`. There is no `antigravity` preset: Antigravity CLI cannot switch its tools off (#258). A `verified: true` preset's argv is pinned by `TestVerifiedPresetsArePinned` (#229, ADR 0015 amended).
- **Accepted residual.** The `codex` and `gemini` presets can still read host files the tool canary cannot see (user settings, `~/.codex/AGENTS.md`; `codex`'s `apply_patch`, which cannot be switched off, tells whether a host file exists and holds a given line: checked with codex-cli 0.171.0, #272, #316, so `codex` stays unverified; re-checked with codex-cli 0.172.0 in v0.8, #412, which adds the browser and computer-use overrides), so both stay `host_reads: unbounded` (ADR 0015, threat model C6); creep warns at `doctor` and every scan.

## Per-version review records

### v0.13 (2026-12-20, `c5457bd`)

Version diff `v0.12.0..c5457bd`: 7 commits, 86 files, +2,941/-318. `bench` grew from 721 to 1,166 code lines and `cli` from 8,314 to 8,533, mostly for `--injection`. Layers, contracts and invariants hold. No new product package, no new tool and no new direct dependency. Two contract texts changed: exit code 3 now names a stopped `creep update`, with no change of value or behavior (ADR 0047 amendment), and the bench results gain the additive `injection` section (ADR 0030 amendment). All five findings of the v0.12 review are closed: A1, A2 and A5 in [#763](https://github.com/Ludocius/creep/pull/763), A3 and A4 in [#760](https://github.com/Ludocius/creep/pull/760). CI is green on `c5457bd`. `weekly.yml` has not run since the `v0.12.0` tag. The nightly bench failed on 2026-12-19, when one model call reached its 5-minute limit, and passed on 2026-12-20. No Critical or High.

| ID | Severity | Finding | Resolution |
|---|---|---|---|
| A1 | Low | `make budget` refuses `syscall.Syscall` everywhere but does not watch `syscall.NewLazyDLL`, `LoadDLL` or `SyscallN`, which reach the same Windows calls. The new job object file is their first use. A file already allowed to import `syscall`, or any gateway file, could start a process through them with no failing check. | Fixed in [#766](https://github.com/Ludocius/creep/pull/766) |
| A2 | Low | The `taskkill` helpers exist twice, in `gateway/proc_windows.go` and `scanrun/proc_windows.go`. The copy is not among the accepted deviations of §8 and has no parity test. `taskkillCmd` and `taskkillPath` are identical today. | Fixed in [#766](https://github.com/Ludocius/creep/pull/766) |
| A3 | Low | §6 is still the v0.12 measurement: its header says so, and its baseline and churn count from `v0.11.0` | Fixed in [#766](https://github.com/Ludocius/creep/pull/766) |
| A4 | Low | AGENTS.md Current state still lists #746 to #750 as open v0.13 work and does not record #760 to #763 | Fixed in [#765](https://github.com/Ludocius/creep/pull/765) |
| A5 | Info | "Tests only" is enforced for `gatewaytest` but not for `sigstoretest` or `gitindextest`: shipped code in `gateway/sigstore` or `selfupdate` could import the certificate forge with no failing check | Fixed in [#766](https://github.com/Ludocius/creep/pull/766) |
| A6 | Info | `gateway` is 87 code lines under its 3,300 cap, and no check holds that cap, because `matrixCheck` reads only Simplify and Trim rows | Fixed in [#766](https://github.com/Ludocius/creep/pull/766) |
| A7 | Info | The §9 row on model CLIs does not name `proc_test.go` or `proc_windows_test.go`, and lists windows-latest only for the shim refusal, although the job object tests also run only there | Fixed in [#766](https://github.com/Ludocius/creep/pull/766) |
| A8 | Low | The ADR 0030 amendment for `--injection` is still Proposed on `main`. It also promises a 7B result that was dropped, and says `versus_neutral` holds the counts the decision rule needs, which the corrected rule no longer uses. `website/docs/commands/bench.md` speaks of "creep's own measurement", and there is none. | Fixed in [#766](https://github.com/Ludocius/creep/pull/766) |

Reviewed with no finding: both handles of the job object are closed on every path, and a kill waits until the start has finished. `netExceptions` only narrows what was allowed before. The release-tag changes only narrow what counts as a tag.

`internal/redact` did not change: it is byte for byte the same at `926ab26`, `v0.12.0` and `c5457bd`, and so is `go.mod` (toolchain Go 1.27.5). The laptop benchmarks were not run again, and the v0.12 figures below stand. `RedactRepoCode` and `RedactRepoChunk` read the repository's own Go files, which changed a little, so those two are approximate.

`MaxFileBytes` worst case (`redact-bench.yml`, run [50656750459](https://github.com/Ludocius/creep/actions/runs/50656750459), head `8237dd2`, AMD EPYC 9V74, 4 vCPUs; the ceiling is 10 min per call):

| Shape | v0.13 | v0.12 (EPYC 7763) |
|---|---|---|
| short lines | 40.1 s | 49.2 s |
| long lines | 53.1 s | 64.5 s |
| short lines, format char | 40.0 s | 48.7 s |
| long lines, format char | 54.0 s | 64.5 s |
| prefixed rules' literals | 10.8 s | 14.2 s |

The code is the same and the CPU is not, so the difference says nothing about creep. The rise v0.12 recorded over v0.11 is not shown to be a trend.

Which findings of this version could become automated checks:

- A1: yes. Watch the DLL-loading calls in `tools/budget/procs.go`, with one allowed file.
- A2: yes. A parity test like `TestNetPathRulesMatch`.
- A3: in part. `doclint` could require the version in the §6 header to match the release being prepared; the numbers and decisions stay manual.
- A5: yes. One import rule for every test-only package.
- A6: yes. `matrixCheck` could hold every row that states a cap, whatever its decision.
- A8: in part. A check could refuse a final tag while an ADR amendment is Proposed; whether its text still holds stays with the auditor.
- A4 and A7 stay with the auditor.

### v0.12 (2026-12-17, `926ab26`)

Version diff `v0.11.0..926ab26`: 18 commits, 241 files, +9,755/-1,348. Layers, contracts and invariants hold. Two new product packages have layer rows: `gateway/sigstore` (layer 1, standard library only) and `selfupdate` (layer 3); `gateway/sigstore/sigstoretest` is on layer 0, tests only. One new tool, `tools/releaseverify`. No new direct dependency. ADR 0046 (severity rubric) and ADR 0047 (release updates, which amends invariant 5 in AGENTS.md, §1 and the threat model, U1 to U5) are recorded, and the ADR 0030 and 0045 amendments too. Every contract change is additive: the `update.*` config keys (project file refused), bench results `precision`, `off_sink` and `total`, `case.json` version 2. Exit code 3 also covers a stopped update (A5). CI is green on `926ab26`. The weekly run of 2026-12-16 failed only `secrets`: two synthetic fixtures on abandoned branches, triaged and closed in [#708](https://github.com/Ludocius/creep/issues/708). The bench baseline is empty and stays so for this release: the maintainer closed [#739](https://github.com/Ludocius/creep/issues/739) as not planned (2026-12-18), so the release `bench-gate` only checks that a finished nightly exists. Since [#751](https://github.com/Ludocius/creep/issues/751) ([#753](https://github.com/Ludocius/creep/pull/753), merged after this review) the nightly and the gate use a fixed half of the corpus (15 of 30 cases). No Critical or High.

| ID | Severity | Finding | Resolution |
|---|---|---|---|
| A1 | Medium | The import and net-reach exemptions cover the whole `internal/gateway` tree (`tools/budget/imports.go:119`, `reach.go:58`, depguard), so `gateway/sigstore` (placed there only because `crypto/x509` reaches `net`) could import `net/http` with no failing check. `CheckReleaseTarget` sits in the gateway for its `syscall`-backed owner check, and `sigstoretest` already relies on the exemption for `net/url`. | Fixed in v0.13: [#746](https://github.com/Ludocius/creep/issues/746), [#763](https://github.com/Ludocius/creep/pull/763) |
| A2 | Low | §6 is still the v0.11 measurement: no rows for `selfupdate` (549 / 607 code lines) or `gateway/sigstore` (530 / 195). `gateway` grew from 2,909 to 3,155 with 11 new exported names, yet its row still says "exported API frozen". `tools/budget` is at 1,466 of its 1,467 cap. | Fixed in v0.13: [#747](https://github.com/Ludocius/creep/issues/747), [#763](https://github.com/Ludocius/creep/pull/763) |
| A3 | Low | `selfupdate/schedule.go:116` `staleSeen` is a mutable package-level test hook outside the §8 accepted deviation, which covers only the gateway's three | Fixed in v0.13: [#748](https://github.com/Ludocius/creep/issues/748), [#760](https://github.com/Ludocius/creep/pull/760) |
| A4 | Low | The release-tag grammar has four Go copies with different rules (`buildinfo`, `selfupdate` twice, `tools/releaseverify`) | Fixed in v0.13: [#749](https://github.com/Ludocius/creep/issues/749), [#760](https://github.com/Ludocius/creep/pull/760) |
| A5 | Low | ADR 0047 says the SLSA attestation is verified, but the code does not verify it. Exit 3's contract text (`exitcode` golden, §3, `website/docs/exit-codes.md`) does not cover `creep update`, and the §3 `gateway` row omits `CheckReleaseTarget`. | Fixed in v0.13: [#750](https://github.com/Ludocius/creep/issues/750), [#763](https://github.com/Ludocius/creep/pull/763) |

Reviewed with no finding: `selfupdate` opens nothing and starts nothing; every download, exec and target check comes in through `Deps`, which the CLI wires to the gateway. Its download caps (256 MiB archive, 256 MiB binary) are read only after the digest from a verified `checksums.txt` matches. The bench precision denominator and the additive results fields. `discover.WithBatch` carries the batch number in the call context so the CLI can count only sent batches (#728); this is request-scoped metadata, pinned by `TestBatchFateMatchesEgressLog`.

`MaxFileBytes` worst case (`redact-bench.yml` on `workflow_dispatch`, run [50207531479](https://github.com/Ludocius/creep/actions/runs/50207531479), head `926ab26`, AMD EPYC 7763, 4 vCPUs): short lines 49.2 s, long lines 64.5 s, short lines with a format char 48.7 s, long lines with a format char 64.5 s, the prefixed rules' literals 14.2 s. The ceiling is 10 min per call. v0.11 recorded 40 to 54 s, so the slowest shape rose by about a fifth on the same CPU model. That is within runner variance; re-measure at v0.13 before reading it as a trend.

`internal/redact` benchmarks: `go test -run '^$' -bench . -benchtime 1x ./internal/redact/`, Windows 11 amd64, Go 1.27.5, i7-10510U, other agent work on the same machine, so every figure is an upper bound:

| Benchmark | v0.12 | v0.10 (same laptop, also loaded) |
|---|---|---|
| `FileEveryKeyword` short, long, short + format char, long + format char | 54.2, 71.4, 54.3, 77.2 s | 219.7, 174.2, 404.3, 714.9 s (inputs before `MaxFileWork`, not comparable) |
| `FileEveryKeyword/prefixed_rules'_literals` | 15.2 s | 22 s (v0.11, #705) |
| `FileRepoCode` | 5.15 s (0.20 MB/s) | 6.38 s |
| `FileWholeFileRules` curl_user, curl_header, freemius_gaps | 1.85, 3.66, 2.20 s | 4.36, 6.38, 5.19 s |
| `PrivateKeysRepoCode` | 12.2 ms (86 MB/s) | 12.7 ms |
| `PrivateKeysWorstCase` (worst: adjacent) | 33.7 ms (31 MB/s) | 42.5 ms |
| `Redact/every_keyword`, with format char | 8.4, 18.3 s | 16.4, 21.8 s |
| `Redact`, the other 36 shapes | 86 to 783 ms (env_keys slowest) | 104 ms to 1.19 s |
| `RedactRepoCode` / `RedactRepoChunk` | 28.9 s / 26.2 s, median 260 ms per chunk | 27.8 s / 26.6 s, median 281 ms |
| `SweepGrowth` seen=1500, 12000, 48000 | 120, 113, 91 ms | 99, 124, 105 ms |
| `SweepOverflow` 0; 256; 256 crafted | 276, 283, 172 ms | 356, 391, 201 ms |
| `FileOverflowFull` runs false, true; short_runs; short_runs + format char | 1.66, 6.69, 8.04, 15.5 s (105 and 223 MB on the last two) | 1.76, 3.52, 3.90, 6.22 s |

`FileOverflowFull` read about twice v0.10's figures. An A/B run of `v0.10.1` against `926ab26`, back to back on the same laptop, found no regression: HEAD was the same or faster in both rounds (for example, short_runs with a format char took 23.4 s and 5.6 s at `v0.10.1`, and 7.2 s and 6.0 s at HEAD). The laptop's load explains the gap; the memory stays within the documented sweep bound.

Which findings of this version could become automated checks:

- A1: yes. Make the budget exemption exact for `internal/gateway`, and give `gateway/sigstore` a reviewed reach-through list (`crypto/x509`), with a broken-fixture test.
- A2: a doclint rule that every product package added since the last tag has a §6 row, whatever its size.
- A3: an allowlist of package-level `func` variables in product code (gateway's three, plus any accepted one), so a new hook is a visible change. This is the second package with such a hook.
- A4: a parity test over one table of tags, or one owner in `buildinfo`.
- A5: in part. `tools/sitedocs` could require `website/docs/exit-codes.md` to name each command that the exit-code golden names. Whether an ADR's claims match the code stays with the auditor.

### v0.11 (2026-12-16, `c28a95d`)

Version diff `v0.10.1..c28a95d`. Layers, contracts and invariants hold: two new layer-5 packages split from `cli` (`filerole`, `estimate`) with their layer rows, two new tools (`tools/filecaps`, `tools/repotree`), no new direct dependency, ADR 0044 and ADR 0045 for the release workflow. Release pentest (P1–P5) and architecture review (A1–A11): no Critical or High. Every fixable finding is fixed in one pull request, [#705](https://github.com/Ludocius/creep/pull/705); the release prep is [#706](https://github.com/Ludocius/creep/pull/706).

| ID | Severity | Finding | Resolution |
|---|---|---|---|
| P1 | Low | `package-repos` re-downloaded `checksums.txt` after `package-verify`, so a release-write token could swap it in between | Fixed in #705: `release-checksums.sh` fails closed unless the release is `immutable` and the download's sha256 equals GitHub's digest (`TestReleaseChecksumsFailsClosed`, threat model P3) |
| P2 | Info | The weight-1 assumption for prefixed rules was not timed | Fixed in #705: a `prefixed rules' literals` shape in `BenchmarkFileEveryKeyword` (22 s against 63–85 s for the slow-rule shapes, i7-10510U) |
| P3 | Info | A `redact_failed` from the work limit needs a person in pull request mode | Fixed in #705: `website/docs/ci.md`, `troubleshooting.md` |
| P4 | Info | New protections not in `PROTECTION_TESTS` | Fixed in #705 |
| P5 | Info | A passphrase of common words joined under a key naming text (`password_hint`, `secret_link`) is still sent; seed phrases, scheme credentials and random URL segments stay masked (`text_key.go`, `limits.go`). | Accepted residual, documented in `limits.go` |
| A1 | Medium | §6 counted newlines, so comments and blank lines moved the caps | Fixed in #705: doclint counts code lines (`codeLines`); large-package threshold 1,000 code lines; redact cap 3,600 (3,516 used) |
| A2 | Low | §6 header and numbers not re-based for v0.11 | Fixed in #705 (§6 code-line caps checked by doclint `matrixCheck`); `tools/filecaps` row added |
| A3 | Low | §3 redact row lacked the `MaxFileWork` refusal | Fixed in #705 |
| A4 | Low | No §9 row for the per-file work bound | Fixed in #705: "Redaction work per file is bounded" |
| A5 | Low | AGENTS.md Current state still said the MaxFileBytes worst case takes ~5 min (plan for 10, #661) and did not record #698, #700, #703. | Fixed in the release prep (#706) |
| A6 | Low | estimate's canned reply was a bare answer the `claude-code` and `gemini` envelope parsers read as malformed | Fixed in #705: `models.CannedReply` per contract, mode and envelope |
| A7 | Low | estimate repeated the budget key strings | Fixed in #705: `config.KeyMaxTokens`, `KeyMaxCalls`, `KeyMaxSeconds` |
| A8 | Low | File-size caps lived inside `tools/budget` | Fixed in #705: `tools/filecaps` (run by `make budget`), shared skip rules in `tools/repotree`; budget cap 1,467 code lines |
| A9 | Info | The work bound's margin was not checked on dense configs | Fixed in #705: dense YAML and properties at `MaxFileBytes` stay under half of `MaxFileWork` (`TestFileWorkBounds`) |
| A10 | Info | About 97 agent worktrees (13 locked) remain under `.claude/worktrees/`, against the AGENTS.md rule that throwaway worktrees go outside the repo and are removed. | Pending the maintainer's decision (destructive) |
| A11 | Info | Workflows were outside the 400-line cap | Fixed in #705 (release.yml 354, ci.yml 360 lines) |

`MaxFileWork` supersedes the v0.10 "plan for 10 minutes per file": a file over the counted budget is refused before any detector runs, and the costliest admitted shapes take about 40–54 s per `File` call on a runner (`redact-bench.yml`, now monthly through `weekly.yml` with a 10-minute ceiling per call).

### v0.10 (2026-12-14, `ad2d7ea`)

Version diff `v0.9.0..ad2d7ea`: 100 commits, 574 files, +45,862/-1,814. Layers, contracts and invariants hold: no layer row changed, no new product package, no new direct dependency, every contract change additive with its PR note or ADR (0042, 0043 and the ADR 0009, 0011, 0014, 0017 amendments). No Critical or High. Findings for the maintainer to decide (no issues opened yet):

| ID | Severity | Finding |
|---|---|---|
| A1 | Medium (scalability) | The `MaxFileBytes` worst case is minutes per file (table below; 4.8 min on a quiet runner): a hostile repository needs only a few dozen such files to spend the default 2 h deadline and force exit 4. It fails closed and is a documented residual (threat model R12), but it is the scan's scaling limit, and this version added detector passes (escaped literals, seed phrases, mixed and host-path words). Follow-up: [#673](https://github.com/Ludocius/creep/issues/673). |
| A2 | Medium | §6 says `redact` is frozen ("Simplify. Features stay frozen"), yet 16 commits grew it from 3,825 to 5,747 source lines (+50%) and 5,380 to 8,209 test lines, with seven new files. Several fixes undo each other's side effects (mask more: #604, #633; keep text readable: #591, #631). The decision column no longer describes the package. Follow-up: [#674](https://github.com/Ludocius/creep/issues/674). |
| A3 | Medium | `discover` doubled (2,301 to 4,576 source lines), mostly language-specific Go: the Perl line scanner (`perl*.go`, about 1,130 lines, plus a weekly perl 5.38 differential) and the Actions expression lexer (`tripwire_expr*.go`, about 570). Each step has an ADR 0017 amendment, but §5 still says "no language needs Go code" and this page said "Step 2 has no per-language code". The Perl scanner runs on every file, since perl may load any file, only so the declaration rule (#481) can drop import lines; its slowest 1 MiB input takes 0.7 to 0.8 s on an i7-10510U. Its precision payoff has not been measured against that cost. Follow-up: [#675](https://github.com/Ludocius/creep/issues/675). |
| A4 | Low | `cli` grew 9,149 to 11,062 source lines; the `estimate` stage is now six files and 1,089 lines, and `filerole.go` (218 lines of path tables) is non-wiring logic. The §6 Watch rule says such logic moves into its own package. Follow-up: [#676](https://github.com/Ludocius/creep/issues/676). |
| A5 | Low | `tools/budget` is at 1,954 source lines against the 1,861 restart in §6; it crossed during v0.9 (1,951 at `v0.9.0`) unseen. Second time since v0.3 (1,830 over 1,803). Follow-up: [#677](https://github.com/Ludocius/creep/issues/677). |
| A6 | Low | The §6 matrix is still the v0.8 measurement (2026-12-03), with no v0.9 record here; `discover` and `models` (1,547 to 2,075) have no row although they grew most. Follow-up: [#678](https://github.com/Ludocius/creep/issues/678). |
| A7 | Low | The device and UNC path rules exist twice, in `gateway/finalpath.go` and `repofile/netpath.go` (#527), kept identical by `tools/budget:TestNetPathRulesMatch`; the same shape as the build-mirror deviation (v0.3 A8), but not listed as an accepted deviation in §8. Follow-up: [#679](https://github.com/Ludocius/creep/issues/679). |
| A8 | Low | CI shell grew from 1,476 to 2,175 lines (`.github/scripts`, `action`); `presets-live.sh` is 402 lines. The 400-line cap and the complexity ratchet cover Go only. Follow-up: [#680](https://github.com/Ludocius/creep/issues/680). |
| A9 | Info | `tools/commandusage` reads the Gemini CLI 0.70.0 session layout, which is not a contract; it feeds the bytes-per-token floor data and runs only by hand, so a layout change goes unnoticed until the next sample. Follow-up: [#681](https://github.com/Ludocius/creep/issues/681). |
| A10 | Info | Test time: `redact` and `calibrate` needed their own shard parts and the 60% per-process limit (#629, #646). Watch before adding CPU-heavy tests. Follow-up: [#682](https://github.com/Ludocius/creep/issues/682). |

`internal/redact` benchmarks at `ad2d7ea`: `go test -run '^$' -bench . -benchmem ./internal/redact/`, one run (default benchtime, so one iteration for the slow ones), Windows 11 amd64, Go 1.27.5, on the maintainer's laptop (Intel Core i7-10510U, 4 cores, 8 threads). Another `go test ./internal/redact/` ran on the same machine during part of the run, so read every figure as an upper bound, not a trend point; the quiet-runner worst case is the #647 record below.

| Benchmark | Time per op | Throughput | Memory per op | v0.2 (same laptop, also loaded) |
|---|---|---|---|---|
| `FileEveryKeyword/short_lines` | 219.7 s (3.7 min) | | 76 MB | 133 s |
| `FileEveryKeyword/long_lines` | 174.2 s (2.9 min) | | 71 MB | 308 s |
| `FileEveryKeyword/short_lines,_format_char` | 404.3 s (6.7 min) | | 162 MB | 626 s |
| `FileEveryKeyword/long_lines,_format_char` | 714.9 s (11.9 min) | | 164 MB | not measured |
| `FileRepoCode` | 6.38 s | 0.16 MB/s | 53 MB | 4.7 s (0.22 MB/s) |
| `FileWholeFileRules` curl_user, curl_header, freemius_gaps | 4.36 s, 6.38 s, 5.19 s | 0.24, 0.16, 0.20 MB/s | 18, 18, 238 MB | 1.6 s, 5.7 s, 2.4 s |
| `PrivateKeysRepoCode` | 12.7 ms | 82 MB/s | 6.8 MB | 17.7 ms (59 MB/s) |
| `PrivateKeysWorstCase` escape_every_other_line, literal_arrays, separators, adjacent, near_miss | 13.2, 10.8, 30.4, 42.5, 9.1 ms | 80, 97, 34, 25, 115 MB/s | 5.3, 3.2, 44, 56, 0.02 MB | adjacent 49.9 ms (21 MB/s) |
| `Redact/every_keyword`, with format char | 16.4 s, 21.8 s | | 2.7, 5.9 MB | 8.0 s, 16.2 s |
| `Redact` env_keys, hex_kw, raw_literals | 1.19 s, 913 ms, 835 ms | 0.06, 0.07, 0.08 MB/s | 3.2, 5.6, 9.6 MB | |
| `Redact`, the other 33 shapes | 104 to 416 ms | 0.16 to 0.63 MB/s | 1.3 to 7.5 MB | |
| `RedactRepoCode` | 27.8 s | | 284 MB | 10.0 s (a smaller repository: the input is every `.go` file of the repository, so not comparable) |
| `RedactRepoChunk` | 26.6 s, median 281 ms per chunk | | 285 MB | 5.3 s, median 108 ms per chunk |
| `SweepGrowth` seen=1500, 12000, 48000 | 99, 124, 105 ms | 0.56, 0.45, 0.53 MB/s | 2.7, 2.3, 2.2 MB | 54, 58, 105 ms |
| `SweepOverflow` overflow=0; 256; 256 crafted | 356, 391, 201 ms | 0.18, 0.17, 0.33 MB/s | 3.6, 3.3, 7.0 MB | crafted 287 ms |
| `FileOverflowFull/runs` overflow_full=false, true | 1.76 s, 3.52 s | 0.60, 0.30 MB/s | 14, 24 MB | |
| `FileOverflowFull/short_runs` overflow_full=true | 3.90 s | 0.27 MB/s | 107 MB | |
| `FileOverflowFull/short_runs,_format_char` overflow_full=true | 6.22 s | 0.17 MB/s | 216 MB | 7.7 s |

Reading: the overflow sweep stays within its documented memory (about 100 MiB, about doubled by a format character: 107 and 216 MB), but `FileEveryKeyword/long_lines,_format_char` took 11.9 min on this loaded laptop, past the "plan for 10 minutes" figure, which holds only for an idle CPU (4.8 min on the quiet runner, #647). The median per redaction chunk of the repository's own code rose from 108 to 281 ms since v0.2; the chunks' content changed and both runs were loaded, so re-measure it idle before reading it as a regression (finding A1).

Which findings of this version could become automated checks:

- A5: a `tools/budget` source-line cap as a test inside `tools/budget` (test files do not count toward the cap), reusing `checkCap`; first proposed in the v0.3 review and now missed twice.
- A2 and A5, generalized: a size ratchet for every §6 row whose decision is Simplify or Trim (a recorded ceiling of source lines; raising it is a visible change in the PR).
- A6: a doclint check that every product package over 1,500 source lines has a §6 row; the numbers and the decision stay manual (v0.4 A7).
- A8: extend `lineProblems` to `.github/scripts/*.sh` and `action/*.sh` (split `presets-live.sh` first).
- A1: run `redact-bench.yml` on a monthly schedule with a ceiling per shape on the runner, its failure reported through the weekly report job, so the trend no longer depends on a laptop at the review.
- Not objective, so they stay with the auditor: A3 (whether per-language code pays for itself), A4 (what is wiring), A7 (whether a duplicate is accepted; each pair already has its parity test), A9, A10.

### v0.10: redact worst case (MaxFileBytes), v0.10, #647

`BenchmarkFileEveryKeyword`, `-benchtime=1x`, on a GitHub-hosted `ubuntu-latest` runner (AMD EPYC 7763, 4 vCPUs, quiet: `redact-bench.yml`, run 49396818367, head fa56748). The input is a 1 MiB file that wakes every rule, opens every detector gate and runs the encoded-separator pass in every chunk (`TestWorstCaseOpensEveryGate`, `TestWorstCaseEncodedPassInEveryChunk`).

| Shape | Time |
|---|---|
| short lines | 1.8 min (106.9 s) |
| long lines | 2.4 min (144.8 s) |
| short lines, format char | 3.6 min (213.3 s) |
| long lines, format char | 4.8 min (289.4 s) |

A second run on an AMD EPYC 9V74 runner (run 49410428917, head 272bcb6) took 1.4, 2.0, 2.9 and 4.0 min for the same shapes.

~~Plan for 10 minutes per file on a comparable idle CPU.~~ Superseded in v0.11 by `MaxFileWork` (#702): such a file is now refused before any detector runs (`redact_failed`, exit 4). Earlier runs on a loaded i7-10510U (#609, before the encoded pass ran in every chunk) took 3.1 to 17.7 min. Those are upper bounds from a busy laptop, not a trend point. Re-measure at each per-version review with `gh workflow run redact-bench.yml`.

### v0.8 (2026-12-03, `ff71396`)

Version diff `v0.7.0..ff71396` (#415, #416, #417, #420, #421): 64 files, +2006/-167. Layers, contracts and invariants hold; no Critical, High or Medium. Low: the §6 matrix is stale after #421 (`gateway`, `cli`, presets follow-ups); the presets' `tools_off` flags are restated in `models/canary_fix.go` and `cli/doctorexit.go` with only a one-way test; the §9 command-model row does not name the Windows shim refusal or its windows-latest-only test. Info: `TestPackageReposTokenOnlyInPushStep` grew to 70 lines and `cli/scanout.go` sits at 370 of 400; the ADR 0009, 0014, 0015, 0017 and 0040 amendments must be Accepted on `main` before the tag. All are planned for one release-review PR.

### v0.6 (2026-11-29, released as `v0.6.0`)

Version diff `v0.5.1..main`. No Critical or High. Fixed in [#386](https://github.com/Ludocius/creep/pull/386): the vendor proof moved to `internal/vendortree` (Medium), ignore-pattern caps with a fail-safe re-walk (Medium), `gatewaytest` test-only imports marked (Info); pentest: vendor totals in every format (Low), `live-record.yml` never runs for a fork (Low), threat model X17 on migrate-planted data (Info). Fixed in [#389](https://github.com/Ludocius/creep/pull/389): an ignore file creep cannot read whole, a link or a swap proves nothing (Medium, Low). Not fixed: shared `flaskpg` wheels (Low, twins need their own build context). Follow-ups in v0.7: #385 (M and L live fixtures), #387 (canary entry and sink lines apart), #388 (slash-free wildcard cost).

### v0.5 (2026-11-25, `9863f4e`)

Version diff `v0.4.0..9863f4e`: 10 files, +293/-8. Layers hold, no Go product change, no Critical or High. Every finding is fixed in [#349](https://github.com/Ludocius/creep/pull/349). Medium: A1 (the push script's fail-closed cases lived in a non-required job; now `tools/releasescripts` in `protections`), A2 (the token test was not a listed protection and had no broken fixtures). Low: duplicated pin check, hard-coded pin counts, a spoofable committer signal, stale threat-model status. Pentest: the token shared a runner with the build tools (R1, now its own job), no downgrade guard (R2), pins not bound to URL and version (R4), the rendered cask unchecked (R5). Automation added: the script tests and a table of broken workflows for the token check.

### v0.4 (2026-11-24, `ac8f140`)

Version diff `v0.3.0..ac8f140`: 56 files, +2039/-213. Layers hold, no file over 400 lines, no Critical or High; the release pentest found 4 Low and 2 Info. Every finding is fixed in [#342](https://github.com/Ludocius/creep/pull/342). Medium: A1 (a refused resume relied on sequential sends; `respond` now refuses out-of-order steps), A2 (ADR 0032 fields missing from §4 and the fixtures), A3 (no fitness lines for ADR 0031 and 0032; now checked by `TestADRsNameFitnessFunction`). Low: files read twice for the digest, `session` size, hand-kept §6 numbers, the ADR index, AGENTS.md drift. Pentest: the files digest is bounded and cancellable (P1), `model.env` values are in the keyed header (P2), `gemini` is verified only with `GEMINI_CLI_HOME` (P3), scanner and PoC time count on resume (P4). Automation added: the ADR fitness-line check, an out-of-order step refusal test, v1 fixtures with every optional field. New benchmark: `BenchmarkFilesDigest` (about 190 MB/s on the review machine).

### v0.3 (2026-11-24, `7d5843c`)

Version diff `v0.2.0..7d5843c`: 175 files, +9368/-167. Layers hold, no file over 400 lines, no Critical or High. Findings go to the release fix PR (no issues, by maintainer decision): Medium docs gaps (no §9 row and no ADR 0029 fitness line for the build mirror; `creep.lock` and the bench results JSON missing from §4; §6 matrix still at v0.2), and Lows: `tools/budget` past its 1803-line cap (1830), recipe store logic in `cli`, `benchgate` re-deriving the bench rates, the sandbox mirror set by a setter after `Open`. Automation candidates: a `make budget` check of the `tools/budget` size cap, and a test that every accepted ADR has a `Fitness function:` line.

### v0.2 (2026-11-22, `5d7d2cb`)

Review PR: [#306](https://github.com/Ludocius/creep/pull/306) (findings table there; no issues by maintainer decision). `internal/redact` benchmarks, one run (`-count 1 -benchmem`), Windows amd64, i7-10510U, measured while `make check` and other jobs ran on the same machine, so read them as an upper bound:

| Benchmark | Time per op | Note |
|---|---|---|
| `FileEveryKeyword/short_lines` | 133 s | documented 2.3 min (`file.go`) |
| `FileEveryKeyword/long_lines` | 308 s | documented 4 to 5 min |
| `FileEveryKeyword/short_lines,_format_char` | 626 s | documented 4.7 min, "plan for 10": over the plan under load; re-measure on an idle machine before the tag |
| `FileRepoCode` | 4.7 s (0.22 MB/s) | documented about 2 s per MiB |
| `FileWholeFileRules` (curl_user, curl_header, freemius_gaps) | 1.6 s, 5.7 s, 2.4 s | |
| `RedactRepoCode` / `RedactRepoChunk` | 10.0 s / 5.3 s (median 108 ms per chunk) | |
| `PrivateKeysRepoCode` | 17.7 ms (59 MB/s) | |
| `PrivateKeysWorstCase` (worst: adjacent) | 49.9 ms (21 MB/s) | |
| `Redact/every_keyword`, with format char | 8.0 s, 16.2 s | |
| `SweepGrowth` seen=1500 / 12000 / 48000 | 54 / 58 / 105 ms | |
| `SweepOverflow` overflow=256 crafted | 287 ms | #106 |
| `FileOverflowFull/short_runs,_format_char` | 7.7 s | #106 |

Which findings could become automated checks: unused layer allowances could be a `make budget` warning, but `tools/budget` is size-capped, so it stays a review item; docs drift and function length stay with the auditor (the gocognit ratchet covers complexity).

## Engineering principles

[docs/architecture.md §8](https://github.com/Ludocius/creep/blob/main/docs/architecture.md#8-engineering-principles): defaults the developer follows and the auditor checks on every PR (patterns only for real duplication, deep modules, tests on edge cases and failure paths, bounded work, Go-style SOLID, plain functions first).

## Fitness functions

[docs/architecture.md §9](https://github.com/Ludocius/creep/blob/main/docs/architecture.md#9-fitness-functions): automated checks that guard architectural properties. Among them: network only through `gateway`, `os/exec` only in `gateway`, `scanrun` and `sandbox`, every container hardened and cleaned, the layer table, no dependency without an ADR, the 400-line file cap, redaction leak and linearity tests, and no text in planner input, and the tripwire's recall on the testdata apps (`TestTripwireRecall`); since v0.4 also the init template changing no effective value, a resume refusing changed settings, files, tier or recordings with nothing sent, a reopened `egress.log` charging the budget, and every accepted ADR naming its fitness function; since v0.3 also the link-time third-party reach proof (`linkcheck`), MCP tools writing only under `.creep/`, installed recipes used only as pinned, the bench corpus disjoint from calibration, published bench numbers replaying, and the nightly bench regression gate. since v0.10 also command usage checked against the CLI's envelope in the weekly live preset check, a file role that only orders, the site documenting every command and flag, every test in a required job, release archives shipping their licenses, and the Perl line scanner agreeing with perl 5.38; since v0.11 also redaction work per file bounded (`MaxFileWork`, monthly bench ceiling), §6 caps in code lines, the 400-line cap on CI scripts and workflows (`tools/filecaps`), and the README release note before a final tag; since v0.12 also `creep update` installing only a verified newer release (offline Sigstore check against the pinned root, fixed release hosts, no downgrade), and bench precision in the nightly regression gate; since v0.13 also the network rules on every package under `internal/gateway`, with a reviewed list of exceptions. The fixed protections each have a test with a broken fixture, run by the required CI job `protections` (`make protections`, #17).

## Evolutionary architecture

[docs/architecture.md §10](https://github.com/Ludocius/creep/blob/main/docs/architecture.md#10-evolutionary-architecture): which ideas from *Building Evolutionary Architectures* creep adopts for a single-binary CLI (fitness functions, incremental change, anticorruption layer, data over code) and which it skips on purpose.
