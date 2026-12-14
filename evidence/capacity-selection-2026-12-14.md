# Weighted capacity selection: Ergodis against CBC and CP-SAT (2026-12-14)

## Result

The Ergodis score axis (`ergodis::allocation_surface::ScoreSurface`) gives
the optimum on every instance it admits, in agreement with every
comparator run that proves one. One preparation answers every budget from zero to the
capacity; each comparator solve answers one budget.

- On the six multiple-choice instances (two to four options per family,
  1,000 or 4,096 families), one Ergodis preparation plus one query costs
  0.37 to 0.57 G instructions. CBC needs 1.88 to 15.9 G for the same single
  budget, model build included: 3.8 to 29 times as many. Each further
  budget costs Ergodis 19 to 76 k instructions.
- CP-SAT with one worker proves no optimum on those six instances within
  60 s, and none on the 1,000-family k = 1 instance within 300 s. Its best
  score there stays at 29,620 against the optimum 29,948.
- CBC wins on the three instances with one option per family (two 0/1
  knapsacks and an orders-then-units instance, capacity 25,000): 0.18 to
  0.38 G instructions per budget against 0.61 to 0.72 G for the Ergodis
  preparation and one query. CP-SAT proves those in 1.7 to 3.3 G.
- Ergodis refuses the 4,096-family instance with capacity 100,000 and no
  common load divisor (`WorkspaceLimit`): its table would need 4,096 times
  100,001 choice cells, above the 32 million ceiling. CBC and CP-SAT find
  feasible selections there but prove no optimum, within 60 s or within
  300 s. CBC's incumbent and bound are the same at both limits; the bound
  proves the best score, 243,888, but not the smallest load that reaches
  it.
- With certificate retention, the dense suffix-bound certificate of one
  budget costs 1.9 to 2.1 G instructions and 131 to 151 MB for tables of
  1,000 families by 10,001 capacities with k = 1. Certificate retention refuses
  the larger tables (k > 1 at that size, capacity 25,000, and 4,096
  families) because the retained layers or the largest possible
  certificate exceed 256 MiB.

## What was measured

Problem: each family offers options with an unsigned load and k integer
scores. A selection takes at most one option per family; within a budget it
maximizes the scores in lexicographic order, then minimizes the load.
Ergodis also returns the smallest optimal choice vector; the comparators
return any optimal selection, and the runner compares score vectors and
loads.

Instances: `scripts/capacity_selection_instances.py`, SplitMix64 draws from
fixed seeds. The manifest, with every file's seed, shape and SHA-256, is the
first line of each raw file. Every query uses budget = prepared maximum =
capacity.

| instance                     | families | options | load range         | scores                                      | capacity |       k |
|------------------------------|---------:|--------:|--------------------|---------------------------------------------|---------:|--------:|
| `small`                      |       50 |  2 to 4 | 1 to 60            | first 2·load + U(−20, 20), others U(−8, 55) |    1,000 |       1 |
| `mc-1000-k1`, `-k2`, `-k4`   |    1,000 |  2 to 4 | 1 to 30            | as `small`; one family set, first k scores  |   10,000 | 1, 2, 4 |
| `mc-1000-divisor10`          |    1,000 |  2 to 4 | 10 to 300, step 10 | as `small`, on load / 10                    |  100,000 |       1 |
| `mc-1000-uncorrelated`       |    1,000 |  2 to 4 | 1 to 30            | U(1, 100)                                   |   10,000 |       1 |
| `knapsack-1000-uncorrelated` |    1,000 |       1 | 1 to 100           | U(1, 100)                                   |   25,000 |       1 |
| `knapsack-1000-strong`       |    1,000 |       1 | 1 to 100           | load + 10                                   |   25,000 |       1 |
| `orders-1000-k2`             |    1,000 |       1 | 1 to 100           | (1, load): most orders, then most units     |   25,000 |       2 |
| `mc-4096-divisor20`          |    4,096 |  2 to 4 | 20, 40 or 60       | as `small`, on load / 20                    |  100,000 |       1 |
| `mc-4096-divisor1`           |    4,096 |  2 to 4 | 1 to 60            | as `small`                                  |  100,000 |       1 |

Arms:

| arm                   | program                                                                                                                    |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------|
| `ergodis`             | `examples/allocation_surface_bench.rs file`, witness retention                                                             |
| `ergodis-certificate` | the same with certificate retention, then the dense certificate of the queried budget                                      |
| `cbc`                 | `scripts/capacity_selection_control.py ... cbc`: CBC 2.10.12 through OR-Tools `pywraplp`, one thread, relative gap 0       |
| `cp-sat`              | `scripts/capacity_selection_control.py ... cp-sat`: CP-SAT, `num_workers = 1`, `random_seed = 0`, other parameters default |

Comparator model: one Boolean per option whose load fits the capacity, an
at-most-one constraint per family, one capacity row. With k = 1 the
objective is (C + 1)·s − load. With k > 1 the tiers 1 to k − 1 are
maximized in turn and each optimum is fixed by an equality before the next;
the last tier is (C + 1)·s_k − load. One weighted objective over four tiers
does not fit in 64 bits at these sizes, so every k > 1 instance uses the
sequence. The time limit (60 s, and 300 s in
the second run) covers all tiers together. Every tier's status is checked:
a run that does not end OPTIMAL at some tier stops there and reports no
answer, only that tier's status, incumbent and bound.

Stage boundaries. Every program stops after a cumulative stage, and a
stage's user-space instructions are the difference of two stops of the
same program on the same input, which cancels process start, imports and
input reading:

- Ergodis preparation: stop `build` minus stop `load`. It covers
  `ScoreSurface::new` (admission and allocation) and one full `build`, which
  answers every budget up to the capacity. One query: stop `query` with
  1,001 answers minus stop `query` with one, over 1,000; the clock stops at
  the in-memory scores, load and witness. Certificate emission: stop `emit`
  minus stop `query`, which writes the `capacity-selection.le.v1` envelope
  into a presized buffer.
- CBC and CP-SAT: model build is stop `build` minus stop `load`; the solve
  is stop `solve` minus stop `build`, covering every tier and the witness
  read-back into Python. The matched single-budget figure is model build
  plus solve.
- In-process wall times use the same boundaries. Each Ergodis preparation
  runs once in a fresh process, so it includes page faults on its new
  tables; the first query after the build is cold, and the further-budget
  time is the mean of 1,000 warm repeats of the same budget.

Every completed witness is replayed in Python against the instance
(feasibility, score vector and load), Ergodis's own reported score and load
must match the replay, and all optimal arms must agree. They did on every
instance and repeat.

Versions and host: Ergodis at 972bec1f, the commit that adds the harness,
built with `nix develop path:nix -c cargo build --locked --release
--example allocation_surface_bench` (rustc 1.95.0, default features,
baseline x86-64; its SHA-256 is in each raw header). OR-Tools 9.14.6206
from the PyPI wheel (CBC 2.10.12) under Python 3.12.12. AMD Ryzen AI 9 HX
370, CPU 11 (3.29 GHz maximum) pinned, `performance`
governor, Linux 7.2.14, perf 7.3.4. Every process ran alone on that CPU,
serially, under `choom -n 1000`, `systemd-run --scope -p MemoryMax=4G -p
MemorySwapMax=0` and `perf stat -e instructions:u`. The host ran other
jobs: the 1-minute load was 4.6 to 12.4 at process starts (5.5 to 12.0 in
the second run). Instruction counts decide; wall times are context.

Runs: three repeats of every arm and stop, the instance order fixed and the
arm order rotated by repeat and instance. The second run repeats every arm
three times on `mc-4096-divisor1` with a 300 s limit for both comparators.

## Reproduction

```text
uv venv --python 3.12 <venv>
uv pip install --python <venv>/bin/python ortools==9.14.6206
nix develop path:nix -c cargo build --locked --release --example allocation_surface_bench
python3 scripts/capacity_selection_instances.py <instances>
python3 scripts/capacity_selection_comparison.py run \
  --ergodis <target>/release/examples/allocation_surface_bench \
  --python <venv>/bin/python --instances <instances> \
  --raw-jsonl capacity-selection.raw.jsonl --repeats 3 --cpu <cpu> \
  --limit 60 --long-limit 300 --long-instances mc-1000-k1,knapsack-1000-uncorrelated
python3 scripts/capacity_selection_comparison.py summary capacity-selection.raw.jsonl
```

The second run takes a directory holding only `mc-4096-divisor1.txt` and
its manifest entry, with `--limit 300` and no long instances.

Files: `capacity-selection-2026-12-14.raw.jsonl` and
`capacity-selection-2026-12-14-long.raw.jsonl` (every process: stop,
exit status, instructions, process wall time, load and the program's JSON
line, with witnesses replaced by their SHA-256), and
`capacity-selection-2026-12-14.json` and
`capacity-selection-2026-12-14-long.json`, the summaries.

## Limitations

- One host, one CPU, one thread per solver, and generated random instances
  from one generator. They are not application data and do not rank the
  solvers in general.
- Each comparator solve answers one budget. Neither comparator was run over
  a series of budgets, so a CBC or CP-SAT session that reuses its model or
  a previous solution across budgets is not measured. The comparison is one
  Ergodis preparation plus one query against one fresh comparator solve,
  and separately the Ergodis cost of each further budget.
- The comparator models are the direct formulations above, built through
  the Python APIs; a C++ model build would be cheaper, which is why model
  build is reported separately in the summaries. Other formulations were
  not tried.
- CP-SAT ran with one worker. Its default portfolio is designed for several
  workers, and more workers would change its results. On the uncorrelated
  0/1 knapsack, which CP-SAT proves in under a second, the 300 s limit
  changes nothing.
- The Python controls' instructions include interpreter work inside each
  stage, such as building expressions and reading the witness back.
- The one-option instances have capacity 25,000, so their Ergodis tables
  are larger than those of the 1,000-family multiple-choice instances.
  Smaller capacities would lower the Ergodis preparation; they were not
  measured.
- The host was shared, and CPU 11's SMT sibling was not kept idle. Wall
  times varied between repeats. Instruction counts of every completed stage
  agree across repeats to within 0.3 per cent; the time-limited solves vary
  by up to 54 per cent, because their work depends on the speed of the
  shared CPU.

## Tables

Generated by `scripts/capacity_selection_comparison.py summary --details`
from the two raw files. Instructions are medians of three runs, and stage
differences are taken between medians. Times are medians of in-process
clocks.

Summary, main run (60 s limit; the `300s` entries are the long-limit arm on
two instances):

| Instance                   | Families | Capacity | k | Ergodis preparation and one query | Ergodis further budget | CBC model build and solve                | CP-SAT model build and solve                                                              | Optimum (score, load)                 |
|----------------------------|----------|----------|---|-----------------------------------|------------------------|------------------------------------------|-------------------------------------------------------------------------------------------|---------------------------------------|
| small                      | 50       | 1,000    | 1 | 2.59 M, 0.238 ms                  | 1.05 k, 0.136 µs       | 0.114 G, 0.0308 s                        | 0.77 G, 0.102 s                                                                           | [[2475], 1000]                        |
| mc-1000-k1                 | 1,000    | 10,000   | 1 | 0.443 G, 25.1 ms                  | 19 k, 6.62 µs          | 3.76 G, 0.347 s                          | no proof in 60 s (0/3 optimal; FEASIBLE); 300s: no proof in 300 s (0/3 optimal; FEASIBLE) | [[29948], 10000]                      |
| mc-1000-k2                 | 1,000    | 10,000   | 2 | 0.498 G, 37.9 ms                  | 19 k, 7.46 µs          | 1.88 G, 0.315 s                          | no proof in 60 s (0/3 optimal; FEASIBLE)                                                  | [[29948, 17856], 10000]               |
| mc-1000-k4                 | 1,000    | 10,000   | 4 | 0.572 G, 45.6 ms                  | 19 k, 7.79 µs          | 2.94 G, 0.322 s                          | no proof in 60 s (0/3 optimal; FEASIBLE)                                                  | [[29948, 17856, 16615, 17447], 10000] |
| mc-1000-divisor10          | 1,000    | 100,000  | 1 | 0.446 G, 25.5 ms                  | 19.1 k, 7.19 µs        | 3.82 G, 0.405 s                          | no proof in 60 s (0/3 optimal; FEASIBLE)                                                  | [[29934], 100000]                     |
| mc-1000-uncorrelated       | 1,000    | 10,000   | 1 | 0.366 G, 20.8 ms                  | 20.5 k, 7.16 µs        | 3.18 G, 0.322 s                          | no proof in 60 s (0/3 optimal; FEASIBLE)                                                  | [[66629], 10000]                      |
| knapsack-1000-uncorrelated | 1,000    | 25,000   | 1 | 0.611 G, 33.9 ms                  | 17.9 k, 6.88 µs        | 0.334 G, 0.0458 s                        | 1.72 G, 0.221 s; 300s: 1.72 G, 0.221 s                                                    | [[40080], 25000]                      |
| knapsack-1000-strong       | 1,000    | 25,000   | 1 | 0.61 G, 35.5 ms                   | 18.7 k, 8.61 µs        | 0.18 G, 0.0174 s                         | 1.69 G, 0.222 s                                                                           | [[32030], 25000]                      |
| orders-1000-k2             | 1,000    | 25,000   | 2 | 0.718 G, 42.9 ms                  | 18.5 k, 8.58 µs        | 0.382 G, 0.0535 s                        | 3.26 G, 0.444 s                                                                           | [[675, 25000], 25000]                 |
| mc-4096-divisor20          | 4,096    | 100,000  | 1 | 0.548 G, 43.9 ms                  | 75.8 k, 21.2 µs        | 15.9 G, 2.43 s                           | no proof in 60 s (0/3 optimal; FEASIBLE)                                                  | [[50168], 100000]                     |
| mc-4096-divisor1           | 4,096    | 100,000  | 1 | refused: WorkspaceLimit           | -                      | no proof in 60 s (0/3 optimal; FEASIBLE) | no proof in 60 s (0/3 optimal; FEASIBLE)                                                  | None                                  |

Ergodis stages, witness retention:

| Instance                   | Preparation | New + build | Transitions | Workspace bytes | Query  | First query | Warm query | Peak RSS KiB |
|----------------------------|-------------|-------------|-------------|-----------------|--------|-------------|------------|--------------|
| small                      | 2.58 M      | 0.226 ms    | 125,259     | 85,578          | 1.05 k | 12.6 µs     | 0.136 µs   | 2,284        |
| mc-1000-k1                 | 0.443 G     | 24.9 ms     | 21,427,562  | 10,380,536      | 19 k   | 105 µs      | 6.62 µs    | 12,300       |
| mc-1000-k2                 | 0.498 G     | 37.9 ms     | 21,807,209  | 10,558,936      | 19 k   | 88.7 µs     | 7.46 µs    | 12,544       |
| mc-1000-k4                 | 0.572 G     | 45.4 ms     | 21,807,209  | 10,913,912      | 19 k   | 123 µs      | 7.79 µs    | 12,904       |
| mc-1000-divisor10          | 0.446 G     | 25.4 ms     | 21,777,518  | 10,381,376      | 19.1 k | 102 µs      | 7.19 µs    | 12,288       |
| mc-1000-uncorrelated       | 0.366 G     | 20.8 ms     | 17,319,922  | 10,370,648      | 20.5 k | 75.1 µs     | 7.16 µs    | 12,268       |
| knapsack-1000-uncorrelated | 0.611 G     | 33.8 ms     | 24,948,688  | 25,833,032      | 17.9 k | 102 µs      | 6.88 µs    | 27,288       |
| knapsack-1000-strong       | 0.61 G      | 35.4 ms     | 24,950,887  | 25,833,032      | 18.7 k | 102 µs      | 8.61 µs    | 27,292       |
| orders-1000-k2             | 0.718 G     | 42.8 ms     | 24,948,305  | 26,241,048      | 18.5 k | 102 µs      | 8.58 µs    | 27,628       |
| mc-4096-divisor20          | 0.548 G     | 43.7 ms     | 23,940,561  | 20,791,832      | 75.8 k | 168 µs      | 21.2 µs    | 22,704       |

Comparators, main run:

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

Certificate retention:

| Instance                   | Preparation             | Emission | Emission time | Certificate bytes | Peak RSS KiB |
|----------------------------|-------------------------|----------|---------------|-------------------|--------------|
| small                      | 2.58 M                  | 9.27 M   | 0.812 ms      | 612,080           | 3,444        |
| mc-1000-k1                 | 0.443 G                 | 2.06 G   | 176 ms        | 150,702,420       | 315,516      |
| mc-1000-k2                 | refused: WorkspaceLimit | -        | -             | -                 | -            |
| mc-1000-k4                 | refused: WorkspaceLimit | -        | -             | -                 | -            |
| mc-1000-divisor10          | 0.446 G                 | 2.06 G   | 163 ms        | 150,163,380       | 315,064      |
| mc-1000-uncorrelated       | 0.366 G                 | 1.9 G    | 149 ms        | 130,657,820       | 295,896      |
| knapsack-1000-uncorrelated | refused: WorkspaceLimit | -        | -             | -                 | -            |
| knapsack-1000-strong       | refused: WorkspaceLimit | -        | -             | -                 | -            |
| orders-1000-k2             | refused: WorkspaceLimit | -        | -             | -                 | -            |
| mc-4096-divisor20          | refused: WorkspaceLimit | -        | -             | -                 | -            |
| mc-4096-divisor1           | refused: WorkspaceLimit | -        | -             | -                 | -            |

Second run, `mc-4096-divisor1` with a 300 s limit for both comparators:

| Instance         | Families | Capacity | k | Ergodis preparation and one query | Ergodis further budget | CBC model build and solve                 | CP-SAT model build and solve              | Optimum (score, load) |
|------------------|----------|----------|---|-----------------------------------|------------------------|-------------------------------------------|-------------------------------------------|-----------------------|
| mc-4096-divisor1 | 4,096    | 100,000  | 1 | refused: WorkspaceLimit           | -                      | no proof in 300 s (0/3 optimal; FEASIBLE) | no proof in 300 s (0/3 optimal; FEASIBLE) | None                  |

| Instance         | Arm    | Limit s | Optimal runs | Tier statuses | Model build | Solve   | Model build + solve | Last tier incumbent / bound     | Peak RSS KiB |
|------------------|--------|---------|--------------|---------------|-------------|---------|---------------------|---------------------------------|--------------|
| mc-4096-divisor1 | cbc    | 300     | 0/3          | FEASIBLE      | 1.08 G      | 2,275 G | 2,276 G             | 24,388,943,888 / 24,388,972,460 | 329,120      |
| mc-4096-divisor1 | cp-sat | 300     | 0/3          | FEASIBLE      | 0.971 G     | 2,370 G | 2,371 G             | 24,235,442,353 / 24,684,387,658 | 500,636      |
