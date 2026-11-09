# poker-solver

Heads-up no-limit Hold'em solver for one postflop tree. Board length is 3 (flop), 4 (turn), or 5 (river). Bet and raise sizes come from the config. The result is an equilibrium of that tree.

Engine: `StreetBatchSolver` in `include/solver/street_batch.hpp`, code under `src/solver/postflop/`. Flop, turn, and river use one public betting tree. Later board cards are dealt in that tree. Deals are enumerated. There is no RNG.

Documented against `main` at `ad323d5`. Longer specs are in `docs/`. Index: `docs/README.md`.

No public license. See `LICENSE`.

## Programs

| Program | Role |
| --- | --- |
| `street_solver` | Flop, turn, or river |
| `river_solver` | Five-card front end on the same engine |
| `equity_calculator` | Equity. Does not train |
| `explorer` | HTTP API on `127.0.0.1:8765` |
| `desktop/` | React Study UI. The Windows installer wraps explorer and the UI. See [[Getting started]]. |

Save and Open use a `.psol` file. The file stores regrets and strategy sums.

## Pages

| Page | Contents |
| --- | --- |
| [[Getting started]] | Build, installer, first command, Study UI |
| [[How the solver works]] | Tree, CFR schedules, pipeline |
| [[Repository guide]] | Directories and entry points |
| [[Concepts]] | Terms |

## Printed results

`street_solver` prints `player0_expected_utility` (OOP), `nash_gap`, and `accuracy`.

`nash_gap` is NashConv. It is the sum of both players' gains from a unilateral best response to the average strategy.

`accuracy` is NashConv / 2. `--accuracy` stops on Accuracy. The default unit is a fraction of the pot. Pass `chips` for absolute chips.

Every runout card uses the same bet sizes.
