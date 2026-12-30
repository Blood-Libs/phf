# Third-Party Notices and Attribution

This package (`phf`) is an independent, clean-room implementation of minimal perfect hash
function (PHF) generation (CHD), O(1) zero-allocation lookup containers, compact zero-copy
binary table serialization (`PhfBytesTable`), and Blood `const` code generation written in
pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero external dependencies, compatible with
native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `rust-phf/rust-phf`
- **Repository:** <https://github.com/rust-phf/rust-phf>
- **Commit studied:** `91997063c15a9a8e2838887453d0f1bccbd98bfe`
- **Original License:** MIT
- **Original Copyright:** Copyright (c) 2014-2022 Steven Fackler, Yuki Okushi

API surface (`Map`, `Set`, `OrderedMap`, `OrderedSet`, `PhfHash`, `displace`, `get_index`,
CHD displacement generation, case-insensitive lookup patterns, code generation structure, and
test cases) was studied from `rust-phf/rust-phf` and re-implemented idiomatically in pure Blood.

## Algorithms & Specifications Implemented Clean-Room

- **SipHash-1-3 & SipHash-1-3-128** — Jean-Philippe Aumasson & Daniel J. Bernstein (2012),
  verified against all 64 official reference vectors (`len = 0..64`) plus boundary lengths
  `64`, `256`, and `257`.
- **CHD (Compress, Hash, and Displace)** — Djamal Belazzougui, Fabiano C. Botelho, and
  Martin Dietzfelbinger, *"Hash, Displace, and Compress"* (ESA 2009), implemented with
  `lambda = 5`, O(N) counting-sort bucket ordering, `u64` bitset slot occupancy, O(1)
  amortized singleton placement, and deterministic SplitMix64 seed retries.
- **SplitMix64** — Sebastiano Vigna (2015), public-domain 64-bit mixing PRNG used for
  deterministic CHD retry key derivation.
