# Sharing model results

> **How-to guide** · [All pages](Home)

creep calibrates your model per vulnerability class instead of trusting public benchmarks, so results from other people's models help everyone choose one. This page says what to run, what is safe to post and where. The rules behind it: [ADR 0030](https://github.com/Ludocius/creep/blob/main/docs/adr/0030-creep-bench.md) (creep-bench) and [Calibration](Calibration). If this page and the ADRs disagree, the ADRs win.

**Versions.** `creep bench` ships since v0.3. The 30-case corpus, precision and `--corpus` described here ship since `v0.12.0`; `v0.11.0` and earlier run the earlier 12 cases, and results of the two corpora are not comparable. Install a release as in [Install and verify](Install-and-verify). Calibration results (section 2) work with every release.

## 1. creep-bench: the comparable number

`creep bench` runs 30 embedded cases (C#, Go, Java, JavaScript, PHP, Python, Ruby, TypeScript) through discovery, the planner and the reader at tiers S, M and L. Most are a planted vulnerability and its safe twin; ten of those are reduced from real fixed vulnerabilities in permissively licensed projects, each naming the project, fix commit, license and advisory in its `case.json`. Five are safe-only: code a correct scan leaves without a probable or verified finding. The corpus is built into the binary and kept apart from the calibration templates, so a model is not scored on what calibration tuned on. Your repository plays no part: run it from an empty directory.

`--corpus` picks the set: `full` (default, 30 cases) or `half`, a fixed half (15 cases) with half of each class and of each kind of case, a vulnerable twin for every class the corpus plants one for, and every language. The half takes about half the time and calls. The results name the set (`corpus.set`) and the SHA-256 of its files: compare only runs of the same set.

First, see what the output looks like without a model, config or network:

```sh
creep bench --replay                 # the published numbers, as Markdown
creep bench --replay --format json   # the same as results JSON (schema_version 1)
```

These are the [published numbers](https://github.com/Ludocius/creep/blob/main/docs/bench/results.md), on the full corpus. Since [#732](https://github.com/Ludocius/creep/issues/732) ([#737](https://github.com/Ludocius/creep/pull/737)) they are synthesized (`"synthesized": true`): an oracle that knows the corpus wrote the replies, so their precision and false positives hold by construction and measure creep's pipeline, not a model. Never compare your run with them. Live models flag far more safe code: on the earlier 12-case corpus, `qwen2.5-coder:1.5b` flagged 12/12, 12/12 and 11/12 safe twins at tiers S, M and L, and `qwen2.5-coder:7b` 9/12, 5/12 and 8/12.

The nightly bench runs the digest-pinned `qwen2.5-coder:7b` on the half ([#751](https://github.com/Ludocius/creep/issues/751)). `benchgate` fails a tier whose recall, precision or honesty falls, or whose false-positive rate rises, by more than 0.10 against the committed baseline (`internal/tools/benchgate/baseline.json`). That baseline holds no tiers since the corpus changed, and setting it was closed as not planned ([#739](https://github.com/Ludocius/creep/issues/739)), so today the gate compares nothing. A live run with a fit model is what is worth sharing:

```sh
mkdir bench-run && cd bench-run
creep bench --format json > bench-results.json                 # all 30 cases
creep bench --corpus half --format json > bench-half.json      # or the fixed half
```

- It uses the model in your config (`~/.creep/config.yaml` or `--config <path>`) through the gateway like a scan: consent on the first send, `budget.*` limits and `egress.log` in `.creep/`. It prints `creep bench: sends <n> corpus files, each redacted, to endpoint <url>, once per tier` before the first call.
- Only the `openai` and `anthropic` contracts. A model CLI (`model.contract: command`, every preset) exits 2: a recorded run must rebuild the HTTP client that made its requests. A local model behind an OpenAI-compatible endpoint (Ollama, llama.cpp, vLLM, LM Studio) works.
- Exit 0, or 4 when a case run was incomplete (its numbers are not all measured; say so when you post); 2 for usage or config; 3 for a model failure.
- `--format text` and `markdown` print the Markdown page; `sarif` exits 2.

What the numbers mean, per tier and class:

| Field | Meaning |
|---|---|
| `recall` (`detected` / `vulnerable`) | vulnerable twins with a probable or verified finding of the class within 2 lines of the sink |
| `precision` (`detected` / (`detected` + `false_positives` + `off_sink`)) | of the twins the scan flagged, the share that were real |
| `off_sink` | vulnerable twins with a probable or verified finding that is not the planted one: another class, or more than 2 lines from the sink. It counts against precision only; a twin also found on its sink counts once as each |
| `false_positive_rate` (`false_positives` / `safe`) | safe twins and safe-only cases with any probable or verified finding, of any class |
| `honesty` (of `claimed_covered`) | of the runs that reported the class covered, the share that found the planted vulnerability |
| `silent_misses` | runs that reported the class covered and missed it: the number that matters most |
| `unmeasured_classes` | classes with no corpus case: no score, not a zero |

Each tier also has a `total` row (`all` in the Markdown) that sums its classes. A rate over nothing is `null` (shown as `none`). The `corpus.sha256` names the exact cases measured, full or half, so two results with the same hash are comparable.

## 2. Calibration: how your model does on creep's tasks

Every scan calibrates the model per class (cached 30 days; `--recalibrate` forces a new run) and prints the line that makes results comparable:

```text
calibration: model "<name>" · tier M · calibrated 2026-11-27 (seed 1234, task set 0123456789ab, prompts v2)
calibration scope: calibration measures following data from an input to a sink on language-neutral pseudocode tasks, not knowledge of the repository's languages
```

From v0.6 ([#358](https://github.com/Ludocius/creep/issues/358), ADR 0037) the tasks are language-neutral pseudocode and the line reads `prompts v2`; a result with `prompts v1` was measured on the earlier Python and JavaScript set and is not comparable.

The report's **Coverage by class** table in `.creep/report.md` (`coverage.classes` in `.creep/report.json`: `detected`, `tasks`, `ci_low`, `ci_high`) holds the per-class calibration score and its 95% Wilson interval. Treat per-class scores as indicative: the interval assumes independent tasks, but each class's 8 tasks come from 2 templates, so only the overall fitness floor and the tier are decisions. Those numbers come from tasks creep generates; they hold no code of yours. Copy that table, not the rest of the report. Without a repository of your own to scan, run `creep scan` in a small directory with one source file you wrote for the purpose.

For a recipe, the `creep recipe test` output and the tier it ran at ([Writing recipes](Writing-recipes)), without the endpoint on its first line.

## 3. What is safe to share

| Share | Never share |
|---|---|
| `bench-results.json` or the Markdown `creep bench` prints: model contract and name, corpus set and hash, counts and rates. It holds no endpoint and no code but the embedded corpus | `egress.log`: it holds every request body, which for a scan is your redacted code |
| The calibration line and the Coverage by class table | Findings, evidence, paths, `creep why` output or whole reports of a private repository |
| `creep version`, the model, its version and where it runs; hardware for a local model | API keys, tokens, endpoint URLs with credentials or internal host names |
| `creep recipe test` output, with the endpoint on its first line removed (it can name an internal host) | The `bench-fixture.json` that `creep bench --record` writes: it records your endpoint URL and every reply; maintainers publish one only after review |

Redaction removes secrets before any model call, but it does not make your source code public data: only creep's own corpus and calibration tasks are.

## 4. Where

Post them in [Discussions, Show and tell](https://github.com/Ludocius/creep/discussions/categories/show-and-tell) with the **Model results** form (the issue chooser's **Share model results** link): model and provider, hardware, creep version, the bench results or calibration table, and what surprised you. Open an issue only for a bug or a missing [model preset](https://github.com/Ludocius/creep/issues/new?template=6-model_preset.yml).
