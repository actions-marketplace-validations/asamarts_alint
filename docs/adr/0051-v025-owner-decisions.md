---
status: accepted
date: 2026-12-03
decision-makers: asamarts
---

# 0051. v0.25 owner decisions: `version: 2` GA, general-linting DSL completion, pre-P2 API cleanup, CI/Windows hardening, and Plugin Slice P2 to v0.26

## Status

Accepted (2026-12-03). Scopes v0.25 in [`v0.25/README.md`](../design/v0.25/README.md), graduating
`version: 2` configurations from experimental to General Availability, completing the remaining
high-ROI general-linting DSL and corpus-stratum gaps (Tier 1 and Tier 2), opening remote, nested,
and inline `version: 2` sources, finishing pre-P2 `alint-core` API cleanup, enforcing the
deterministic performance and dogfood gates, and adding Windows support to the GitHub Action.
Amends [ADR-0048](0048-v024-owner-decisions.md) decision 2 by moving Plugin Hosts Slice P2 (native
Rust plugins, `alint-plugin-api`, `fixer` world, `alint build`, and freezing
`alint:plugin@0.1.0`) to v0.26 so `version: 2` settles completely before the plugin contract
freezes (tracked in #688).

## Context

- **v0.24.0 shipped on 2026-12-02**, draining all 41 pre-v0.24 issues (#545 to #621), completing
  Phase 3 of [`general-linter.md`](../design/general-linter.md) (lifting pooled 20-repo stratum
  coverage from 51% to 63% and cutting `B-config` from 49 to 5, with 0 left in `locale`,
  `dep-version`, and `toolchain-pin`), completing the `ayaml 1.0.0` / saphyr exit, replacing
  `ignore`'s walker and `tower-lsp`, and upgrading `hcl-rs` to `0.20` (declining `ahcl` in
  [`v0.24/hcl-spike.md`](../design/v0.24/hcl-spike.md)). Only one open issue remains on
  `asamarts/alint` (#622, `ajson` evaluation, now tracked in parallel under `zeropier/ajson`).
- **Remaining program work does not fit one cut.** Full completion of `version: 2` GA (~3-5w),
  high-ROI DSL/stratum gaps (~3-6w), Phase 4 typed modules and exceptions (~5-8w), Phase 5
  snapshot views (~5-8w), Plugin Slices P2-P5 (~27.5-46.5w), and generic multi-resource fixes
  (~4-7w) totals ~50-80+ engineer-weeks across unrelated subsystems.
- **Concrete gaps surfaced by the post-v0.24 audit:**
  - `version: 2` still refuses remote (`https://`), nested (`nested_configs: true`), and inline
    (`alint_dsl::parse`) sources; `constraint` `--trace` emits `TraceMeta::ASSERTION` only (no
    selector/extraction/cardinality stages or `--preview` rows); only 2 of 9 relation `LimitKind`s
    are configurable under `limits:`; `schemas/v2/config.json` is neither embedded in `alint-dsl`
    nor published on `alint.org`; 0/30 `examples/` and 0 automated benchmarks exercise `version: 2`.
  - The draft `wit/alint-plugin/v0.1/plugin.wit` (from v0.21) has six concrete divergences from
    Phase 3's final relation/engine types (#688), making it risky to freeze both `version: 2` and
    `alint:plugin@0.1.0` in the same release.
  - Dogfooding reports 20 `rust-file-max-lines` warnings (>2,000 lines), `perf-gate` remains
    advisory (`DET_PERF_ADVISORY=1`), the official GitHub Action still lacks Windows support
    (`MP-H2`), and `alint_core::Error::Walk(ignore::Error)` is dead in production after `#573`.

## Decision

1. **Headline scope: `v0.25` is `version: 2` GA + General-Linting DSL Completion; Plugin Slice P2
   moves to `v0.26`.** Amends [ADR-0048](0048-v024-owner-decisions.md) decision 2. `v0.25`
   delivers a cohesive, benchmarked, traceable, production-ready `version: 2` DSL without mixing
   two simultaneous contract freezes.
2. **Close Tier 1 and Tier 2 remaining DSL and stratum gaps before `version: 2` GA (requiring a
   focused Phase 1 design doc + ADR gate before implementation because new syntax ships straight
   into GA):**
   - **Tier 1 (core v2 completeness):** `where:` null/missing predicates (`is_missing`, `is_null`,
     `not_null`) and numeric literals; singleton-broadcast / cross-relation `satisfies` target,
     `semver.subset`, and Dart pubspec range dialect; polymorphic / parent-key-scoped `entries:`
     and `records:` extraction; `join: { kind: anti | left }` and `union:` over named relations;
     and `version: 2` reader parity for formats `alint-core` already parses (`xml` including
     Android strings and `.resx`, `dotenv`, `properties`, `ini`, `hcl`, preserving default
     redaction on `dotenv` and `properties`).
   - **Tier 2 (largest remaining general-purpose stratum clusters):** key/array `order` assertion
     (gap B3, 20 stratum units) and Markdown frontmatter reader/adapter (gap E6, 10 stratum units).
   - **Deferred (Tier 3):** domain-specific locale placeholder/CLDR-plural-category/ICU adapters
     (gap D2) and CSV/TSV (`G1`), kept out of `v0.25` as future additive or plugin adapters.
3. **Open all three remaining `version: 2` source classes and ship GA ergonomics:**
   - Open **remote (`https://`)** (after a dedicated remote-v2 trust review), **nested
     (`nested_configs: true`)** (with subtree path confinement for `constraint` selectors and
     relations), and **inline (`alint_dsl::parse`)** `version: 2` sources.
   - Implement full `explain <constraint> --trace [--preview]` (`Selection`, `Extraction`,
     `Cardinality`, and bounded sample rows) and stabilize the trace JSON schema; expose all 9
     relation `LimitKind`s under `limits:`.
   - Graduate `version: 2` (`Config::supports_version(2)`, `config_versions: [1, 2]`, remove
     experimental stderr warnings and badges), embed `schemas/v2/config.json` in `alint-dsl`, and
     publish it on `alint.org`.
   - Ship 3-5 `@v2` bundled rulesets (including upgrading `js/workspace-deps@v2` to
     `include_manifest_paths`), upgrade representative `examples/` to `version: 2`, and add
     automated `version: 2` / `constraint` micro, macro, and `det-perf` benchmarks.
   - Add `alint init --v2` (keeping `alint init` default at `version: 1`), teach `alint suggest`
     about `@v2` bundles, and add offline `alint schema [--version 1|2]`. Do **not** build
     `alint migrate` in `v0.25` (`version: 1` remains permanently supported).
4. **Leave draft `wit/alint-plugin/v0.1/` untouched in `v0.25` and consolidate all P2 contract
   work into `v0.26` (#688).**
   - Ensure `version: 2` GA introduces no syntax or schema collisions with future top-level
     `plugins:` or custom adapter slots (`<plugin>/<format>` / `adapter:`).
   - Reconcile the six Phase-3 WIT divergences, add the `fixer` world, open engine seams
     (`RuleBuilder`, `alint` library entrypoint, open format registry), and freeze
     `alint:plugin@0.1.0` together in `v0.26` P2. Re-evaluate whether P4 (WASM) and P5
     (Python/Go/TS SDKs) block `v1.0` after P2 lands.
5. **Defer Phase 4 (typed modules and exception data), Phase 5 (snapshot views), and generic
   multi-resource fixes past `v0.25`.**
   - Keep `constraint` report-only through `v0.25` GA; include only lightweight editor hygiene
     directly supporting `version: 2` (watching arbitrary local `extends:` files in VS Code / LSP
     and syncing stale editor headers).
6. **Complete pre-P2 API cleanup, code hygiene, CI enforcement, and Windows Action support in
   `v0.25` (keeping `ajson` #622 decoupled until ready):**
   - **Live bugs & doc/schema hygiene (Phase 0):** fix `export-agents-md` `constraint` `input:`
     fallback/redaction, `alint.org` `/api/rulesets.json` `@v2` URI/URL and `/api/rules.json`
     missing `constraint`, 3 stale schema fix-op descriptions, and stale design/roadmap docs.
     (The 5 post-tag `<!-- alint:since=0.24.0 -->` blocks are intentionally retained until
     `v0.25.0` is tagged, as required by `ci/scripts/check-docs-overlay-since.py`.)
   - **Dogfood cleanliness (Q6a):** split the 20 source files over 2,000 lines to reach 0 dogfood
     warnings and enable `--fail-on-warning` in `ci/scripts/dogfood.sh`.
   - **Enforcing deterministic perf gate (Q6b):** fix `ci/scripts/det-perf-gate.sh` to handle
     base/head `gungraun` version mismatches, flip `DET_PERF_ADVISORY` to `"0"`, add `perf-gate`
     to `summary.needs`, and remove the dead `bench-smoke` job.
   - **Windows GitHub Action & installer (Q6c, `MP-H2`):** add Windows support to `action.yml`
     with a PowerShell installer consuming our existing native Windows release archives.
   - **Pre-P2 `alint-core` API cleanup (Q6d):** remove the dead `Error::Walk(ignore::Error)`
     variant, review `Error::Glob`, and complete the open public-field struct audit + CI gate in
     `v0.25` so `alint-core` is clean before `v0.26` Slice P2 introduces external Rust plugin
     crates.

## Consequences

- **One crisp GA cut for `version: 2`:** Adopters get a complete, stable, remote/nested-capable,
  benchmarked, and traceable `version: 2` DSL (targeting ~70%+ pooled stratum coverage) without
  combining two major contract freezes in one release.
- **No double-churn on WIT `0.1.0`:** Deferring WIT reconciliation to `v0.26` P2 (#688) avoids
  revising `plugin.wit`, `wire.lock`, `alint-witforge-consumer`, and `plugin_api` twice without a
  live plugin host exercising them.
- **Clean Rust library API ahead of P2, at the cost of one pre-1.0 minor break:** Removing dead
  `Error::Walk(ignore::Error)` and sealing/cleaning remaining open structs in `v0.25` (Q6d) is a
  documented minor-version breaking change in `alint-core`, taken deliberately before `v0.26`
  external Rust plugin authors begin targeting `alint-core`.
- **Unsoaked Tier 1/2 syntax enters GA directly:** Mitigated by requiring an explicit Phase 1
  design doc + ADR review before implementation, complete conformance/proptest/stratum-replay
  coverage, and strict adherence to existing `version: 2` conventions.
- **LSP cross-file/`constraint` diagnostics continue to refresh on save** until Phase 5 snapshot
  views land post-`v0.25`.

## Considered Options

- **Headline scope:** bundling Plugin Slice P2 (or P2 + Phase 5a) into `v0.25` (rejected: 10-24w
  risky mega-release combining two or three contract/architectural freezes).
- **DSL gaps:** Tier 1 only (faster, leaves 30 high-ROI `order`/frontmatter stratum units open at
  GA) or Tier 1 + 2 + 3 (adds domain-specific locale placeholder/CLDR/ICU grammars to core).
- **v2 CLI ergonomics:** defaulting `alint init` to `version: 2` and building `alint migrate`
  (rejected: unnecessary churn while `version: 1` remains permanently supported); or deferring
  `nested_configs: true` v2 (rejected: clashes with `alint init --monorepo`).
- **WIT in `v0.25`:** reconciling the 6 WIT divergences in `v0.25` without a host (rejected:
  likely churns again in `v0.26`); narrowing `v1.0` to P2+P3 immediately (deferred until P2 lands).
- **Phases 4-5:** pulling Phase 5a (LSP unsaved-buffer overlay) or Phase 4a (exception relations)
  into `v0.25` (rejected to keep `v0.25` focused and avoid unsoaked top-level blocks).
- **API & hygiene:** deferring Q6a-Q6d or keeping `v0.25` library-API non-breaking by leaving
  `Error::Walk` until pre-1.0 (rejected in favor of landing the small `alint-core` cleanup before
  `v0.26` P2 plugin authors depend on it).

## More Information

- [`v0.25/README.md`](../design/v0.25/README.md): phased execution plan for v0.25.
- [`general-linter.md`](../design/general-linter.md): sections 11, 12.4, and 13.
- [`plugin-architecture.md`](../design/plugin-architecture.md): section 10.3 (Slice P2 moved to
  v0.26).
- [ADR-0027](0027-plugin-contract-0-1-stays-a-draft.md),
  [ADR-0034](0034-v2-version-boundary-and-phase-3-design.md),
  [ADR-0038](0038-owned-yaml-types-and-the-api-gate.md),
  [ADR-0048](0048-v024-owner-decisions.md),
  [ADR-0050](0050-v024-phase-3-completion-design.md).
- Issues #622 (`ajson` evaluation, parallel track) and #688 (`v0.26` Plugin Slice P2 WIT
  reconciliation).
