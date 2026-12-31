# NOTICE

`npy_tensor` (`Blood-Libs/npy-tensor`) is an independent, clean-room pure Blood
implementation of the NumPy `.npy` N-dimensional array/tensor binary format
(NEP-1 versions 1.0, 2.0, and 3.0: magic `\x93NUMPY`, Python literal dict header,
scalar and structured compound `dtype` descriptors, C-order and Fortran-order
strides/indexing, zero-allocation streaming readers, and canonical 64-byte-aligned
writer).

## Upstream Reference Studied

- **Project:** `npyz` (`ExpHP/npyz`)
- **Repository:** <https://github.com/ExpHP/npyz>
- **Repository Version & Commit SHA studied:** `v0.9.1` (`59f1b54aa45d3bb57b5a48837fb7c13d76dfbfb7`)
- **Rust crate benchmarked:** `npyz` `0.9.1` (crates.io, `default-features = false`)
- **Original Authors & Contributors:** Michael Lamparski (`diagonaldevice@gmail.com`),
  Pavel Potocek (`pavelpotocek@gmail.com`), and the `npyz` contributors
- **Original License:** MIT License

## Standards & Specifications Implemented

- **NumPy Enhancement Proposal 1 (NEP-1) — A Simple File Format for NumPy Arrays
  (Format Versions 1.0, 2.0, and 3.0):**
  `\x93NUMPY` magic, `u16_le` (v1.0) and `u32_le` (v2.0/v3.0) header lengths,
  ASCII (v1.0/v2.0) and UTF-8 (v3.0) Python literal dict headers (`'descr'`,
  `'fortran_order'`, `'shape'`), NumPy Array Interface `typestr` and structured
  field lists, C-contiguous vs Fortran-contiguous layouts, and 64-byte data alignment.
  <https://numpy.org/doc/stable/reference/generated/numpy.lib.format.html>

This repository contains no code copied verbatim from `npyz`; all Blood source
files are original implementations written to conform byte-for-byte with the
NumPy `.npy` (NEP-1) specification and are licensed under the MIT License
(see `LICENSE`).
