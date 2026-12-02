# creep wiki

`creep` is a model-agnostic CLI, written in Go as a single binary (Apache-2.0), that finds vulnerabilities in your own local source code with whatever model you have, small or large, local or cloud. It calibrates your model per vulnerability class, reports what it did **not** check (exit 4 for an incomplete run), redacts secrets before any model call and logs every call in `egress.log`. See the [README](https://github.com/Ludocius/creep#readme) for install and a quick start; the details live here, under [Reference](#reference-moved-from-the-readme).

[docs/architecture.md](https://github.com/Ludocius/creep/blob/main/docs/architecture.md) is the source of truth. This wiki summarizes and links to it.

## Status (2026-12-02)

**v0.7 in progress.** creep moved from `sneakercreepers/creep` to the personal account: the repository is [`Ludocius/creep`](https://github.com/Ludocius/creep) and the module `github.com/Ludocius/creep` from v0.7.0 ([ADR 0040](https://github.com/Ludocius/creep/blob/main/docs/adr/0040-personal-project-move.md), Proposed, #403). Install from v0.7.0 with `go install github.com/Ludocius/creep/cmd/creep@latest` (until then `go install github.com/sneakercreepers/creep/cmd/creep@v0.6.0`), `brew tap Ludocius/creep https://github.com/Ludocius/creep && brew install --cask Ludocius/creep/creep`, or `scoop bucket add creep https://github.com/Ludocius/creep && scoop install creep/creep`; the cask and the manifest now live in the creep repository and the old tap and bucket are retired. Releases from v0.7.0 are signed as `Ludocius/creep`; v0.1.0-rc.1 to v0.6.0 keep the `sneakercreepers/creep` signer ([Install and verify](Install-and-verify)). Merged so far: live tier-M and tier-L reader fixtures from Claude models (#385), canary spacing in discovery tests (#387), bounded wildcard cost (#388), CI after the move (#400); the release review PR is pending. Every issue and PR: [v0.7 Progress](v0.7-Progress).

**[`v0.6.0`](https://github.com/Ludocius/creep/releases/tag/v0.6.0) released (2026-11-29).** It is the current release; how to check it: [Install and verify](Install-and-verify). Every [v0.6](https://github.com/Ludocius/creep/milestone/8) issue is closed and the v0.6 release pentest and architecture review findings are fixed (#386, #389; no Critical or High); follow-ups #385, #387, #388 are in v0.7. Every issue and PR: [v0.6 Progress](v0.6-Progress).

v0.6 adds: an **unfit model exits 3** unless `--allow-unfit-model`, which labels every model finding `unreliable_model`, and language-neutral calibration (#363, #358, ADR 0036, 0037); **`creep doctor` probes the model** with two synthetic calls (#362, ADR 0035); every report lists the **classes not looked for**, and code eval and deserialization are `code_injection` and `insecure_deserialization` (#365, #371, ADR 0034); **any text file is read** except known non-code formats, and a tree is vendor only when gitignored and untracked; under an index that disagrees with the files on disk, vendor hides at most the code bytes discovery reads, past which it is `vendor_exceeds_read` (exit 4); vendor totals in every report (#366, #380, ADR 0039); `flaskpg` **verified end to end** in CI (#364); a nightly **Ollama end-to-end** job, live tier-S fixtures from a pinned `qwen2.5-coder:1.5b`, and the nightly bench on a pinned `qwen2.5-coder:7b` with its first baseline gating releases (#367, #356, #355, ADR 0038); Homebrew and Scoop installs checked in CI (#357).

**[`v0.5.1`](https://github.com/Ludocius/creep/releases/tag/v0.5.1) (2026-11-26).** Every [v0.5](https://github.com/Ludocius/creep/milestone/7) issue is closed and the v0.5 release pentest and architecture review findings are fixed (#349). v0.5.1 fixes the first Homebrew and Scoop publish, which failed for [`v0.5.0`](https://github.com/Ludocius/creep/releases/tag/v0.5.0) (2026-11-25, #352). Previous releases: [`v0.5.0`](https://github.com/Ludocius/creep/releases/tag/v0.5.0) (2026-11-25, no tap or bucket entry), [`v0.4.0`](https://github.com/Ludocius/creep/releases/tag/v0.4.0) (2026-11-24), [`v0.3.0`](https://github.com/Ludocius/creep/releases/tag/v0.3.0) (2026-11-24), [`v0.2.0`](https://github.com/Ludocius/creep/releases/tag/v0.2.0) (2026-11-22) and [`v0.1.0`](https://github.com/Ludocius/creep/releases/tag/v0.1.0) (2026-11-17). Every issue and PR: [v0.5 Progress](v0.5-Progress).

v0.5 adds: **Homebrew and Scoop**: `brew install sneakercreepers/tap/creep` and `scoop install creep` from the `sneakercreepers` bucket, written by the release workflow from a separate job that alone holds the push token, re-verifies the signed checksums and refuses a downgrade (#344, #346, #349, [ADR 0033](https://github.com/Ludocius/creep/blob/main/docs/adr/0033-package-managers.md)); that tap and bucket are retired since [ADR 0040](https://github.com/Ludocius/creep/blob/main/docs/adr/0040-personal-project-move.md), which moved the cask and the manifest into the creep repository; and `go install` first in Install (#345).

v0.3.0 adds: the read-only **MCP server** `creep mcp` (#32, [ADR 0027](https://github.com/Ludocius/creep/blob/main/docs/adr/0027-mcp-server.md)); **pinned recipe installs** with `creep recipe add` and `creep.lock` (#34, [ADR 0028](https://github.com/Ludocius/creep/blob/main/docs/adr/0028-recipe-install-and-lock.md)); the public **`creep bench`** with safe twins, an honesty metric and a nightly run on a free local model that gates releases (#35, #36, [ADR 0030](https://github.com/Ludocius/creep/blob/main/docs/adr/0030-creep-bench.md)); a **registry mirror** for the sandbox build, Podman only (#277, [ADR 0029](https://github.com/Ludocius/creep/blob/main/docs/adr/0029-build-mirror.md)); guides [Writing recipes](Writing-recipes), [Using creep from an agent](Using-creep-from-an-agent) and [Sharing model results](Sharing-model-results) (#38).

v0.2.0 adds: **language-agnostic analysis** (#265, [ADR 0017](https://github.com/Ludocius/creep/blob/main/docs/adr/0017-language-agnostic-analysis.md)); the optional **sandbox** with offline app build, PoC verification 5 times against HEAD and `creep reproduce` (#21–#25), which needs Docker Engine >= 25.0.2 with runc >= 1.1.12, or Podman with Buildah >= 1.35.3 and runc >= 1.1.12 or crun >= 1.4.4 (#311); **`--mode pr|nightly`** (#28), **`--baseline`** and `creep accept` (#27), **`--changed`** (#26), **`--stability N`** (#37, [ADR 0024](https://github.com/Ludocius/creep/blob/main/docs/adr/0024-discovery-stability.md)); **`creep recipe new|lint|test`** (#309, [ADR 0025](https://github.com/Ludocius/creep/blob/main/docs/adr/0025-recipes.md)); the **GitHub Action** (#29). The `codex` preset stays unverified: its flags were checked with codex-cli 0.171.0, but `apply_patch` cannot be switched off and probes host files (#272, #316). Commits on `main` must be signed ([ADR 0026](https://github.com/Ludocius/creep/blob/main/docs/adr/0026-signed-commits.md), #313). Live tracking: [Roadmap project](https://github.com/users/Ludocius/projects/5).

## Roadmap

The README's version table with every issue and ADR: [Roadmap](Roadmap). Live tracking: [Roadmap project](https://github.com/users/Ludocius/projects/5).

| Version | Themes |
|---|---|
| **v0.1** (released: `v0.1.0`) | `scan`, `why`, `estimate`, `--stats`, `doctor`; Python (Flask, FastAPI) and JS/TS (Express) via static analysis, replaced in v0.2; calibration, planner, reader; HTTP and command contracts with tool canary and presets; redaction, gateway, `egress.log`; gitleaks and osv-scanner offline; SARIF, JSON, Markdown; protection tests; signed release workflow |
| **v0.2** (released: `v0.2.0`) | Language-agnostic analysis (#265); sandbox runtime, run network, synthetic database and canary, offline build, PoC verification and `creep reproduce` (#21–#25), minimum engine versions (#311); `--changed` (#26), baseline and accepted risks (#27), gate per mode and nightly scan (#28), GitHub Action (#29), guides (#31), `--stability N` (#37); coverage gaps (#213, #214), scan deadline (#260), redaction, gateway and config hardening; preset policy (#229, #258, #272); signed commits (#49) |
| **v0.3** (released: `v0.3.0`) | Read-only MCP server (#32), recipes and pinned installs with `creep.lock` (#33, #34), public `creep bench` and nightly bench CI with a release gate (#35, #36), registry mirror for the app build (#277), recipe, MCP and model results guides (#38); release review fixed (#330) |
| **v0.4** (released: `v0.4.0`) | `creep init` (#334), `creep resume` continuation (#335), codex checked with a ChatGPT login and `gemini` verified with an AI Studio key (#333, #338); release review fixed (#342) |
| **v0.5** (released: `v0.5.1`) | Homebrew tap and Scoop bucket published by the release workflow (#344, #346, [ADR 0033](https://github.com/Ludocius/creep/blob/main/docs/adr/0033-package-managers.md)), `go install` first (#345); release review fixed (#349); first tap and bucket publish fixed (#352) |
| **v0.7** (in progress) | Live tier-M and tier-L reader fixtures (#385), canary spacing (#387), bounded wildcard cost (#388); move to `Ludocius/creep` with the cask and the manifest in the repository and `package-check` required (#403, #400, ADR 0040); release review pending |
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
7. [v0.7 Progress](v0.7-Progress): v0.7 in progress: every issue and PR, the move to `Ludocius/creep`
