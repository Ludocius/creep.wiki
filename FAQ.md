# FAQ

> **FAQ** · If this page and the [ADRs](Decisions) disagree, the ADRs win.

## Do I need Docker?

No. The sandbox is optional. Without it creep scans as in v0.1 and every finding the reader confirms is `probable`. Docker (or rootless Podman) is needed only to **verify** findings in a nightly scan and for `creep reproduce`. See [Sandbox](Sandbox).

## Does creep run my code?

Only in the sandbox, only in a nightly scan with `sandbox.enabled`, and only after you configured it outside the repository (the project's `creep.yaml` cannot turn it on). The app is built offline from the repository's own compose file or `Dockerfile` and runs on an internal network with no published port. Model output is never executed: a PoC is a closed template creep renders and sends from a runner container.

## Why does my pr scan not verify anything?

By design (ADR 0021): a pr scan never builds the app or runs a PoC, so it never waits for verification. Run `creep scan --mode nightly`, or let a GitHub Actions `schedule` event pick nightly mode.

## Why is a finding still `probable` after a nightly scan?

One of: the sandbox is off or unavailable (the report says why, for example `no_runtime`, `base_image_missing`, `no_port`); the class has no PoC template (`ssrf`, `command_injection`, `nosql_injection`, scanner findings); the scan hit its cap of 16 PoCs; the model gave no valid PoC; or the PoC ran 5 times and never verified. A PoC can only raise a status, never lower it, because the repository builds the app it runs against. See [Verification statuses](Verification-statuses).

## What does "verified in 3/5 runs, intermittent" mean?

The PoC verified in 3 of its 5 runs: a race or a flaky app. The finding is `verified`. The rate is in the text summary, Markdown and SARIF; JSON v1 only says `verified`.

## My nightly job fails on probable findings. Why?

When verification did not run for every candidate, the nightly gate is read at probable (`verified:high` as `probable:high`) so an unverified finding cannot pass silently. Findings with no PoC template are always read at probable in nightly mode. A nightly scan also applies `gates.pr`. The `gate:` line on stderr says which rule applied. Accept a reviewed finding with `creep accept <id> --expires 90d --reason "..."` and `--baseline`.

## Does Podman work?

It is supported but **untested**: its command lines were reviewed and are pinned by the same protection tests as Docker's, and it fails closed (local only, Linux only, no remote service; rootful Podman gets no run network, so no PoC runs there). Use rootless Podman and check `creep doctor` first. See [Sandbox](Sandbox#podman-for-enterprises).

## creep says an image is missing. Can it pull it?

No, creep never pulls. `creep doctor` prints the exact pull command for each missing pinned image, aimed at the engine creep uses. Base images of your own `Dockerfile` must be local too; a missing one is `base_image_missing`.

## Containers or networks were left behind

Run `creep clean`. It removes every container, app image and network with creep's label, from any run (also one still running).

## How do I scan only what a pull request changed?

`--changed <file>` with a NUL-separated list from `git diff --name-only -z "$BASE_SHA"...HEAD`. The Action does it by default on pull requests (`incremental: true`, checkout with `fetch-depth: 2`). Other files are listed `unchanged`; keep a full nightly scan.

## How do I stop old findings from failing every build?

Take a baseline from a complete scan: `creep scan --baseline creep-baseline.json --baseline-write`, commit the file, then scan with `--baseline creep-baseline.json`. Entries expire (baseline entries after 90 days, accepted risks when you say, at most 365 days). In a pull request, read the baseline from the base commit; the Action does.

## Can a pull request add its own finding to the baseline?

Only if CI reads the pull request's copy. Read it from the base commit (`git show "$BASE_SHA:creep-baseline.json"`), as the Action does, so a new entry takes effect only after review and merge. Every suppression is still listed in every report with its reason and expiry.

## Can the repository's `creep.yaml` weaken the scan?

No. It cannot set the model, endpoint, `egress.allow`, `sandbox.*`, `scanners.enabled`, `report.formats`, `output.format` or `model.tier`; it may only make gates stricter and only lower `budget.max_tokens`, `budget.max_calls`, `budget.max_seconds`, `model.timeout_seconds`, `model.max_output_bytes` and `calibration.cache_days`. Lowering a budget makes the run incomplete (exit 4), which fails CI like a gate. There is no `mode` key: only `--mode` and the CI event pick the mode.

## My scan ended with exit 4 and reason `budget` after two hours

`budget.max_seconds` (default 7200, 1 to 86400) is the scan deadline, counted after calibration. Past it creep lists what it did not reach as not evaluated, writes its reports and exits 4. Raise it in your user file or policy, or scan with `--changed`. `creep estimate` shows the expected calls and time first.

## Which permissions does the Action need?

`contents: read`, plus `security-events: write` for SARIF (and `actions: read` on a private repository) and `pull-requests: write` for the comment. See [CI with the Action](CI-with-the-Action#minimal-permissions).

## Does the Action run on Windows runners?

No. Linux and macOS (X64, ARM64) only, until a release check for the `.zip` archives exists.

## `creep doctor` says `old_runtime` or `unknown_version`

Your engine is older than the minimum, or creep could not read its version: Docker Engine >= 25.0.2 with runc >= 1.1.12 as its default runtime, or Podman with Buildah >= 1.35.3 and runc >= 1.1.12 or crun >= 1.4.4. Older engines let a build escape through links a Dockerfile check cannot see, so creep builds nothing (`no_runtime`) and findings stay `probable`. Upgrade the engine; a distribution backport to an older version is refused. See [Sandbox](Sandbox#engine-versions).

## Two scans of the same code found different things. Which one is right?

A live model can propose different entry points and sinks on each run. `--stability N` (1 to 5) sends every discovery batch and hypothesis N times and labels a probable finding seen in fewer runs, for example `unstable discovery: seen in 2 of 3 runs` (JSON `stability`). It never lowers a finding or changes the gate, and costs about N times the calls (`creep estimate --stability N` shows it). `--record`/`--replay` keep repeated runs identical. See [ADR 0024](https://github.com/Ludocius/creep/blob/main/docs/adr/0024-discovery-stability.md).

## Can I write my own rules?

Recipes are the format for that ([ADR 0025](https://github.com/Ludocius/creep/blob/main/docs/adr/0025-recipes.md)). `creep recipe new <file.json>` writes a template, `creep recipe lint` checks it with no model call, and `creep recipe test` loads it through the reader and your model: its vulnerable fixture must be flagged and its safe fixture clean. `creep scan` loads no recipe yet; installing recipes pinned to a commit is v0.3 (#34).

## Is the `codex` preset safe to use?

Not on untrusted code. Its shell, image, web and app tools are off (checked with codex-cli 0.171.0, #272; re-checked on 0.172.0, #412, #417), but `apply_patch` cannot be switched off and lets injected code learn whether a host file exists and holds a given line, and the CLI reads `~/.codex/AGENTS.md`. So the preset stays unverified and creep warns at `creep doctor` and every scan. Prefer `claude-code` or `ollama`.
