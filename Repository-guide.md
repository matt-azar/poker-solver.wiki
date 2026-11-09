# Repository guide

Where to look in [matt-azar/poker-solver](https://github.com/matt-azar/poker-solver). Layout matches `README.md` and `CMakeLists.txt` on `main` at `ad323d5`. How a solve runs is [[How the solver works]].

## Top level

| Path | Role |
| --- | --- |
| `include/` | Public C++ headers. Nothing under `include/` includes `legacy/ui/` or `desktop/`. |
| `src/` | Engine libraries and process entry points. |
| `desktop/` | React + TypeScript Study UI and the Tauri Windows shell. Product UI. |
| `legacy/ui/` | Previous explorer page. Served when `desktop/dist` is absent, and kept for regression tests. |
| `configs/` | Default spots, templates, named ranges, range-profile catalogue. |
| `docs/` | Primary documents. The index is `docs/README.md`. Planning notes, payoff notes, and the Kuhn/Leduc writeups are under `docs/auxiliary/`. |
| `examples/` | Short CLI recipes: `streets.md`, `river.md`, `kuhn.md`, `leduc.md`. |
| `tests/` | CTest sources. |
| `benchmarks/` | Study benchmark runner and street micro-benches. |
| `cmake/` | Extra CMake, including the equity targets. |
| `CMakeLists.txt` | Library boundaries and executables. Project version `0.1.0`. |
| `LICENSE` | No public license is granted. |

`docs/ai-context/` holds the text packs the Study assistant imports. Those packs are model-facing notes, not the engine.

## CMake libraries

Dependency direction is one way.

| Target | Sources | Role |
| --- | --- | --- |
| `poker_primitives` | `src/poker/` | Cards, seven-card evaluator, hand categories, ranges. |
| `poker_solver` | `src/solver/regret_matching.cpp`, `street_batch.cpp`, `src/solver/postflop/` | Production postflop engine. |
| `poker_solver_reference` | `src/reference/` | Kuhn object code. Built when `POKER_SOLVER_ENABLE_REFERENCE` is ON (default). Defines `POKER_SOLVER_HAS_REFERENCE`. |
| `poker_solver_legacy_river` | `src/legacy/river_batch.cpp` | `RiverBatchSolver` for PSOL kind 2 and oracle fixtures. Default ON. Production `poker_solver` does not link this target. |
| `poker_study` | `src/explorer/value_worker.cpp`, `checkpoint.cpp` | Session services on top of the solver. Links the legacy river library when that option is ON. |
| `poker_equity` | via `cmake/EquityTargets.cmake` | Check-down equity. Depends only on primitives. |
| `poker_solver_core` | interface library | Old name for `poker_study`. |

Header-only pieces stay out of those libraries and are pulled in by the translation unit that includes them: `StreetGame`, `RiverGame`, and `CfrTrainer` (`include/game/`, `include/solver/trainer.hpp`).

## Headers to open first

| Header | Why |
| --- | --- |
| `include/solver/street_batch.hpp` | Facade for the production solver: solve, memory report, inspect, action values, `checkdown_equity`. |
| `include/solver/solve_types.hpp` | `Algorithm`, `SolveConfig`, `SolveStats`, checkpoint algorithm tags. |
| `include/game/street_config.hpp` | Board, pot, stack, sizes, rake, ICM, incentives, `memory_mib`, `threads`. |
| `include/game/street_config_text.hpp` | `street-config 1` parse and format. |
| `include/game/street_game.hpp` | Reference enumerator behind `--reference`. |
| `include/game/river_config.hpp` | River config that `river_solver` converts into a `StreetConfig`. |
| `include/solver/trainer.hpp` | `CfrTrainer<Game>` for Kuhn, Leduc, and `--reference`. |
| `include/solver/regret_matching.hpp` | Current strategy from cumulative regret. |
| `include/solver/node_lock.hpp` | `FullNode` and `SelectedCombos` locks. |
| `include/solver/tree_edit.hpp` | Force, remove, and add-size on a public path. |
| `include/poker/card.hpp`, `hand_eval.hpp`, `range.hpp` | Card ids, hand values, range text. |
| `include/poker/equity.hpp` | Standalone check-down equity. |
| `include/explorer/checkpoint.hpp` | `.psol` document. |
| `include/explorer/session.hpp` | Study session held by the HTTP server. |

## `src/solver/postflop/`

`street_batch.cpp` is the public method shell. The private `Engine` is split as follows (`docs/ARCHITECTURE.md`):

| File | Responsibility |
| --- | --- |
| `engine.hpp` | Private `Engine` declaration. |
| `tree.cpp` | Public betting tree, deals, slot plan. |
| `tables.cpp` | Compact indexing, table allocation, training-state I/O. |
| `showdown.cpp` | Rank caches, blockers, terminal values. |
| `traversal.cpp` | `frozen_walk` and sequential deal CFR. |
| `algorithms/cfr_plus.hpp` | One CFR+ iteration. Read this before the other schedules. |
| `algorithms/vanilla_cfr.hpp` | Vanilla schedule. |
| `algorithms/dcfr.hpp` | DCFR schedule. The discount formula itself is `include/solver/dcfr.hpp`. |
| `algorithms/pcfr_plus.hpp` | PCFR+ schedule. |
| `schedules.cpp` | Dispatch, including which algorithms require `--frozen`. |
| `evaluation.cpp` | Profile utility, best response, NashConv. |
| `inspection.cpp` | Node inspect, action values, reaches, runouts. |
| `execution.cpp` | Worker threads and slot passes (freeze, floor, discount). |

## Process entry points

| Binary | Source | What it does |
| --- | --- | --- |
| `street_solver` | `src/cli/street_main.cpp` | Flop, turn, or river on `StreetBatchSolver`. `--reference` uses `StreetGame`. |
| `river_solver` | `src/cli/river_main.cpp` | Five-card CLI. Maps the river config onto the street path. |
| `explorer` | `src/cli/explorer_main.cpp`, `src/explorer/server_*.cpp`, `equity_jobs.cpp`, `equity_http.cpp` | HTTP server. Default bind `127.0.0.1:8765`. Built only when the legacy-river option is ON. |
| `equity_calculator` | `src/cli/equity_main.cpp` | Check-down equity CLI. |
| `kuhn_solver` | `src/cli/kuhn_main.cpp` | Kuhn. Reference option only. |
| `leduc_solver` | `src/cli/leduc_main.cpp` | Leduc. Reference option only. |

Study UI: `desktop/src/main.tsx`. The typed HTTP client is `desktop/src/engine/client.ts`. The Windows shell is `desktop/src-tauri/src/main.rs`, which starts the explorer sidecar. Packaging notes are in `docs/DESKTOP_UI.md`.

## Config assets

| Path | Contents |
| --- | --- |
| `configs/street_default.txt` | Default turn spot. First line `street-config 1`. |
| `configs/river_default.json` | Default river spot (`AA` vs `KK` on `Ah Kd 7c 4s 2h`). |
| `configs/kuhn_default.json` | Kuhn trainer note. The CLI flags still control the run. |
| `configs/templates/` | Street-config templates. `GET /api/templates` lists filename stems. Override the directory with `POKER_SOLVER_TEMPLATES`. |
| `configs/ranges/` | Named range strings, including `open/`, `defend/`, and `draw/`. `GET /api/ranges`. Override with `POKER_SOLVER_RANGES`. |
| `configs/range-profiles/` | Catalogue the Study client imports directly. There is no copy under `desktop/`. |

## Tests that pin the engine

| File | What it locks |
| --- | --- |
| `tests/unit/test_streets.cpp` | Street tree, including five-card agreement with `RiverGame`. |
| `tests/unit/test_river.cpp` | River toy equilibrium (aces or fives versus kings). |
| `tests/unit/test_cfr.cpp`, `test_kuhn.cpp`, `test_leduc.cpp` | `CfrTrainer` on the reference games. Compiled only with the reference option. |
| `tests/unit/test_nashconv.cpp` | NashConv. |
| `tests/unit/test_dcfr.cpp`, `test_pcfr.cpp` | DCFR and PCFR+. |
| `tests/unit/test_node_lock.cpp`, `test_lock_apply.cpp` | Locks. |
| `tests/unit/test_tree_edit.cpp` | Tree edits. |
| `tests/unit/test_budget.cpp` | The mebibyte budget. |
| `tests/unit/test_rake.cpp`, `test_icm.cpp`, `test_incentives.cpp` | Optional payoffs, including solve tests for ICM and incentives. |
| `tests/unit/test_checkpoint.cpp` | `.psol` round trip. |
| `tests/unit/test_explorer_http.cpp`, `test_explorer_workflow.cpp` | HTTP API. The workflow test spawns `explorer`. |
| `tests/equity/` | Check-down equity and the equity CLI. |

`tests/harness.hpp` is shared by the unit suites. `tests/legacy_ui/browse.test.js` covers the fallback page.

## Docs map

Start at `docs/ARCHITECTURE.md` (modules and schedules), then `docs/STREETS.md` (the tree and the CLI) and `docs/MATHEMATICS.md` (regret matching, NashConv, action values). Card and range encoding is `docs/HOLDEM.md`. The five-card CLI is `docs/RIVER.md`. Equity is `docs/EQUITY.md`. The HTTP server is `docs/EXPLORER.md`. The UI is `docs/DESKTOP_UI.md`.
