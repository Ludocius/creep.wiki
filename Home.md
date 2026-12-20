# creep wiki

`creep` is a model-agnostic CLI, written in Go as a single binary (Apache-2.0), that finds vulnerabilities in your own local source code with whatever model you have, small or large, local or cloud. It calibrates your model per vulnerability class, reports what it did **not** check (exit 4 for an incomplete run), redacts secrets before any model call and logs every call in `egress.log`. See the [README](https://github.com/Ludocius/creep#readme) for install and a quick start; the details live here, under [Reference](#reference-moved-from-the-readme).

[docs/architecture.md](https://github.com/Ludocius/creep/blob/main/docs/architecture.md) is the source of truth. This wiki summarizes and links to it.

## Status (2026-12-20)

**[`v0.11.0`](https://github.com/Ludocius/creep/releases/tag/v0.11.0) released (2026-12-16):** redaction work budget per file (#702), one release approval per run (#690), README release note checked before a final tag (#694), `estimate` and `filerole` packages (#700). Details: [v0.11 Progress](v0.11-Progress).

**[`v0.12.0`](https://github.com/Ludocius/creep/releases/tag/v0.12.0) released (2026-12-18):** `creep update` and an opt-in update check, verified offline (#730), 30-case bench corpus with precision (#732, #740), `log.level` and egress counts fixed (#714–#716, #728). Details: [v0.12 Progress](v0.12-Progress).

Earlier: [`v0.10.1`](https://github.com/Ludocius/creep/releases/tag/v0.10.1) (2026-12-15, [v0.10 Progress](v0.10-Progress); `v0.10.0` tagged, never published), [`v0.9.0`](https://github.com/Ludocius/creep/releases/tag/v0.9.0) (2026-12-05, [v0.9 Progress](v0.9-Progress)), [`v0.8.2`](https://github.com/Ludocius/creep/releases/tag/v0.8.2) (2026-12-04, [v0.8 Progress](v0.8-Progress); `v0.8.0` and `v0.8.1` tagged, never published), [`v0.7.0`](https://github.com/Ludocius/creep/releases/tag/v0.7.0) (2026-12-03, move to `Ludocius/creep`, [v0.7 Progress](v0.7-Progress)), [`v0.6.0`](https://github.com/Ludocius/creep/releases/tag/v0.6.0) (2026-11-29), [`v0.5.1`](https://github.com/Ludocius/creep/releases/tag/v0.5.1) (2026-11-26), [`v0.4.0`](https://github.com/Ludocius/creep/releases/tag/v0.4.0), [`v0.3.0`](https://github.com/Ludocius/creep/releases/tag/v0.3.0) (2026-11-24), [`v0.2.0`](https://github.com/Ludocius/creep/releases/tag/v0.2.0) (2026-11-22), [`v0.1.0`](https://github.com/Ludocius/creep/releases/tag/v0.1.0) (2026-11-17). Per-version scope: [Roadmap](Roadmap).

**`v0.13.0` is being released (2026-12-20):** a Windows model CLI ended with its process tree (#756), `creep bench --injection` (#764), v0.12 architecture follow-ups (#746–#750). Details: [v0.13 Progress](v0.13-Progress).

## Roadmap

The README's version table with every issue and ADR: [Roadmap](Roadmap). Live tracking: [Roadmap project](https://github.com/users/Ludocius/projects/5).

| Version | Themes |
|---|---|
| **v0.1** (released: `v0.1.0`) | `scan`, `why`, `estimate`, `--stats`, `doctor`; Python (Flask, FastAPI) and JS/TS (Express) via static analysis, replaced in v0.2; calibration, planner, reader; HTTP and command contracts with tool canary and presets; redaction, gateway, `egress.log`; gitleaks and osv-scanner offline; SARIF, JSON, Markdown; protection tests; signed release workflow |
| **v0.2** (released: `v0.2.0`) | Language-agnostic analysis (#265); sandbox runtime, run network, synthetic database and canary, offline build, PoC verification and `creep reproduce` (#21–#25), minimum engine versions (#311); `--changed` (#26), baseline and accepted risks (#27), gate per mode and nightly scan (#28), GitHub Action (#29), guides (#31), `--stability N` (#37); coverage gaps (#213, #214), scan deadline (#260), redaction, gateway and config hardening; preset policy (#229, #258, #272); signed commits (#49) |
| **v0.3** (released: `v0.3.0`) | Read-only MCP server (#32), recipes and pinned installs with `creep.lock` (#33, #34), public `creep bench` and nightly bench CI with a release gate (#35, #36), registry mirror for the app build (#277), recipe, MCP and model results guides (#38); release review fixed (#330) |
| **v0.4** (released: `v0.4.0`) | `creep init` (#334), `creep resume` continuation (#335), codex checked with a ChatGPT login and `gemini` verified with an AI Studio key (#333, #338); release review fixed (#342) |
| **v0.5** (released: `v0.5.1`) | Homebrew tap and Scoop bucket published by the release workflow (#344, #346, [ADR 0033](https://github.com/Ludocius/creep/blob/main/docs/adr/0033-package-managers.md)), `go install` first (#345); release review fixed (#349); first tap and bucket publish fixed (#352) |
| **v0.13** (in release: `v0.13.0`) | Windows model CLI ended with its whole tree (#756), `creep bench --injection` (#764), network rules on the `gateway` subpackages (#746), v0.12 architecture follow-ups (#747–#750) |
| **v0.12** (released: `v0.12.0`) | `creep update` and staleness notice (#730), 30-case bench with gated precision (#732, #740, #751), log level and egress counts fixed (#714–#716, #728), severity rubric (#727); release pentest fixed (#752) |
| **v0.11** (released: `v0.11.0`) | One release approval per run (#685), docs updated before the final tag (#686), architecture follow-ups (#673–#684) |
| **v0.10** (released: `v0.10.1`) | `creep why`, scan progress, CLI-reported token charging, redaction and discovery hardening, licence notices; release pentest fixed (#672) |
| **v0.9** (released: `v0.9.0`) | Package PR passes prcheck on its own (#453), weekly live preset check (#454); release pentest fixed (#456) |
| **v0.8** (released: `v0.8.2`) | HTML report (#415), GitHub App package token (#416, #438), `codex` re-check (#417), Scorecard advisories (#427), review agents and doc checks (#432, #439–#444) |
| **v0.7** (released: `v0.7.0`) | Move to `Ludocius/creep` (#403, ADR 0040), live tier-M/L fixtures (#385), canary spacing (#387), bounded wildcard cost (#388); release review fixed (#406) |
| **v0.6** (released: `v0.6.0`) | Unfit-model floor (#363), language-neutral calibration (#358), `creep doctor` model probes (#362), classes not looked for (#365, #371), any text file read and a proven vendor (#366, #380), `flaskpg` verified end to end (#364, #374), Ollama end-to-end job, live fixtures and a pinned 7B bench baseline (#367, #356, #355), package installs checked (#357); release review fixed (#386, #389) |

## Reference (moved from the README)

The README keeps what creep does, install, a quick start and links; since 2026-12-02 everything else is here.

- [Commands and flags](Commands-and-flags): every command and flag; incremental scans with `--changed`
- [Output and exit codes](Output-and-exit-codes): report files, exit codes 0 to 4, baselines and accepted risks
- [Configuration](Configuration): layers, what the repository's `creep.yaml` cannot do, the scan deadline, optional scanners
- [Models and presets](Models-and-presets): `claude-code`, `gemini`, `codex`, `ollama`, the HTTP contract, your own model CLI, `creep doctor` probes
- [Local models](Local-models): Ollama setup and what a small local model does today
- [Calibration](Calibration): tiers, cost, cache and the unfit-model floor
- [Languages](Languages): what is read, what is not, and the language limits
- [Guarantees and limits](Guarantees-and-limits): the pipeline, the fixed guarantees, classes not looked for, redaction, vendor and link limits
- [Roadmap](Roadmap): every version and its scope

## Guides (v0.2, `main`)

- [Quickstart](Quickstart): install, configure the model outside the repository, scan, verify
- [Sandbox](Sandbox): what runs where, isolation levels, Podman for enterprises
- [Verification statuses](Verification-statuses): verified, verified with a rate, probable, discarded, not evaluated; `creep reproduce`
- [CI with the Action](CI-with-the-Action): `action.yml`, `--mode pr|nightly`, `--changed`, `--baseline`, minimal permissions; `--stability` in the [Quickstart](Quickstart)
- [Nightly scan](Nightly-scan): a scheduled workflow that verifies
- [FAQ](FAQ)

## Contributor guides (v0.3)

`creep recipe add`, `creep mcp` and `creep bench` ship in `v0.3.0`.

- [Writing recipes](Writing-recipes): write, lint and test a recipe with your model, then install it pinned to a commit with `creep recipe add` and `creep.lock` (#33, #34)
- [Using creep from an agent (MCP)](Using-creep-from-an-agent): register `creep mcp` in Claude Code or any MCP client; its read-only tools `scan`, `findings` and `why` (#32)
- [Sharing model results](Sharing-model-results): run `creep bench` with your model or copy your calibration table; what is safe to share and where (#35)

## Pages

1. [Architecture](Architecture): context, pipeline, components and layers diagrams; principles, fitness functions, evolutionary architecture
2. [v0.1 Progress](v0.1-Progress): what is done, grouped by component; release steps
3. [v0.2 Progress](v0.2-Progress): v0.2 complete: every issue and PR, the language-agnostic migration and the 2026-11-17 triage
4. [Decisions](Decisions): Architecture Decision Records
5. [Development Workflow](Development-Workflow): agent loop, branch/commit/PR conventions (signed commits), `make check`
6. [Install and verify](Install-and-verify): Go, Homebrew, Scoop or a release archive; check its signature (old and new signer), checksums and provenance
7. [v0.7 Progress](v0.7-Progress): v0.7.0, the move to `Ludocius/creep`
8. [v0.8 Progress](v0.8-Progress): v0.8.2, HTML report, GitHub App token, doc checks
9. [v0.9 Progress](v0.9-Progress): released as `v0.9.0`, live preset check
10. [v0.10 Progress](v0.10-Progress): released as `v0.10.1`, `creep why`, token charging, redaction
11. [v0.11 Progress](v0.11-Progress): released as `v0.11.0`, redaction work budget, one release approval, `estimate` and `filerole` packages
12. [v0.12 Progress](v0.12-Progress): released as `v0.12.0`, `creep update`, 30-case bench corpus with precision, severity rubric
13. [v0.13 Progress](v0.13-Progress): `v0.13.0`, Windows process tree, `creep bench --injection`
