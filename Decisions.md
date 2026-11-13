# Decisions

Architecture Decision Records live in [docs/adr/](https://github.com/sneakercreepers/creep/tree/main/docs/adr). An ADR is needed when a change adds a dependency or alters a public contract, and to change the agent loop. Index in [docs/architecture.md](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md#adr-index).

| ADR | Title | Status | Decision |
|---|---|---|---|
| [0001](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0001-yaml-parser.md) | YAML parser for config files | Accepted (2026-11-12) | Use `go.yaml.in/yaml/v3` for strict, line-numbered config decoding |
| [0002](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0002-agent-loop-scope.md) | Shared context in the agent loop, pentester only on security-sensitive issues | Accepted (2026-11-13); amended by 0004, 0005 | Developer, tester and auditor share context; the pentester stays independent |
| [0003](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0003-architecture-layers.md) | Architecture layers, stable contracts and maintainability decisions | Accepted (2026-11-13) | `docs/architecture.md` is the source of truth with a machine-checked layer table; module moves to `github.com/sneakercreepers/creep` |
| [0004](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0004-pentester-per-release.md) | Pentester once per version and on external pull requests | Accepted (2026-11-13) | Pentester runs over the whole version diff before release, and on every external PR |
| [0005](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0005-auditor-architecture-review.md) | Auditor reviews architecture; per-version architecture review | Accepted (2026-11-13) | Auditor checks every PR against `architecture.md` and runs a holistic review before each release |

New ADRs start from [the template](https://github.com/sneakercreepers/creep/blob/main/docs/adr/0000-template.md). Allowed dependencies: [dependencies.txt](https://github.com/sneakercreepers/creep/blob/main/docs/adr/dependencies.txt).
