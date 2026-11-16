# Install and verify

Mirrors the [README install section](https://github.com/sneakercreepers/creep#install) and [SECURITY.md](https://github.com/sneakercreepers/creep/blob/main/SECURITY.md#verifying-a-release). If they disagree, SECURITY.md wins.

## From the GitHub release

The current release is [`v0.1.0-rc.1`](https://github.com/sneakercreepers/creep/releases/tag/v0.1.0-rc.1), a **pre-release** (release candidate). The final `v0.1.0` will be tagged on the same commit.

Each release has:

- archives for linux, darwin (`.tar.gz`) and windows (`.zip`), amd64 and arm64: `creep_<version>_<os>_<arch>`;
- `checksums.txt`: the SHA-256 of every archive and SBOM;
- `checksums.txt.sigstore.json`: the cosign keyless bundle for `checksums.txt` (no signing key exists; the workflow signs with its GitHub OIDC identity);
- `<archive>.sbom.json`: an SPDX SBOM per archive;
- a build provenance attestation for every file listed in `checksums.txt`.

Download your archive, `checksums.txt` and `checksums.txt.sigstore.json`, then verify with cosign v3+ and the GitHub CLI. For `v0.1.0-rc.1` on linux/amd64:

```sh
cosign verify-blob \
  --certificate-identity 'https://github.com/sneakercreepers/creep/.github/workflows/release.yml@refs/tags/v0.1.0-rc.1' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --bundle checksums.txt.sigstore.json checksums.txt
sha256sum --check --ignore-missing checksums.txt   # macOS: shasum -a 256 --check --ignore-missing checksums.txt
gh attestation verify creep_0.1.0-rc.1_linux_amd64.tar.gz \
  --repo sneakercreepers/creep \
  --signer-workflow sneakercreepers/creep/.github/workflows/release.yml
```

For another release, replace the tag in the certificate identity and the version in the archive name. A certificate or attestation naming any other workflow, ref or repository means the file was not built by the release workflow: do not run it, and [report it](https://github.com/sneakercreepers/creep/security/advisories/new).

The release workflow runs these same commands against its own draft and publishes only when they pass. It builds only a `v*` tag whose commit is on `main`.

## With Go

```sh
go install github.com/sneakercreepers/creep/cmd/creep@latest
```

From source: `git clone https://github.com/sneakercreepers/creep && cd creep && make build`.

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
