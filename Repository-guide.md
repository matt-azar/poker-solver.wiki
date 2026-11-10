# Repository guide

[matt-azar/poker-solver](https://github.com/matt-azar/poker-solver) at `main` `48ea498`. Layout from `README.md` and `CMakeLists.txt`. Solve path: [[How the solver works]]. HTTP: [[Explorer API]]. Study: [[Study]].

## Top level

| Path | Role |
| --- | --- |
| `include/` | Public headers. Does not include `legacy/ui/` or `desktop/`. |
| `src/` | Libraries and `main` functions |
| `desktop/` | React Study UI and the Tauri Windows shell |
| `legacy/ui/` | Old explorer page. Served when `desktop/dist` is absent. |
| `configs/` | Default spots, templates, named ranges, range profiles |
| `docs/` | Specs. Index `docs/README.md`. Notes under `docs/auxiliary/`. |
| `docs/ai-context/` | Text packs imported by the Study assistant |
| `examples/` | CLI examples: `streets.md`, `river.md`, `kuhn.md`, `leduc.md` |
| `tests/` | CTest sources |
| `benchmarks/` | Study benchmark runner and street micro-benches |
| `cmake/` | Extra CMake, including equity targets |
| `CMakeLists.txt` | Libraries and executables. Version `0.1.0`. |
| `LICENSE` | No public license |

## Libraries

Each target depends only on rows above it.

| Target | Sources | Role |
| --- | --- | --- |
| `poker_primitives` | `src/poker/` | Cards, evaluator, categories, ranges |
| `poker_solver` | `src/solver/regret_matching.cpp`, `street_batch.cpp`, `src/solver/postflop/` | Postflop engine |
| `poker_solver_reference` | `src/reference/` | Kuhn. `POKER_SOLVER_ENABLE_REFERENCE` defaults ON. Defines `POKER_SOLVER_HAS_REFERENCE`. |
| `poker_solver_legacy_river` | `src/legacy/river_batch.cpp` | `RiverBatchSolver` for PSOL kind 2. Default ON. `poker_solver` does not link it. |
| `poker_study` | `src/explorer/value_worker.cpp`, `checkpoint.cpp` | Checkpoints and the value worker. Links legacy river when that option is ON. |
| `poker_equity` | `cmake/EquityTargets.cmake` | Equity. Depends on primitives only. |
| `poker_solver_core` | interface | Alias of `poker_study` |

`StreetGame`, `RiverGame`, and `CfrTrainer` are header-only (`include/game/`, `include/solver/trainer.hpp`).

## Headers

| Header | Contents |
| --- | --- |
| `include/solver/street_batch.hpp` | Solve, memory report, inspect, action values, `checkdown_equity` |
| `include/solver/solve_types.hpp` | `Algorithm`, `SolveConfig`, `SolveStats`, algorithm tags |
| `include/game/street_config.hpp` | Board, pot, stack, sizes, rake, ICM, incentives, `memory_mib`, `threads` |
| `include/game/street_config_text.hpp` | `street-config 1` parse and format |
| `include/game/street_game.hpp` | Enumerator for `--reference` |
| `include/game/river_config.hpp` | River config converted to `StreetConfig` |
| `include/solver/trainer.hpp` | `CfrTrainer<Game>` |
| `include/solver/regret_matching.hpp` | Strategy from cumulative regret |
| `include/solver/node_lock.hpp` | `FullNode` and `SelectedCombos` |
| `include/solver/tree_edit.hpp` | Force, remove, add-size |
| `include/poker/card.hpp`, `hand_eval.hpp`, `range.hpp` | Card ids, hand values, range text |
| `include/poker/equity.hpp` | Equity |
| `include/explorer/checkpoint.hpp` | `.psol` |
| `include/explorer/session.hpp` | HTTP session |

## `src/solver/postflop/`

`street_batch.cpp` is the public wrapper. `docs/ARCHITECTURE.md` splits the private `Engine` like this:

| File | Role |
| --- | --- |
| `engine.hpp` | `Engine` declaration |
| `tree.cpp` | Public tree, deals, slot plan |
| `tables.cpp` | Indexing, allocation, training-state I/O |
| `showdown.cpp` | Ranks, blockers, terminal values |
| `traversal.cpp` | `frozen_walk`, per-deal CFR |
| `algorithms/cfr_plus.hpp` | One CFR+ iteration |
| `algorithms/vanilla_cfr.hpp` | Vanilla schedule |
| `algorithms/dcfr.hpp` | DCFR schedule. Formula in `include/solver/dcfr.hpp`. |
| `algorithms/pcfr_plus.hpp` | PCFR+ schedule |
| `schedules.cpp` | Dispatch. Records which algorithms require `--frozen`. |
| `evaluation.cpp` | Average strategy, best response, NashConv |
| `inspection.cpp` | Node inspect, action values, reaches, runouts |
| `execution.cpp` | Workers and slot passes (freeze, floor, discount) |

## Entry points

| Binary | Source | Role |
| --- | --- | --- |
| `street_solver` | `src/cli/street_main.cpp` | Flop, turn, or river. `--reference` uses `StreetGame`. |
| `river_solver` | `src/cli/river_main.cpp` | Five-card CLI onto the street path |
| `explorer` | `src/cli/explorer_main.cpp`, `src/explorer/server_*.cpp`, `equity_jobs.cpp`, `equity_http.cpp` | HTTP server, default `127.0.0.1:8765`. Requires the legacy-river option. |
| `equity_calculator` | `src/cli/equity_main.cpp` | Equity CLI |
| `kuhn_solver` | `src/cli/kuhn_main.cpp` | Kuhn. Reference option. |
| `leduc_solver` | `src/cli/leduc_main.cpp` | Leduc. Reference option. |

Study UI: `desktop/src/main.tsx`. HTTP client: `desktop/src/engine/client.ts`. Windows shell: `desktop/src-tauri/src/main.rs`. Packaging: `docs/DESKTOP_UI.md`.

## Configs

| Path | Contents |
| --- | --- |
| `configs/street_default.txt` | Default turn spot. First line `street-config 1`. |
| `configs/river_default.json` | Default river spot. `AA` vs `KK` on `Ah Kd 7c 4s 2h`. |
| `configs/kuhn_default.json` | Kuhn note. CLI flags still set the run. |
| `configs/templates/` | `street-config 1` templates. `GET /api/templates`. Override with `POKER_SOLVER_TEMPLATES`. |
| `configs/ranges/` | Range strings, including `open/`, `defend/`, `draw/`. `GET /api/ranges`. Override with `POKER_SOLVER_RANGES`. |
| `configs/range-profiles/` | Catalogue imported by the Study client. No copy under `desktop/`. |

## Tests

| File | Covers |
| --- | --- |
| `tests/unit/test_streets.cpp` | Street tree, including five-card match to `RiverGame` |
| `tests/unit/test_river.cpp` | Aces or fives versus kings |
| `tests/unit/test_cfr.cpp`, `test_kuhn.cpp`, `test_leduc.cpp` | `CfrTrainer`. Reference option only. |
| `tests/unit/test_nashconv.cpp` | NashConv |
| `tests/unit/test_dcfr.cpp`, `test_pcfr.cpp` | DCFR and PCFR+ |
| `tests/unit/test_node_lock.cpp`, `test_lock_apply.cpp` | Locks |
| `tests/unit/test_tree_edit.cpp` | Tree edits |
| `tests/unit/test_budget.cpp` | `memory_mib` |
| `tests/unit/test_rake.cpp`, `test_icm.cpp`, `test_incentives.cpp` | Rake, ICM, incentives |
| `tests/unit/test_checkpoint.cpp` | `.psol` round trip |
| `tests/unit/test_explorer_http.cpp`, `test_explorer_workflow.cpp` | HTTP. Workflow test starts `explorer`. |
| `tests/equity/` | Equity library and CLI |
| `tests/harness.hpp` | Shared unit harness |
| `tests/legacy_ui/browse.test.js` | Fallback page |

## Docs

`docs/ARCHITECTURE.md` for modules. `docs/STREETS.md` for the tree and CLI. `docs/MATHEMATICS.md` for regret matching, NashConv, and action values. `docs/HOLDEM.md` for cards and ranges. `docs/RIVER.md` for the five-card CLI. `docs/EQUITY.md` for equity. `docs/EXPLORER.md` for HTTP. `docs/DESKTOP_UI.md` for the UI.
