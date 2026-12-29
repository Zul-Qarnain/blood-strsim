---
name: blood-strsim
description: String similarity metrics in Blood — strsim.levenshtein, osa_distance, damerau_levenshtein, hamming, jaro, jaro_winkler, sorensen_dice and normalized scores, over Unicode codepoints, caps []. Use when a Blood program needs fuzzy matching, did-you-mean search, dedupe or typo tolerance.
---

# blood-strsim

Package `strsim` (repo `Zul-Qarnain/blood-strsim`), pinned to
Blood 0.0.26. Pure Blood, `caps: []`. Port of Rust strsim 0.11.1
semantics and test vectors.

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-strsim@v0.1.1 --name strsim
blood pkg lock
```

No caps or grants lines needed.

## API

Distances return `u64` (0 = identical); similarities return `f64`
0.0–1.0 (1.0 = identical). All operate on Unicode codepoints.

```blood
strsim.hamming("hamming", "hammers")?        // 3; fails { strsim.Error } on unequal length
strsim.levenshtein("kitten", "sitting")      // 3
strsim.normalized_levenshtein("kitten", "sitting")  // 0.5714...
strsim.osa_distance("ab", "bca")             // 3 (substring edited once)
strsim.damerau_levenshtein("ab", "bca")      // 2 (true Damerau)
strsim.normalized_damerau_levenshtein(a, b)  // f64
strsim.jaro("martha", "marhta")              // 0.9444...
strsim.jaro_winkler("martha", "marhta")      // 0.9611... (prefix boost, Jaro > 0.7 only)
strsim.sorensen_dice("healed", "sealed")     // 0.8 (whitespace ignored)
// Generic variants over Vec<T: std.Eq> (annotate the Vec type):
strsim.generic_hamming(xs, ys)?              // fails on unequal length
strsim.generic_levenshtein(xs, ys)           // e.g. word-level Vec<str>
strsim.generic_damerau_levenshtein(xs, ys)
strsim.generic_jaro(xs, ys)
strsim.generic_jaro_winkler(xs, ys)
```

## Rules an agent must not get wrong

- `hamming`/`generic_hamming` are the only failing functions: unequal codepoint counts
  fail with `strsim.Error.DifferentLengthArgs`. Handle with `?` or
  `try ... match`.
- Empty strings: normalized scores, `jaro`, `jaro_winkler` and
  `sorensen_dice` return 1.0 for `("", "")` and 0.0 when exactly one
  side is empty — except `sorensen_dice("", " ")` is 1.0 because
  whitespace is ignored.
- Codepoints, not grapheme clusters and not bytes. Bangla and emoji
  count one per codepoint.
- Pick the metric deliberately: `jaro_winkler` for names/short
  tokens with prefixes, `levenshtein` for edit counts,
  `sorensen_dice` for longer text overlap, `damerau_levenshtein`
  when transpositions should cost 1 and the triangle inequality
  matters. Blood std also has `std.text.damerau_levenshtein(a, b, cap)`
  for a capped distance only.
- Quadratic time/memory on long strings; keep inputs word/short-text
  sized.
- Example/test data must be clearly fake. Docs and examples in
  English.
