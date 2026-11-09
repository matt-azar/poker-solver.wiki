# How the solver works

The solver trains a strategy for one heads-up postflop tree, then measures how far the average strategy is from equilibrium on that same tree. This page follows the code on `main` at `ad323d5`. Definitions of the words are in [[Concepts]]. File locations are in [[Repository guide]].

## The spot

A `StreetConfig` (`include/game/street_config.hpp`) is the whole spot:

- A board of 3, 4, or 5 distinct cards. Three cards start on the flop, four on the turn, five on the river.
- A pot and one stack behind, stored as integer tenths of a chip (`include/game/chips.hpp`). Config text still uses chip units: `pot 100` is 100.0 chips.
- Two ranges. Player 0 is out of position and acts first on every street. Player 1 is in position.
- Bet and raise sizes, optional donk sizes, and switches for all-in, a pot cap, and a 3-bet.

The pot is dead money the players already posted equally. A terminal utility is net chips from the start of the solved streets (`include/solver/chip_payoff.hpp`, `docs/RIVER.md`):

- Win, or the opponent folds: `pot/2` plus the opponent's further investment.
- Loss, or you fold: the negation of `pot/2` plus your own further investment.
- Split, once the street investments match: 0.

With rake at zero the game is zero-sum, so player 1's chips are the negation of player 0's. Three optional terminal adjustments default to off:

| Adjustment | Flags | Header |
| --- | --- | --- |
| Pot rake | `--rake-rate`, `--rake-cap` | `include/solver/rake.hpp` |
| Malmuth-Harville ICM | `--icm-stacks`, `--icm-payouts` | `include/solver/icm.hpp` |
| Action-label incentives | `--incentive`, `--edge-tag` | `include/solver/incentives.hpp` |

When any of those is on, the Nash gap is still the sum of unilateral gains, and it is no longer "chip EV of a best response plus chip EV of the other best response". Production evaluation uses `EvaluationResult` (`include/solver/evaluation.hpp`).

## One public tree

`StreetBatchSolver` stores the betting structure once and reuses it on every runout (`src/solver/postflop/tree.cpp`). A turn decision is one public node, shared by every river that can follow it. You cannot give one river card a different size menu from another. Hands are not bucketed.

Chance deals in a fixed order (`docs/STREETS.md`):

1. An ordered pair of private hands, with probability proportional to the product of the two range weights, and only when the four private cards and the board are disjoint (`include/poker/range.hpp`).
2. If the street checks or calls through, the next board card, uniform over cards that are not on the board and not in either hand. A flop tree then deals the river the same way. A five-card tree has no later public card.

A fold ends the hand. Chips already invested stay in the pot. The next street starts with nothing to call.

An information set is the acting player's own hand, the cards already dealt, and the public action line. It does not contain the opponent's hand. A hand that uses a board card, or that has no compatible opponent left, is structurally unsupported and has no information set. A supported hand with zero strategic reach still has a slot and still receives a counterfactual value.

| Board | Production | Reference enumerator |
| --- | --- | --- |
| 3, 4, or 5 cards | `StreetBatchSolver` | `StreetGame` + `CfrTrainer`, selected with `--reference` |

`river_solver` and fresh solves in `explorer` both send five-card boards through `StreetBatchSolver`. `RiverGame` (`include/game/river_game.hpp`) is the five-card oracle the tests pin against. `RiverBatchSolver` (`src/legacy/river_batch.cpp`) opens legacy river-kind `.psol` files and oracle fixtures. Production `poker_solver` does not link it. Kuhn and Leduc stay on `CfrTrainer` only.

## What is abstracted

The CLI prints `abstraction: fixed bet sizes, not every legal chip amount`. Sizes in `street-config 1` and on the `street_solver` command line (`include/game/size_spec.hpp`, `docs/STREETS.md`):

| Token | Meaning |
| --- | --- |
| `0.5` | Half the pot. An opening bet is `round(fraction * pot)` tenths of a chip. A raise fraction is of the pot after calling. |
| `75%` | 75 percent of the pot. |
| `20c` | 20 chips, exactly. A negative size in the config is the same idea. |
| `2.5x` | Raise to 2.5 times the opponent's street total. Valid on a raise list. |
| `e`, `2e`, `3e` | Geometric split of the chips still behind into that many equal pot-fraction bets over the streets left, including the current one. One street left, `e` is all-in. |
| `a` | Add all-in, including a short all-in when the all-in switch is off. |
| `-` | Explicit empty. That situation is check-only and does not inherit the shared size list. |

A list omitted for one street uses the shared list. A zero-length list also uses the shared list. `-` does not. Raise lists are separate from bet lists. The engine does not copy bet sizes into an explicit-empty raise list. On the CLI, an omitted raise list copies that player's bet sizes when raise multiples are also empty (`src/cli/street_main.cpp`).

Other rules that shape the tree:

- At most 8 actions at one decision (`kMaxStreetActions`). That is the scratch limit in the trainer.
- `max_raises` counts facing raises only. `0` allows a bet and forbids raises. `--no-three-bet` allows a bet and one raise.
- `--pot-cap 1` cuts a larger bet or raise increment down to the pot. `0` leaves the size alone.
- `--all-in-threshold` is a fraction of the starting stack. A size that would commit more than that fraction becomes all-in when all-ins are allowed.
- Two amounts that round to the same tenth of a chip are one action. A later raise must increase the commitment by at least the previous full bet or raise. The minimum opening add is 0.1 chip.
- OOP donk sizes apply only when IP bet or raised the previous street and OOP is first to act. The first street has no donk.
- `merge-threshold` collapses two chip amounts whose gap is within that fraction of the larger one. Zero, the default, keeps every distinct amount.

`TreeEditSet` (`include/solver/tree_edit.hpp`) applies after those rules, in list order, on matching public paths: force one action, remove one action, or add one size. Paths accept display labels (`Check`, `Bet 50`) and compact tokens (`c`, `b50`, `r100`).

`StreetGame` refuses a reference walk above 200,000 terminals and tells the caller to use the batch solver. `StreetBatchSolver` does not use that cap. Its limit is `memory_mib`, default 1024. Zero is rejected.

## Pipeline

1. **Parse.** `street_solver` fills a `StreetConfig`. `--config` reads `street-config 1` through `parse_street_config` (`include/game/street_config_text.hpp`). `river_solver` maps JSON or river flags with `street_config_from_river`.
2. **Build the public tree.** `src/solver/postflop/tree.cpp` creates betting nodes, chance nodes, terminals, and the deal list. `--plan-memory` stops here, after `plan_street_memory` (`include/solver/memory_plan.hpp`) records `estimated_peak_bytes`, and before deals, slot indexes, and regret tables are allocated.
3. **Index slots.** `src/solver/postflop/tables.cpp` keys storage by public node, legal runout (an off-board card or an ordered pair), and supported hand. It is not a dense `52×52×hands` table. A decision with exactly one legal action is implicit probability 1: it counts as an infoset and it allocates no regret row. Each stored slot is 12 bytes.
4. **Cache showdown.** `src/solver/postflop/showdown.cpp` fills rank and blocker tables before the first pass. The CLI prints that as `phase: cache_init`. The rank cache is allocated up front so a training pass does not allocate it.
5. **Train.** `src/solver/postflop/schedules.cpp` picks a schedule header under `src/solver/postflop/algorithms/`. The walk is `frozen_walk` or per-deal `cfr_deal` in `src/solver/postflop/traversal.cpp`. The current strategy is regret matching (`src/solver/regret_matching.cpp`). If `SolveConfig::locks` is set, `apply_lock_to_strategy` replaces the matched row after regret matching (`include/solver/node_lock.hpp`).
6. **Evaluate.** `src/solver/postflop/evaluation.cpp` plays both average strategies for the profile value, then an exact best response for each player. Best response walks deepest information set first and keeps the lower action index on a tie (`include/solver/best_response.hpp`). It is exact on the tree that was solved.
7. **Inspect or save.** Node strategy, reaches, action values, and runouts come from `src/solver/postflop/inspection.cpp`. Explorer writes a `.psol` checkpoint: the config text plus regret and strategy-sum tables (`include/explorer/checkpoint.hpp`).

Regret, strategy-sum, and one shared sigma workspace are `float` (`TableScalar`, `include/solver/table_scalar.hpp`). The sigma buffer holds the frozen strategy during a pass and the normalized average during evaluation, never both at once. Counterfactual values, NashConv, and the other reductions stay `double`. `CfrTrainer` (Kuhn, Leduc, `--reference`) and legacy `RiverBatchSolver` keep `double` tables.

## Algorithms

`Algorithm` is in `include/solver/solve_types.hpp`. CFR+ is the default on `street_solver`, `river_solver`, and the explorer.

| CLI name | Where | Update |
| --- | --- | --- |
| `cfr_plus` | `street_solver`, `river_solver`, `kuhn_solver`, `leduc_solver` | Alternating passes. Freeze regret matching, add counterfactual regret for one player, then floor that player's cumulative regret at 0. The other player's table is unchanged. The average is weighted by the iteration index and by the acting player's reach. Schedule: `src/solver/postflop/algorithms/cfr_plus.hpp`. |
| `vanilla` | same CLIs | One traversal updates both players. Regrets stay signed. The average weight is reach, with the iteration index replaced by 1. |
| `dcfr` | `street_solver --frozen`, or `--reference`. Not a `river_solver` flag. | Alternating frozen passes. Regrets stay signed and are discounted after the updating player's pass. Default is DCFR(1.5, 0, 2): positive regrets multiply by `t^1.5/(t^1.5+1)`, non-positive regrets by `1/2`, average weight `t^2` (`include/solver/dcfr.hpp`). `--dcfr-alpha`, `--dcfr-beta`, and `--dcfr-gamma` override the triple and require `--algorithm dcfr`. |
| `pcfr_plus` | `street_solver --frozen`, or `--reference`. Not a `river_solver` flag. | Predictive CFR+. Regret matching uses cumulative regret plus the previous pass's instantaneous counterfactual regret `m`. Cold start is `m = 0`. The CFR+ floor runs after the pass. The average uses the iteration index. Notes: `include/solver/pcfr.hpp`. |
| `linear` or `linear_cfr` | `kuhn_solver` only | The new regret and the average contribution are both multiplied by the iteration index. Regrets are not floored. Both players update in one traversal. The street schedules do not implement it. |

`schedules.cpp` is the gate. On the public tree without `--frozen`, only vanilla CFR and CFR+ run. DCFR and PCFR+ throw unless the pass is frozen (or you are on `--reference`, which uses `CfrTrainer`). The frozen pass implements vanilla, CFR+, DCFR, and PCFR+.

The frozen CFR+ iteration (`train_frozen_cfr_plus_iterations`) is: increment the iteration, freeze, walk updating player 0, floor player 0 and freeze the new strategy, walk updating player 1, floor player 1. The non-frozen CFR+ loop does the same two passes, walking the deal list directly.

Explorer's algorithm selector offers CFR+ (default), vanilla CFR, and DCFR. DCFR forces the frozen pass. The server rejects DCFR when frozen is off. Older river-kind `.psol` files reopen on `RiverBatchSolver` and cannot carry DCFR (`docs/EXPLORER.md`).

### Frozen pass and threads

`--frozen` is one public-tree pass per player. A child is reached with the frozen strategy's probability. Own-reach averaging uses the acting player's reach.

`--threads N` is the frozen-pass thread count, including the caller. The default is 1. `N` must be from 1 through 64. `N > 1` requires `--frozen`. The split is the first future public card: river cards on a turn, turn cards on a flop. The worker that takes a turn card deals that card's rivers itself. Betting before the chance node stays on the caller. Workers write disjoint descendant slots, then the caller adds the card values in ascending card order. Evaluation does not run on the workers.

Average-strategy action values on a cold flop reuse that same first-card split (`ad323d5`). Nested chance stays serial.

## Stopping

`SolveConfig` (`include/solver/solve_types.hpp`):

- `max_iterations` — the cap. `street_solver` defaults to 400. `river_solver` defaults to 500.
- `accuracy_threshold` — stop when Accuracy, in chips, is at or below this value. Negative means off. On `street_solver`, `--accuracy 0.05` means Accuracy / pot ≤ 0.05. A trailing `chips` uses absolute chips. The street CLI checks every 20 iterations unless you pass `--eval-every`. The library default for `eval_every` is 1.
- `max_wall_seconds` — `--time-limit SECONDS` stops at the next finished iteration. The solvers print `time_limit_reached: 1` when the clock caused the stop. Accuracy and the time limit can both be set; whichever hits first ends the run.

Runtime reported by `solve` is the regret-update loop, including the accuracy checks that end the run early.

## Numbers the code checks

These are recorded in the repo docs and tests. They are properties of specific trees, not of a generic full no-limit game.

- Check-down on `Kh Kd 7c 4s`, `AhAd` versus `2c3d`, is +50 for OOP. With one pot-sized all-in and no raises, CFR+ at 400 iterations reached `50.0016209123` with Nash gap `0.00187032418952` (`docs/STREETS.md`). The no-argument `street_solver` spot is that board and those hands, with `max_raises` 1, so it is a different tree from the "no raises" check.
- Check-only on flop `Ah Kd 7c`, queens versus jacks, matches the average over 1,980 runouts: `41.6161616162`, Nash gap 0 (`docs/STREETS.md`).
- River toy in `docs/RIVER.md` and `tests/unit/test_river.cpp`: pot 100, stack 100, one all-in, no raises, OOP `AcAd` or `5c5d` versus IP `KsKc`, board `Ah Kd 7c 4s 2h`. Equilibrium: aces always bet, fives bet with probability 1/2, kings call with probability 1/2, OOP value +25.
- Kuhn, used only to pin `CfrTrainer`: equilibrium value for the first player is `-1/18` (`docs/MATHEMATICS.md`).

## Action values and equity

After training, a node query can force one action and then follow the stored average. That conditional value is defined when some compatible opponent reach remains. The query does not invent a uniform opponent for a hand with no compatible mass. Hero's own strategic reach can be zero and the counterfactual value can still be defined. The formula is in `docs/MATHEMATICS.md`. Folding's root-centered value includes chips already invested. Study displays a local basis by default (fold shows as 0) and can switch to the root-centered number.

Check-down equity is the expected fraction of the pot won at showdown, with a tie worth one half. It is not chip EV and it does not read the betting strategy as a training target.

- `equity_calculator` and `poker::holdem::showdown_equity` enumerate board completions pair by pair (`include/poker/equity.hpp`).
- Study's node `/equity` calls `StreetBatchSolver::checkdown_equity`: the node's reaching weights and the solver's cached rank tables. On a flop it averages one representative per unordered completion. The docs state that this matches `showdown_equity` on those reaches (`docs/EQUITY.md`).

## Memory

The budget is bytes `StreetBatchSolver` requests from its allocator, checked before the call. A growing container is charged for the old block and the new block while both exist. Construction throws when a request would pass `memory_mib`, and the partial tree is freed.

Three figures are different (`StreetMemoryReport` in `include/solver/street_batch.hpp`):

| Field | What it is |
| --- | --- |
| `estimated_peak_bytes` | Labeled plan from the dry run. |
| `allocated_bytes`, `peak_allocated_bytes` | Measured charges after a full build. |
| `process_peak_working_set_bytes` | Whole-process working set, when the OS provides it. |

`regret_strategy_sum_bytes` is the regret array plus the strategy-sum array. `sigma_workspace_bytes` is the shared frozen/average buffer. Together those three tables are 12 bytes per stored hand-action. PCFR+ may allocate an extra float prediction table on first use. Process RSS, native thread stacks, and a later strategy export sit outside the budget.

## Checkpoint

A `.psol` file stores the config text (which rebuilds the tree) and the regret and strategy-sum tables for that tree (`include/explorer/checkpoint.hpp`). Kind 1 is a street tree. Kind 2 is a legacy river tree. Algorithm tags are stable: `0` vanilla, `1` CFR+, `2` linear, `3` DCFR, `4` PCFR+. Payload version 2 adds locks. Version 3 also stores DCFR parameters and the PCFR+ prediction vector `m`. Version 1 opens with empty locks. Version 2 opens PCFR+ with a cold start (`m = 0`). Save and Open share a 2 GiB ceiling. Free-form strategy edits are session-only and are not written into the file.
