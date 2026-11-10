## Follow a solve through the code

1. `src/cli/street_main.cpp` runs a solve from the CLI. `src/explorer/server_http.cpp` and `server_jobs.cpp` run it for Study.
2. `include/game/street_config.hpp` defines the tree inputs and sizing rules. `src/solver/street_batch.cpp` exposes the production engine.
3. `src/solver/postflop/` builds the tree, trains the strategy, and answers node queries.

| File under `src/solver/postflop/` | Responsibility |
| --- | --- |
| `tree.cpp`, `tables.cpp` | Tree construction, hand support, and compact table storage |
| `algorithms/`, `schedules.cpp` | Iteration schedules and algorithm dispatch |
| `traversal.cpp`, `execution.cpp` | Tree walks, reach updates, and worker coordination |
| `showdown.cpp` | Rank caches and terminal evaluation |
| `evaluation.cpp`, `inspection.cpp` | NashConv, ranges, action EVs, and runouts |

## Build targets

| Target | Responsibility |
| --- | --- |
| `poker_primitives` | Cards, ranks, categories, and range parsing |
| `poker_solver` | Production postflop engine |
| `poker_equity` | Standalone equity calculations |
| `poker_study` | Checkpoint and analysis services for the explorer |
| `poker_solver_reference` | Small reference games and trainer verification |
| `poker_solver_legacy_river` | River oracle and support for older checkpoints |

`POKER_SOLVER_ENABLE_REFERENCE` controls the reference CLIs and related coverage. `POKER_SOLVER_ENABLE_LEGACY_RIVER` controls the legacy target and the explorer build. See [CMakeLists.txt](https://github.com/matt-azar/poker-solver/blob/main/CMakeLists.txt).

## Other entry points

- Study UI and the Tauri shell. [[Study UI]]
- Shipped configs, templates, and range data. [configs/](https://github.com/matt-azar/poker-solver/tree/main/configs)
- Engine, service, and HTTP test suites. [tests/](https://github.com/matt-azar/poker-solver/tree/main/tests)
- Timing and memory cases you can run separately from CTest. [benchmarks/](https://github.com/matt-azar/poker-solver/tree/main/benchmarks)
- Detailed specs and engineering notes. [Documentation index](https://github.com/matt-azar/poker-solver/blob/main/docs/README.md)
