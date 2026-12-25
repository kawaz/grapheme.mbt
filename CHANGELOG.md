# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.11.0] - 2026-12-25

Requires MoonBit 0.1.20261218 or a compatible later toolchain. Use 0.10.4 on older toolchains.

### Added
- `GraphemeView::at` and `GraphemeView::clamped_view`, the named forms of `view[i]` and `view[start:end]`

### Changed
- `GraphemeView::op_get` and `GraphemeView::op_as_view` are replaced by the methods above. The old names still compile but produce a deprecation warning
- `GraphemeView` is now an abstract type in the public interface (its fields were already private)
- Explicitly export `hash` and `equal` as `GraphemeView` methods, since the compiler no longer does so for trait implementations
- Migrate deprecated syntax and core APIs (`#derive`, `Iter(...)`, `Array(...)`, `exact_view`)

### Fixed
- Module failed to load on current Moon because `exclude` was removed from `moon.mod`; packaged files are now controlled by `.moonignore` ([#1](https://github.com/kawaz/grapheme.mbt/issues/1))

## [0.10.4] - 2026-06-26

### Changed
- justfile fully realigned to kawaz canonical pattern (bump-semver vcs delegation, `sync`/`promote`/`ensure-clean`/`check-on-default-branch`/`check-translations`/`check-version-bumped` gate stack, `bump-version`/`version`/`push`/`on-success-release` recipes). just variables removed; `set unstable`/`set guards` enabled for `?test` guard syntax
- `.github/workflows/publish.yml` switched from tag-trigger (`on: push: tags: 'v*'`) to paths-trigger (`on: push: branches:[main], paths:[moon.mod]`). Workflow now verifies the bumped version vs the latest tag with bump-semver, runs `moon publish`, then `gh release create v${VERSION} --generate-notes` so the tag *and* GitHub Release are created by CI — humans/AI never tag manually
- `.github/workflows/ci.yml`: matrix tightened to `native / wasm-gc / wasm / js`, lint job separated from test
- `docs/decisions/DR-0002-justfile-canonical-alignment.md` records the realignment rationale

## [0.10.3] - 2026-06-26

### Changed
- Migrate to MoonBit 0.1.20260618 new manifest format (`moon.mod.json` → `moon.mod`, `moon.pkg.json` → `moon.pkg`)
- Update `impl ... with output` blocks to required `impl ... with fn output` form
- Bundle size: wasm-gc ~23 KB / wasm ~27 KB (improved by MoonBit compiler update)
- README: add Performance section with benchmark results
- justfile aligned with kawaz canonical task-runner shape (`default` → `list`, `ci` recipe, release `hint`)
- docs/ reorganized to docs-structure canon: `STRUCTURE.md`, `ROADMAP.md`, `decisions/INDEX.md` + `DR-0001-moonbit-new-syntax-migration`, `journal/`

### Fixed
- Replace deprecated `not()` with `!` operator (MoonBit v0.8.3 compat)
- Replace deprecated `StringView::to_string()` calls with `to_owned()` (lib + tests + generator)
- Replace deprecated `inspect(...)` on composed values with `@debug.debug_inspect(...)`; add `moonbitlang/core/debug` import scoped to `wbtest`
- `tools/gen_uax29_tests.py` now emits `to_owned()` so regenerated UAX #29 tests stay deprecation-free

### Added
- 22 edge case tests: RI parity (3-8 code points), InCB deep nesting, skin tone modifiers, long ZWJ chains, sliced view grapheme_indices offset precision
- 5 malformed UTF-16 tests covering lone surrogates (lib.mbt coverage: 125/126 → 126/126)

## [0.10.2] - 2026-03-20

### Changed
- GCB Stage1 table limited to Plane 0-2 (768 entries, -82%), Plane 14 handled by branch
- Bundle size: wasm-gc ~25 KB / js ~59 KB / native ~56 KB

## [0.10.1] - 2026-03-20

### Changed
- InCB tables (linker/extend) packed to Bytes — JS bundle -41%
- Bundle size: wasm-gc ~29 KB / js ~67 KB / native ~56 KB

## [0.10.0] - 2026-03-20

### Changed
- GCB table migrated to two-stage lookup table: O(log n) → O(1) constant time
- Bundle size reduced 48-72% (wasm-gc ~38 KB, js ~114 KB, native ~139 KB)
- ASCII fast path removed (unnecessary with O(1) table lookup)
- README: import instructions, Features section, bundle size, complexity info
- DESIGN: Phase terminology removed, two-stage table documentation

### Fixed
- Lone surrogate guard in `grapheme_iter()` UTF-16 decoding
- GitHub Actions: `permissions` declarations, credentials cleanup with `trap`

## [0.9.0] - 2026-03-20

### Changed
- **Package renamed**: `kawaz/unicodegrapheme` → `kawaz/grapheme`
- Repository renamed: `kawaz/unicodegrapheme.mbt` → `kawaz/grapheme.mbt`
- GitHub Actions publish workflow (tag push triggers `moon publish`)
- `just release` recipe for automated release flow
- README: badges, catchphrase, 3-layer table, NFC/NFD note, enriched Usage examples
- Docstrings: `grapheme_indices()` offset terminology, `Eq` normalization note, `iter2()` index clarification
- `release-check` recipe order fixed (fmt-check → check → info → test)

### Added
- GitHub Actions CI workflow (`moon check`, `moon test` on wasm-gc/js/native, `moon fmt --check`)
- `justfile` with build/test/coverage/bench/gen recipes
- CHANGELOG.md
- `grapheme_iter()`/`graphemes()` content equivalence test (11 input patterns)
- GB5 Any÷LF/CR, emoji state reset, InCB state extend unit tests
- Gen scripts now emit `///|` block separators

## [0.8.0] - 2026-03-20

### Added
- Unicode 17.0.0 support (upgraded from 16.0.0)
- Myanmar InCB properties (Consonant, Linker, Extend) per Unicode 17.0.0

### Changed
- GCB tables regenerated from Unicode 17.0.0 UCD data (1618 entries)
- Official test suite updated to Unicode 17.0.0 (766 tests)
- README API section replaced with mooncakes.io link
- Copyright year updated to 1991-2025 in generated tables

## [0.7.1] - 2026-03-19

### Fixed
- Repository URL in moon.mod.json

## [0.7.0] - 2026-03-19

### Added
- `grapheme_iter()` lazy iterator (up to 64x faster for early-break use cases)
- `SegmenterState` extraction for shared state machine logic

## [0.5.0] - 2026-03-18

### Added
- `grapheme_indices()` API with UTF-16 code unit offsets
- `Hash` trait for `GraphemeView`
- 105 abnormal/boundary/special Unicode tests
- Publish size optimization (exclude test/bench files)

## [0.1.0] - 2026-03-16

### Added
- Initial release on mooncakes.io
- UAX #29 compliant grapheme cluster segmentation (Unicode 16.0.0)
- `graphemes()` and `GraphemeView` with full API
- ASCII fast path optimization
- `Show`/`Eq` traits, `get`/`is_empty`/`to_string`
- Slice operations (`op_as_view`)
- `rev_iter`, `iter2`
- 1,093 official UAX #29 test cases passing

[Unreleased]: https://github.com/kawaz/grapheme.mbt/compare/v0.11.0...HEAD
[0.11.0]: https://github.com/kawaz/grapheme.mbt/compare/v0.10.4...v0.11.0
[0.10.4]: https://github.com/kawaz/grapheme.mbt/compare/v0.10.3...v0.10.4
[0.10.3]: https://github.com/kawaz/grapheme.mbt/compare/v0.10.2...v0.10.3
[0.10.2]: https://github.com/kawaz/grapheme.mbt/compare/v0.10.1...v0.10.2
[0.10.1]: https://github.com/kawaz/grapheme.mbt/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/kawaz/grapheme.mbt/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/kawaz/grapheme.mbt/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/kawaz/grapheme.mbt/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/kawaz/grapheme.mbt/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/kawaz/grapheme.mbt/compare/v0.5.0...v0.7.0
[0.5.0]: https://github.com/kawaz/grapheme.mbt/compare/v0.1.0...v0.5.0
[0.1.0]: https://github.com/kawaz/grapheme.mbt/releases/tag/v0.1.0
