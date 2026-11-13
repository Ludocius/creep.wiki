# creep wiki

`creep` is a model-agnostic CLI, written in Go as a single binary (Apache-2.0), that finds vulnerabilities in your own local source code with whatever model you have, small or large, local or cloud. It calibrates your model per vulnerability class, reports what it did **not** check, redacts secrets before any model call and logs every call in `egress.log`. See the [README](https://github.com/sneakercreepers/creep#readme).

**Status:** pre-alpha, nothing released. Milestone [v0.1](https://github.com/sneakercreepers/creep/milestone/1) is in progress: 22 of 82 issues closed (about 27%) as of 2026-11-13. Live tracking: [Roadmap project](https://github.com/orgs/sneakercreepers/projects/1).

[docs/architecture.md](https://github.com/sneakercreepers/creep/blob/main/docs/architecture.md) is the source of truth. This wiki summarizes and links to it.

## Pages

1. [Architecture](Architecture): context, pipeline, components and layers diagrams; principles, fitness functions, evolutionary architecture
2. [v0.1 Progress](v0.1-Progress): what is done, grouped by component; what remains; release steps
3. [Decisions](Decisions): Architecture Decision Records
4. [Development Workflow](Development-Workflow): agent loop, branch/commit/PR conventions, `make check`
