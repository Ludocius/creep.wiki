# Nightly scan

Mirrors the [README CI section](https://github.com/sneakercreepers/creep#ci-pull-request-and-nightly-scans) (v0.2, #28). If they disagree, the README wins.

The scan's mode picks the gate that judges it ([ADR 0021](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0021-gate-per-mode.md)):

| Mode | Gate (default) | Sandbox | Chosen by |
|---|---|---|---|
| `pr` | `gates.pr` (`probable:critical`) | never: no build and no PoC, even with `sandbox.enabled`, so it never waits for verified findings | the default |
| `nightly` | `gates.nightly` (`verified:high`) | builds the app and runs PoCs when `sandbox.enabled` | `--mode nightly`, or a GitHub Actions `schedule` event |

The mode is never a config key, so the scanned repository cannot pick it; `--mode` always wins. Each mode reads its own key with the same rules: the policy's `limits.gates.pr` and `limits.gates.nightly` floor both in every mode, and the project file may only make either stricter. A nightly scan that could not verify (`sandbox.enabled` false, verification unavailable for any reason, or a PoC candidate that got no run) reads `gates.nightly` at probable, `verified:high` as `probable:high`, so a finding nothing verified fails the run instead of passing it. Each scan prints its gate on stderr, for example `gate: nightly mode (GitHub Actions schedule event): gates.nightly "verified:high" (default) read as "probable:high": verification unavailable (no_runtime)`, and `creep config explain` ends with the `mode` and `gate` rows. A PoC that ran and never verified leaves its finding `probable`, which the nightly gate does not read; set `gates.nightly: probable:high` in the user file or policy to fail on those too.

A nightly workflow. Everything creep trusts comes from outside the repository: the policy (model, endpoint, consent, sandbox) is written by the workflow, the model key is the only secret and reaches only the scan step, the token is read-only and every action is pinned by SHA. Replace the placeholders, and pull the images `creep doctor` lists first (creep never pulls):

```yaml
# .github/workflows/creep-nightly.yml
name: creep nightly
on:
  schedule:
    - cron: "41 2 * * *"   # a schedule event: nightly mode without a flag
  workflow_dispatch:
permissions: {}
jobs:
  nightly:
    runs-on: ubuntu-latest
    timeout-minutes: 150
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: actions/setup-go@b7ad1dad31e06c5925ef5d2fc7ad053ef454303e # v7.0.0
        with:
          go-version: "1.27"
          cache: false
      - name: Install creep
        run: |
          go install github.com/sneakercreepers/creep/cmd/creep@<release tag>
          echo "$(go env GOPATH)/bin" >> "$GITHUB_PATH"
      - name: Policy, outside the repository
        run: |
          mkdir -p "$RUNNER_TEMP/creep"
          cat > "$RUNNER_TEMP/creep/policy.yaml" <<'EOF'
          defaults:
            model: { contract: openai, endpoint: "https://<host>/v1", name: "<model>" }
            egress: { allow: ["<host>"] }
            sandbox: { enabled: true }
          consent: ["<the consent key creep doctor prints>"]
          EOF
      - name: Sandbox images
        env:
          CREEP_POLICY: ${{ runner.temp }}/creep/policy.yaml
        run: |
          creep doctor
          docker pull "<each image doctor lists as missing, by digest>"
      - name: Nightly scan
        env:
          CREEP_POLICY: ${{ runner.temp }}/creep/policy.yaml
          CREEP_API_KEY: ${{ secrets.CREEP_API_KEY }}
        run: creep scan --mode nightly
```

Exit `1` fails the job when a finding reaches the nightly gate, `4` when the run is incomplete. The reports are in `.creep/`; upload them with `actions/upload-artifact` (pinned by SHA) if you want them after the run. The pull request workflow is the same without `sandbox` and with `creep scan` (pr mode).
