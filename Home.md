# poker-solver

Heads-up no-limit Texas Hold'em postflop solver. It computes an approximate equilibrium of a betting tree you configure: a flop (3 cards), a turn (4), or a river (5), with a fixed menu of bet and raise sizes. The equilibrium is of that tree. The engine does not search every legal chip amount, and it does not solve preflop or multiway pots.

The production engine is `StreetBatchSolver` (`include/solver/street_batch.hpp`, implementation under `src/solver/postflop/`). Flop, turn, and river share one public betting tree. Cards still to come are dealt inside that tree. There is no random-number generator; every runout is enumerated.

This page describes the repository at `main` commit `ad323d5`. Longer specifications live in `docs/`, indexed by `docs/README.md`.

No public license is granted for this version. See `LICENSE`.

## Who it is for

- Someone studying one heads-up postflop spot: two ranges, a board, a pot, equal stacks behind, and a list of sizes.
- Someone running the local Study workstation (solve, browse, lock, compare, save).
- Someone reading or changing the C++ engine, the explorer HTTP API, or the React UI.

Kuhn and Leduc (`kuhn_solver`, `leduc_solver`) are tiny games that check the shared CFR trainer. They are not the Study product.

## Two ways to run a spot

**Command line.** `street_solver` is the main program. `river_solver` is a five-card front end onto the same engine. `equity_calculator` reports check-down showdown equity and does not train a strategy.

**Study workstation.** `explorer` solves and serves `http://127.0.0.1:8765`. The React app in `desktop/` is the UI. A Windows NSIS installer wraps both; see [[Getting started]].

Save and Open use a `.psol` file so a later session resumes the same regrets and strategy sums.

## Map

| Page | What you will find |
| --- | --- |
| [[Getting started]] | Requirements, build, the Windows installer, a first solve, and how to open Study |
| [[How the solver works]] | The public tree, the CFR schedules, what is abstracted, and the path from a config to a Nash gap |
| [[Repository guide]] | Directories, CMake libraries, and which file is the entry point |
| [[Concepts]] | Poker and solver words the code actually uses, in plain language |

## What a solve reports

`street_solver` prints `player0_expected_utility` for the out-of-position player, `nash_gap`, and `accuracy`.

- **Nash gap** is NashConv: the sum of the two players' gains from unilaterally best-responding to the average strategy.
- **Accuracy** is NashConv divided by two (the exploitability figure this project aligns with PioSOLVER). Stopping on `--accuracy` uses Accuracy, as a fraction of the pot unless you ask for chips.

This project does not include PioSOLVER. It uses the same postflop tree shape: one betting structure, reused on every turn card and every river card.
