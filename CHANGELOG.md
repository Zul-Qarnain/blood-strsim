# Changelog

## 0.1.1 — 2026-12-29

### Added

- The Rust crate's five generic variants, over `Vec<T: std.Eq>`:
  `generic_hamming`, `generic_levenshtein`,
  `generic_damerau_levenshtein`, `generic_jaro` and
  `generic_jaro_winkler`. The string functions now delegate to
  these cores (codepoints as `u64`, since `std.text.Char` has no
  `std.Eq` impl in Blood 0.0.26). Word-level distance over
  `Vec<str>` works.
- 6 more tests (32 total): generic variants, Unicode-whitespace
  Sorensen-Dice, combining marks.

### Fixed

- CI was red on every push: `blood pkg fetch` failed because no
  `package.lock` was committed. The (empty) lockfile is now in the
  repo, so fetch/check/lint/test/example all run.
- README/CONTRIBUTING claimed a star-gate check blocked merging;
  no such workflow existed. Corrected: a star is appreciated, not
  required.

## 0.1.0 — 2026-12-29

First release. Pilot #1 of the Rust to Blood series.

### Added

- Full port of the Rust `strsim` 0.11.1 string API to pure Blood
  (`caps: []`, pinned to Blood 0.0.26):
  `hamming` (fails with `Error.DifferentLengthArgs` on unequal
  codepoint counts), `levenshtein`, `normalized_levenshtein`,
  `osa_distance`, `damerau_levenshtein`,
  `normalized_damerau_levenshtein`, `jaro`, `jaro_winkler` and
  `sorensen_dice`.
- Unicode codepoint semantics throughout, matching Rust `chars()`;
  Sorensen-Dice ignores Unicode whitespace, as in Rust.
- 26 offline tests: the Rust crate's own test vectors plus Bangla,
  emoji, symmetry, range and long-string cases.
- `examples/did_you_mean.blood`: fuzzy search plus a tour of every
  metric.
