# `npy_tensor` (`Blood-Libs/npy-tensor`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/npy-tensor/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/npy-tensor/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/npy-tensor@v0.1.0 --name npy_tensor`
> **Docs & Benchmarks:** [blood-libs.github.io/npy-tensor/](https://blood-libs.github.io/npy-tensor/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.042 ms | 0.105 ms | **Blood 2.49× faster** |
| WASM32 `Oz` gz | 8.0 KiB | 75.0 KiB | -89% |
| Native ELF / RSS | 154.8 KiB / 1600 KiB | 564.4 KiB / 2868 KiB | -73% ELF |
| LLVM Tests | 37/37 passed (0.89s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) zero-allocation binary codec for **NumPy `.npy` (NEP-1 v1.0, v2.0, v3.0)** —
magic `\x93NUMPY`, strict Python literal dict header parser, scalar & structured compound `DType`
descriptors (`<f4`, `>f8`, `<i1..i8`, `>i2..i8`, `<u1..u8`, `>u2..u8`, `|b1`, `<c8`, `<c16`,
`|S<n>`, `<U<n>`, `|V<n>`, `M8`/`m8`, `|O`, nested records & sub-shapes), C-order vs Fortran-order
strides & indexing, zero-allocation `PlainNpyView` + streaming typed iterators & `RecordReader`,
and canonical 64-byte-aligned `NpyWriter` — inspired by `ExpHP/npyz` (`npyz 0.9.1`, MIT).

- **Zero capabilities:** `caps: []`
- **Zero `unsafe` / zero `extern service`:** 100% pure Blood, zero external dependencies (`std` only)
- **Zero-allocation fast-path & streaming readers:** `PlainNpyView.parse`, `F32Iter`, `F64Iter`,
  `I8Iter`..`I64Iter`, `U8Iter`..`U64Iter`, `BoolIter`, `Complex64Iter`, `Complex128Iter`,
  `ByteStrIter`, `UnicodeStrIter`, `UnicodeCodePointsIter`, `RecordReader`, and `RecordCursor`
  proven `@budget(max_heap_allocs: 0)` in the Blood BIR VM
- **Universal targets:** Native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports)

## Modules

| Module | Scope |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `NpyError` (35 variants), checked `u64` arithmetic & shape products, endian-aware numeric load/push helpers, decimal & Python string literal formatters, trailing-NUL byte-string trimming |
| `dtype.blood` | `Endianness` (`<`, `>`, `\|`, `=`), `TypeChar` (`b`, `i`, `u`, `f`, `c`, `S`/`a`, `U`, `V`, `M`, `m`, `O`), `TimeUnits` (all 13 NumPy units), `@derive(Copy)` `TypeStr` zero-alloc parser & formatter, recursive structured `DType` (`Plain` \| `Record(Vec<Field>)` with `Field { name, dtype, shape }`), checked `item_bytes()`, `field_offset()`, `find_field_offset()`, and canonical `'descr'` writer |
| `header.blood` | `NpyVersion` (`1.0`/`2.0`/`3.0`), `Order` (`C`/`Fortran`), strict Python dict literal parser (single/double quotes, `u` prefix, `\xNN`/`\uNNNN`/`\UNNNNNNNN`/octal/line-continuation escapes, trailing commas, encoding validation ASCII vs UTF-8, duplicate/unknown/missing key rejection, nesting depth guard), full `NpyHeader`, zero-alloc `@derive(Copy)` `PlainNpyView` fast-path (`rank <= 8`), `compute_strides`, `index_flat` |
| `reader.blood` | Zero-alloc `@derive(Copy)` typed streaming iterators (`F32Iter`, `F64Iter`, `I8Iter`..`I64Iter`, `U8Iter`..`U64Iter`, `BoolIter` validating `0`/`1`, `Complex64Iter`, `Complex128Iter`, `ByteStrIter`, `UnicodeStrIter`, `UnicodeCodePointsIter`, `decode_unicode_str`) and structured `RecordReader` / `RecordCursor` |
| `writer.blood` | Canonical `NpyWriter` over `std.bytes.Bytes` with automatic NEP-1 version selection (`v1.0`, `v2.0` for `> 65535B` headers, `v3.0` for UTF-8 headers), mandatory 64-byte alignment (`(preamble + header_len) % 64 == 0`, `0x20` padding + `\n`), scalar & structured writing, and strict element-count verification on `finish()` |

## Feature Parity Matrix vs. `npyz 0.9.1`

| Capability | `npyz 0.9.1` (Rust) | `npy_tensor v0.1.0` (Blood) |
|---|---|---|
| NEP-1 `.npy` v1.0 (`u16_le`), v2.0 (`u32_le`), v3.0 (UTF-8) | Full | Full (strict ASCII on v1/v2, strict UTF-8 on v3) |
| Python dict literal parser (quotes, escapes, key order, commas) | `py_literal` + `HashMap` | Native zero-alloc scanner + structured recursive parser |
| `TypeStr` (`b/i/u/f/c/S/a/U/V/M/m/O`, `<`/`>`/`\|`/`=`, 13 `TimeUnits`) | Full (`<`, `>`, `\|`) | Full (`<`, `>`, `\|`, `=` native) |
| Structured compound dtypes, nested records & field sub-shapes | Full (`DType::Record` / `Array`) | Full (`DType.Record(Vec<Field>)` + `RecordReader`/`RecordCursor`) |
| C-order & Fortran-order strides + multi-D indexing | `strides()` (`Vec<u64>`) | `strides()`, `byte_strides()`, zero-alloc `PlainNpyView.strides()` & `index_flat()` |
| Strict `\|b1` validation (`0`/`1` only) & UCS-4 `<U<n>` validation | Yes | Yes (`InvalidBoolByte`, `InvalidUnicodeCodePoint`) |
| Canonical 64-byte-aligned writer with auto v1.0/v2.0/v3.0 | `NpyWriter` | `NpyWriter` (`std.bytes.Bytes`) |
| Zero-allocation parse + streaming read | Allocates `String`/`HashMap`/`Vec` per header | Proven `@budget(max_heap_allocs: 0)` end-to-end |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes (`default-features = false`) | Yes (`caps: []`, `0 unsafe`) |

## Quick Usage

### Zero-Allocation `.npy` Parse & Stream (`@budget(max_heap_allocs: 0)`)

```blood
@budget(max_heap_allocs: 0)
pub fn sum_f32_tensor(npy_bytes: [u8]) -> f32 fails { npy_tensor.NpyError } {
    let view: npy_tensor.PlainNpyView = npy_tensor.PlainNpyView.parse(npy_bytes)?
    let it: npy_tensor.F32Iter = view.f32_iter()?
    let acc: f32 = 0.0f32
    loop {
        let .Some(x) = it.next() else { break }
        acc = acc + x
    }
    acc
}
```

### Canonical 64-Byte-Aligned Writing & Round-Trip

```blood
let w: npy_tensor.NpyWriter = npy_tensor.NpyWriter.plain(
    npy_tensor.TypeStr.f64_be(),
    [2u64, 3u64],
    true, // Fortran-order
)?
w.write_f64_slice([1.0f64, 4.0f64, 2.0f64, 5.0f64, 3.0f64, 6.0f64])?
let raw: Vec<u8> = w.finish()?

let view: npy_tensor.PlainNpyView = npy_tensor.PlainNpyView.parse(raw.view_of())?
let idx: u64 = view.index_flat([1u64, 2u64])? // row 1, col 2 -> flat index 5
let val: f64 = view.f64_iter()?.get(idx)?    // 6.0
```

## Verification

```sh
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `npyz` 0.9.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`3923607611727427810`), ABBA interleaving, and `5×` liveness gates. Full harness and all 159 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 153-npy-tensor Benchmark Workload (NumPy `.npy` v1.0 & v2.0 Multi-DType Tensor Decode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.042 ms/call | 0.105 ms/call | **Blood 2.49× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1600 KiB | 2868 KiB | -44% |
| **Native ELF binary** (stripped release) | 154.8 KiB | 564.4 KiB | -73% |
| **Release build time** (cold) | 1.4s | 10.7s | 7.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.046 ms/call | 0.193 ms/call | **Blood 4.21× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 19.6 KiB / **8.2 KiB** | 297.5 KiB / 84.0 KiB | -90% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 17.7 KiB / **8.0 KiB** | 195.3 KiB / 75.0 KiB | -89% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=37 executed=37 passed=37 failed=0 skipped=0 refused=0` (0.89s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.49× faster natively** (`0.042 ms` vs `0.105 ms`) and **Blood is 4.21× faster in WASM32** (-89% `Oz` gz), with `0 unsafe`, `caps: []`, -73% native ELF, and -44% Peak RSS.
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

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
