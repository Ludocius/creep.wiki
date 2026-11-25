# Install and verify

Mirrors the [README install section](https://github.com/sneakercreepers/creep#install) and [SECURITY.md](https://github.com/sneakercreepers/creep/blob/main/SECURITY.md#verifying-a-release). If they disagree, SECURITY.md wins.

## With Go (quickest)

Needs Go 1.25 or later:

```sh
go install github.com/sneakercreepers/creep/cmd/creep@latest
```

This builds from source through the Go module proxy and checksum database, so there is no cosign signature or attestation to check; for a verified binary use the release archive below. Or from a clone: `git clone https://github.com/sneakercreepers/creep && cd creep && make build`. Homebrew and Scoop: see [With Homebrew or Scoop](#with-homebrew-or-scoop).

## From the GitHub release

Download your archive (linux, darwin, windows · amd64, arm64), `checksums.txt` and `checksums.txt.sigstore.json` from [Releases](https://github.com/sneakercreepers/creep/releases). The current one is [`v0.4.0`](https://github.com/sneakercreepers/creep/releases/tag/v0.4.0).

Verify before running it, with cosign v3+ and the GitHub CLI ([SECURITY.md](https://github.com/sneakercreepers/creep/blob/main/SECURITY.md#verifying-a-release)). For `v0.4.0` on linux/amd64:

```sh
cosign verify-blob \
  --certificate-identity 'https://github.com/sneakercreepers/creep/.github/workflows/release.yml@refs/tags/v0.4.0' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --bundle checksums.txt.sigstore.json checksums.txt
sha256sum --check --ignore-missing checksums.txt   # macOS: shasum -a 256 --check --ignore-missing checksums.txt
gh attestation verify creep_0.4.0_linux_amd64.tar.gz \
  --repo sneakercreepers/creep \
  --signer-workflow sneakercreepers/creep/.github/workflows/release.yml
```

A certificate or attestation naming any other workflow, ref or repository means the file was not built by the release workflow: do not run it. Each archive also ships an SPDX SBOM (`<archive>.sbom.json`).

## With Homebrew or Scoop

From v0.5.0 the release workflow also publishes a Homebrew cask (macOS and Linux, amd64 and arm64) and a Scoop manifest (Windows, amd64 and arm64):

```sh
brew install sneakercreepers/tap/creep

scoop bucket add sneakercreepers https://github.com/sneakercreepers/scoop-bucket
scoop install creep
```

Both install the release archive above and check only its SHA-256, which the release workflow pinned after verifying the signature and provenance. brew and scoop do not check the cosign signature or the attestation themselves, so for that assurance still run the commands above on the archive they downloaded (`brew --cache --cask sneakercreepers/tap/creep`, or `scoop cache show creep`) ([ADR 0033](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0033-package-managers.md)).

## First run

```yaml
# ~/.creep/config.yaml (never the repository's creep.yaml)
model: { preset: claude-code }
```

```sh
creep version
creep config explain
creep doctor
creep scan
```

Presets, the HTTP contract, exit codes and config rules: [README](https://github.com/sneakercreepers/creep#quick-start).
