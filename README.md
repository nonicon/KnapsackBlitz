[![0/1 Knapsack Blitz](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![Rank](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/nonicon/KnapsackBlitz/rank.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![Reward](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/nonicon/KnapsackBlitz/reward.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)

# KnapsackBlitz

An exact, fast 0/1 knapsack solver — an entry for the make.fun bounty
["0/1 Knapsack Blitz: Fastest Solver Wins"](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313).

`main.py` (Python 3.13, standard library only) reads a batch of knapsack
cases from the single file in `/input` and writes one answer line per case
to `/output/<id>.out`. Each answer is the exact maximum total value of a
set of items, each taken at most once, whose total weight is at most the
capacity.

## How it works

For every case the solver picks, case by case, the cheapest exact method
for that case:

- **Everything fits** — when the total weight of the usable items is at
  most the capacity, the answer is the sum of their values.
- **DP over capacities** — when `n * W` is small.
- **DP over values** — when `n * total value` is small (the capacity may
  be as large as 10^18).
- **Meet in the middle** — when there are at most 30 usable items.
- **Pareto frontier** — a defensive fallback for any case the other
  methods do not cover.

Before solving, items heavier than the capacity and items of value zero
are dropped (they can never be part of an optimal solution), and when
many items share a weight only the most valuable ones that could ever
fit are kept. The dynamic programs use tight reverse loops with no
per-item allocation, which benchmarked about twice as fast as slice/map
updates on the test machine.

## Running it

```sh
python3 main.py            # reads /input/<id>.in, writes /output/<id>.out
```

## Verification

- All 4 public examples from the kit pass with byte-identical output,
  and repeated runs are deterministic.
- Randomized cross-checks against independent references (brute-force
  subset enumeration, textbook DP, and a Pareto-frontier solver) pass on
  1,700+ cases across all four bound regimes, including hand-made edge
  cases (no items, zero capacity, exact fits, zero values, equal weights,
  and weights/values up to 10^12 / 10^9).
- Synthetic batches shaped like the hidden tests run well inside their
  time caps on this machine (worst about 0.20 s against a 1.6 s cap):
  3 cases of 15,000 items, N = 20,000 with W = 4,000, meet-in-the-middle
  cases of 26/28/30 items, N = 150 with W = 8,000, N = 20,000 with
  W = 60, 20 cases of 80–120 items, and 2 cases of 500 items with
  values 1–4.

## License

MIT — see [LICENSE](LICENSE).
