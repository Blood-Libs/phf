# Changelog

All notable changes to `phf` (Blood) are documented in this file.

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
