# Guarantees and limits

Moved from the README (2026-12-02). Where this page and the ADRs disagree, the ADRs win.

`creep scan` runs, in order: **calibration** (measures your model per vulnerability class, picks a tier and refuses a model that is unfit; see [Unfit models](Calibration#unfit-models)), **discovery** (an inventory by file name and bytes, a lexical tripwire of known sink calls, and the model reading whole redacted source files for entry points and sinks; see [Languages](Languages)), the **planner** (deterministic ranking, no model call), the **reader** (the model reads redacted code slices and answers in a closed schema), in a nightly scan with the sandbox enabled **verification** (the app built offline and a PoC run 5 times against it; see [Sandbox and verification](Sandbox)), and the **report**.

**Guarantees** (fixed; no config key can turn them off — except that the `codex` and `gemini` presets can read host files outside redaction, `egress.log` and `egress.allow`; see [Limits](Guarantees-and-limits#limits)):

- **Redaction through the gateway.** Every model call goes through one package that redacts secrets from the whole file before fragmenting it, checks consent and the token budget, and only then sends.
- **`egress.log`.** Every request is written and fsynced before a byte is sent, then its result, with a payload file (mode `0600`).
- **The planner never reads code.** It receives only IDs, enums, booleans and bounded numbers, so text in the scanned repository cannot steer it.
- **Honest incompleteness.** Anything not evaluated (a file discovery did not read in full, a batch whose discovery canary the model missed, skipped sink, failed scanner, budget hit, a file name that is not a clean relative path) is listed and the run exits `4`, never `0`.
- **Model output is never executed** on your machine.
- No telemetry; no network except the model endpoints you configure.

## Limits

**Not looked for.** creep looks for these classes: `sqli`, `nosql_injection`, `command_injection`, `code_injection` (CWE-94), `insecure_deserialization` (CWE-502), `path_traversal`, `ssrf` and `template_injection`, plus the optional scanners' classes. No scan looks for any other class in any language, so a clean report says nothing about them; every report (text, Markdown, SARIF and JSON `coverage.not_looked_for`) lists them beside the coverage ([ADR 0034](https://github.com/Ludocius/creep/blob/main/docs/adr/0034-classes-not-looked-for.md)). On a C or C++ repository that includes its main bug class, memory safety. The list (the README keeps the same list, equal to the reports by `TestReadmeListsNotLookedFor`):

<!-- not-looked-for:start -->
- memory-safety bugs in C, C++ and unsafe Rust, such as buffer overflows, use after free and format strings (`memory_safety`, CWE-119)
- cross-site scripting (`xss`, CWE-79)
- XML external entities (`xxe`, CWE-611)
- cross-site request forgery (`csrf`, CWE-352)
- open redirects (`open_redirect`, CWE-601)
- insecure direct object references (`idor`, CWE-639)
- missing authentication on a route or function (`missing_auth`, CWE-306)
- broken authentication, such as weak session, token or password checks (`broken_auth`, CWE-287)
- prototype pollution (`prototype_pollution`, CWE-1321)
- weak or misused cryptography (`weak_crypto`, CWE-327)
- race conditions (`race_condition`, CWE-362)
- regular-expression denial of service (`redos`, CWE-1333)
- business-logic flaws (`business_logic`, CWE-840)
<!-- not-looked-for:end -->

- Languages: any text file is read; quality is measured only on the Python and JavaScript test apps. See [Languages](Languages).
- Discovery sends **whole redacted source files** to your model endpoint (the scan says how many on stderr before the first call; `creep estimate` shows the volume). A file whose numbered lines do not fit one discovery call (8 KiB at tier S, 32 KiB at M, 128 KiB at L, less a small canary file and the line numbers) is listed `too_large`, never split, and makes the run incomplete.
- Redaction masks secrets by their shape and context. It does not mask a token built by concatenation (`"ghp_" + "..."`), a value under 8 bytes that shows up again without its key in a later file, a value found only by its context (a URL password, a key's value) that shows up again without it later in the same file, at any length, a digit-free dotted passphrase that starts with a config receiver (`config.is.sparta`), the first argument of a lookup (`getSecret("...")`), a value on a later line than its key, a bare AWS secret key whose key id only appears in a later file, a token disguised with look-alike or invisible characters outside Unicode category Cf (variation selectors, combining marks, Hangul fillers, the braille blank), or a key id that has a format character inside it and is glued to a word by another one. Zero-width and other format characters inside a token are otherwise handled. Full list: [`internal/redact/doc.go`](https://github.com/Ludocius/creep/blob/main/internal/redact/doc.go) (Detection limits).
- The `codex` and `gemini` presets can read host files outside redaction and `egress.log` (see [Presets](Models-and-presets#presets), [ADR 0015](https://github.com/Ludocius/creep/blob/main/docs/adr/0015-model-presets.md)).
- Dependency trees and build output: a file is listed `vendor` without being read only when the repository's own `.gitignore` files or `.git/info/exclude` ignore it or a directory above it, and the repository's git index tracks nothing in that tree. No directory name counts by itself: committed code, a `vendor/` tree included, is read like your own, and an ignored tree with any committed file is read in full. A file that is untracked but not ignored is your own work and is read. Global git excludes (`core.excludesFile`) are not read. Without a readable `.git/index` at the scan root (a subdirectory or a tarball, a split or sparse index, `index.skipHash`), nothing is vendor and every file is read, which can make the run incomplete. An index that disagrees with the files on disk is trusted only up to the bytes creep reads whole; past that, vendor files stay unread but are listed `vendor_exceeds_read` and the run is incomplete (exit 4; the criteria are in [ADR 0017](https://github.com/Ludocius/creep/blob/main/docs/adr/0017-language-agnostic-analysis.md) and threat model R9, the totals in [ADR 0039](https://github.com/Ludocius/creep/blob/main/docs/adr/0039-vendor-totals-and-vendortree.md)). A consistent index is trusted however it was written, and a repository that git-ignores its own code is scanned as git sees it, with that code listed `vendor`. A complete run prints how many files it left out by design.
- Links and Windows junctions are never followed. A symbolic link whose relative target names a directory or file creep scans at its own path is not listed: pnpm, npm or yarn workspace links on Linux and macOS, a venv's `lib64 -> lib`. Any other link that could be a directory is listed `not_regular` and makes the run incomplete: an absolute, outside, missing or chained target, a link into the root `.git` or `.creep`, and every Windows junction, so a pnpm or npm workspace tree on Windows, which uses junctions, ends incomplete. Inside an ignored, untracked tree it is `vendor`. A link to a file is listed unless its name is a text format discovery never opens ([#214](https://github.com/Ludocius/creep/issues/214), [#366](https://github.com/Ludocius/creep/issues/366)).

Design and threat model: [docs/design.md](https://github.com/Ludocius/creep/blob/main/docs/design.md), [docs/architecture.md](https://github.com/Ludocius/creep/blob/main/docs/architecture.md), [docs/threat-model.md](https://github.com/Ludocius/creep/blob/main/docs/threat-model.md).
