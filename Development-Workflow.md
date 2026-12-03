# Development Workflow

Full rules: [AGENTS.md](https://github.com/Ludocius/creep/blob/main/AGENTS.md#workflow-spec-driven) and [CONTRIBUTING.md](https://github.com/Ludocius/creep/blob/main/CONTRIBUTING.md). This page summarizes them.

## The issue is the spec

Each GitHub issue holds context, scope and acceptance criteria. If the spec changes, the issue is edited. Up to three features in flight, in different packages, each with its own loop ([ADR 0006](https://github.com/Ludocius/creep/blob/main/docs/adr/0006-three-features-in-flight.md)).

## Agent loop

Mandatory for every model-assisted change, enforced by `make budget` ([ADR 0002](https://github.com/Ludocius/creep/blob/main/docs/adr/0002-agent-loop-scope.md), [0004](https://github.com/Ludocius/creep/blob/main/docs/adr/0004-pentester-per-release.md), [0005](https://github.com/Ludocius/creep/blob/main/docs/adr/0005-auditor-architecture-review.md)).

```mermaid
flowchart LR
  dev["developer<br/>implements the issue"] --> test["tester<br/>checks every acceptance criterion"]
  test --> aud["auditor<br/>re-rates findings, checks architecture.md,<br/>posts decision"]
  aud -- "Critical/High (max 3 cycles)" --> dev
  pen["pentester (independent)<br/>once per version and on external PRs"] -.-> aud
```

- **Per PR:** developer → tester → auditor, with shared context (issue, diff, test output, earlier verdicts).
- **Pentester:** no shared context. Runs once per version over the whole version diff before tagging, and on every PR from an external contributor (not a maintainer in CODEOWNERS). The maintainer-only `security-sensitive` label marks what the release pentest covers first.
- **Auditor:** re-rates each finding by real impact and checks the PR against [docs/architecture.md](https://github.com/Ludocius/creep/blob/main/docs/architecture.md) (layers, contracts, principles §8, fitness functions §9). Before each release it also runs the per-version architecture review and updates the [Architecture](Architecture) diagrams.
- **Blocking:** a confirmed Critical or High blocks the merge; after 3 cycles, escalate to the maintainer. Medium, Low and Info become follow-up issues on the Roadmap.
- **Docs-only** PRs (only `*.md` or `docs/`, no policy files) run only the auditor.
- Changing the loop needs an ADR and maintainer approval.

## Branches, commits and PRs

- Branch `feat/<issue>-<slug>`; PR body `Closes #N`; labels from the issue plus a release-note label.
- [Conventional Commits](https://www.conventionalcommits.org/) titles, `Signed-off-by` on every commit (`git commit -s`, DCO). Every commit on `main` must also be signed with SSH or GPG and show as verified on GitHub ([ADR 0026](https://github.com/Ludocius/creep/blob/main/docs/adr/0026-signed-commits.md), #49, #313): set `commit.gpgsign true` (with `gpg.format ssh` and `user.signingkey` for SSH) and add the key to your GitHub account as a signing key. A pull request with an unsigned commit cannot merge; re-sign your branch and push it again.
- Squash merge only, when checks are green, the tester passes and the auditor allows it.
- After each merge, AGENTS.md *Current state* is updated.

## Local checks

```sh
make check                        # fmt, vet, budget and tests; run before every PR
make budget                       # dependency allowlist, caps, file length, workflow pinning
make test PKG=./internal/<pkg>    # one package
make protections                  # fixed-protection tests (required CI job `protections`)
```

CI also runs golangci-lint, govulncheck and gitleaks.

## Rotating `PACKAGE_REPOS_TOKEN`

The release workflow's `package-token` job checks this token before anything is built ([#413](https://github.com/Ludocius/creep/issues/413)). To rotate it:

1. GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token: resource owner `Ludocius`, **Only select repositories: `Ludocius/creep`**, expiration **90 days or less**, repository permissions **Contents: Read and write** and **Pull requests: Read and write** (Metadata read is added automatically). Nothing else.
2. Check it before storing it: `make package-token`, then paste the token at the prompt (not echoed), or pipe it from a password manager. Never pass it as an argument. The check asks GitHub for a pull request from `main` into `main`, which GitHub refuses (422) after its permission check, so nothing is opened.
3. Store it: repository Settings → Environments → `release` → `PACKAGE_REPOS_TOKEN` → Update secret.
4. Revoke the previous token.
5. At the next tag, approve `package-token` first; if it fails, nothing was built or published: fix the token and re-run. Then approve `release`, then `package-repos`.
6. Rotate early when the preflight warns the token expires within 14 days, and right away on any suspicion of a leak.
