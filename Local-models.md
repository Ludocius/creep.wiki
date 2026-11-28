# Local models

What creep does today on a local model in Ollama, measured on the real user path: `creep init`, `doctor`, `estimate`, then `creep scan --mode pr` on every `testdata/apps` twin, with a real calibration and no `--tier` override. The `Ollama e2e` workflow re-runs it daily and uploads the numbers as the `ollama-e2e` artifact ([#367](https://github.com/sneakercreepers/creep/issues/367)).

**Short version:** the pinned small model is refused as unfit (exit 3), which is the correct answer for it. The `ollama` preset stays unverified until a local model passes end to end.

## Latest run (2026-11-28)

Model `qwen2.5-coder:1.5b` (digest `d7372fd82851`, `temperature 0`, `seed 7`, `num_ctx 16384`) in Ollama 0.40.17 on a GitHub `ubuntu-latest` runner (CPU), HTTP contract `openai`, creep from PR #379 on top of `main` 7a2591e. Workflow `Ollama e2e`, run [46100283203](https://github.com/sneakercreepers/creep/actions/runs/46100283203) (21 min, green). Nothing forced: no `--tier`, fresh calibration cache.

| Step | Result |
|---|---|
| `creep init` | exit 0, commented-out `creep.yaml` |
| `creep doctor` | exit 0: model reachable, a synthetic tier S discovery batch came back inside the schema with its canary; usable context holds the 10 KiB tier S needs (`num_ctx` is raised to 16384, so the too-small-context warning had nothing to catch here) |
| `creep estimate` | 73 calls, ~43k tokens in, "6m5s" per tier |
| Calibration (first scan) | **89 calls** (83 tasks, 3 tool, 3 context), **62,049 tokens in, 1,736 out, 6 min 56 s**; tier S; **unfit (`below_chance`)**: 16 of 64 planned-class tasks right (95% lower bound 0.160, needs 0.5), 23 of 32 safe twins flagged (needs at most half) |
| `creep scan --mode pr` (default), every twin | **exit 3** on all 8 twins: `model unfit (below_chance)`; the calibration is cached, so each later refusal takes under a second |
| `creep why sink-1` | exit 0 |

Past the floor (`--allow-unfit-model`, every finding labeled `unreliable_model`):

| App | Vulnerable: recall | Vulnerable: other findings | Safe twin: false positives | Exit and reason (vulnerable / safe) |
|---|---|---|---|---|
| express | 2/4 | 2 | 3 | 4 `truncated` / 4 `invalid_output` |
| fastapi | 2/3 | 2 | 4 | 4 `parse_failed` / 4 `parse_failed` |
| flask | 3/4 | 1 | 4 | 4 `truncated` / 4 `truncated` |
| flaskpg | 2/2 | 2 | 4 | 4 `parse_failed` / 4 `inconclusive` |
| **total** | **9/13** | 7 | **15** | no run with exit 0 or 1 |

Each scan after calibration took 26 to 132 s.

## What this means for you

- A 1–3B model is too small: calibration finds it below chance and `creep scan` exits 3. `--allow-unfit-model` scans anyway, but every finding is labeled `unreliable_model`, and on these apps the safe twins got as many findings as the vulnerable ones.
- Calibration costs about 7 minutes on a 4-core CPU runner (89 calls); it is cached for 30 days per model and settings.
- Raise Ollama's `num_ctx` (16384 was used here); `creep doctor` warns when the usable context is below what a discovery call needs.
- No mid-size (7–8B) model has been measured yet. Results from your own hardware are welcome: [Sharing model results](Sharing-model-results).
