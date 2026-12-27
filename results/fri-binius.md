# FRI-Binius / Plonky3 `p3-binary-pcs` Benchmark Results

Measurements of [Plonky3 `p3-binary-pcs`](https://github.com/Plonky3/Plonky3) (`BinaryPcs` over additive Cantor-domain Reed–Solomon with BaseFold-style folding, and `BooleanPcs` with bit-packing + FRI-Binius-style ring switching) for `k` from 20 to 30.

> **Naming & Protocol Note**: This codebase implements Binius/FRI-Binius techniques inside Plonky3 (`p3-binary-pcs`), rather than a standalone paper-exact FRI-Binius reference artifact.

## Setup & Parameters

- **Hardware & Runtime**: AMD EPYC 9754, 503 GiB RAM, 32 physical cores pinned to CPUs 0–31 (`RAYON_NUM_THREADS=32`); optimized release build (`target-cpu=native`, `parallel` feature enabled)
- **Field & Challenges**:
  - `BinaryPcs` (`gf32`, `gf64`, `gf128`): `BinaryField32`, `BinaryField64`, or `BinaryField128` base elements with `BinaryField128` challenges; `k` denotes `2^k` **base-field elements**.
  - `BooleanPcs` (`boolean`): `GF(2)` bits packed 128 per `BinaryField128` element (with ring switching and inner `BinaryPcs<BinaryField128, BinaryField128>`); `k` denotes `2^k` **bits** (i.e., `2^(k-7)` packed `GF(2^128)` elements).
- **Hash / Transcript**: `Keccak256Hash` Merkle tree (`MerkleTreeMmcs`) and `BinaryChallenger` (`HashChallenger<Keccak256Hash>`)
- **Security Target**: Target 100 bits (unique-decoding algebraic security bound via `BinaryPcsRegime` / `BooleanPcs::opening_security`, excluding hash/transcript collision resistance). Where `BinaryPcsConfig` rejects 100 bits, the highest accepted integer target `<= 100` is used and reported in `algebraic_bits` (dropping to `94.518` bits at `k = 30, rate = 1/2, PoW 8` and `94.444` bits at `PoW 0`). `BooleanPcs` reaches `100.44`–`102.39` algebraic bits (including ring switching).
- **Scheme Constants**: Code rates `1/2` and `1/4`; `pow_bits = 8` and `pow_bits = 0` for `BinaryPcs`, and `pow_bits = 0` for `BooleanPcs`; single-point opening at Boolean hypercube index `⌊2^k / 3⌋`.

## Measurement Methodology

- **Sampling**: 1 warmup followed by 3 measured runs per configuration; reported timings and proof sizes are **medians** across the 3 measured runs, and all 3 per-run raw measurements are recorded in [`fri-binius.csv`](fri-binius.csv) (`*_run1`, `*_run2`, `*_run3`).
- **Timing Scope**: `Commit` includes transcript observation; `Open` excludes commitment; `Prover` is the median of each sample's `Commit + Open` sum, so it may differ slightly from the sum of the displayed `Commit` and `Open` medians; `Verify` excludes replaying the commitment. `Peak RSS` is per-configuration process peak resident memory (including warmup and verification checks).
- **Proof Size**: Reported in KiB (`1 KiB = 1024 bytes`) rounded to 3 decimal places from `postcard` serialization of the `proof` object; **excludes** the separately transmitted commitment (and for `BooleanPcs`, also excludes the separately transmitted evaluation value).
- **Verification & Missing Values**: Every executed configuration passed verification and rejected corrupted claims. `—` denotes unmeasured runs skipped prior to execution due to predicted memory overflow (`SKIPPED_MEMORY` at `k = 30, rate = 1/4` for `BinaryPcs`, estimated at `685.4 GiB`, `708.3 GiB`, and `754.4 GiB` vs. `~428 GiB` safe machine limit).

## Results

### BinaryPcs — GF(2^32) base, GF(2^128) challenges (Rate 1/2, PoW 8)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.031 | 0.047 | 0.078 | 3.877 | 672.767 | 0.270 | 101.326 |
| 22 | 0.088 | 0.200 | 0.298 | 4.633 | 863.276 | 1.150 | 101.166 |
| 24 | 0.267 | 0.719 | 0.986 | 5.519 | 1098.293 | 4.676 | 100.659 |
| 26 | 1.031 | 2.786 | 3.815 | 6.309 | 1319.807 | 18.772 | 98.613 |
| 28 | 4.236 | 11.055 | 15.300 | 7.166 | 1578.516 | 75.123 | 96.566 |
| 30 | 17.367 | 44.517 | 61.916 | 8.107 | 1829.793 | 300.465 | 94.518 |

### BinaryPcs — GF(2^32) base, GF(2^128) challenges (Rate 1/4, PoW 8)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.054 | 0.084 | 0.127 | 2.821 | 497.352 | 0.560 | 101.446 |
| 22 | 0.135 | 0.327 | 0.476 | 3.408 | 644.479 | 2.307 | 101.117 |
| 24 | 0.521 | 1.260 | 1.774 | 3.863 | 771.117 | 9.295 | 99.557 |
| 26 | 2.094 | 5.005 | 7.067 | 4.750 | 927.559 | 37.243 | 97.535 |
| 28 | 8.350 | 19.848 | 28.198 | 5.055 | 1101.197 | 148.996 | 95.513 |
| 30 | — | — | — | — | — | — | — |

### BinaryPcs — GF(2^64) base, GF(2^128) challenges (Rate 1/2, PoW 8)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.034 | 0.069 | 0.103 | 3.852 | 672.987 | 0.285 | 101.326 |
| 22 | 0.089 | 0.178 | 0.264 | 4.631 | 870.802 | 1.196 | 101.166 |
| 24 | 0.283 | 0.706 | 0.984 | 5.508 | 1097.838 | 4.864 | 100.659 |
| 26 | 1.205 | 2.644 | 3.847 | 6.512 | 1318.451 | 19.511 | 98.613 |
| 28 | 4.493 | 10.478 | 14.958 | 7.163 | 1570.637 | 78.096 | 96.566 |
| 30 | 20.317 | 42.051 | 62.368 | 7.995 | 1814.600 | 312.483 | 94.518 |

### BinaryPcs — GF(2^64) base, GF(2^128) challenges (Rate 1/4, PoW 8)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.056 | 0.114 | 0.169 | 2.870 | 506.356 | 0.582 | 101.446 |
| 22 | 0.146 | 0.323 | 0.477 | 3.417 | 644.407 | 2.387 | 101.117 |
| 24 | 0.569 | 1.229 | 1.798 | 3.938 | 794.318 | 9.609 | 99.557 |
| 26 | 2.145 | 4.843 | 7.004 | 4.509 | 939.159 | 38.484 | 97.535 |
| 28 | 9.144 | 19.469 | 28.564 | 6.154 | 1079.356 | 153.977 | 95.513 |
| 30 | — | — | — | — | — | — | — |

### BinaryPcs — GF(2^128) base, GF(2^128) challenges (Rate 1/2, PoW 8)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.031 | 0.097 | 0.128 | 3.796 | 669.703 | 0.317 | 101.326 |
| 22 | 0.081 | 0.195 | 0.276 | 4.622 | 887.666 | 1.328 | 101.166 |
| 24 | 0.255 | 0.746 | 1.002 | 5.448 | 1097.096 | 5.355 | 100.659 |
| 26 | 1.119 | 2.922 | 4.041 | 6.301 | 1314.683 | 21.440 | 98.613 |
| 28 | 4.175 | 11.559 | 15.735 | 7.127 | 1567.655 | 85.778 | 96.566 |
| 30 | 17.106 | 46.552 | 63.671 | 8.107 | 1855.476 | 343.119 | 94.518 |

### BinaryPcs — GF(2^128) base, GF(2^128) challenges (Rate 1/4, PoW 8)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.038 | 0.102 | 0.141 | 2.837 | 503.599 | 0.623 | 101.446 |
| 22 | 0.136 | 0.366 | 0.498 | 3.339 | 635.686 | 2.552 | 101.117 |
| 24 | 0.501 | 1.307 | 1.807 | 3.799 | 780.068 | 10.248 | 99.557 |
| 26 | 2.379 | 5.237 | 7.616 | 4.539 | 944.567 | 40.994 | 97.535 |
| 28 | 8.555 | 21.016 | 29.593 | 5.087 | 1115.980 | 163.993 | 95.513 |
| 30 | — | — | — | — | — | — | — |

### BinaryPcs — GF(2^32) base, GF(2^128) challenges (Rate 1/2, PoW 0)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.032 | 0.058 | 0.091 | 4.075 | 719.097 | 0.275 | 101.216 |
| 22 | 0.084 | 0.200 | 0.281 | 4.888 | 922.263 | 1.148 | 101.067 |
| 24 | 0.271 | 0.823 | 1.085 | 5.891 | 1179.191 | 4.674 | 100.589 |
| 26 | 1.032 | 2.965 | 3.984 | 6.704 | 1419.037 | 18.773 | 98.541 |
| 28 | 4.021 | 11.236 | 15.257 | 7.863 | 1677.760 | 75.119 | 96.493 |
| 30 | 17.527 | 44.466 | 61.929 | 8.661 | 1961.042 | 300.479 | 94.444 |

### BinaryPcs — GF(2^32) base, GF(2^128) challenges (Rate 1/4, PoW 0)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.051 | 0.076 | 0.127 | 2.996 | 538.208 | 0.560 | 100.943 |
| 22 | 0.132 | 0.353 | 0.495 | 3.586 | 682.884 | 2.307 | 100.704 |
| 24 | 0.549 | 1.393 | 1.923 | 4.170 | 839.939 | 9.294 | 99.642 |
| 26 | 1.982 | 5.166 | 7.166 | 4.839 | 1009.907 | 37.247 | 97.621 |
| 28 | 7.969 | 20.071 | 28.041 | 5.379 | 1187.872 | 148.995 | 95.599 |
| 30 | — | — | — | — | — | — | — |

### BinaryPcs — GF(2^64) base, GF(2^128) challenges (Rate 1/2, PoW 0)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.033 | 0.067 | 0.100 | 4.040 | 718.299 | 0.285 | 101.216 |
| 22 | 0.093 | 0.202 | 0.292 | 4.971 | 939.478 | 1.203 | 101.067 |
| 24 | 0.292 | 0.767 | 1.082 | 5.878 | 1178.835 | 4.862 | 100.589 |
| 26 | 1.220 | 2.799 | 4.019 | 6.705 | 1417.125 | 19.517 | 98.541 |
| 28 | 4.510 | 10.638 | 15.144 | 7.732 | 1702.531 | 78.094 | 96.493 |
| 30 | 19.559 | 42.541 | 62.123 | 8.643 | 1954.491 | 312.461 | 94.444 |

### BinaryPcs — GF(2^64) base, GF(2^128) challenges (Rate 1/4, PoW 0)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.057 | 0.098 | 0.147 | 3.027 | 538.382 | 0.580 | 100.943 |
| 22 | 0.149 | 0.365 | 0.524 | 3.627 | 689.696 | 2.386 | 100.704 |
| 24 | 0.563 | 1.388 | 1.949 | 4.211 | 850.771 | 9.610 | 99.642 |
| 26 | 2.255 | 5.077 | 7.352 | 4.764 | 1007.222 | 38.486 | 97.621 |
| 28 | 9.331 | 19.707 | 29.096 | 5.392 | 1194.426 | 153.980 | 95.599 |
| 30 | — | — | — | — | — | — | — |

### BinaryPcs — GF(2^128) base, GF(2^128) challenges (Rate 1/2, PoW 0)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.029 | 0.086 | 0.115 | 4.029 | 716.233 | 0.316 | 101.216 |
| 22 | 0.089 | 0.215 | 0.303 | 4.930 | 938.390 | 1.323 | 101.067 |
| 24 | 0.271 | 0.834 | 1.105 | 5.831 | 1177.153 | 5.355 | 100.589 |
| 26 | 1.215 | 3.113 | 4.345 | 6.691 | 1419.749 | 21.436 | 98.541 |
| 28 | 4.204 | 11.764 | 15.970 | 7.620 | 1685.253 | 85.772 | 96.493 |
| 30 | 16.931 | 46.507 | 63.438 | 8.669 | 1984.378 | 343.116 | 94.444 |

### BinaryPcs — GF(2^128) base, GF(2^128) challenges (Rate 1/4, PoW 0)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.047 | 0.102 | 0.149 | 3.025 | 545.809 | 0.626 | 100.943 |
| 22 | 0.140 | 0.395 | 0.532 | 3.516 | 678.341 | 2.550 | 100.704 |
| 24 | 0.518 | 1.485 | 1.999 | 4.164 | 844.442 | 10.246 | 99.642 |
| 26 | 2.221 | 5.410 | 7.676 | 4.754 | 1021.392 | 40.996 | 97.621 |
| 28 | 8.688 | 21.182 | 29.925 | 5.399 | 1197.831 | 163.998 | 95.599 |
| 30 | — | — | — | — | — | — | — |

### BooleanPcs — GF(2) bits packed into GF(2^128) (Rate 1/2, PoW 0)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.002 | 0.003 | 0.005 | 1.889 | 220.215 | 0.006 | 102.098 |
| 22 | 0.005 | 0.006 | 0.011 | 2.435 | 330.060 | 0.004 | 102.096 |
| 24 | 0.010 | 0.016 | 0.025 | 3.085 | 461.446 | 0.018 | 102.087 |
| 26 | 0.020 | 0.053 | 0.073 | 3.857 | 640.053 | 0.149 | 102.052 |
| 28 | 0.057 | 0.093 | 0.149 | 4.644 | 842.932 | 0.654 | 101.918 |
| 30 | 0.153 | 0.324 | 0.474 | 5.544 | 1069.032 | 2.678 | 101.480 |

### BooleanPcs — GF(2) bits packed into GF(2^128) (Rate 1/4, PoW 0)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) | Algebraic Bits |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.004 | 0.005 | 0.009 | 1.555 | 184.332 | 0.002 | 102.387 |
| 22 | 0.006 | 0.008 | 0.014 | 1.881 | 258.246 | 0.004 | 102.381 |
| 24 | 0.014 | 0.016 | 0.030 | 2.347 | 356.563 | 0.062 | 102.360 |
| 26 | 0.029 | 0.051 | 0.080 | 2.877 | 487.749 | 0.308 | 102.275 |
| 28 | 0.091 | 0.179 | 0.267 | 3.424 | 611.020 | 1.269 | 101.980 |
| 30 | 0.278 | 0.624 | 0.901 | 3.994 | 765.188 | 5.110 | 100.437 |
## Scheme-Specific Parameters & Notes

- **Input size comparability**: Under the same `k`, `gf32`, `gf64`, and `gf128` represent `2^k` field elements (`4·2^k`, `8·2^k`, and `16·2^k` bytes respectively), whereas `boolean` represents `2^k` bits (`2^(k-3)` bytes, packed into `2^(k-7)` `GF(2^128)` elements). Do not compare `BinaryPcs` and `BooleanPcs` directly at equal `k` without accounting for input byte size.
- **Skipped runs (`SKIPPED_MEMORY`)**: `gf32-rate-1/4`, `gf64-rate-1/4`, and `gf128-rate-1/4` at `k = 30` were skipped before running based on `k = 28` peak memory extrapolation (`685.4 GiB`, `708.3 GiB`, `754.4 GiB` > `~428 GiB` safe limit), rather than failing with a runtime OOM crash.
- **Queries & configured targets**: Per-configuration `queries`, `pow_bits`, `configured_bits`, `algebraic_bits`, `status`, and per-run raw metrics are recorded in [`fri-binius.csv`](fri-binius.csv).
