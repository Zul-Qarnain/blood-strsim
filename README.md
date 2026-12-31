# blood-strsim

[![CI](https://github.com/Zul-Qarnain/blood-strsim/actions/workflows/ci.yml/badge.svg)](https://github.com/Zul-Qarnain/blood-strsim/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-red.svg)](https://github.com/anomalyco/blood)
[![Tests](https://img.shields.io/badge/tests-32%20offline-brightgreen.svg)](#develop)
[![BloodPkg](https://bloodpkg.org/badge/zul-qarnain/blood-strsim.svg)](https://bloodpkg.org/pkg/zul-qarnain/blood-strsim/)

**String similarity metrics for [Blood](https://github.com/anomalyco/blood)** —
Hamming, Levenshtein, optimal string alignment, Damerau-Levenshtein,
Jaro, Jaro-Winkler and Sorensen-Dice, ported from the Rust
[`strsim`](https://crates.io/crates/strsim) crate (0.11.1) with the
same semantics and test vectors.

Pure Blood, `caps: []` — no filesystem, network, clock or randomness.
Every function works on **Unicode codepoints**, not bytes, so Bangla
text and emoji count one character each, exactly like Rust's `chars()`.

> **Pre-alpha warning:** Blood itself is early pre-alpha with no
> backward compatibility before 1.0. This package is pinned to Blood
> **0.0.26**.

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-strsim@v0.1.1 --name strsim
blood pkg lock
```

Or from the [blood.supply registry](https://blood.supply/registry/#/zul-qarnain/strsim):

```sh
blood pkg add zul-qarnain/strsim
blood pkg lock
```

No caps or grants lines are needed: this package asks for nothing.

## Quick start

```blood
let dist = strsim.levenshtein("kitten", "sitting")          // 3
let sim = strsim.jaro_winkler("martha", "marhta")           // 0.9611...
let dice = strsim.sorensen_dice("healed", "sealed")         // 0.8
let ham = strsim.hamming("hamming", "hammers")?             // 3, fails on unequal length
```

Did-you-mean search is the classic use:

```blood
let words = ["apple", "apply", "apricot", "banana"]
let best = ""
let best_score = 0.0
for i in 0..words.len() {
    let score = strsim.jaro_winkler("aple", words[i])
    if score > best_score {
        best_score = score
        best = words[i].clone()
    }
}
// best == "apple"
```

Run the full example (all data fake):

```sh
blood run strsim.examples.did_you_mean.main
```

## API

Distances return `u64` (0 = identical). Similarities return `f64`
from 0.0 to 1.0 (1.0 = identical).

| Function | Returns | Notes |
|----------|---------|-------|
| `strsim.hamming(a, b)` | `u64` fails `{ strsim.Error }` | Positions that differ. Fails with `Error.DifferentLengthArgs` when codepoint counts differ, like Rust's `Err(DifferentLengthArgs)` |
| `strsim.levenshtein(a, b)` | `u64` | Insertions, deletions, substitutions |
| `strsim.normalized_levenshtein(a, b)` | `f64` | `1 - dist / max_len`; `("", "")` is 1.0, one empty is 0.0 |
| `strsim.osa_distance(a, b)` | `u64` | Optimal string alignment: Levenshtein + adjacent transpositions, each substring edited at most once |
| `strsim.damerau_levenshtein(a, b)` | `u64` | True Damerau-Levenshtein: unlimited edits, triangle inequality holds |
| `strsim.normalized_damerau_levenshtein(a, b)` | `f64` | Normalized form; same empty-string rules |
| `strsim.jaro(a, b)` | `f64` | Jaro similarity; `("", "")` is 1.0, one empty is 0.0 |
| `strsim.jaro_winkler(a, b)` | `f64` | Jaro + common-prefix boost (max 4 codepoints), only when Jaro > 0.7 |
| `strsim.sorensen_dice(a, b)` | `f64` | Bigram Dice coefficient; whitespace is ignored entirely |
| `strsim.generic_hamming(xs, ys)` | `u64` fails `{ strsim.Error }` | Hamming over any `Vec<T: std.Eq>` |
| `strsim.generic_levenshtein(xs, ys)` | `u64` | Levenshtein over any `Vec<T: std.Eq>` (e.g. word-level `Vec<str>`) |
| `strsim.generic_damerau_levenshtein(xs, ys)` | `u64` | True Damerau-Levenshtein over any `Vec<T: std.Eq>` |
| `strsim.generic_jaro(xs, ys)` | `f64` | Jaro over any `Vec<T: std.Eq>` |
| `strsim.generic_jaro_winkler(xs, ys)` | `f64` | Jaro-Winkler over any `Vec<T: std.Eq>` |

The five `generic_*` functions are the Rust crate's generic API.
Annotate the element type so Blood builds a `Vec`, not an array:

```blood
let a: Vec<u64> = [1, 2, 3]
let b: Vec<u64> = [0, 2, 5]
let d = strsim.generic_levenshtein(a, b)  // 2, the upstream example
```

Edge cases match Rust strsim exactly, including the odd ones:
`sorensen_dice("", " ")` is 1.0, `sorensen_dice("apple event", "apple    event")`
is 1.0, and `osa_distance("ca", "abc")` is 3 while
`damerau_levenshtein("ca", "abc")` is 2.

## Honest limits

- **Codepoints, not grapheme clusters.** `"e\u{301}"` (e + combining
  accent) is 2 here, same as Rust. Grapheme-aware metrics need a
  segmentation package first.
- **Generic variants take `Vec<T: std.Eq>` only.** Rust accepts any
  iterator/slice pair (and different element types for some
  functions); Blood 0.0.26 has no equivalent bound here, and
  `std.text.Char` has no `std.Eq` impl, so codepoints are handled
  as `u64` internally. There is no `generic_osa_distance`,
  generic normalized score or generic Sorensen-Dice upstream, so
  none is invented here.
- **No `qgram`.** The Rust crate dropped it before 0.11.1, so there
  is nothing to port.
- **Quadratic time/memory** for the edit distances, like the Rust
  crate. Fine for names, words and short text; not for documents.
  Blood's own `std.text.damerau_levenshtein(a, b, cap)` exists if you
  only need a capped Damerau distance — this package is the full
  metric set with normalized scores.
- Sorensen-Dice whitespace uses the Unicode `White_Space` property,
  matching Rust `char::is_whitespace`.

## Attribution

Behaviour and test vectors are ported from the Rust
[strsim](https://github.com/rapidfuzz/strsim-rs) crate, version
0.11.1, MIT licensed (Copyright (c) 2015 Danny Guo, 2016 Titus
Wormer, 2018 Akash Kurdekar). This is an independent Blood
implementation written from the crate's documented semantics; see
[LICENSE](LICENSE) and [NOTICE](NOTICE).

Part of the **Rust to Blood** series: porting well-known Rust crates
to Blood, one by one, only where nobody else has made them yet.

## Develop

```sh
blood check
blood lint
blood test
blood run strsim.examples.did_you_mean.main
```

32 offline tests: the Rust crate's own vectors plus generic
variants, Bangla, emoji and edge cases.

## Contributing

Issues and pull requests are welcome; see
[CONTRIBUTING.md](CONTRIBUTING.md). A star is appreciated — it helps
this small project get discovered — but it is not required.

## License

MIT — see [LICENSE](LICENSE).
