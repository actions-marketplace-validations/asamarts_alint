# v0.25: `version: 2` General Availability, General-Linting DSL Completion, Pre-P2 API Cleanup, and CI/Windows Hardening

Status: accepted (2026-12-03, [ADR-0051](../../adr/0051-v025-owner-decisions.md)); Phase 0 in progress.
Decisions: [ADR-0051](../../adr/0051-v025-owner-decisions.md) (owner decisions and scope for v0.25);
[ADR-0048](../../adr/0048-v024-owner-decisions.md) (v0.24 decisions; decision 2 amended to move
Plugin Slice P2 to v0.26);
[ADR-0050](../../adr/0050-v024-phase-3-completion-design.md) (v0.24 Phase 3 completion design);
[ADR-0034](../../adr/0034-v2-version-boundary-and-phase-3-design.md) (version 2 boundary);
[ADR-0027](../../adr/0027-plugin-contract-0-1-stays-a-draft.md) (plugin contract 0.1 stays a draft
until P2 loads plugins in v0.26).

v0.25 graduates `version: 2` from experimental to General Availability, closes the remaining
high-ROI general-linting DSL and corpus-stratum gaps (Tier 1 and Tier 2, targeting ~70%+ pooled
coverage across the 20-repo stratum), opens remote, nested, and inline `version: 2` sources,
adds full `constraint` `--trace` / `--preview` and automated `version: 2` benchmarks, completes
pre-P2 `alint-core` API cleanup, brings dogfooding to 0 warnings with an enforcing deterministic
performance gate, and ships Windows support for the official GitHub Action.

Plugin Hosts Slice P2 (native Rust plugins, `alint-plugin-api`, `fixer` world, `alint build`, and
freezing `alint:plugin@0.1.0`) moves to **v0.26** (#688).

## 1. Phased Execution Plan

### Phase 0: Governance, Live Bugs, and Doc/Schema Hygiene

- Record [ADR-0051](../../adr/0051-v025-owner-decisions.md), this plan
  (`docs/design/v0.25/README.md`), the ADR index entry (`docs/design/README.md`),
  `docs/design/ROADMAP.md` (`roadmap.json`), and refresh stale sections in
  `docs/design/general-linter.md`, `docs/design/v0.24/README.md`, `docs/design/constitution.md`,
  `docs/design/v0.21/witforge-adoption.md`, `docs/design/plugin-architecture.md`, and
  `docs/design/ARCHITECTURE.md`.
- File #688 tracking the six Phase-3 divergences in draft `wit/alint-plugin/v0.1/plugin.wit` and
  the engine seams required for `v0.26` Plugin Slice P2.
- Fix three live bugs identified by the post-v0.24 audit (note: the five post-`v0.24.0`-tag
  `<!-- alint:since=0.24.0 -->` blocks are intentionally retained for
  `ci/scripts/check-docs-overlay-since.py` until `v0.25.0` is tagged):
  1. `crates/alint/src/export_agents_md/mod.rs`: `constraint_fallback_directive` reads
     `spec.extra.get("input")` (instead of `"relation"` / `"from"`) and enforces sensitivity checks
     on `"input"` and `"assert"`.
  2. `alint.org` `/api/rulesets.json`: emit valid URI, name, and `source_url` for `@v2` bundled
     rulesets (including `js/workspace-deps@v2`).
  3. `alint.org` `/api/rules.json`: include `constraint` (and any future v2-only kinds) alongside
     the v1 schema dispatch so `/api/rules.json` matches `facts.json` (105 canonical kinds + 11
     aliases).
- Fix three stale JSON Schema descriptions (`executable_bit`, `indent_style`,
  `shebang_has_executable`) across `schemas/v1/config.json`, `crates/alint-dsl/schemas/v1/config.json`,
  and `schemas/v2/config.json`, update stale `editors/emacs/alint.el` header version, and fix the
  stale `det-perf-gate.sh` threshold message.

### Phase 1: Design Gate & Core DSL / Stratum Completion (Tier 1 + Tier 2)

Because Tier 1 and Tier 2 syntax ships directly into `version: 2` GA without an experimental soak
release, Phase 1 starts with a focused design doc (`docs/design/v0.25/dsl-completion.md`) and
owner ADR before implementation:

- **Tier 1 (core v2 completeness and sharp-edge fixes):**
  - `where:` null/missing predicates (`is_missing`, `is_null`, `not_null`) and numeric literals in
    `where:` and `assert:`.
  - Singleton-broadcast / cross-relation target for `satisfies` (eliminating synthetic dummy join
    keys on 5 toolchain-pin units), `semver.subset` range-within-range comparison (3 units), and
    Dart pubspec version-range dialect (1 unit).
  - Polymorphic / parent-key-scoped `entries:` and `records:` extraction (e.g., skipping non-scalar
    siblings cleanly instead of failing before `where:` runs, plus `entry.key` in `records:`).
  - `join: { kind: anti | left }` (composite-key anti-join and left join) and `union:` over named
    relations.
  - `version: 2` reader parity (`entries:`, `records:`, `read:`) for formats `alint-core` already
    parses (`xml` including Android strings and `.resx`, `dotenv`, `properties`, `ini`, `hcl`),
    preserving default redaction on `dotenv` and `properties`.
- **Tier 2 (largest remaining general-purpose stratum clusters, +30 units):**
  - Key / array **`order` assertion** (gap B3, 20 stratum units).
  - **Markdown frontmatter** reader/adapter (gap E6, 10 stratum units: YAML/TOML frontmatter in
    `.md` / `.mdx` files).
- **Forward-compatibility check:** verify `version: 2` GA grammar and schema leave clean,
  collision-free slots for future `v0.26` top-level `plugins:` and custom adapter selection
  (`<plugin>/<format>` / `adapter:`).
- **Stratum re-score:** re-score the 20-repo corpus stratum against shipped Phase 1 features and
  update `docs/design/general-linter.md` section 12.4 (target: **63% -> ~70%+** pooled coverage).

### Phase 2: `version: 2` Source Opening, Trace, Limits & GA Graduation

- **Dedicated remote-v2 trust review & source opening:**
  - Open **remote (`https://...`)** `version: 2` `extends:` (including `as:` aliases), enforcing
    all trust-boundary invariants (no `ignore:`, no env interpolation, no spawning, path
    confinement, post-resolution capability monotonicity, and sensitivity closure).
  - Open **nested (`nested_configs: true`)** `version: 2` configs with subtree path confinement on
    `constraint` selectors and relations.
  - Open **inline string parsing (`alint_dsl::parse`)** for `version: 2` configs for Rust library
    embedders.
- **Full `constraint` tracing & limits:**
  - Upgrade `constraint` from `TraceMeta::ASSERTION` to full `Selection`, `Extraction`,
    `Cardinality`, and bounded `--preview` row traces in `alint explain <id> --trace [--preview]`,
    and stabilize the rule-trace JSON schema (moving out of `schemas/experimental/`).
  - Expose all 9 relation `LimitKind`s under top-level `limits:` (today only 2 of 9 are
    configurable).
- **GA graduation & CLI ergonomics:**
  - Flip `Config::supports_version(2)`, promote `2` into `config_versions: [1, 2]` in `facts.json`,
    remove experimental stderr warnings and CLI/docs badges.
  - Embed `schemas/v2/config.json` in `alint-dsl`, switch `$id` from experimental draft to the
    stable URL, and export it in `xtask docs-export` so `alint.org` serves both v1 and v2 schemas.
  - Add `alint schema [--version 1|2]` for offline schema export, `alint init --v2` (keeping
    `alint init` default at `version: 1`), and teach `alint suggest` about `@v2` bundled rulesets.

### Phase 3: v2 Ecosystem Proof, Benchmarks & Editor Hygiene

- **Bundled `@v2` rulesets (3-5 total):** upgrade `alint://bundled/js/workspace-deps@v2` to use
  `include_manifest_paths`, and ship additional high-demand `@v2` rulesets (for example Cargo
  workspace deps, Python workspace deps, locale key parity, and CI/K8s `records:` checks) with full
  `alint test` ownership suites.
- **Examples & user docs:** migrate representative `examples/*/.alint.yml` fixtures (monorepos) to
  `version: 2`, refresh root `README.md` and `docs/site/configuration/version-2.md` for GA.
- **Automated `version: 2` benchmarks:** add `version: 2` / `constraint` coverage to Criterion
  micro-benches, `det-perf-gate` (`det_engine`/`det_check`), and `bench-scale` scenarios, and
  record fresh v2 vs v1 measurements in `general-linter.md` section 12.4.
- **Small editor hygiene:** watch arbitrary local `extends:` files in VS Code / LSP (common with
  v2 aliased composition).

### Phase 4: Pre-P2 API Cleanup, Code Hygiene, CI Enforcement & Windows Distribution

- **Q6d — Pre-P2 `alint-core` API cleanup (minor-version breaking Rust library change):**
  - Remove the dead `alint_core::Error::Walk(ignore::Error)` variant and review
    `Error::Glob(globset::Error)`.
  - Complete the `alint-core` / published-crate open public-field struct audit and add a CI gate
    listing every intentionally open plain-data struct, so `alint-core`'s API is clean before
    `v0.26` Slice P2 introduces external Rust plugin crates.
- **Q6a — Dogfood cleanliness (0 warnings):**
  - Split the 20 source files exceeding `.alint.yml`'s 2,000-line `rust-file-max-lines` ceiling
    into clean submodules (no behavior change), bringing `alint check` dogfood to 0 errors and 0
    warnings, and enable `--fail-on-warning` in `ci/scripts/dogfood.sh`.
- **Q6b — Enforcing deterministic perf gate:**
  - Update `ci/scripts/det-perf-gate.sh` to install matching `gungraun-runner` versions per
    checked-out `Cargo.lock` (preventing tooling failures on `gungraun` bumps), flip
    `DET_PERF_ADVISORY` from `"1"` to `"0"`, add `perf-gate` to `summary.needs`, and remove the
    permanently skipped `bench-smoke` job.
- **Q6c — Windows GitHub Action & PowerShell installer (`MP-H2`):**
  - Add a PowerShell installer (`install.ps1`) and Windows runner branch in `action.yml` consuming
    our existing signed/checksummed `x86_64-pc-windows-msvc` and `aarch64-pc-windows-msvc` release
    tarballs, with Windows CI self-test coverage in `action-selftest.yml`.

### Phase 5: Release Qualification & `v0.25.0` Cut

- Pre-release security, trust, and correctness audit covering remote/nested v2, new Tier 1/2
  operators, `alint-core` API changes, and Windows Action/installer.
- Full release qualification: YAML differential/memory gates, 130-repo corpus replay vs `v0.24.0`,
  enforcing `perf-gate` + `reference-perf-gate`, `bench-record`, cross-platform CI (Linux, macOS,
  Windows x64/ARM64), CHANGELOG ("Upgrading from 0.24" detailing `version: 2` GA and the Q6d
  `alint-core` Rust API cleanup), tag `v0.25.0`, verify all publish channels, and sync `alint.org`.

## 2. Out of Scope (Deferred Deliberately)

- **v0.26:** Plugin Hosts Slice P2 (reconcile the 6 draft WIT gaps in #688, add `fixer` world,
  publish `alint-plugin-api`, implement `alint build`, freeze `alint:plugin@0.1.0`), plus
  opportunistic `ajson` (#622) integration once `zeropier/ajson` ships in parallel.
- **v0.27+:** Phase 5 snapshot views (LSP unsaved-buffer overlay for cross-file/`constraint` rules
  + Git tree views), Plugin Slice P3 (out-of-process stdio protobuf host + `alint.lock` + Rust
  SDK), Phase 4 (typed modules and expiring exception relations if v2 reuse pressure confirms),
  Plugin Slices P4-P5 (WASM host + Python/Go/TS SDKs, re-evaluated vs `v1.0` after P2), generic
  multi-resource fixes, Tier 3 domain adapters (locale placeholder/CLDR/ICU, CSV), and
  `alint migrate`.

## 3. Phases Summary

| Phase | Contents | Key gates / links |
|---|---|---|
| 0 | ADR-0051, this plan, ROADMAP/docs sync, #688, 3 live bugs (`export-agents-md`, `alint.org` APIs), 3 stale schema descriptions | PRs on `alint` & `alint.org`, `xtask` drift gates |
| 1 | Phase 1 design doc + ADR -> Tier 1 + Tier 2 DSL/stratum completion -> stratum re-score (~70%+) | Stratum replay, e2e/proptest, trust/redaction tests |
| 2 | Remote/nested/inline v2 + trust review, full `constraint` `--trace`/`--preview`, 9 limits, GA flip, embedded/published v2 schema, `init --v2` / `schema` | Remote/nested confinement tests, schema parity, trace JSON contract |
| 3 | 3-5 `@v2` bundled rulesets, v2 `examples/`, automated v2 micro/macro/`det-perf` benches, VS Code local-`extends:` watch | Bundled `alint test`, bench coverage, VS Code e2e |
| 4 | Q6d (`Error::Walk` + open-struct audit), Q6a (20 file splits + `--fail-on-warning`), Q6b (`DET_PERF_ADVISORY=0`), Q6c (Windows Action + `install.ps1`) | Public API gate, 0-warning dogfood, enforcing Callgrind, Windows Action self-test |
| 5 | Pre-release audit, full qualification, `v0.25.0` cut, `bench-record`, `alint.org` sync | All release & post-publish smoke gates |
