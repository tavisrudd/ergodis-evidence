# Exact phasor moments: Ergodis against FLINT (2026-12-14)

## Result

FLINT 3.5.0 computes the same exact moments with fewer instructions than
the Ergodis transform route. Ergodis loses to the matched FLINT arm
(`flint-base-tree`) at every measured point. Of the other FLINT arms, the
fat-GMP tree arm ties Ergodis at n = 512, M = 16 (1.0003 of its
instructions), and the whole-integer arm loses to Ergodis at the points
listed below.

- To the moments (setup, per-prime passes and lift), the matched FLINT arm
  (`flint-base-tree`: no fft_small, generic non-fat GMP) uses 0.22 to 0.38
  of the Ergodis instructions at eight of the nine points. At n = 512,
  M = 16 that arm uses 0.89, and the direct-power arm
  (`flint-base-direct`) uses 0.24. The best FLINT arm at each point uses
  0.21 to 0.29 (3.4 to 4.8 times fewer instructions).
- Through the reduced fractions, `flint-base-tree` uses 0.17 to 0.31 of the
  Ergodis instructions (0.17 to 0.19 at M = 1024), except 0.86 at n = 512,
  M = 16. Only the matched tree arm and the fat-GMP arm ran this stage.
- The FLINT build with AVX2 and fft_small (`flint-avx2-tree`) is
  20 to 25 per cent cheaper than the matched arm at M = 1024. Ergodis is
  built for baseline x86-64, so that arm is not the matched comparison.
- The whole-integer formulation (`fmpz_poly` power sums, `fmpq_poly`
  logarithm and exponential) is the only FLINT formulation that loses to
  Ergodis: at n = 512, M = 16 and at the M = 1024 points (except the AVX2
  build at n = 64, M = 1024). Its rows were recorded before the control
  moved the creation of its result series inside the timed forward stage;
  they were not rerun.
- Fraction reduction is the largest Ergodis stage: 20.5 to 30.2 G
  instructions at M = 1024 against 1.7 to 1.8 G for FLINT
  (`fmpq_set_fmpz_frac`). The Ergodis lift is 3.7 to 4.3 times FLINT's
  prefix lift at M = 1024.

The forward ratios rest on FLINT's tuning: at M <= 1024 its stock build
runs the basecase (quadratic) exponential, logarithm and series division
per prime, because its cutoff tables put Newton iteration only beyond a
few thousand terms. At n = 8, M = 1024 the asymptotically faster transform
route in Ergodis costs about 15 M instructions per prime against about
5.8 M for FLINT's quadratic pipeline; at n = 512 Ergodis costs about 22 M
per prime.

## What was measured

Inputs: n distinct step lengths of exactly 14 bits, b_i = 2^13 + (i * s
mod 2^13) with s = (0x9e3779b97f4a7c15 mod 2^13) | 1, for n in {8, 64,
512} and order M in {16, 128, 1024}. Output: the integers
A_j = (j!)^2 [z^j] prod_i U(b_i^2 z), j <= M, U(z) = sum z^j / (j!)^2,
and, in the reduce stage, A_j / B^(2j) in lowest terms.

Arms:

| arm                 | program and library                                                                                                      |
|---------------------|--------------------------------------------------------------------------------------------------------------------------|
| `ergodis`           | `examples/phasor_timing.rs` at 13dc0167 (main 036ae397 and 058e0353 plus the digest output), transform route          |
| `flint-base-tree`   | `benches/phasor_moments_flint.c` `nmod-tree`: per prime product_roots, power_sums, log_series, exp_series; prefix CRT   |
| `flint-base-direct` | as `nmod-tree`, power sums by direct powers                                                                              |
| `flint-avx2-tree`   | `nmod-tree` against FLINT configured with `--enable-avx2` (fft_small)                                                    |
| `flint-fatgmp-tree` | `nmod-tree` against the unmodified nixpkgs FLINT and its `--enable-fat` GMP                                              |
| `flint-*-fmpq`      | whole-integer: fmpz_poly product and power sums, fmpq_poly log_series and exp_series                                     |

Versions: FLINT 3.5.0 and GMP 6.3.0 from the nixpkgs revision pinned by
`nix/flake.lock`; the builds are `nix/flint-control.nix`, compiled by
`scripts/build-phasor-moments-flint.sh` with GCC 15.3.0 at `-O2`. The
`base` and `avx2` builds link a GMP configured without `--enable-fat`
(generic x86-64 assembly, no CPU dispatch), with MPFR rebuilt against it
and NTL left out; `fatgmp` links the nixpkgs GMP, which dispatches to
CPU-tuned assembly at run time. Store paths, configure flags and SHA-256
digests of every linked library and binary are in
`phasor-moments-flint-2026-12-14.build.txt`; the store paths are also
content-addressed by their inputs.

Choices inside the FLINT control:

- Primes: the largest primes below 2^59, descending, until their product
  exceeds B^(2M). 59 bits gave the fewest instructions at n = 64,
  M = 1024 of the sizes tried from 50 to 64 bits; 63 and 64 bits cost about
  20 per cent more there. At n = 64, M = 128 the sizes from 56 to 64 bits
  are within about six per cent, 60 bits being half a per cent below 59.
  The sweep is the `SWEEP prime_bits` lines of the raw file. Ergodis
  chooses its own primes; prime counts differ by up to five per cent.
- Lift: as in Ergodis, each A_j is rebuilt from only the shortest prefix of
  the primes whose product exceeds B^(2j). FLINT's CRT tree (`fmpz_comb`)
  serves one prime set, so setup builds trees on a ladder of nested
  prefixes growing by a factor 1.25; A_j uses the shortest tree that covers
  it. This moves cost from lift to setup (FLINT setup is 76 to 103 M
  instructions at M = 1024, Ergodis 19 to 29 M). At n = 512, M = 1024 it
  cuts the FLINT lift from 2.23 G instructions with one tree over all
  primes to 1.17 G, and whole-process setup plus lift from 2.28 G to
  1.29 G (the
  `SWEEP ladder_ratio` lines of the raw file, where a ratio of 1000 means
  one tree).
- Outputs are allocated inside the timed stage that produces them in both
  programs, and each round starts from scratch, including prime search.

Stage boundaries (cumulative stops, the same in both programs): `setup`
(prime search, workspace, and for FLINT the CRT trees), `forward` (all
per-prime passes, including log U per prime in both), `lift` (exact A_j
in memory), `reduce` (reduced fractions in memory). Clocks start after
process start, library initialisation and input generation.

The timed Ergodis binary is built in the core checkout at 13dc0167 with
`nix develop path:nix -c cargo build --locked --release --example
phasor_timing` (default features, baseline x86-64).

Measurement: `scripts/phasor-moments-flint-grid.sh` runs each arm and each
stop at R and 2R rounds, alternating arms, serially, pinned to one CPU,
under `choom -n 1000` and a 4 GiB memory cap. Per-round user-space
instructions per stage are differences of `perf stat` counts, which cancel
process start and library loading; instruction counts decide, and wall
times are in-process medians reported for context only. The M = 1024
points were repeated three times with the per-prime arms. Every run prints
FNV-1a digests of its last round's A_0..A_M and of the reduced fractions;
`scripts/phasor_moments_flint_summary.py` compares every FLINT digest with
the digests of the timed Ergodis binary at the same point. Parity held for
every arm at every point and repeat.

Host: AMD Ryzen AI 9 HX 370, CPU 2 (a full-size core) pinned, its SMT
sibling CPU 14 shared with other work, `performance` governor, Linux
7.2.14, perf 7.3.4. The host ran other jobs: the 1-minute load was 4.7 to
10.6, and the SMT sibling was busy 1 to 92 per cent of each point (table
below).

## Limitations

- The host was shared. Instruction counts agree to within a few parts per
  million across the three M = 1024 repeats; wall times varied by up to 2.6 times between repeats at
  n = 512, M = 1024, and the SMT sibling was busy for most of the M <= 128
  points. Wall ratios are not claims.
- One CPU model, one compiler and one FLINT release; the matched arm keeps
  GMP's generic x86-64 assembly, while Ergodis big integers are portable
  Rust. GMP's assembly therefore still favours FLINT's big-integer stages
  (lift, reduce, whole-integer arm) somewhat.
- Both programs recompute the input-independent log U series per call;
  neither amortizes it across calls.
- FLINT's lift ladder ratio (1.25) and prime size (59 bits) were chosen by
  the small sweeps in the raw file, which count whole single-round
  processes. Through setup plus the lift, ratios from 1.05 to 2 were
  within 13 per cent of the 1.25 value at n = 512, M = 1024 and within
  18 per cent at n = 8, M = 128, where 1.5 was one per cent lower.
- Grid of 14-bit distinct steps only; repeated lengths and other operand
  sizes were not measured.

## Tables

Generated by `scripts/phasor_moments_flint_summary.py
phasor-moments-flint-2026-12-14.raw.txt`.

Host: cpu=2 siblings=2,14 governor=performance; model=AMD Ryzen AI 9 HX 370 w/ Radeon 890M; kernel=7.2.14 perf=7.3.4

| n | M | repeat | load (1, 5, 15 min) at start and end | busy share of the pinned CPU and its SMT sibling |
|---|---|---|---|---|
| 8 | 16 | 1 | 9.94,9.99,6.80 / 9.62,9.93,6.80 | cpu2 61%, cpu14 92% |
| 64 | 16 | 1 | 9.62,9.93,6.80 / 9.33,9.86,6.79 | cpu2 59%, cpu14 91% |
| 512 | 16 | 1 | 9.33,9.86,6.79 / 8.51,9.67,6.76 | cpu2 87%, cpu14 65% |
| 8 | 128 | 1 | 8.51,9.67,6.76 / 8.07,9.56,6.74 | cpu2 75%, cpu14 30% |
| 64 | 128 | 1 | 8.07,9.56,6.74 / 7.44,9.37,6.71 | cpu2 84%, cpu14 62% |
| 512 | 128 | 1 | 7.44,9.37,6.71 / 6.75,9.16,6.67 | cpu2 90%, cpu14 12% |
| 8 | 1024 | 1 | 6.75,9.16,6.67 / 5.97,8.32,6.58 | cpu2 99%, cpu14 2% |
| 8 | 1024 | 2 | 5.97,8.32,6.58 / 5.01,7.68,6.46 | cpu2 100%, cpu14 1% |
| 8 | 1024 | 3 | 5.01,7.68,6.46 / 6.54,7.59,6.49 | cpu2 100%, cpu14 4% |
| 64 | 1024 | 1 | 6.54,7.59,6.49 / 5.19,6.88,6.32 | cpu2 98%, cpu14 7% |
| 64 | 1024 | 2 | 5.19,6.88,6.32 / 4.67,6.47,6.20 | cpu2 98%, cpu14 13% |
| 64 | 1024 | 3 | 4.67,6.47,6.20 / 7.27,6.91,6.37 | cpu2 98%, cpu14 19% |
| 512 | 1024 | 1 | 7.27,6.91,6.37 / 10.57,7.72,6.68 | cpu2 99%, cpu14 19% |
| 512 | 1024 | 2 | 10.57,7.72,6.68 / 7.24,7.39,6.66 | cpu2 100%, cpu14 9% |
| 512 | 1024 | 3 | 7.24,7.39,6.66 / 7.71,7.48,6.75 | cpu2 100%, cpu14 13% |

Instructions per stage and to the moments (setup, forward and lift); first repeat of each point.

| n | M | arm | primes / bits | setup | forward | lift | reduce | to moments | ins vs Ergodis | to moments wall | wall vs Ergodis | peak RSS KiB | parity |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8 | 16 | ergodis | 9 / 558 | 373 k | 1.53 M | 35 k | 816 k | 1.94 M | 1.00 | 0.203 ms | 1.00 | 2784 | reference |
| 8 | 16 | flint-base-tree | 9 / 531 | 283 k | 224 k | 42.3 k | 151 k | 549 k | 0.28 | 0.054 ms | 0.27 | 6804 | ok |
| 8 | 16 | flint-base-direct | 9 / 531 | 283 k | 213 k | 35.3 k | - | 532 k | 0.27 | 0.056 ms | 0.28 | 6768 | ok |
| 8 | 16 | flint-avx2-tree | 9 / 531 | 283 k | 223 k | 42.8 k | - | 549 k | 0.28 | 0.055 ms | 0.27 | 6788 | ok |
| 8 | 16 | flint-fatgmp-tree | 9 / 531 | 286 k | 222 k | 41.2 k | 153 k | 550 k | 0.28 | 0.039 ms | 0.19 | 8260 | ok |
| 8 | 16 | flint-base-fmpq | - | 0 | 591 k | 60.1 k | - | 652 k | 0.34 | 0.054 ms | 0.27 | 6828 | ok |
| 8 | 16 | flint-avx2-fmpq | - | 0 | 598 k | 60.8 k | - | 659 k | 0.34 | 0.053 ms | 0.26 | 6800 | ok |
| 64 | 16 | ergodis | 11 / 682 | 415 k | 3.37 M | 41.9 k | 867 k | 3.83 M | 1.00 | 0.331 ms | 1.00 | 2760 | reference |
| 64 | 16 | flint-base-tree | 11 / 649 | 330 k | 927 k | 38 k | 156 k | 1.29 M | 0.34 | 0.104 ms | 0.31 | 6772 | ok |
| 64 | 16 | flint-base-direct | 11 / 649 | 330 k | 596 k | 40.7 k | - | 967 k | 0.25 | 0.103 ms | 0.31 | 6792 | ok |
| 64 | 16 | flint-avx2-tree | 11 / 649 | 330 k | 926 k | 38.4 k | - | 1.29 M | 0.34 | 0.108 ms | 0.33 | 6844 | ok |
| 64 | 16 | flint-fatgmp-tree | 11 / 649 | 333 k | 927 k | 38.2 k | 155 k | 1.3 M | 0.34 | 0.108 ms | 0.33 | 8312 | ok |
| 64 | 16 | flint-base-fmpq | - | 0 | 2.08 M | 58.9 k | - | 2.14 M | 0.56 | 0.175 ms | 0.53 | 6888 | ok |
| 64 | 16 | flint-avx2-fmpq | - | 0 | 2.09 M | 59.6 k | - | 2.15 M | 0.56 | 0.177 ms | 0.53 | 6928 | ok |
| 512 | 16 | ergodis | 12 / 744 | 535 k | 17.3 M | 48.7 k | 914 k | 17.9 M | 1.00 | 0.947 ms | 1.00 | 2792 | reference |
| 512 | 16 | flint-base-tree | 13 / 767 | 396 k | 15.5 M | 36.1 k | 153 k | 16 M | 0.89 | 1.18 ms | 1.24 | 6996 | ok |
| 512 | 16 | flint-base-direct | 13 / 767 | 396 k | 3.92 M | 37.8 k | - | 4.35 M | 0.24 | 0.536 ms | 0.57 | 6800 | ok |
| 512 | 16 | flint-avx2-tree | 13 / 767 | 395 k | 14 M | 45.1 k | - | 14.4 M | 0.81 | 1.08 ms | 1.14 | 7276 | ok |
| 512 | 16 | flint-fatgmp-tree | 13 / 767 | 397 k | 17.5 M | 35.6 k | 164 k | 17.9 M | 1.00 | 0.849 ms | 0.90 | 8328 | ok |
| 512 | 16 | flint-base-fmpq | - | 0 | 187 M | 85.1 k | - | 188 M | 10.46 | 10.1 ms | 10.67 | 12820 | ok |
| 512 | 16 | flint-avx2-fmpq | - | 0 | 95.3 M | 56 k | - | 95.4 M | 5.32 | 8.46 ms | 8.93 | 17044 | ok |
| 8 | 128 | ergodis | 69 / 4278 | 1.88 M | 93.7 M | 5.75 M | 80.6 M | 101 M | 1.00 | 5.83 ms | 1.00 | 3344 | reference |
| 8 | 128 | flint-base-tree | 72 / 4248 | 2.98 M | 16.7 M | 2.15 M | 11.9 M | 21.8 M | 0.22 | 1.77 ms | 0.30 | 7500 | ok |
| 8 | 128 | flint-base-direct | 72 / 4248 | 2.98 M | 17.5 M | 2.15 M | - | 22.6 M | 0.22 | 1.94 ms | 0.33 | 7212 | ok |
| 8 | 128 | flint-avx2-tree | 72 / 4248 | 2.96 M | 16.7 M | 2.15 M | - | 21.8 M | 0.21 | 1.79 ms | 0.31 | 7208 | ok |
| 8 | 128 | flint-fatgmp-tree | 72 / 4248 | 3.26 M | 16.7 M | 2.16 M | 11.9 M | 22.1 M | 0.22 | 1.83 ms | 0.31 | 8728 | ok |
| 8 | 128 | flint-base-fmpq | - | 0 | 80.5 M | 5.3 M | - | 85.8 M | 0.85 | 5.44 ms | 0.93 | 8060 | ok |
| 8 | 128 | flint-avx2-fmpq | - | 0 | 68.3 M | 5.32 M | - | 73.6 M | 0.73 | 4.93 ms | 0.85 | 9568 | ok |
| 64 | 128 | ergodis | 81 / 5022 | 2.13 M | 144 M | 7.68 M | 93 M | 154 M | 1.00 | 13 ms | 1.00 | 3544 | reference |
| 64 | 128 | flint-base-tree | 85 / 5015 | 4.64 M | 26.7 M | 2.86 M | 12.2 M | 34.2 M | 0.22 | 3.85 ms | 0.30 | 7612 | ok |
| 64 | 128 | flint-base-direct | 85 / 5015 | 4.64 M | 40.3 M | 2.85 M | - | 47.8 M | 0.31 | 5.07 ms | 0.39 | 7452 | ok |
| 64 | 128 | flint-avx2-tree | 85 / 5015 | 4.61 M | 26.7 M | 2.87 M | - | 34.2 M | 0.22 | 3.92 ms | 0.30 | 7512 | ok |
| 64 | 128 | flint-fatgmp-tree | 85 / 5015 | 5.28 M | 26.7 M | 2.86 M | 12.3 M | 34.9 M | 0.23 | 3.71 ms | 0.28 | 8968 | ok |
| 64 | 128 | flint-base-fmpq | - | 0 | 95.7 M | 5.59 M | - | 101 M | 0.66 | 9.57 ms | 0.74 | 8144 | ok |
| 64 | 128 | flint-avx2-fmpq | - | 0 | 84.9 M | 5.61 M | - | 90.5 M | 0.59 | 8.72 ms | 0.67 | 9768 | ok |
| 512 | 128 | ergodis | 94 / 5828 | 2.62 M | 517 M | 9.82 M | 102 M | 529 M | 1.00 | 26.1 ms | 1.00 | 3584 | reference |
| 512 | 128 | flint-base-tree | 98 / 5782 | 6.84 M | 144 M | 3.72 M | 12.4 M | 155 M | 0.29 | 8.42 ms | 0.32 | 7740 | ok |
| 512 | 128 | flint-base-direct | 98 / 5782 | 6.84 M | 228 M | 3.68 M | - | 239 M | 0.45 | 31.1 ms | 1.19 | 7640 | ok |
| 512 | 128 | flint-avx2-tree | 98 / 5782 | 6.78 M | 133 M | 3.66 M | - | 143 M | 0.27 | 8.57 ms | 0.33 | 7988 | ok |
| 512 | 128 | flint-fatgmp-tree | 98 / 5782 | 8.05 M | 159 M | 3.74 M | 12.4 M | 171 M | 0.32 | 13.8 ms | 0.53 | 9256 | ok |
| 512 | 128 | flint-base-fmpq | - | 0 | 292 M | 5.76 M | - | 298 M | 0.56 | 17.4 ms | 0.67 | 13524 | ok |
| 512 | 128 | flint-avx2-fmpq | - | 0 | 188 M | 5.74 M | - | 193 M | 0.37 | 13.6 ms | 0.52 | 17848 | ok |
| 8 | 1024 | ergodis | 547 / 33914 | 19.4 M | 8.35 G | 2.53 G | 20.5 G | 10.9 G | 1.00 | 1.14 s | 1.00 | 35664 | reference |
| 8 | 1024 | flint-base-tree | 574 / 33866 | 76 M | 3.3 G | 690 M | 1.69 G | 4.06 G | 0.37 | 492 ms | 0.43 | 23456 | ok |
| 8 | 1024 | flint-base-direct | 574 / 33866 | 76 M | 3.36 G | 690 M | - | 4.13 G | 0.38 | 620 ms | 0.55 | 18352 | ok |
| 8 | 1024 | flint-avx2-tree | 574 / 33866 | 75.6 M | 2.3 G | 690 M | - | 3.07 G | 0.28 | 326 ms | 0.29 | 18856 | ok |
| 8 | 1024 | flint-fatgmp-tree | 574 / 33866 | 88.9 M | 3.3 G | 828 M | 1.71 G | 4.21 G | 0.39 | 573 ms | 0.50 | 24924 | ok |
| 8 | 1024 | flint-base-fmpq | - | 0 | 15.4 G | 1.24 G | - | 16.6 G | 1.52 | 1.64 s | 1.45 | 96928 | ok |
| 8 | 1024 | flint-avx2-fmpq | - | 0 | 10.5 G | 1.24 G | - | 11.7 G | 1.07 | 1.56 s | 1.37 | 168792 | ok |
| 64 | 1024 | ergodis | 647 / 40114 | 23.9 M | 11.4 G | 3.49 G | 25.6 G | 15 G | 1.00 | 977 ms | 1.00 | 41912 | reference |
| 64 | 1024 | flint-base-tree | 680 / 40120 | 81.4 M | 4.1 G | 877 M | 1.76 G | 5.06 G | 0.34 | 359 ms | 0.37 | 26204 | ok |
| 64 | 1024 | flint-base-direct | 680 / 40120 | 81.4 M | 5.23 G | 877 M | - | 6.19 G | 0.41 | 533 ms | 0.55 | 20092 | ok |
| 64 | 1024 | flint-avx2-tree | 680 / 40120 | 81.1 M | 2.93 G | 877 M | - | 3.88 G | 0.26 | 291 ms | 0.30 | 20808 | ok |
| 64 | 1024 | flint-fatgmp-tree | 680 / 40120 | 94.7 M | 4.1 G | 1.06 G | 1.78 G | 5.26 G | 0.35 | 378 ms | 0.39 | 27376 | ok |
| 64 | 1024 | flint-base-fmpq | - | 0 | 16.8 G | 1.32 G | - | 18.2 G | 1.21 | 1.25 s | 1.28 | 100164 | ok |
| 64 | 1024 | flint-avx2-fmpq | - | 0 | 12 G | 1.33 G | - | 13.4 G | 0.89 | 1.03 s | 1.05 | 171856 | ok |
| 512 | 1024 | ergodis | 746 / 46252 | 28.9 M | 16.4 G | 4.57 G | 30.2 G | 21 G | 1.00 | 1.24 s | 1.00 | 47376 | reference |
| 512 | 1024 | flint-base-tree | 784 / 46256 | 103 M | 6.76 G | 1.06 G | 1.81 G | 7.92 G | 0.38 | 517 ms | 0.42 | 27976 | ok |
| 512 | 1024 | flint-base-direct | 784 / 46256 | 103 M | 17.6 G | 1.06 G | - | 18.7 G | 0.89 | 2.01 s | 1.62 | 21284 | ok |
| 512 | 1024 | flint-avx2-tree | 784 / 46256 | 103 M | 4.83 G | 1.06 G | - | 5.99 G | 0.29 | 400 ms | 0.32 | 21776 | ok |
| 512 | 1024 | flint-fatgmp-tree | 784 / 46256 | 119 M | 6.88 G | 1.29 G | 1.85 G | 8.29 G | 0.39 | 535 ms | 0.43 | 29444 | ok |
| 512 | 1024 | flint-base-fmpq | - | 0 | 40.4 G | 1.38 G | - | 41.8 G | 1.99 | 4.04 s | 3.25 | 155608 | ok |
| 512 | 1024 | flint-avx2-fmpq | - | 0 | 34.7 G | 1.39 G | - | 36 G | 1.72 | 4.45 s | 3.58 | 184644 | ok |

Through the reduced fractions (arms that run the reduce stage); first repeat.

| n | M | arm | to reduced | ins vs Ergodis | to reduced wall | wall vs Ergodis |
|---|---|---|---|---|---|---|
| 8 | 16 | ergodis | 2.75 M | 1.00 | 0.278 ms | 1.00 |
| 8 | 16 | flint-base-tree | 700 k | 0.25 | 0.067 ms | 0.24 |
| 8 | 16 | flint-fatgmp-tree | 703 k | 0.26 | 0.067 ms | 0.24 |
| 64 | 16 | ergodis | 4.69 M | 1.00 | 0.415 ms | 1.00 |
| 64 | 16 | flint-base-tree | 1.45 M | 0.31 | 0.108 ms | 0.26 |
| 64 | 16 | flint-fatgmp-tree | 1.45 M | 0.31 | 0.107 ms | 0.26 |
| 512 | 16 | ergodis | 18.8 M | 1.00 | 1.45 ms | 1.00 |
| 512 | 16 | flint-base-tree | 16.1 M | 0.86 | 0.763 ms | 0.53 |
| 512 | 16 | flint-fatgmp-tree | 18.1 M | 0.96 | 1.31 ms | 0.91 |
| 8 | 128 | ergodis | 182 M | 1.00 | 9.66 ms | 1.00 |
| 8 | 128 | flint-base-tree | 33.7 M | 0.19 | 3.1 ms | 0.32 |
| 8 | 128 | flint-fatgmp-tree | 34 M | 0.19 | 3.1 ms | 0.32 |
| 64 | 128 | ergodis | 247 M | 1.00 | 13.8 ms | 1.00 |
| 64 | 128 | flint-base-tree | 46.4 M | 0.19 | 4.03 ms | 0.29 |
| 64 | 128 | flint-fatgmp-tree | 47.1 M | 0.19 | 3.96 ms | 0.29 |
| 512 | 128 | ergodis | 631 M | 1.00 | 31.1 ms | 1.00 |
| 512 | 128 | flint-base-tree | 167 M | 0.27 | 9.74 ms | 0.31 |
| 512 | 128 | flint-fatgmp-tree | 183 M | 0.29 | 10.4 ms | 0.33 |
| 8 | 1024 | ergodis | 31.4 G | 1.00 | 2.98 s | 1.00 |
| 8 | 1024 | flint-base-tree | 5.76 G | 0.18 | 768 ms | 0.26 |
| 8 | 1024 | flint-fatgmp-tree | 5.92 G | 0.19 | 784 ms | 0.26 |
| 64 | 1024 | ergodis | 40.6 G | 1.00 | 2.36 s | 1.00 |
| 64 | 1024 | flint-base-tree | 6.82 G | 0.17 | 525 ms | 0.22 |
| 64 | 1024 | flint-fatgmp-tree | 7.04 G | 0.17 | 526 ms | 0.22 |
| 512 | 1024 | ergodis | 51.3 G | 1.00 | 5.67 s | 1.00 |
| 512 | 1024 | flint-base-tree | 9.74 G | 0.19 | 1.17 s | 0.21 |
| 512 | 1024 | flint-fatgmp-tree | 10.1 G | 0.20 | 1.23 s | 0.22 |

Spread over repeats: to-moments instructions and wall, and the ratio to the Ergodis run of the same repeat (minimum, median, maximum).

| n | M | arm | repeats | to moments | ins vs Ergodis | to moments wall | wall vs Ergodis |
|---|---|---|---|---|---|---|---|
| 8 | 1024 | ergodis | 3 | 10.9 G, 10.9 G, 10.9 G | 1.00, 1.00, 1.00 | 969 ms, 1.01 s, 1.14 s | 1.00, 1.00, 1.00 |
| 8 | 1024 | flint-base-tree | 3 | 4.06 G, 4.06 G, 4.06 G | 0.37, 0.37, 0.37 | 351 ms, 492 ms, 525 ms | 0.35, 0.43, 0.54 |
| 8 | 1024 | flint-base-direct | 3 | 4.13 G, 4.13 G, 4.13 G | 0.38, 0.38, 0.38 | 398 ms, 585 ms, 620 ms | 0.40, 0.55, 0.60 |
| 8 | 1024 | flint-avx2-tree | 3 | 3.07 G, 3.07 G, 3.07 G | 0.28, 0.28, 0.28 | 320 ms, 326 ms, 385 ms | 0.29, 0.33, 0.38 |
| 8 | 1024 | flint-fatgmp-tree | 3 | 4.21 G, 4.21 G, 4.21 G | 0.39, 0.39, 0.39 | 389 ms, 436 ms, 573 ms | 0.39, 0.45, 0.50 |
| 64 | 1024 | ergodis | 3 | 15 G, 15 G, 15 G | 1.00, 1.00, 1.00 | 906 ms, 977 ms, 993 ms | 1.00, 1.00, 1.00 |
| 64 | 1024 | flint-base-tree | 3 | 5.06 G, 5.06 G, 5.06 G | 0.34, 0.34, 0.34 | 355 ms, 359 ms, 405 ms | 0.37, 0.39, 0.41 |
| 64 | 1024 | flint-base-direct | 3 | 6.19 G, 6.19 G, 6.19 G | 0.41, 0.41, 0.41 | 507 ms, 533 ms, 536 ms | 0.54, 0.55, 0.56 |
| 64 | 1024 | flint-avx2-tree | 3 | 3.88 G, 3.88 G, 3.88 G | 0.26, 0.26, 0.26 | 277 ms, 291 ms, 301 ms | 0.30, 0.30, 0.31 |
| 64 | 1024 | flint-fatgmp-tree | 3 | 5.26 G, 5.26 G, 5.26 G | 0.35, 0.35, 0.35 | 378 ms, 398 ms, 481 ms | 0.39, 0.40, 0.53 |
| 512 | 1024 | ergodis | 3 | 21 G, 21 G, 21 G | 1.00, 1.00, 1.00 | 1.24 s, 2.77 s, 3.18 s | 1.00, 1.00, 1.00 |
| 512 | 1024 | flint-base-tree | 3 | 7.92 G, 7.92 G, 7.92 G | 0.38, 0.38, 0.38 | 517 ms, 1.1 s, 1.28 s | 0.40, 0.40, 0.42 |
| 512 | 1024 | flint-base-direct | 3 | 18.7 G, 18.7 G, 18.7 G | 0.89, 0.89, 0.89 | 2.01 s, 4.14 s, 4.37 s | 1.38, 1.50, 1.62 |
| 512 | 1024 | flint-avx2-tree | 3 | 5.99 G, 5.99 G, 5.99 G | 0.29, 0.29, 0.29 | 400 ms, 867 ms, 894 ms | 0.28, 0.31, 0.32 |
| 512 | 1024 | flint-fatgmp-tree | 3 | 8.29 G, 8.29 G, 8.29 G | 0.39, 0.39, 0.39 | 535 ms, 1.01 s, 1.15 s | 0.32, 0.42, 0.43 |

FLINT forward sub-phases, wall medians (log U, power sums, exponential and scaling); first repeat.

| n | M | arm | log U | power sums | exp and scale |
|---|---|---|---|---|---|
| 8 | 16 | flint-base-tree | 0.008 ms | 0.005 ms | 0.007 ms |
| 8 | 16 | flint-base-direct | 0.008 ms | 0.005 ms | 0.007 ms |
| 8 | 16 | flint-avx2-tree | 0.008 ms | 0.005 ms | 0.007 ms |
| 8 | 16 | flint-fatgmp-tree | 0.005 ms | 0.003 ms | 0.004 ms |
| 8 | 16 | flint-base-fmpq | 0.02 ms | 0.002 ms | 0.025 ms |
| 8 | 16 | flint-avx2-fmpq | 0.02 ms | 0.002 ms | 0.025 ms |
| 64 | 16 | flint-base-tree | 0.009 ms | 0.048 ms | 0.008 ms |
| 64 | 16 | flint-base-direct | 0.009 ms | 0.049 ms | 0.008 ms |
| 64 | 16 | flint-avx2-tree | 0.009 ms | 0.05 ms | 0.008 ms |
| 64 | 16 | flint-fatgmp-tree | 0.009 ms | 0.049 ms | 0.008 ms |
| 64 | 16 | flint-base-fmpq | 0.024 ms | 0.115 ms | 0.028 ms |
| 64 | 16 | flint-avx2-fmpq | 0.025 ms | 0.115 ms | 0.029 ms |
| 512 | 16 | flint-base-tree | 0.015 ms | 1.07 ms | 0.014 ms |
| 512 | 16 | flint-base-direct | 0.012 ms | 0.451 ms | 0.011 ms |
| 512 | 16 | flint-avx2-tree | 0.015 ms | 0.976 ms | 0.014 ms |
| 512 | 16 | flint-fatgmp-tree | 0.008 ms | 0.798 ms | 0.006 ms |
| 512 | 16 | flint-base-fmpq | 0.041 ms | 9.99 ms | 0.043 ms |
| 512 | 16 | flint-avx2-fmpq | 0.065 ms | 8.27 ms | 0.074 ms |
| 8 | 128 | flint-base-tree | 0.63 ms | 0.114 ms | 0.604 ms |
| 8 | 128 | flint-base-direct | 0.631 ms | 0.295 ms | 0.595 ms |
| 8 | 128 | flint-avx2-tree | 0.641 ms | 0.115 ms | 0.609 ms |
| 8 | 128 | flint-fatgmp-tree | 0.643 ms | 0.116 ms | 0.611 ms |
| 8 | 128 | flint-base-fmpq | 1.11 ms | 0.057 ms | 3.74 ms |
| 8 | 128 | flint-avx2-fmpq | 1.09 ms | 0.056 ms | 3.28 ms |
| 64 | 128 | flint-base-tree | 1.07 ms | 0.702 ms | 1.17 ms |
| 64 | 128 | flint-base-direct | 0.789 ms | 2.91 ms | 0.754 ms |
| 64 | 128 | flint-avx2-tree | 1.1 ms | 0.711 ms | 1.17 ms |
| 64 | 128 | flint-fatgmp-tree | 1.01 ms | 0.652 ms | 1.08 ms |
| 64 | 128 | flint-base-fmpq | 1.76 ms | 1.3 ms | 5.78 ms |
| 64 | 128 | flint-avx2-fmpq | 1.7 ms | 1.29 ms | 4.99 ms |
| 512 | 128 | flint-base-tree | 0.9 ms | 5.8 ms | 0.867 ms |
| 512 | 128 | flint-base-direct | 0.979 ms | 28.2 ms | 0.955 ms |
| 512 | 128 | flint-avx2-tree | 0.944 ms | 5.82 ms | 0.914 ms |
| 512 | 128 | flint-fatgmp-tree | 1.2 ms | 9.89 ms | 1.32 ms |
| 512 | 128 | flint-base-fmpq | 1.21 ms | 11.3 ms | 4.36 ms |
| 512 | 128 | flint-avx2-fmpq | 1.21 ms | 7.86 ms | 3.91 ms |
| 8 | 1024 | flint-base-tree | 216 ms | 12.9 ms | 177 ms |
| 8 | 1024 | flint-base-direct | 252 ms | 44.2 ms | 218 ms |
| 8 | 1024 | flint-avx2-tree | 105 ms | 17.1 ms | 134 ms |
| 8 | 1024 | flint-fatgmp-tree | 230 ms | 9.4 ms | 217 ms |
| 8 | 1024 | flint-base-fmpq | 498 ms | 5.52 ms | 1.04 s |
| 8 | 1024 | flint-avx2-fmpq | 365 ms | 5.62 ms | 910 ms |
| 64 | 1024 | flint-base-tree | 146 ms | 20.8 ms | 132 ms |
| 64 | 1024 | flint-base-direct | 149 ms | 188 ms | 135 ms |
| 64 | 1024 | flint-avx2-tree | 95.9 ms | 21.2 ms | 111 ms |
| 64 | 1024 | flint-fatgmp-tree | 150 ms | 21.3 ms | 137 ms |
| 64 | 1024 | flint-base-fmpq | 312 ms | 91.7 ms | 730 ms |
| 64 | 1024 | flint-avx2-fmpq | 227 ms | 94.3 ms | 600 ms |
| 512 | 1024 | flint-base-tree | 163 ms | 137 ms | 148 ms |
| 512 | 1024 | flint-base-direct | 162 ms | 1.63 s | 147 ms |
| 512 | 1024 | flint-avx2-tree | 105 ms | 105 ms | 121 ms |
| 512 | 1024 | flint-fatgmp-tree | 165 ms | 141 ms | 150 ms |
| 512 | 1024 | flint-base-fmpq | 451 ms | 2.24 s | 1.16 s |
| 512 | 1024 | flint-avx2-fmpq | 361 ms | 2.56 s | 1.13 s |
