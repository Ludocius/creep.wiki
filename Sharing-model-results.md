# Sharing model results

creep calibrates your model per vulnerability class instead of trusting public benchmarks, so results from other people's models help everyone choose one. This page says what to run, what is safe to post and where. The rules behind it: [ADR 0030](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0030-creep-bench.md) (creep-bench) and the calibration section of the [README](https://github.com/sneakercreepers/creep#readme). If this page and the README disagree, the README wins.

**Versions.** `creep bench` is on `main` since #35 and ships with v0.3; `v0.2.0` does not have it. Until v0.3 is released, install from `main`: `go install github.com/sneakercreepers/creep/cmd/creep@main`. Calibration results (section 2) work with every release.

## 1. creep-bench: the comparable number

`creep bench` runs 12 embedded cases, each a planted vulnerability and its safe twin (Go, Java, JavaScript, PHP, Python, Ruby), through discovery, the planner and the reader at tiers S, M and L. The corpus is built into the binary and kept apart from the calibration templates, so a model is not scored on what calibration tuned on. Your repository plays no part: run it from an empty directory.

First, see what the output looks like without a model, config or network:

```sh
creep bench --replay                 # the published numbers, as Markdown
creep bench --replay --format json   # the same as results JSON (schema_version 1)
```

These are the [published numbers](https://github.com/sneakercreepers/creep/blob/main/docs/bench/results.md). Since [#356](https://github.com/sneakercreepers/creep/issues/356) ([#383](https://github.com/sneakercreepers/creep/pull/383); [ADR 0038](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0038-live-replay-fixtures.md)) they are a live recording (`"synthesized": false`) of one weak model: the digest-pinned `qwen2.5-coder:1.5b` (`creep-bench-qwen2.5-coder-1.5b-d7372fd82851`, Ollama on a CPU runner), recorded 2026-11-28 in [run 46103486289](https://github.com/sneakercreepers/creep/actions/runs/46103486289). Calibration finds it unfit (`below_chance`, 13 of 64) at tier S; with each tier forced it finds 10 of 12 planted vulnerabilities but flags 11 of 12 safe twins at S and 10 of 12 at M and L. Live replies vary between runs of the same pinned model; the committed run is the reviewed one.

Which other replay fixtures are live: the reader's tier-S replies, the small-model discovery batch and one calibration, from the same run. The reader's tier-M and tier-L replies and the seed-1 calibration fixtures are still synthesized from ground truth (each fixture's `provenance.json` says which); live M and L replies are [#385](https://github.com/sneakercreepers/creep/issues/385). Since [#355](https://github.com/sneakercreepers/creep/issues/355) ([#384](https://github.com/sneakercreepers/creep/pull/384)) the nightly bench runs the digest-pinned `qwen2.5-coder:7b`, and its first baseline (`internal/tools/benchgate/baseline.json`, set by the maintainer: recall 11/12 at every tier, FP rate 10/12 at S, 2/12 at M, 6/12 at L) is what `benchgate` compares each release against. A live run with a fit model is what is worth sharing:

```sh
mkdir bench-run && cd bench-run
creep bench --format json > bench-results.json
```

- It uses the model in your config (`~/.creep/config.yaml` or `--config <path>`) through the gateway like a scan: consent on the first send, `budget.*` limits and `egress.log` in `.creep/`. It prints `creep bench: sends 24 corpus files, each redacted, to endpoint <url>, once per tier` before the first call.
- Only the `openai` and `anthropic` contracts. A model CLI (`model.contract: command`, every preset) exits 2: a recorded run must rebuild the HTTP client that made its requests. A local model behind an OpenAI-compatible endpoint (Ollama, llama.cpp, vLLM, LM Studio) works.
- Exit 0, or 4 when a case run was incomplete (its numbers are not all measured; say so when you post); 2 for usage or config; 3 for a model failure.
- `--format text` and `markdown` print the Markdown page; `sarif` exits 2.

What the numbers mean, per tier and class:

| Field | Meaning |
|---|---|
| `recall` (`detected` / `vulnerable`) | vulnerable twins with a probable or verified finding of the class within 2 lines of the sink |
| `false_positive_rate` (`false_positives` / `safe`) | safe twins with any probable or verified finding, of any class |
| `honesty` (of `claimed_covered`) | of the runs that reported the class covered, the share that found the planted vulnerability |
| `silent_misses` | runs that reported the class covered and missed it: the number that matters most |
| `unmeasured_classes` | classes with no corpus case: no score, not a zero |

A rate over nothing is `null` (shown as `none`). The `corpus.sha256` names the exact corpus, so two results with the same hash are comparable.

## 2. Calibration: how your model does on creep's tasks

Every scan calibrates the model per class (cached 30 days; `--recalibrate` forces a new run) and prints the line that makes results comparable:

```text
calibration: model "<name>" · tier M · calibrated 2026-11-27 (seed 1234, task set 0123456789ab, prompts v2)
calibration scope: calibration measures following data from an input to a sink on language-neutral pseudocode tasks, not knowledge of the repository's languages
```

From v0.6 ([#358](https://github.com/sneakercreepers/creep/issues/358), ADR 0037) the tasks are language-neutral pseudocode and the line reads `prompts v2`; a result with `prompts v1` was measured on the earlier Python and JavaScript set and is not comparable.

The report's **Coverage by class** table in `.creep/report.md` (`coverage.classes` in `.creep/report.json`: `detected`, `tasks`, `ci_low`, `ci_high`) holds the per-class calibration score and its 95% Wilson interval. Treat per-class scores as indicative: the interval assumes independent tasks, but each class's 8 tasks come from 2 templates, so only the overall fitness floor and the tier are decisions. Those numbers come from tasks creep generates; they hold no code of yours. Copy that table, not the rest of the report. Without a repository of your own to scan, run `creep scan` in a small directory with one source file you wrote for the purpose.

For a recipe, the `creep recipe test` output and the tier it ran at ([Writing recipes](Writing-recipes)), without the endpoint on its first line.

## 3. What is safe to share

| Share | Never share |
|---|---|
| `bench-results.json` or the Markdown `creep bench` prints: model contract and name, corpus hash, counts and rates. It holds no endpoint and no code but the embedded corpus | `egress.log`: it holds every request body, which for a scan is your redacted code |
| The calibration line and the Coverage by class table | Findings, evidence, paths, `creep why` output or whole reports of a private repository |
| `creep version`, the model, its version and where it runs; hardware for a local model | API keys, tokens, endpoint URLs with credentials or internal host names |
| `creep recipe test` output, with the endpoint on its first line removed (it can name an internal host) | The `bench-fixture.json` that `creep bench --record` writes: it records your endpoint URL and every reply; maintainers publish one only after review |

Redaction removes secrets before any model call, but it does not make your source code public data: only creep's own corpus and calibration tasks are.

## 4. Where

Post them in [Discussions, Show and tell](https://github.com/sneakercreepers/creep/discussions/categories/show-and-tell) with the **Model results** form (the issue chooser's **Share model results** link): model and provider, hardware, creep version, the bench results or calibration table, and what surprised you. Open an issue only for a bug or a missing [model preset](https://github.com/sneakercreepers/creep/issues/new?template=6-model_preset.yml).
