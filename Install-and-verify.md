# Install and verify

The full install guide; the [README](https://github.com/Ludocius/creep#install) keeps a short form. Verification follows [SECURITY.md](https://github.com/Ludocius/creep/blob/main/SECURITY.md#verifying-a-release). If they disagree, SECURITY.md wins.

## With Go (quickest)

Needs Go 1.25 or later. From v0.7.0 on:

```sh
go install github.com/Ludocius/creep/cmd/creep@latest
```

Until v0.7.0 is tagged, `@latest` on that path resolves v0.6.0, whose `go.mod` still names the old path, and fails; install the current release with `go install github.com/sneakercreepers/creep/cmd/creep@v0.6.0` instead.

This builds from source through the Go module proxy and checksum database, so there is no cosign signature or attestation to check; for a verified binary use the release archive below. Or from a clone: `git clone https://github.com/Ludocius/creep && cd creep && make build`. Homebrew and Scoop: see [With Homebrew or Scoop](#with-homebrew-or-scoop).

The module path is `github.com/Ludocius/creep` from v0.7.0 on, spelled with the capital `L` (the module cache stores it as `!ludocius`; a lowercase path fails with "module declares its path as"). The old path `github.com/sneakercreepers/creep` serves only v0.1.0 to v0.6.0, so switch to the new one ([ADR 0040](https://github.com/Ludocius/creep/blob/main/docs/adr/0040-personal-project-move.md)).

## From the GitHub release

Download your archive (linux, darwin, windows · amd64, arm64), `checksums.txt` and `checksums.txt.sigstore.json` from [Releases](https://github.com/Ludocius/creep/releases). The current one is [`v0.6.0`](https://github.com/Ludocius/creep/releases/tag/v0.6.0).

Verify before running it, with cosign v3+ and the GitHub CLI ([SECURITY.md](https://github.com/Ludocius/creep/blob/main/SECURITY.md#verifying-a-release)). The signer depends on the release, because the repository moved from `sneakercreepers/creep` to `Ludocius/creep` on 2026-12-02 ([ADR 0040](https://github.com/Ludocius/creep/blob/main/docs/adr/0040-personal-project-move.md)).

**New signer: v0.7.0 and later.** Here `vX.Y.Z` on linux/amd64:

```sh
cosign verify-blob \
  --certificate-identity 'https://github.com/Ludocius/creep/.github/workflows/release.yml@refs/tags/vX.Y.Z' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --bundle checksums.txt.sigstore.json checksums.txt
sha256sum --check --ignore-missing checksums.txt   # macOS: shasum -a 256 --check --ignore-missing checksums.txt
gh attestation verify creep_X.Y.Z_linux_amd64.tar.gz \
  --repo Ludocius/creep \
  --signer-workflow Ludocius/creep/.github/workflows/release.yml
```

**Old signer: v0.1.0-rc.1 to v0.6.0** (v0.5.1 included). They were built before the repository moved, so they carry the old identity and keep it. For `v0.6.0` (the same for any earlier tag):

```sh
cosign verify-blob \
  --certificate-identity 'https://github.com/sneakercreepers/creep/.github/workflows/release.yml@refs/tags/v0.6.0' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --bundle checksums.txt.sigstore.json checksums.txt
sha256sum --check --ignore-missing checksums.txt
gh attestation verify creep_0.6.0_linux_amd64.tar.gz \
  --owner sneakercreepers \
  --signer-workflow sneakercreepers/creep/.github/workflows/release.yml
```

Their attestations did not move with the repository and stayed with the old owner, which is kept as an empty placeholder against repojacking, so `gh attestation verify` needs `--owner sneakercreepers` (with `--repo` it finds none); [SECURITY.md](https://github.com/Ludocius/creep/blob/main/SECURITY.md#verifying-a-release) also gives the offline check against the bundles committed in `attestations/<tag>.intoto.jsonl` (#400).

A certificate or attestation naming any other workflow, ref or repository means the file was not built by the release workflow: do not run it. Each archive also ships an SPDX SBOM (`<archive>.sbom.json`).

## With Homebrew or Scoop

The Homebrew cask (macOS and Linux, amd64 and arm64) and the Scoop manifest (Windows, amd64 and arm64) live in the creep repository itself, in [`Casks/creep.rb`](https://github.com/Ludocius/creep/blob/main/Casks/creep.rb) and [`bucket/creep.json`](https://github.com/Ludocius/creep/blob/main/bucket/creep.json):

```sh
brew tap Ludocius/creep https://github.com/Ludocius/creep
brew install --cask Ludocius/creep/creep

scoop bucket add creep https://github.com/Ludocius/creep
scoop install creep/creep
```

Both install the release archive above and check only its SHA-256, which the release workflow pinned after verifying the signature and provenance, in a release pull request (branch `packages/creep-<tag>`) that the maintainer merges once the required `package-check` job has installed from it. brew and scoop do not check the cosign signature or the attestation themselves, so for that assurance still run the commands above on the archive they downloaded (`brew --cache --cask Ludocius/creep/creep`, or `scoop cache show creep`) ([ADR 0033](https://github.com/Ludocius/creep/blob/main/docs/adr/0033-package-managers.md), [ADR 0040](https://github.com/Ludocius/creep/blob/main/docs/adr/0040-personal-project-move.md)).

**Moving from the old tap or bucket.** `sneakercreepers/tap` and the `sneakercreepers` bucket are retired: `brew untap sneakercreepers/tap` or `scoop bucket rm sneakercreepers`, then add the ones above. Both commands clone the whole creep repository; on Windows its longest path needs about 137 characters under the bucket folder, so a deep custom Scoop root can fail with "Filename too long": keep the default root (`C:\Users\<name>\scoop`) or a short one, or run `git config --global core.longpaths true` first.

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

Presets and the HTTP contract: [Models and presets](Models-and-presets); exit codes: [Output and exit codes](Output-and-exit-codes); config rules: [Configuration](Configuration); every command: [Commands and flags](Commands-and-flags).
