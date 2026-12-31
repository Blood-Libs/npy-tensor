# Changelog

All notable changes to `npy_tensor` (`Blood-Libs/npy-tensor`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Binary Primitives (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `NpyError` (35 variants covering magic, versions,
    header encoding, Python literal syntax/escapes, duplicate/unknown/missing keys, dtype/size/unit
    validation, overflow, bounds, bool/UCS-4 validation, and writer state).
  - Checked `u64` arithmetic (`checked_add_u64`, `checked_mul_u64`, `checked_shape_product`),
    endian-aware load/push helpers (`u16/u32/u64/i16/i32/i64/f32/f64`), decimal & Python string
    literal formatters, and zero-alloc `trim_trailing_nul`.
- **DType & TypeStr Codec (`dtype.blood`):**
  - `Endianness` (`<`, `>`, `|`, `=`), `TypeChar` (`b`, `i`, `u`, `f`, `c`, `S`/`a`, `U`, `V`,
    `M`, `m`, `O`), all 13 `TimeUnits`, and zero-alloc `@derive(Copy)` `TypeStr` parser/formatter.
  - Recursive structured `DType` (`Plain(TypeStr)` | `Record(Vec<Field>)` with
    `Field { name, dtype, shape }`), checked `item_bytes()`, `field_offset()`,
    `find_field_offset()`, and canonical `'descr'` serializer.
- **Header Parser & Zero-Alloc Fast-Path (`header.blood`):**
  - Full NEP-1 v1.0 (`u16_le` ASCII), v2.0 (`u32_le` ASCII), and v3.0 (`u32_le` UTF-8) parser.
  - Strict Python dict literal scanner supporting single/double quotes, `u` prefix, full escape
    sequences (`\'`, `\"`, `\\`, `\n`, `\r`, `\t`, `\xNN`, `\uNNNN`, `\UNNNNNNNN`, octal,
    line continuations), arbitrary key order, trailing commas, nesting depth guard (`32`), and
    rejection of missing/duplicate/unknown keys, bare `(N)` non-tuples, negative/overflowing dims,
    and trailing non-whitespace bytes.
  - Owned `NpyHeader` (arbitrary rank + structured dtypes), zero-alloc `@derive(Copy)`
    `PlainNpyView` fast-path (`rank <= 8`), `compute_strides`, `byte_strides`, and `index_flat`
    for both C-order and Fortran-order.
- **Typed Streaming Readers & Record Cursors (`reader.blood`):**
  - Zero-alloc `@derive(Copy)` streaming iterators: `F32Iter`, `F64Iter`, `I8Iter`..`I64Iter`
    (including `M8`/`m8`), `U8Iter`..`U64Iter`, `BoolIter` (strict `0`/`1` check), `Complex64Iter`,
    `Complex128Iter`, `ByteStrIter`, `UnicodeStrIter`, `UnicodeCodePointsIter`, `decode_unicode_str`,
    plus structured `RecordReader` and `RecordCursor`.
- **Canonical Writer (`writer.blood`):**
  - `NpyWriter` over `std.bytes.Bytes` with automatic v1.0 / v2.0 (`> 65535B` header) / v3.0
    (UTF-8 header) selection, mandatory 64-byte alignment (`(preamble + header_len) % 64 == 0`),
    optional forced version, typed scalar/slice/string/Unicode/raw-record writers, and strict
    element-count validation on `finish()`.
- **Verification Suite (`dtype_header_tests.blood`, `reader_writer_tests.blood`, `property_tests.blood`):**
  - 37 tests covering v1.0/v2.0/v3.0, every `TypeStr` & `TimeUnits`, 0-D / 1-D / multi-D / empty /
    high-rank tensors, C vs Fortran strides & indexing, nested structured records with sub-shapes,
    64-byte alignment, auto v2.0 (>65 KiB header) & v3.0 (UTF-8), strict error rejection,
    `@budget(max_heap_allocs: 0)` proofs across `PlainNpyView.parse`, all core scalar iterators,
    strings, Unicode, and `RecordReader`, plus `std.Tape` round-trip property and zero-trap fuzz tests.
