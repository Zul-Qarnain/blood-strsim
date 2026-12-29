# Contributing to blood-strsim

Thanks for your interest in contributing! Issues and pull requests
are welcome.

A star is appreciated — it helps this small project get
discovered — but it is not required to contribute or merge.

## Before you push

- Keep all example and test data obviously fake. Never commit real
  personal data.
- Run the full check suite and make sure it is green:

  ```sh
  blood check && blood lint && blood test
  blood run strsim.examples.did_you_mean.main
  ```

- Behaviour must keep matching Rust `strsim` 0.11.1 semantics,
  including edge cases. If you change behaviour, add or update tests
  (prefer the Rust crate's own vectors) and note it in
  `CHANGELOG.md`.
- Blood is pre-alpha: pin versions and expect breakage. This package
  is pinned to Blood 0.0.26 and declares `caps: []` — keep it that
  way; no host access.
- Write examples, tests and docs in English so everyone can follow.
