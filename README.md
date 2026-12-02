[![competition](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/vickyair1/nonogram-solver-01-run-20261202/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/vickyair1/nonogram-solver-01-run-20261202/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)

# Nonogram Solver — BP + Agreement Decimation + Conflict Branching

Single-file deterministic solver (Node stdlib only). Run-length automaton
per line with exact line forcing; belief propagation over the automata;
tiered agreement decimation in sub-batches with conflict-driven suspect
branching; lookahead-DFS endgame with probing; ICM local search and
conflict-repaired LNS as portfolio fallbacks. Budgets are counted in
deterministic work units, never wall clock, so two runs write identical
bytes. A global work pool is allocated across instances by ascending size.

Run: `MAKEFUN_INPUT_DIR=<in> MAKEFUN_OUTPUT_DIR=<out> node main.ts`
