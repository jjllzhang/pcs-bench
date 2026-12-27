# ERA Benchmark Results

Measurements of ERA using the [anonymous artifact provided with the paper](https://anonymous.4open.science/r/agnostir-F3B4/).

## Setup & Parameters

- **Hardware & Runtime**: AMD EPYC 9754, 503 GiB RAM, 32 threads
- **Field**: secp256k1 scalar field
- **Hash / Transcript**: BLAKE3-256
- **Security Target**: Conditional 100-bit

## Measurement Methodology

- **Sampling**: 1 warmup followed by 3 measured samples; `Commit`, `Open`, `Prover`, `Verify`, and `Proof` are **medians** across the 3 measured runs, and all 3 per-run raw measurements are recorded in [`era.csv`](era.csv) (`*_run1`, `*_run2`, `*_run3`).
- **Timing Scope**: `Setup` (parameter/encoding precomputation) is reported separately ahead of `Commit`. `Open` measures the evaluation-opening proof generation phase. `Prover` is the median of each sample's `Commit + Open` sum, so it may differ slightly from the sum of the displayed `Commit` and `Open` medians.
- **Proof Size**: Reported in KiB (`1 KiB = 1024 bytes`) rounded to 3 decimal places; **excludes** the commitment (fixed at 32 bytes in every configuration).
- **Verification**: All measured samples passed verification. `Peak RSS` is process peak resident memory in GiB.

## Results

`k` denotes the number of multilinear variables (`2^k` field elements).

| k | Setup (s) | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.967 | 0.114 | 0.144 | 0.258 | 61.503 | 2662.914 | 0.56 |
| 22 | 0.968 | 0.232 | 0.364 | 0.593 | 71.663 | 3916.820 | 1.28 |
| 24 | 0.970 | 0.791 | 1.255 | 2.047 | 104.516 | 8932.633 | 4.13 |
| 26 | 0.968 | 2.888 | 4.336 | 7.224 | 249.022 | 28996.664 | 15.03 |
| 28 | 4.500 | 15.458 | 16.537 | 32.018 | 1171.556 | 39591.195 | 58.80 |
| 30 | 4.506 | 59.809 | 65.731 | 125.540 | 1335.004 | 59174.289 | 231.73 |

## Scheme-Specific Parameters & Notes

Per-`k` protocol parameters:
- `row_log2`: `log2` of the row length in the 2D polynomial matrix layout (`2^row_log2` elements per row).
- `rows`: number of rows in the 2D polynomial matrix.
- `eta`: ERA protocol batching/folding parameter for the chosen matrix shape.
- `Assumed Distance`: assumed relative minimum distance of the underlying code.
- `Queries`: number of Merkle/codeword queries sampled by the verifier.
- `Commitment (B)`: commitment size in bytes (32-byte Merkle root, excluded from `Proof (KiB)`).

| k | row_log2 | rows | eta | Assumed Distance | Queries | Commitment (B) |
|---:|---:|---:|---:|---:|---:|---:|
| 20 | 16 | 16 | 4 | 0.22037 | 836 | 32 |
| 22 | 16 | 64 | 6 | 0.22037 | 836 | 32 |
| 24 | 16 | 256 | 8 | 0.22037 | 836 | 32 |
| 26 | 16 | 1024 | 10 | 0.22037 | 836 | 32 |
| 28 | 20 | 256 | 8 | 0.225055 | 816 | 32 |
| 30 | 20 | 1024 | 10 | 0.225055 | 816 | 32 |
