# Changelog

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
