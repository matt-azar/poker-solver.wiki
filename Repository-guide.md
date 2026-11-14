# Repository guide

Source revision `3101f1a` on `main`.

| Path | Role |
| --- | --- |
| `engine/` | `poker_engine`. Cards, betting tree, CFR+, inspection. |
| `app/` | `poker_app`. Session train, pause, save, open. Entry: `app/src/session.zig`. |
| `formats/` | PSOL version 4. `formats/src/psol_v4.zig`. |
| `host/` | `solver-engine`. `host/src/main.zig`, `host/src/ipc.zig`, `host/src/dispatch.zig`. |
| `cli/` | `street-config-check` (`cli/src/main.zig`) and `gate-bench` (`cli/src/gate_bench.zig`). |
| `desktop/` | React Study UI and the Tauri shell. |
| `configs/` | `street-config 1` samples, `configs/templates/`, `configs/range-profiles/`. |
| `benchmarks/study/` | Study benchmark cases. |
| `docs/` | Doc index: `docs/README.md`. |
| `build.zig` | Installs `solver-engine`, `street-config-check`, and `gate-bench`. The `test` step runs engine, app, formats, and host tests. |

## Engine modules

| Path | Role |
| --- | --- |
| `engine/src/poker/` | Cards, evaluator, ranges, chips, rake, ICM, incentives. |
| `engine/src/game/` | `street-config 1`, betting rules, compile, tree edits. |
| `engine/src/solve/` | CFR+, frozen walk, locks, strategy edits, training tables. |
| `engine/src/analysis/` | Action values, equity, categories, best response. |
| `engine/src/kernel/terminal.zig` | Chip payoff, then rake, then ICM, then path incentives. |

The Study client is `desktop/src/engine/client.ts`. It calls the Tauri command `solver_engine_request`. The shell bridge is `desktop/src-tauri/src/solver_engine.rs`.

[[Build from source]] · [[Config]] · [[Solver internals]] · [[Engine IPC]] · [[Study UI]]
