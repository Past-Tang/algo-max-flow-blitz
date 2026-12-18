# Maximum Flow Blitz — Exact Max-Flow / Min-Cut Solver

[![make.fun bounty](https://make.fun/badge/u-bryanphan-maximum-flow-blitz-fastest-exact-min-cut-c699727b.svg)](https://make.fun/bounty/u-bryanphan-maximum-flow-blitz-fastest-exact-min-cut-c699727b)
[![make.fun rank](https://make.fun/badge/u-bryanphan-maximum-flow-blitz-fastest-exact-min-cut-c699727b/Past-Tang/algo-max-flow-blitz/rank.svg)](https://make.fun/bounty/u-bryanphan-maximum-flow-blitz-fastest-exact-min-cut-c699727b)
[![make.fun reward](https://make.fun/badge/u-bryanphan-maximum-flow-blitz-fastest-exact-min-cut-c699727b/Past-Tang/algo-max-flow-blitz/reward.svg)](https://make.fun/bounty/u-bryanphan-maximum-flow-blitz-fastest-exact-min-cut-c699727b)

Pure Python 3.13 (standard library only) exact directed maximum $s$-$t$ flow / minimum cut solver built for the [Maximum Flow Blitz: Fastest Exact Min-Cut Solver](https://make.fun/bounty/u-bryanphan-maximum-flow-blitz-fastest-exact-min-cut-c699727b) competition on make.fun.

## Architecture

- **Zero-slice C-level input parsing**: Reads large inputs (`> 2 KiB`) via `readinto` into a pre-framed `bytearray` and parses all integers directly in C with `_json.make_scanner` (avoiding `json` module import overhead and intermediate token allocations), with automatic fallback to `map(int, raw.split())`.
- **Compact dict-of-dicts residual graph with separated source/sink arrays**:
  - Builds coalesced residual capacities in a single C-looped `islice(zip(it, it, it), m)` pass, merging parallel and antiparallel edges automatically while discarding self-loops and zero-capacity edges.
  - Extracts `S` and `D` into flat `s_cap` and `d_cap` arrays, eliminating reverse edges `(x -> S)` and `(D -> x)` (which never cross any $S$-$D$ cut).
- **Exact O(1) / linear pre-reductions**:
  - Closed-form fast paths for `M == 0`, `N == 2`, and `N == 3`.
  - Exact 1-hop (`S -> D`) accumulation, exact 2-hop (`S -> x -> D`) cut-invariant reduction, and exact 3-hop (`S -> w -> v -> D`) direct drain before running any BFS.
  - Early termination the moment cumulative flow hits `min(rem_s, rem_d)`.
- **Adaptive Reverse-BFS Dinic + Phase-1 HLPP Hybrid**:
  - **Reverse-BFS Dinic** builds exact distances from `live_d` to `S` layer-by-layer (eliminating dead-end branches in DFS), compacts `live_d` every round, uses a zero-recursion exact blocking flow for `nlv == 2`, and inlines leaf pushes (`lu == 2`) with lazy `iter(au.items())` current-arc pointers.
  - **Adaptive Phase-1 Highest-Label Push-Relabel (HLPP)** takes over seamlessly on deep layered networks, bidirectional grids, and high-round graphs (`9 <= nlv <= 55` with multiple active source neighbors, or `rounds >= 6`), featuring O(1) direct sink pushes at height 1, `max_h`-guarded gap heuristic, and periodic global relabeling.

## Usage

Runs under Python 3.13 (`python3 -P -s main.py`), reading the single `.in` file from `MAKEFUN_INPUT_DIR` (default `/input`) and writing `<id>.out` to `MAKEFUN_OUTPUT_DIR` (default `/output`).

## License

MIT (`SPDX-License-Identifier: MIT`). See [LICENSE](LICENSE).
