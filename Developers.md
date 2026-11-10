# Developers

Source build, command-line solvers, and the C++ engine. The player app is [[Players]].

Documented against `main` at `48ea498`. Specs in the repository are indexed by `docs/README.md`. No public license. See `LICENSE`.

| Page | Contents |
| --- | --- |
| [[Getting started]] | CMake build, tests, running `explorer` with the dev UI |
| [[Command line]] | `street_solver`, `river_solver`, `equity_calculator`, Kuhn, Leduc |
| [[Config]] | `street-config 1` field order and river JSON |
| [[How the solver works]] | `StreetBatchSolver`, CFR schedules, memory, checkpoints |
| [[Study]] | Study screens mapped to HTTP, for people changing the UI |
| [[Explorer API]] | Routes on `127.0.0.1:8765` |
| [[Repository guide]] | Directories, CMake targets, entry points |
| [[Concepts]] | Terms as the code uses them |

## Programs

| Program | Role |
| --- | --- |
| `street_solver` | Flop, turn, or river on `StreetBatchSolver` |
| `river_solver` | Five-card front end onto that engine |
| `equity_calculator` | Equity. Does not train |
| `explorer` | HTTP API. Study talks only to this process |
| `kuhn_solver`, `leduc_solver` | `CfrTrainer` on the reference games |

## Printed results

`street_solver` prints `player0_expected_utility` (OOP), `nash_gap`, and `accuracy`.

`nash_gap` is NashConv: the sum of both players' gains from a unilateral best response to the average strategy.

`accuracy` is NashConv / 2. `--accuracy` stops on Accuracy. The default unit is a fraction of the pot. Pass `chips` for absolute chips.

Save files are `.psol`. They store the config text, regrets, and strategy sums.
