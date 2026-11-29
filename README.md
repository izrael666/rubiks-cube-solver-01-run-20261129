# Rubik's Cube Solver — 29 November 2026

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/izrael666/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/izrael666/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

A Rubik's Cube solver written from scratch: one program answers 10
scrambled 3x3x3 cubes in a single run, as short as it can in the
half-turn metric.

## How it works

`main.ts` (Node 22, standard library only) implements Herbert Kociemba's
two-phase algorithm:

- The cube is kept in cubie form (corner/edge permutation and orientation).
- Phase 1 reaches the subgroup `<U, D, R2, F2, L2, B2>` with an IDA*
  search guided by pruning tables for corner twist, edge flip and the
  E-slice combination.
- Phase 2 solves inside the subgroup, guided by pruning tables for the
  corner and edge permutations, the E-slice order and the parity.
- All tables are built once at startup by breadth-first search; nothing
  is shipped as a lookup file, so the whole repository stays small.
- The search keeps going after its first solution for shorter ones until
  a fixed node budget is spent (30,000,000 nodes per cube). It counts
  nodes, never the wall clock, so two runs write the same bytes.

The house baseline is the same algorithm stopping at its *first*
solution of at most 22 moves. On the kit's practice set the baseline
scores 564,967 (mostly 22-move answers). This solver scores **662,198**
there — 16 to 21 moves per cube — in about 15 seconds for the whole set,
well inside the 60-second wall. On a fresh set of 10 random scrambles it
scored 673,813.

## Run it

```
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

It reads `/input/<id>/cube.txt` for each of the 10 instances and writes
`/output/<id>/solution.txt` (moves separated by spaces, at most 1,024
bytes). Every solution is verified by replaying it on the cube before
anything is written.

## Files

- `main.ts` — the solver (cube model, Kociemba coordinates, pruning
  tables, two-phase search, driver)
- `LICENSE` — MIT
- `.makefun/owner.json` — the entrant's wallet
