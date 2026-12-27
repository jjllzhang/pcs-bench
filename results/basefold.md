# BaseFold Benchmark Results

Measurements of the optimized mixed-field BaseFold implementation from [Quasar-Full](https://github.com/someone846/Quasar-Full) (derived from [plonkish_basefold](https://github.com/hadasz/plonkish_basefold)) using BLAKE3 Merkle hashing, shared Merkle multiproofs, fused base-field encoding/opening, and native release optimization.

## Setup & Parameters

- **Hardware & Runtime**: AMD EPYC 9754, 503 GiB RAM, 32 physical cores pinned to CPUs 0–31 (`taskset -c 0-31`, `RAYON_NUM_THREADS=32`); optimized release build (`target-cpu=native`, thin LTO, single codegen unit)
- **Field & Challenges**: Goldilocks base field (`2^64 - 2^32 + 1`) with cubic extension challenges, or M127 base field (`2^127 - 1`) with quadratic extension challenges
- **Hash / Transcript**: BLAKE3 Merkle hashing with shared Merkle multiproofs
- **Security Target**: Conditional ordinary knowledge soundness (`gamma = 2^-24`, query-error budget `2^-102`)
- **Scheme Constants**: Code rate `1/2`; base-code message length `64`, codeword length `128`. `RS` (Reed–Solomon) has minimum distance `65`; `QA` (Quasi-Abelian) uses the systematic code `(m, H diag(a / 64) H m)` where `H` is the 64×64 Walsh–Hadamard matrix and `diag(a / 64)` uses random nonzero base-field diagonal entries

## Measurement Methodology

- **Sampling**: 1 warmup followed by 3 measured samples per configuration in an isolated process; reported timings and proof sizes are **medians** across the 3 measured runs. `Prover` is the median of each sample's `Commit + Open` sum, so it may differ slightly from the sum of the displayed `Commit` and `Open` medians. All 3 raw per-run measurements are recorded in [`basefold.csv`](basefold.csv) (`*_run1`, `*_run2`, `*_run3`).
- **Timing Scope**: Setup, input generation, and external evaluation are excluded; transcript writing is included in `Open`. `Verify` measures proof verification against the commitment. `Peak RSS` is process peak resident memory (`/usr/bin/time -v`), not memory consumption for the timed prover stage alone.
- **Proof Size**: Reported in KiB (`1 KiB = 1024 bytes`) rounded to 3 decimal places; **includes** the commitment.
- **Verification & Missing Values**: Every measured sample passed verification. `—` denotes an unmeasured metric. `2^30` benchmarks were not run (linear extrapolation from `2^29` gives ~421 GiB for Goldilocks and ~561 GiB for M127 against the machine's 503 GiB RAM); QA odd exponents and QA `2^29` were not requested or measured.

## Results

`k` denotes the number of multilinear variables (`2^k` base-field polynomial evaluations).

### RS — Goldilocks (cubic extension)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) |
|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.022 | 0.041 | 0.063 | 25.789 | 1775.453 | 0.64 |
| 21 | 0.058 | 0.103 | 0.160 | 31.259 | 2192.070 | 1.04 |
| 22 | 0.094 | 0.141 | 0.234 | 36.539 | 2666.594 | 1.94 |
| 23 | 0.207 | 0.261 | 0.466 | 44.467 | 3229.227 | 3.67 |
| 24 | 0.395 | 0.495 | 0.891 | 51.374 | 3860.172 | 6.94 |
| 25 | 0.821 | 0.973 | 1.792 | 60.394 | 4618.805 | 13.67 |
| 26 | 1.731 | 1.922 | 3.656 | 72.551 | 5442.281 | 26.64 |
| 27 | 3.706 | 3.841 | 7.551 | 88.081 | 6433.086 | 53.06 |
| 28 | 8.457 | 7.587 | 16.043 | 103.146 | 7552.344 | 105.52 |
| 29 | 18.894 | 15.491 | 34.386 | 131.526 | 8823.227 | 210.60 |
| 30 | — | — | — | — | — | — |

### RS — M127 (quadratic extension)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) |
|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.044 | 0.043 | 0.087 | 18.305 | 1430.875 | 0.79 |
| 21 | 0.106 | 0.081 | 0.188 | 20.935 | 1698.688 | 1.27 |
| 22 | 0.233 | 0.150 | 0.383 | 24.104 | 1999.688 | 2.53 |
| 23 | 0.469 | 0.278 | 0.748 | 27.946 | 2318.812 | 4.73 |
| 24 | 0.924 | 0.534 | 1.458 | 31.029 | 2662.031 | 9.16 |
| 25 | 1.913 | 1.057 | 2.970 | 36.804 | 3069.969 | 17.84 |
| 26 | 4.018 | 2.081 | 6.123 | 45.117 | 3497.094 | 35.34 |
| 27 | 8.340 | 4.151 | 12.496 | 52.098 | 3995.844 | 70.27 |
| 28 | 19.632 | 8.612 | 28.244 | 59.958 | 4499.594 | 140.41 |
| 29 | 35.621 | 17.072 | 52.693 | 71.479 | 5071.250 | 280.49 |
| 30 | — | — | — | — | — | — |

### QA — Goldilocks (cubic extension)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) |
|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.026 | 0.055 | 0.077 | 49.741 | 2933.484 | 0.63 |
| 22 | 0.103 | 0.146 | 0.249 | 66.298 | 4554.188 | 1.93 |
| 24 | 0.381 | 0.511 | 0.892 | 95.597 | 6850.953 | 6.91 |
| 26 | 1.663 | 1.946 | 3.616 | 145.075 | 9983.766 | 26.68 |
| 28 | 8.104 | 7.622 | 15.691 | 209.370 | 14385.188 | 105.53 |
| 30 | — | — | — | — | — | — |

### QA — M127 (quadratic extension)

| k | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) | Peak RSS (GiB) |
|---:|---:|---:|---:|---:|---:|---:|
| 20 | 0.033 | 0.044 | 0.077 | 19.267 | 1511.562 | 0.74 |
| 22 | 0.179 | 0.149 | 0.326 | 26.544 | 2112.844 | 2.43 |
| 24 | 0.697 | 0.547 | 1.244 | 33.307 | 2866.281 | 9.10 |
| 26 | 3.209 | 2.092 | 5.300 | 47.050 | 3746.344 | 35.35 |
| 28 | 14.340 | 8.598 | 22.951 | 69.233 | 4832.000 | 140.38 |
| 30 | — | — | — | — | — | — |

## Scheme-Specific Parameters & Notes

`Distance` is a calculated conditional relative-distance lower bound, and `Queries` is a calculated query count rather than an empirical measurement of the actual minimum distance.

### RS — Goldilocks (cubic extension)

| k | Distance | Queries |
|---:|---:|---:|
| 20 | 0.28474760 | 844 |
| 21 | 0.27156425 | 893 |
| 22 | 0.25867736 | 945 |
| 23 | 0.24609858 | 1002 |
| 24 | 0.23383847 | 1062 |
| 25 | 0.22190666 | 1128 |
| 26 | 0.21031167 | 1198 |
| 27 | 0.19906095 | 1275 |
| 28 | 0.18816082 | 1357 |
| 29 | 0.17761652 | 1447 |
| 30 | 0.16743219 | 1544 |

### RS — M127 (quadratic extension)

| k | Distance | Queries |
|---:|---:|---:|
| 20 | 0.39139843 | 570 |
| 21 | 0.38383341 | 585 |
| 22 | 0.37631047 | 600 |
| 23 | 0.36883187 | 615 |
| 24 | 0.36140004 | 631 |
| 25 | 0.35401730 | 648 |
| 26 | 0.34668601 | 665 |
| 27 | 0.33940843 | 683 |
| 28 | 0.33218681 | 701 |
| 29 | 0.32502334 | 720 |
| 30 | 0.31792015 | 740 |

### QA — Goldilocks (cubic extension)

| k | Distance | Queries |
|---:|---:|---:|
| 20 | 0.15789557 | 1646 |
| 22 | 0.13932657 | 1885 |
| 24 | 0.12219796 | 2171 |
| 26 | 0.10654426 | 2511 |
| 28 | 0.09231348 | 2921 |
| 30 | 0.07946490 | 3416 |

### QA — M127 (quadratic extension)

| k | Distance | Queries |
|---:|---:|---:|
| 20 | 0.36872387 | 615 |
| 22 | 0.35391021 | 648 |
| 24 | 0.33930281 | 683 |
| 26 | 0.32491939 | 720 |
| 28 | 0.31077717 | 760 |
| 30 | 0.29689254 | 803 |

### Parameter selection

The query counts follow a conditional ordinary knowledge-soundness calculation. With `gamma = 2^-24` and query-error budget `2^-102`, the calculation sets `beta = 1 - delta + k*gamma` and `q = ceil(102 / -log2(beta))`, where `delta = min(J_gamma(J_gamma(Delta)), (Delta + k*gamma)/3) - 10^-6`, `J_gamma(x) = 1 - sqrt(1 - x*(1-gamma))`, and `Delta` is the calculated relative distance lower bound.

The resulting counts do not certify 100-bit PCS round-by-round knowledge soundness or Fiat–Shamir security. The recursive distance bound and its applicability to this implementation require independent justification. For QA, the calculation additionally assumes the imported random-base-code lower bounds `d0 >= 44` for Goldilocks and `d0 >= 62` for M127. The conditional error accounting does not include the probability of a bad QA base code, and the fixed benchmark seed does not itself certify its distance.

### Implementation and reproducibility notes

Both the RS and QA measurements use the same optimized mixed-field BaseFold implementation from `Quasar-Full` (commit `33a8afa`), build settings, and hardware; a 4-line local fix in `basefold/mixed.rs` aligns query-challenge squeezing after writing the terminal oracle so mixed opening matches `open_from_components` and `verify` (confirmed by the crate's own `goldilocks_cubic_commit_open_and_binding`, `m127_quadratic_commit_open_and_binding`, and wire-compatibility tests). Goldilocks RS uses an FFT bottom encoder, while M127 RS uses forward-difference / direct evaluation. The QA bottom encoder and verifier share the same sampled base-field diagonal (embedded into the challenge field for verification), using a fixed benchmark setup seed.
