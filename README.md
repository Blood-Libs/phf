# phf

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/phf/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/phf/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/phf@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/phf/](https://blood-libs.github.io/phf/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.052 ms | 0.071 ms | **Blood 1.35× faster** |
| WASM32 `Oz` gz | 15.9 KiB | 12.2 KiB | +31% |
| Native ELF / RSS | 172.9 KiB / 1880 KiB | 318.4 KiB / 2220 KiB | -46% ELF |
| LLVM Tests | 32/32 passed (0.86s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` **Minimal Perfect Hash Function (PHF)** toolkit inspired by [`rust-phf/rust-phf`](https://github.com/rust-phf/rust-phf): deterministic **CHD (Compress-Hash-Displace)** table generator, branchless **SipHash-1-3** hash engine, **O(1) zero-allocation** runtime maps/sets (`PhfMap`, `PhfSet`, `OrderedPhfMap`, `OrderedPhfSet`, `AsciiCaseInsensitiveMap`, `TypedPhfMap`), compact **zero-copy binary format** (`PhfBytesTable`), and Blood **`const` source code generator** (`emit_blood_const_table`).

- **`caps: []` and `0 unsafe`** — 100% pure, zero host capabilities, zero external dependencies (only `std`), runs on native LLVM, Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Zero-allocation O(1) hot paths** — every lookup (`PhfMap.get_bytes`/`get_str`, `PhfSet.contains`, `OrderedPhfMap.get_str`/`get_index`, `AsciiCaseInsensitiveMap.get_str`, `TypedPhfMap.get`, and direct-on-`[u8]` `PhfBytesTable.lookup`/`lookup_u64`/`lookup_value_bytes`) performs **1 SipHash-1-3 + 1 `disps` read + 1 key comparison** with **zero probing, zero chains, and zero heap allocations**, verified under `@budget(max_heap_allocs: 0)`.
- **Flat-arena key storage** — all string/byte keys sit in a single contiguous `Vec<u8>` indexed by `(offset, len)` spans, eliminating per-key heap fragmentation and keeping lookups cache-local.
- **SWAR ASCII case-insensitive hashing & comparison** — lowercases 8 bytes per `u64` word branchlessly without modifying UTF-8 non-ASCII bytes (`>= 0x80`).

## Installation

```sh
blood pkg add github:Blood-Libs/phf@v0.2.0
```

## Quick Start

### Static O(1) Map & Set (`PhfMap<V>`, `PhfSet`)

```blood
let methods: phf.PhfMap<u32> = phf.PhfMap.from_entries([
    ("GET", 1u32),
    ("POST", 2u32),
    ("PUT", 3u32),
    ("DELETE", 4u32),
])?

assert methods.get_str_cloned("POST") == .Some(2u32)
assert methods.get_bytes(b"DELETE") is .Some(4u32)
assert methods.get_str("PATCH").is_none()

let keywords: phf.PhfSet = phf.PhfSet.from_strs(["fn", "let", "pub", "match"])?
assert keywords.contains("match")
assert !keywords.contains("class")
```

### Order-Preserving Map & Set (`OrderedPhfMap<V>`, `OrderedPhfSet`)

```blood
let om: phf.OrderedPhfMap<i32> = phf.OrderedPhfMap.from_entries([
    ("foo", 10i32),
    ("bar", 11i32),
    ("baz", 12i32),
])?

assert om.get_index("foo") == .Some(0u32)
assert om.get_index("baz") == .Some(2u32)
assert om.index(1u64)? == .Some(("bar", 11i32))
```

### Zero-Alloc ASCII Case-Insensitive Map (`AsciiCaseInsensitiveMap<V>`)

```blood
let headers: phf.AsciiCaseInsensitiveMap<u32> = phf.AsciiCaseInsensitiveMap.from_entries([
    ("Content-Type", 1u32),
    ("Authorization", 2u32),
    ("X-Forwarded-For", 3u32),
])?

assert headers.get_str_cloned("content-type") == .Some(1u32)
assert headers.get_str_cloned("CONTENT-TYPE") == .Some(1u32)
assert headers.contains_key("x-forwarded-for")
```

### Zero-Copy Binary Table (`PhfBytesTable`)

Serialize any `PhfSet`, `PhfMap<u64>`, `PhfMap<str>`, or `AsciiCaseInsensitiveMap<{u64, str}>` into a single contiguous `"PHF1"` byte buffer and query directly on `[u8]` with **zero deserialization and zero heap allocations**:

```blood
let m: phf.PhfMap<u64> = phf.PhfMap.from_entries([("alpha", 100u64), ("beta", 200u64)])?
let raw: Vec<u8> = phf.PhfBytesTable.encode_u64_map(m)

// Zero-copy, zero-alloc lookup directly over `[u8]`
assert phf.PhfBytesTable.lookup_u64_str(raw.view_of(), "beta") == .Some(200u64)
assert phf.PhfBytesTable.lookup_u64_str(raw.view_of(), "missing") == .None
```

### Pure Blood `const` Code Generator (`emit_blood_const_table`)

```blood
let src: str = phf.emit_blood_const_table(
    "HTTP_METHODS",
    ["GET", "POST", "PUT", "DELETE"],
    ["1u32", "2u32", "3u32", "4u32"],
    "u32",
)?
// Produces `pub const HTTP_METHODS_KEY`, `_DISPS`, `_KEYS`, `_VALUES`, and `pub fn HTTP_METHODS_get(k: str) -> Option<u32>`
```

### Direct CHD Generation & SipHash-1-3 Primitives

```blood
let keys: [u64; 4] = [10u64, 20u64, 30u64, 40u64]
let state: phf.HashState = phf.generate_hash(keys, phf.DEFAULT_SEED)?
let h: phf.Hashes = phf.siphash13_for_u64(state.key, 30u64)
let slot: u32 = phf.get_index(h, state.disps.view_of(), state.map.len())
assert state.map[slot.to_u64()] == 2u32
```

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | `PhfError` enum (`DuplicateKey`, `GenerationFailed`, `LengthMismatch`, `TooManyKeys`, `InvalidMagic`, `UnsupportedVersion`, `TruncatedInput`, `CorruptTable`, `InvalidUtf8`) + `.format()` |
| `hash.blood` | Pure branchless `@overflow(wrap)` SipHash-1-3 & SipHash-1-3-128, `SipHasher13`, `Hashes`, `split_hash`, `displace`, `get_index`, SWAR ASCII lowercasing, `AsciiCaseInsensitive`, `UncasedStr`, and `PhfHash` trait |
| `generator.blood` | Deterministic Belazzougui-Botelho-Dietzfelbinger CHD solver (`DEFAULT_LAMBDA = 5`), O(N) counting sort, `u64` bitset occupancy, O(1) singleton placement, SplitMix64 retries, and O(N log N) zero-clone duplicate detection |
| `map.blood` | `PhfMap<V>` (flat-arena O(1) map), `AsciiCaseInsensitiveMap<V>`, and generic `TypedPhfMap<K, V>` |
| `set.blood` | `PhfSet` with O(1) `contains`/`get_index`/`get_key_bytes` and zero-alloc `is_disjoint`/`is_subset`/`is_superset` |
| `ordered.blood` | `OrderedPhfMap<V>` and `OrderedPhfSet` preserving declaration order via `idxs: Vec<u32>` |
| `codec.blood` | Compact `"PHF1"` binary table codec (`PhfBytesTable`) with direct zero-copy `[u8]` lookups and exhaustive validation |
| `codegen.blood` | Pure Blood source emitter (`emit_blood_const_table`, `emit_blood_const_set`, `emit_blood_const_bytes_table`) |

## Parity Matrix vs Upstream `rust-phf`

| Feature | `rust-phf/rust-phf` | `Blood-Libs/phf` | Notes |
|---|---|---|---|
| SipHash-1-3 engine (`HashKey = u64` -> `(key, 0)`, `split_hash`, `displace`, `get_index`) | `phf_shared` (classic SipHash-1-3) | Yes (`hash.blood`) | Verified against all 64 official Aumasson-Bernstein vectors (`0..64`) + `64`/`256`/`257` |
| `PhfHash` trait for bytes, `str`, integers, `bool`, uncased strings | Yes | Yes (`[u8]`, `Vec<u8>`, `Bytes`, `str`, `bool`, `u8..u64`, `i8..i64`, `AsciiCaseInsensitive`, `UncasedStr`) | Little-endian architecture-independent hashing |
| CHD generator (Belazzougui-Botelho-Dietzfelbinger) | `phf_generator` | Yes (`generator.blood`, `DEFAULT_LAMBDA = 5`) | O(N) counting sort, `u64` bitset, O(1) singleton path, SplitMix64 retries |
| Duplicate key detection | `phf_codegen` panic | Explicit `PhfError.DuplicateKey` | Non-panicking O(N log N) zero-clone duplicate check |
| Immutable O(1) `Map<V>` & `Set` | `phf::Map`, `phf::Set` | `PhfMap<V>`, `PhfSet`, `TypedPhfMap<K, V>` | Flat contiguous key arena; `@budget(max_heap_allocs: 0)` lookups |
| Order-preserving `OrderedMap` & `OrderedSet` | `phf::OrderedMap`, `phf::OrderedSet` | `OrderedPhfMap<V>`, `OrderedPhfSet` | `idxs: Vec<u32>` indirection, O(1) `get_index` and `index(i)` |
| ASCII case-insensitive lookup | `unicase` / `uncased` features | Built-in `AsciiCaseInsensitiveMap<V>` + `UncasedStr` | Zero-alloc SWAR 8-byte lowercase hashing & comparison |
| Zero-copy binary table format | Not in upstream | Built-in `PhfBytesTable` (`"PHF1"`) | Direct `[u8]` lookup without deserialization or allocation |
| Source code generation | `phf_codegen` (`build.rs`) | `emit_blood_const_table` / `_set` / `_bytes_table` | Emits valid Blood `v0.0.26` `pub const` arrays + lookup fn |
| Compile-time proc macros (`phf_map!`) | `phf_macros` (Rust proc-macro) | Out of scope (use `emit_blood_const_*` or `PhfBytesTable`) | Blood has no Rust-style proc-macro runtime; codegen & binary tables fill this role |
| `BiMap` / `ptrhash` experimental backend | Optional / experimental in `0.14` | Planned for future release | Core CHD backend is stable and complete |

## Known Limitations

- **Compile-time proc macros:** Blood does not expose Rust-style procedural macros (`phf_map!`). Use `emit_blood_const_table` / `emit_blood_const_set` / `emit_blood_const_bytes_table` to generate static `pub const` tables, or embed a serialized `PhfBytesTable` `[u8]` buffer for zero-copy lookup.
- **Unicode full case folding:** `AsciiCaseInsensitiveMap`, `AsciiCaseInsensitive`, and `UncasedStr` perform fast ASCII case-insensitive folding (`'A'..'Z'` <-> `'a'..'z'`); non-ASCII UTF-8 bytes are compared verbatim.
- **32-bit slot capacity:** Tables hold up to `u32::MAX` entries and up to 4 GiB of concatenated key payload bytes per table.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`972069373805317851`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 54-phf Benchmark Workload (Minimal Perfect Hash CHD Build + O(1) Lookups)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.052 ms/call | 0.071 ms/call | **Blood 1.35× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1880 KiB | 2220 KiB | -15% |
| **Native ELF binary** (stripped release) | 172.9 KiB | 318.4 KiB | -46% |
| **Release build time** (cold) | 1.6s | 2.2s | 1.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.088 ms/call | 0.180 ms/call | **Blood 2.05× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 43.4 KiB / **18.0 KiB** | 40.2 KiB / 15.7 KiB | +15% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 33.0 KiB / **15.9 KiB** | 26.7 KiB / 12.2 KiB | +31% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=32 executed=32 passed=32 failed=0 skipped=0 refused=0` (0.86s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.35× faster natively** (`0.052 ms` vs `0.071 ms`) and **Blood is 2.05× faster in WASM32** (+31% `Oz` gz), with `0 unsafe`, `caps: []`, -46% native ELF, and -15% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream attribution and algorithm credits.
