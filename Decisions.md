# Decisions

Architecture Decision Records live in [docs/adr/](https://github.com/sneakercreepers/creep/tree/main/docs/adr). An ADR is needed when a change adds a dependency or alters a public contract, and to change the agent loop. All fifteen ADRs (0001–0015) were **Accepted** as of v0.1 (2026-11-16); ADR 0016 was accepted on 2026-11-19. Index in [docs/architecture.md](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md#adr-index).

| ADR | Status | Decision |
|---|---|---|
| [0001](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0001-yaml-parser.md) | Accepted | `go.yaml.in/yaml/v3` for strict, line-numbered config decoding |
| [0002](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0002-agent-loop-scope.md) | Accepted | Developer, tester and auditor share context; the pentester stays independent (amended by 0004, 0005) |
| [0003](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0003-architecture-layers.md) | Accepted | `docs/architecture.md` is the source of truth with a machine-checked layer table; module path `github.com/sneakercreepers/creep` |
| [0004](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0004-pentester-per-release.md) | Accepted | Pentester once per version over the whole diff, and on every external PR |
| [0005](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0005-auditor-architecture-review.md) | Accepted | Auditor checks every PR against `architecture.md`; per-version architecture review and wiki diagrams |
| [0006](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0006-three-features-in-flight.md) | Accepted | Up to three features in flight, in different packages, each with its own loop |
| [0007](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0007-exit-code-incomplete.md) | Accepted | Exit code 4: report written, not everything evaluated; never clean |
| [0008](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0008-wazero-tree-sitter.md) | Accepted | tree-sitter grammars as pinned WebAssembly in wazero, with memory, node and time caps |
| [0009](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0009-scan-and-why-contract.md) | Accepted | `creep scan` and `creep why`: `.creep/report.*`, incompleteness rules, gate severities per class (amended by #207: a run with no route is incomplete, `no_routes`; #248: no-route wording, no planner or reader call) |
| [0010](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0010-optional-scanners-detect-only.md) | Accepted | Optional scanners detected on `PATH` and listed with their classes; a match in the repository is refused |
| [0011](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0011-estimate-and-stats.md) | Accepted | `creep estimate` with no transport, `--stats`, prices from flags only |
| [0012](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0012-language-kits.md) | Accepted | Language kits as data (queries, sink tables, fixtures) in a Go matcher; implementation in v0.2 (#217) |
| [0013](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0013-scanner-runner.md) | Accepted | gitleaks and osv-scanner run offline from `internal/scanrun`: fixed arguments, no shell, empty environment; a failure makes the run incomplete (amended by #62: the project file cannot set `scanners.enabled`; header records it, #253) |
| [0014](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0014-command-model-through-gateway.md) | Accepted | A model CLI runs only through the gateway (`EgressLog.Exec`): no shell, never from the repository, empty working directory; tool canary (amended by #229: each call runs in a private `<user cache>/creep/model/run-*` directory with ancestor checks and stop files) |
| [0015](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0015-model-presets.md) | Accepted | Presets embedded in the binary; each declares `verified` and `host_reads`; unverified or host-reading presets warn (amended by #229, #258: gemini `--skip-trust`, MCP blocked, API key only; codex ignores user config, shell and image tools off; no antigravity preset; verified presets pinned) |
| [0016](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0016-sandbox-runtime.md) | Accepted | `internal/sandbox` drives the docker or podman CLI through `os/exec` (exact exception, no `net`, no runtime socket from creep) with one hardened `run` builder; local endpoints only; per-run labels and `creep clean` |

New ADRs start from [the template](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0000-template.md). Allowed dependencies: [dependencies.txt](https://github.com/sneakercreepers/creep/blob/main/docs/adr/dependencies.txt).
