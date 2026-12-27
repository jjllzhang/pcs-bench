# BrakingBase Benchmark Results

Measurements of [BrakingBase](https://github.com/arithmic/BrakingBase) for `k` (number of multilinear variables) from 20 to 30.

## Setup & Parameters

- **Hardware & Runtime**: AMD EPYC 9754, 503 GiB RAM, 32 Rayon threads
- **Field**: Goldilocks (`2^64 - 2^32 + 1`)
- **Hash / Transcript**: BLAKE2s-256
- **Security Target**: 100 bits

## Measurement Methodology

- **Sampling**: 1 setup and trim, followed by 1 warmup and 3 measured samples; `Commit`, `Open`, `Prover`, `Verify`, and `Proof` are reported **medians** across the 3 measured runs, and all 3 per-run raw measurements are recorded in [`brakingbase.csv`](brakingbase.csv) (`*_run1`, `*_run2`, `*_run3`).
- **Timing Scope**: `Setup` (encoding matrix and parameter precomputation) and `Trim` (instance-size matrix trimming/preprocessing) are reported separately ahead of `Commit`. `Commit` includes transcript write; `Verify` includes transcript creation and reads; polynomial generation and evaluation are untimed. `Prover` is the median of each sample's `Commit + Open` sum, so it may differ slightly from the sum of the displayed `Commit` and `Open` medians.
- **Proof Size**: Reported in KiB (`1 KiB = 1024 bytes`) rounded to 3 decimal places, converted from the total proof byte size reported by the benchmark; **includes** the commitment and evaluation.
- **Verification & Missing Values**: Every measured sample passed verification. `—` denotes an unreported metric. The run at `k = 30` failed due to insufficient memory.

## Results

`k` denotes the number of multilinear variables (`2^k` polynomial evaluations).

| k | Setup (s) | Trim (s) | Commit (s) | Open (s) | Prover (s) | Verify (ms) | Proof (KiB) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 20 | 1.302 | 0.204 | 0.021 | 0.929 | 0.950 | 37.580 | 8988.609 |
| 22 | 5.036 | 0.905 | 0.074 | 3.096 | 3.171 | 33.750 | 10360.859 |
| 24 | 19.083 | 3.641 | 0.382 | 11.549 | 11.933 | 35.507 | 12051.078 |
| 26 | 79.702 | 16.390 | 1.990 | 48.028 | 49.949 | 41.146 | 14168.859 |
| 28 | 331.614 | 80.222 | 10.369 | 190.736 | 201.105 | 110.736 | 16837.766 |
| 30 | — | — | — | — | — | — | — |

## Scheme-Specific Parameters & Notes

- No per-`k` coding or query-count parameters were separately reported for BrakingBase; `k = 30` failed with out-of-memory on the 503 GiB host.
