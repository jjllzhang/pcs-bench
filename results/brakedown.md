# Brakedown Benchmark Results

Measurements of Brakedown (`SdigCode3`, Goldilocks base field) using the implementation in [lcpc](https://github.com/conroi/lcpc) (`brakedown_goldilocks_bench`), matching the 32-thread benchmark parameters from [ReedWeave](https://github.com/jjllzhang/ReedWeave/blob/master/results/Brakedown/goldilocks.csv).

## Setup & Parameters

- **Hardware & Runtime**: AMD EPYC 9754, 503 GiB RAM, 32 physical cores pinned to CPUs 0–31 (32 Rayon threads)
- **Field**: Goldilocks (`2^64 - 2^32 + 1`)
- **Hash / Transcript**: BLAKE3 Merkle hashing; Merlin Fiat–Shamir transcript
- **Security Target**: 100-bit configured security parameter (`lambda = 100`)
- **Scheme Constants**: `SdigCode3` (linear-time encodable sparse-matrix erasure code family) with nominal rate approximately `1 / 1.521` (exact rates vary slightly with integer matrix dimensions); `5151` column openings and `3` degree tests; deterministic input seed `0`

## Measurement Methodology

- **Sampling**: Each `k` runs in a separate process with 1 warmup followed by 3 measured samples; reported timings and proof sizes are **medians** across the 3 measured runs, and all 3 per-run raw measurements are recorded in [`brakedown.csv`](brakedown.csv) (`*_run1`, `*_run2`, `*_run3`).
- **Timing Scope**: Setup, input generation, Horner evaluation, and proof `bincode` serialization/deserialization are excluded from `Commit`, `Open`, and `Verify`. `Commit` measures commitment generation, `Open` measures evaluation proof generation, `Prover` is the median of each sample's `Commit + Open` sum (so it may differ slightly from the sum of the displayed `Commit` and `Open` medians), and `Verify` measures proof verification. `Peak RSS` is per-`k` process peak resident memory measured via `/usr/bin/time -v`.
- **Proof Size**: Reported in KiB (`1 KiB = 1024 bytes`) rounded to 3 decimal places from `bincode` serialization of `LcEvalProof`, matching the `lcpc` / ReedWeave reported opening proof size; **excludes** the separately supplied Merkle root commitment.
- **Verification**: Every measured sample passed verification and matched the independent Horner evaluation.

## Results

`k` denotes the number of multilinear variables (`2^k` polynomial coefficients).

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) |
|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.016 | 0.022 | 0.039 | 33.162 | 5631.969 | 0.06 |
| 21 | 0.029 | 0.031 | 0.060 | 45.359 | 6784.820 | 0.10 |
| 22 | 0.079 | 0.044 | 0.123 | 64.406 | 8165.203 | 0.16 |
| 23 | 0.154 | 0.063 | 0.217 | 90.394 | 10269.727 | 0.30 |
| 24 | 0.261 | 0.088 | 0.349 | 126.978 | 12990.219 | 0.54 |
| 25 | 0.510 | 0.132 | 0.640 | 183.233 | 17038.297 | 1.03 |
| 26 | 0.961 | 0.195 | 1.156 | 264.065 | 22479.312 | 1.96 |
| 27 | 1.838 | 0.333 | 2.171 | 376.498 | 30374.258 | 3.82 |
| 28 | 3.587 | 0.473 | 4.071 | 539.557 | 41256.258 | 7.42 |
| 29 | 8.227 | 0.773 | 9.004 | 775.044 | 56844.969 | 14.69 |
| 30 | 18.540 | 1.264 | 19.805 | 1106.636 | 78568.727 | 28.94 |
| 31 | 43.619 | 2.146 | 45.757 | 1662.256 | 109544.938 | 57.51 |
| 32 | 108.850 | 4.032 | 112.882 | 2356.123 | 153032.695 | 114.22 |
| 33 | 276.624 | 9.138 | 285.763 | 3443.327 | 214743.664 | 227.66 |
| 34 | 485.835 | 20.955 | 506.995 | 4976.772 | 301759.391 | 453.80 |

## Scheme-Specific Parameters & Notes

Exact `SdigCode3` outer-code rates for each `k`, where `Rate (exact)` is `message_length / codeword_length` (`k0 / n0`) determined by integer matrix dimensions and `Rate (decimal)` is its floating-point value:

| k | Rate (exact) | Rate (decimal) |
|---:|---:|---:|
| 20 | `42432/64540` | 0.657453 |
| 21 | `60007/91271` | 0.657460 |
| 22 | `84863/129077` | 0.657460 |
| 23 | `120014/182542` | 0.657460 |
| 24 | `169725/258152` | 0.657461 |
| 25 | `240027/365082` | 0.657461 |
| 26 | `339450/516304` | 0.657461 |
| 27 | `480054/730163` | 0.657461 |
| 28 | `678899/1032606` | 0.657462 |
| 29 | `960108/1460325` | 0.657462 |
| 30 | `1357798/2065211` | 0.657462 |
| 31 | `1920216/2920649` | 0.657462 |
| 32 | `2715596/4130422` | 0.657462 |
| 33 | `3840432/5841298` | 0.657462 |
| 34 | `5431191/8260842` | 0.657462 |
