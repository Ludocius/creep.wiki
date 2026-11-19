# creep wiki

`creep` is a model-agnostic CLI, written in Go as a single binary (Apache-2.0), that finds vulnerabilities in your own local source code with whatever model you have, small or large, local or cloud. It calibrates your model per vulnerability class, reports what it did **not** check (exit 4 for an incomplete run), redacts secrets before any model call and logs every call in `egress.log`. See the [README](https://github.com/sneakercreepers/creep#readme).

[docs/architecture.md](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md) is the source of truth. This wiki summarizes and links to it.

## Status (2026-11-19)

**v0.1 complete.** Every [v0.1](https://github.com/sneakercreepers/creep/milestone/1) issue is closed (0 open). The release pentest found 1 High, 3 Medium, 2 Low and 2 Info; all were fixed in [#231](https://github.com/sneakercreepers/creep/pull/231), and [#232](https://github.com/sneakercreepers/creep/pull/232) closed the version. The release workflow published [`v0.1.0-rc.1`](https://github.com/sneakercreepers/creep/releases/tag/v0.1.0-rc.1) as a **pre-release**: binaries for linux, darwin and windows (amd64, arm64), `checksums.txt` signed with cosign keyless, an SBOM per archive, build provenance and notes from labels. How to check it: [Install and verify](Install-and-verify).

v0.2 is in progress: #234–#264 are merged ([v0.2 Progress](v0.2-Progress)), including the sandbox run network, synthetic database and network canary (#22) and the `.creep/lock` state lock (#160); no v0.2 blocker is open (#63 fixed in #239). [`v0.1.0`](https://github.com/sneakercreepers/creep/releases/tag/v0.1.0) is released (Latest, 2026-11-17). **creep becomes language-agnostic** (maintainer decision, 2026-11-19, [#265](https://github.com/sneakercreepers/creep/issues/265)): a scan-time inventory, a lexical tripwire and model discovery, combined by union, are planned to replace the per-language static code in steps A–F; nothing of it is built yet. Next in v0.2: false-coverage fixes (#213, #214), real-model fixtures (#204), a run-level scan deadline (#260) and the rest of the sandbox (#23–#25). In flight: [#266](https://github.com/sneakercreepers/creep/pull/266) (ADR 0017, awaiting the auditor), step A (language-neutral parts of the closed PR #255, closes #213) and step B (`internal/discover`). Waiting on the maintainer: #254. Live tracking: [Roadmap project](https://github.com/orgs/sneakercreepers/projects/1). Details: [v0.1 Progress](v0.1-Progress).

## Roadmap

| Version | Themes |
|---|---|
| **v0.1** (released: `v0.1.0`) | `scan`, `why`, `estimate`, `--stats`, `doctor`; Python (Flask, FastAPI) and JS/TS (Express); calibration, planner, reader; HTTP and command contracts with tool canary and presets; redaction, gateway, `egress.log`; gitleaks and osv-scanner offline; SARIF, JSON, Markdown; protection tests; signed release workflow |
| v0.2 (in progress) | Optional sandbox with PoC against HEAD (#23–#25); GitHub Action, `--diff`, baseline, nightly gate (#26–#29); language-agnostic migration (#265, planned; replaces language kits #217, closed as not planned); false-coverage fixes (#213, #214); review follow-ups (#260, …). Done: sandbox runtime detection and hardened profile, `creep clean` (#21), internal run network, synthetic database and network canary (#22), state lock and planted-state handling (#160), NoSQL sinks (#212), no-route runs incomplete (#207, #248), Express aliases (#210), project-file config gaps (#62, #63, #249, #250), gateway and redaction bounds (#110, #102), format-character redaction and strict rules reader (#70), gemini and codex preset hardening, no antigravity preset (#229, #258) |
| v0.3 (7 open) | Read-only MCP server, YAML recipes, public `creep-bench` |
| v1.0 and later | HTML report; differential verification (v2); suggested fixes with an oracle (v3) |

## Pages

1. [Architecture](Architecture): context, pipeline, components and layers diagrams; principles, fitness functions, evolutionary architecture
2. [v0.1 Progress](v0.1-Progress): what is done, grouped by component; release steps
3. [v0.2 Progress](v0.2-Progress): merged v0.2 work, the 2026-11-17 triage and what is in flight
4. [Decisions](Decisions): Architecture Decision Records
5. [Development Workflow](Development-Workflow): agent loop, branch/commit/PR conventions, `make check`
6. [Install and verify](Install-and-verify): download a release and check its signature, checksums and provenance
