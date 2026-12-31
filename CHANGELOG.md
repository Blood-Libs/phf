# Changelog

All notable changes to `phf` (Blood) are documented in this file.

## [0.2.0] - 2026-12-31

### Performance
- **64-Way SWAR Circular-Bitset CHD Solver (`generator.blood`):**
  - Replaced sequential `d2` scalar probing (which performed ~225,000 hardware `%` divisions on 1,200 keys) with a circular doubled `free_bits` bitset testing 64 candidate `d2` slots per bitwise `AND` (`load_window64`), with pure-register fast path for `b_len == 2`, stack `[u32; 32]` fast path for `3 <= b_len <= 32`, and O(1) `trailing_zeros` singleton placement.
  - Lowered `DEFAULT_LAMBDA` from `5` to `3` (matching upstream `rust-phf`) with power-of-two bucket counts (`choose_buckets_len`, capped at `2^22`), replacing bucket `% disps.len` with a single-cycle `g & mask` across both build and lookup.
  - Eliminated the redundant duplicate-detection SipHash pass, `(u64, u64)` pair allocation, and O(N log N) `sort_unstable_by` closure sort by verifying identical 64-bit hashes inline within attempt-0 buckets (with cold fallback for theoretical `2^-64` collisions).
  - Stack-allocated bucket metadata (`counts`, `starts`, `order`) and `free_bits` for `n <= 1536` (~6.5 KiB total, WASM32-safe), fused prefix-sum with bucket-size histogram, skipped empty buckets in counting sort, and wrote directly into pre-sized slices (0 capacity-check branches, 100% BIR loop-proved).
- **Division-Free O(1) Runtime Lookups & Zero-Alloc Value Permutation (`hash.blood`, `map.blood`, `ordered.blood`, `codec.blood`):**
  - Replaced hardware `%` divisions in `PhfMap`, `AsciiCaseInsensitiveMap`, `OrderedPhfMap`, `TypedPhfMap`, and CHD generation with Lemire's exact 2-instruction `fastmod` (`mul` + `mul_hi`) plus single-cycle power-of-two bitmasking for `disps.len`.
  - Specialized `siphash13_u64_k0` and `siphash13_u64` with `@inline(always)` `@overflow(wrap)`, peeled straight-line blocks for `8..23` B keys, single overlapping `load_u64_le(bytes, n - 8)` branchless tail, inline SipRound arithmetic (depth-1 cross-shard `@inline(always)` mirror), and 0 bounds checks.
  - Added `fast_eq_at` zero-subslice overlapping `u64` key comparison (2–4 loads for `8..=32` B keys) and hoisted all 4 slice views in `PhfMap.get_bytes_cloned` / `get_index_bytes` for full LLVM LICM hoisting.
  - Replaced `permute_values_move`'s `Vec<Option<V>>` + `Vec<V>` double allocation with zero-allocation in-place cycle permutation (`permute_values_in_place` using `std.Vec.swap` + stack `[u64; 32]` visited bitset for `n <= 2048`), and fused key-length summation into attempt-0 hashing.
  - Achieved 0 `CHECKED` bounds/overflow traps across `hash.blood`, `generator.blood`, `map.blood`, `ordered.blood`, `set.blood`, and `codegen.blood` (`blood profile phf --prove`).

## [0.1.0] - 2026-12-30

### Added
- **Pure SipHash-1-3 Hash Engine (`hash.blood`):**
  - Branchless, `@overflow(wrap)` `siphash13_u64`, `siphash13_128`, `siphash13`, `siphash13_str`, `siphash13_for_u64`, and streaming `SipHasher13`.
  - `phf_shared`-compatible `Hashes { g, f1, f2 }`, `split_hash`, `displace(f1, f2, d1, d2)`, and `get_index`.
  - Branchless SWAR 8-bytes-at-a-time ASCII case-insensitive hashing (`siphash13_ascii_lower`) and equality (`eq_ignore_ascii_case_bytes`).
  - `PhfHash` trait implemented for `[u8]`, `Vec<u8>`, `std.bytes.Bytes`, `str`, `bool`, `u8..u64`, `i8..i64`, `AsciiCaseInsensitive`, and `UncasedStr`.
- **Deterministic CHD Generator (`generator.blood`):**
  - Belazzougui-Botelho-Dietzfelbinger CHD (`DEFAULT_LAMBDA = 5`) with flat bucket buffers, O(N) stable counting sort by descending bucket size, `u64` bitset occupancy tracking, O(1) amortized singleton placement via `trailing_zeros`, and SplitMix64 deterministic retry loop.
  - Explicit O(N log N) zero-key-clone duplicate detection (`PhfError.DuplicateKey`).
  - `generate_hash`, `generate_bytes`, `generate_strs`, `generate_ascii_ci_strs`, `generate_keys`, and `*_seeded` variants supporting `0`, `1`, and thousands of keys.
- **Zero-Allocation O(1) Runtime Containers (`map.blood`, `set.blood`, `ordered.blood`):**
  - `PhfMap<V>` with contiguous flat-arena key storage (`get_bytes`, `get_str`, `contains_key`, `get_index`, `iter`, `for_each`, `keys`, `values`).
  - `PhfSet` with `contains`, `contains_bytes`, `get_index`, `get_key_bytes`, `is_disjoint`, `is_subset`, and `is_superset`.
  - `OrderedPhfMap<V>` and `OrderedPhfSet` preserving exact declaration order via `idxs: Vec<u32>` with O(1) `get_index` and `index`.
  - `AsciiCaseInsensitiveMap<V>` for zero-alloc HTTP header / SQL keyword / HTML tag lookups.
  - `TypedPhfMap<K, V>` for arbitrary `K: PhfHash + std.Eq` key types.
- **Zero-Copy Binary Table Codec & Blood Code Generator (`codec.blood`, `codegen.blood`):**
  - `PhfBytesTable` (`"PHF1"` format) for `PhfSet`, `PhfMap<u64>`, `PhfMap<str>`, and `AsciiCaseInsensitiveMap<{u64, str}>` with direct zero-copy, zero-alloc `[u8]` lookups and exhaustive corruption/truncation validation.
  - `emit_blood_const_table`, `emit_blood_const_set`, and `emit_blood_const_bytes_table` generating ready-to-paste Blood `v0.0.26` `pub const` tables and lookup functions.
- **Verification & Compliance:**
  - Comprehensive test suite covering all 64 official Aumasson-Bernstein SipHash-1-3 vectors, `rust-phf` container parity cases, `@budget(max_heap_allocs: 0)` proofs across every O(1) lookup hot path, malformed binary fuzzing, and `std.Tape` property tests proving minimal perfect bijection `0..N` with 100% hits and 0 false positives.
  - `caps: []`, `0 unsafe`, `0` external dependencies, GitHub Actions CI workflow, MIT `LICENSE`, and `NOTICE.md`.
