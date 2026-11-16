# creep wiki

`creep` is a model-agnostic CLI, written in Go as a single binary (Apache-2.0), that finds vulnerabilities in your own local source code with whatever model you have, small or large, local or cloud. It calibrates your model per vulnerability class, reports what it did **not** check (exit 4 for an incomplete run), redacts secrets before any model call and logs every call in `egress.log`. See the [README](https://github.com/sneakercreepers/creep#readme).

[docs/architecture.md](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md) is the source of truth. This wiki summarizes and links to it.

## Status (2026-11-16)

Pre-alpha, nothing released yet. All [v0.1](https://github.com/sneakercreepers/creep/milestone/1) features are merged: 65 issues closed. The release pentest found 1 High, 3 Medium, 2 Low and 2 Info; one PR fixes them all. Then `v0.1.0-rc.1` is tagged. Live tracking: [Roadmap project](https://github.com/orgs/sneakercreepers/projects/1). Details: [v0.1 Progress](v0.1-Progress).

## Roadmap

| Version | Themes |
|---|---|
| **v0.1** (done, rc next) | `scan`, `why`, `estimate`, `--stats`, `doctor`; Python (Flask, FastAPI) and JS/TS (Express); calibration, planner, reader; HTTP and command contracts with tool canary and presets; redaction, gateway, `egress.log`; gitleaks and osv-scanner offline; SARIF, JSON, Markdown; protection tests; signed release workflow |
| v0.2 (88 open) | Optional sandbox with PoC against HEAD (#21–#25); GitHub Action, `--diff`, baseline, nightly gate (#26–#29); language kits as data (#217); NoSQL sinks (#212); false-coverage fixes (#207, #210, #213, #214); security and review follow-ups (#62, #63, #70, #102, #229, …) |
| v0.3 (7 open) | Read-only MCP server, YAML recipes, public `creep-bench` |
| v1.0 and later | HTML report; differential verification (v2); suggested fixes with an oracle (v3) |

## Pages

1. [Architecture](Architecture): context, pipeline, components and layers diagrams; principles, fitness functions, evolutionary architecture
2. [v0.1 Progress](v0.1-Progress): what is done, grouped by component; release steps
3. [Decisions](Decisions): Architecture Decision Records
4. [Development Workflow](Development-Workflow): agent loop, branch/commit/PR conventions, `make check`
