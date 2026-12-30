# Weighted capacity selection: Ergodis measured again (2026-12-30)

## Result

- Ergodis answers `mc-4096-divisor1`, the instance that it refused on 2026-12-14, in 17.4 G
  instructions and 0.81 s: score 243,888 at load 100,000. CBC found a selection with the same
  score and load and proved the score, but not the load, within 300 s.
- On the other instances, one preparation and query needs 0.79 to 0.84 times the instructions
  of 2026-12-14. Every answer is the same as then.
- A further budget costs 0.92 G instructions and 44 ms on `mc-4096-divisor1`, because its table
  keeps only checkpoints and builds the choices again. Elsewhere it costs up to 76 k.

## What was measured

Only the two Ergodis arms ran again. The instances have the SHA-256 values of
[the first run](capacity-selection-2026-12-14.md), whose problem, stages, comparator
models, versions and limitations apply here too. The CBC and CP-SAT figures below are those of that
run, on the same host. The runner chooses checkpoint retention where witness retention refuses
the table for its size, as `ergodis select` does.

Ergodis at 0220010c, `allocation_surface_bench` built with rustc 1.95.0, default features. Three
repeats, serially, pinned to CPU 11 under the `performance` governor, with the memory limit of the first
run. The 1-minute load was 2.8 to 6.1 at process starts. Instruction counts agree across repeats to
within 0.11 per cent. Wall times are context, and part of their change may come from the
lower load.

The query stage does not include a proof. `ergodis select` checks a proof of its answer by default, which
adds time that is not measured here.

## Reproduction

```text
nix develop path:nix -c cargo build --locked --release --example allocation_surface_bench
python3 scripts/capacity_selection_instances.py <instances>
python3 scripts/capacity_selection_comparison.py run \
  --ergodis <target>/release/examples/allocation_surface_bench --python python3 \
  --instances <instances> --raw-jsonl capacity-selection-2026-12-30.raw.jsonl \
  --repeats 3 --cpu <cpu> --arms ergodis,ergodis-certificate
python3 scripts/capacity_selection_comparison.py summary --details \
  capacity-selection-2026-12-14.raw.jsonl capacity-selection-2026-12-30.raw.jsonl
```

`capacity-selection-2026-12-30.json` is that summary, with the comparators of the first run.

## Tables

| Instance                   | Families | Capacity | k | Ergodis preparation and one query | Ergodis further budget | CBC model build and solve                | CP-SAT model build and solve                                                              | Optimum (score, load)                 |
|----------------------------|----------|----------|---|-----------------------------------|------------------------|------------------------------------------|-------------------------------------------------------------------------------------------|---------------------------------------|
| small                      | 50       | 1,000    | 1 | 2.09 M, 0.196 ms                  | 1.17 k, 0.148 µs       | 0.114 G, 0.0308 s                        | 0.77 G, 0.102 s                                                                           | [[2475], 1000]                        |
| mc-1000-k1                 | 1,000    | 10,000   | 1 | 0.357 G, 20.5 ms                  | 19.1 k, 6.3 µs         | 3.76 G, 0.347 s                          | no proof in 60 s (0/3 optimal; FEASIBLE); 300s: no proof in 300 s (0/3 optimal; FEASIBLE) | [[29948], 10000]                      |
| mc-1000-k2                 | 1,000    | 10,000   | 2 | 0.391 G, 22.7 ms                  | 19.1 k, 6.37 µs        | 1.88 G, 0.315 s                          | no proof in 60 s (0/3 optimal; FEASIBLE)                                                  | [[29948, 17856], 10000]               |
| mc-1000-k4                 | 1,000    | 10,000   | 4 | 0.453 G, 25 ms                    | 19.1 k, 6.59 µs        | 2.94 G, 0.322 s                          | no proof in 60 s (0/3 optimal; FEASIBLE)                                                  | [[29948, 17856, 16615, 17447], 10000] |
| mc-1000-divisor10          | 1,000    | 100,000  | 1 | 0.359 G, 20.4 ms                  | 19.2 k, 6.74 µs        | 3.82 G, 0.405 s                          | no proof in 60 s (0/3 optimal; FEASIBLE)                                                  | [[29934], 100000]                     |
| mc-1000-uncorrelated       | 1,000    | 10,000   | 1 | 0.297 G, 17.3 ms                  | 20.6 k, 6.98 µs        | 3.18 G, 0.322 s                          | no proof in 60 s (0/3 optimal; FEASIBLE)                                                  | [[66629], 10000]                      |
| knapsack-1000-uncorrelated | 1,000    | 25,000   | 1 | 0.511 G, 32.1 ms                  | 18 k, 7 µs             | 0.334 G, 0.0458 s                        | 1.72 G, 0.221 s; 300s: 1.72 G, 0.221 s                                                    | [[40080], 25000]                      |
| knapsack-1000-strong       | 1,000    | 25,000   | 1 | 0.51 G, 30.8 ms                   | 18.9 k, 7.95 µs        | 0.18 G, 0.0174 s                         | 1.69 G, 0.222 s                                                                           | [[32030], 25000]                      |
| orders-1000-k2             | 1,000    | 25,000   | 2 | 0.568 G, 35.2 ms                  | 18.6 k, 7.86 µs        | 0.382 G, 0.0535 s                        | 3.26 G, 0.444 s                                                                           | [[675, 25000], 25000]                 |
| mc-4096-divisor20          | 4,096    | 100,000  | 1 | 0.453 G, 25 ms                    | 75.9 k, 17.5 µs        | 15.9 G, 2.43 s                           | no proof in 60 s (0/3 optimal; FEASIBLE)                                                  | [[50168], 100000]                     |
| mc-4096-divisor1           | 4,096    | 100,000  | 1 | 17.4 G, 811 ms                    | 0.916 G, 4.37e+04 µs   | no proof in 60 s (0/3 optimal; FEASIBLE) | no proof in 60 s (0/3 optimal; FEASIBLE)                                                  | [[243888], 100000]                    |

| Instance                   | Preparation | New + build | Transitions   | Workspace bytes | Query   | First query | Warm query  | Peak RSS KiB |
|----------------------------|-------------|-------------|---------------|-----------------|---------|-------------|-------------|--------------|
| small                      | 2.09 M      | 0.195 ms    | 125,259       | 85,578          | 1.17 k  | 1.15 µs     | 0.148 µs    | 2,528        |
| mc-1000-k1                 | 0.357 G     | 20.5 ms     | 21,427,562    | 10,380,536      | 19.1 k  | 69.7 µs     | 6.3 µs      | 12,528       |
| mc-1000-k2                 | 0.391 G     | 22.7 ms     | 21,807,209    | 10,558,936      | 19.1 k  | 68.8 µs     | 6.37 µs     | 12,860       |
| mc-1000-k4                 | 0.453 G     | 24.9 ms     | 21,807,209    | 10,913,912      | 19.1 k  | 59 µs       | 6.59 µs     | 13,104       |
| mc-1000-divisor10          | 0.359 G     | 20.3 ms     | 21,777,518    | 10,381,376      | 19.2 k  | 57.4 µs     | 6.74 µs     | 12,732       |
| mc-1000-uncorrelated       | 0.297 G     | 17.3 ms     | 17,319,922    | 10,370,648      | 20.6 k  | 58.4 µs     | 6.98 µs     | 12,520       |
| knapsack-1000-uncorrelated | 0.511 G     | 32 ms       | 24,948,688    | 25,833,032      | 18 k    | 87 µs       | 7 µs        | 27,512       |
| knapsack-1000-strong       | 0.51 G      | 30.7 ms     | 24,950,887    | 25,833,032      | 18.9 k  | 98 µs       | 7.95 µs     | 27,508       |
| orders-1000-k2             | 0.568 G     | 35.1 ms     | 24,948,305    | 26,241,048      | 18.6 k  | 97.7 µs     | 7.86 µs     | 28,012       |
| mc-4096-divisor20          | 0.453 G     | 24.9 ms     | 23,940,561    | 20,791,832      | 75.9 k  | 88.9 µs     | 17.5 µs     | 23,100       |
| mc-4096-divisor1           | 16.5 G      | 768 ms      | 1,030,589,267 | 56,280,744      | 0.916 G | 4.36e+04 µs | 4.37e+04 µs | 57,456       |

| Instance                   | Arm         | Limit s | Optimal runs | Tier statuses                   | Model build | Solve   | Model build + solve | Last tier incumbent / bound     | Peak RSS KiB |
|----------------------------|-------------|---------|--------------|---------------------------------|-------------|---------|---------------------|---------------------------------|--------------|
| small                      | cbc         | 60      | 3/3          | OPTIMAL                         | 16.3 M      | 98.1 M  | 0.114 G             | -                               | 79,116       |
| small                      | cp-sat      | 60      | 3/3          | OPTIMAL                         | 11.8 M      | 0.758 G | 0.77 G              | -                               | 78,600       |
| mc-1000-k1                 | cbc         | 60      | 3/3          | OPTIMAL                         | 0.25 G      | 3.51 G  | 3.76 G              | -                               | 98,636       |
| mc-1000-k1                 | cp-sat      | 60      | 0/3          | FEASIBLE                        | 0.233 G     | 605 G   | 605 G               | 296,219,620 / 307,734,784       | 131,568      |
| mc-1000-k1                 | cp-sat-300s | 300     | 0/3          | FEASIBLE                        | 0.233 G     | 2,938 G | 2,938 G             | 296,219,620 / 307,734,784       | 132,572      |
| mc-1000-k2                 | cbc         | 60      | 3/3          | OPTIMAL/OPTIMAL                 | 0.311 G     | 1.57 G  | 1.88 G              | -                               | 101,244      |
| mc-1000-k2                 | cp-sat      | 60      | 0/3          | FEASIBLE                        | 0.259 G     | 565 G   | 565 G               | 29,640 / 30,771                 | 133,504      |
| mc-1000-k4                 | cbc         | 60      | 3/3          | OPTIMAL/OPTIMAL/OPTIMAL/OPTIMAL | 0.428 G     | 2.52 G  | 2.94 G              | -                               | 107,340      |
| mc-1000-k4                 | cp-sat      | 60      | 0/3          | FEASIBLE                        | 0.312 G     | 623 G   | 624 G               | 29,640 / 30,771                 | 134,044      |
| mc-1000-divisor10          | cbc         | 60      | 3/3          | OPTIMAL                         | 0.25 G      | 3.57 G  | 3.82 G              | -                               | 99,000       |
| mc-1000-divisor10          | cp-sat      | 60      | 0/3          | FEASIBLE                        | 0.233 G     | 534 G   | 534 G               | 2,957,029,571 / 3,056,880,621   | 126,052      |
| mc-1000-uncorrelated       | cbc         | 60      | 3/3          | OPTIMAL                         | 0.257 G     | 2.92 G  | 3.18 G              | -                               | 98,616       |
| mc-1000-uncorrelated       | cp-sat      | 60      | 0/3          | FEASIBLE                        | 0.237 G     | 588 G   | 588 G               | 664,106,405 / 680,158,010       | 186,776      |
| knapsack-1000-uncorrelated | cbc         | 60      | 3/3          | OPTIMAL                         | 0.107 G     | 0.228 G | 0.334 G             | -                               | 84,816       |
| knapsack-1000-uncorrelated | cp-sat      | 60      | 3/3          | OPTIMAL                         | 94.9 M      | 1.62 G  | 1.72 G              | -                               | 468,812      |
| knapsack-1000-uncorrelated | cp-sat-300s | 300     | 3/3          | OPTIMAL                         | 94.9 M      | 1.62 G  | 1.72 G              | -                               | 468,688      |
| knapsack-1000-strong       | cbc         | 60      | 3/3          | OPTIMAL                         | 0.107 G     | 73 M    | 0.18 G              | -                               | 81,696       |
| knapsack-1000-strong       | cp-sat      | 60      | 3/3          | OPTIMAL                         | 94.5 M      | 1.6 G   | 1.69 G              | -                               | 468,668      |
| orders-1000-k2             | cbc         | 60      | 3/3          | OPTIMAL/OPTIMAL                 | 0.126 G     | 0.257 G | 0.382 G             | -                               | 82,292       |
| orders-1000-k2             | cp-sat      | 60      | 3/3          | OPTIMAL/OPTIMAL                 | 0.102 G     | 3.16 G  | 3.26 G              | -                               | 468,804      |
| mc-4096-divisor20          | cbc         | 60      | 3/3          | OPTIMAL                         | 1.08 G      | 14.8 G  | 15.9 G              | -                               | 148,744      |
| mc-4096-divisor20          | cp-sat      | 60      | 0/3          | FEASIBLE                        | 0.967 G     | 502 G   | 503 G               | 4,918,549,186 / 5,209,752,098   | 277,980      |
| mc-4096-divisor1           | cbc         | 60      | 0/3          | FEASIBLE                        | 1.09 G      | 497 G   | 498 G               | 24,388,943,888 / 24,388,972,460 | 269,280      |
| mc-4096-divisor1           | cp-sat      | 60      | 0/3          | FEASIBLE                        | 0.967 G     | 516 G   | 517 G               | 24,208,242,081 / 24,684,387,658 | 331,796      |

| Instance                   | Preparation             | Emission | Emission time | Certificate bytes | Peak RSS KiB |
|----------------------------|-------------------------|----------|---------------|-------------------|--------------|
| small                      | 2.09 M                  | 6.21 M   | 0.571 ms      | 612,080           | 3,896        |
| mc-1000-k1                 | 0.357 G                 | 1.37 G   | 105 ms        | 150,702,420       | 315,696      |
| mc-1000-k2                 | refused: WorkspaceLimit | -        | -             | -                 | -            |
| mc-1000-k4                 | refused: WorkspaceLimit | -        | -             | -                 | -            |
| mc-1000-divisor10          | 0.359 G                 | 1.37 G   | 104 ms        | 150,163,380       | 315,120      |
| mc-1000-uncorrelated       | 0.297 G                 | 1.27 G   | 93.3 ms       | 130,657,820       | 296,244      |
| knapsack-1000-uncorrelated | refused: WorkspaceLimit | -        | -             | -                 | -            |
| knapsack-1000-strong       | refused: WorkspaceLimit | -        | -             | -                 | -            |
| orders-1000-k2             | refused: WorkspaceLimit | -        | -             | -                 | -            |
| mc-4096-divisor20          | refused: WorkspaceLimit | -        | -             | -                 | -            |
| mc-4096-divisor1           | refused: WorkspaceLimit | -        | -             | -                 | -            |
