# How the solver works

`StreetBatchSolver` trains an average strategy on one heads-up postflop tree, then computes NashConv on that tree. Code at `main` `48ea498`. Terms: [[Concepts]]. Files: [[Repository guide]]. Config text: [[Config]]. Flags: [[Command line]].

## StreetConfig

`include/game/street_config.hpp`

- Board of 3, 4, or 5 cards. 3 starts on the flop, 4 on the turn, 5 on the river.
- Pot and one stack, stored as tenths of a chip (`include/game/chips.hpp`). Config text uses chips. `pot 100` is 100.0 chips.
- Two ranges. Player 0 is OOP and acts first on every street. Player 1 is IP.
- Bet sizes, raise sizes, optional donk sizes, all-in switch, pot cap, 3-bet switch.

The pot is the amount already posted, split equally. Terminal utility is net chips from the start of the solved streets (`include/solver/chip_payoff.hpp`, `docs/RIVER.md`):

- Win, or the opponent folds: `pot/2` plus the opponent's further investment.
- Loss, or you fold: `-(pot/2 + your further investment)`.
- Split after the street investments match: 0.

With rake at 0, player 1's chips are the negation of player 0's. Rake, ICM, and incentives default to off.

| Adjustment | Flags | Header |
| --- | --- | --- |
| Pot rake | `--rake-rate`, `--rake-cap` | `include/solver/rake.hpp` |
| Malmuth-Harville ICM | `--icm-stacks`, `--icm-payouts` | `include/solver/icm.hpp` |
| Action-label incentives | `--incentive`, `--edge-tag` | `include/solver/incentives.hpp` |

With any of those on, Nash gap is the sum of unilateral gains in `EvaluationResult` (`include/solver/evaluation.hpp`).

## Public tree

`src/solver/postflop/tree.cpp` stores the betting lines once and reuses them on every runout. A turn decision is one public node for every following river. Bet sizes do not change per card. Hands are not bucketed.

Deal order (`docs/STREETS.md`):

1. Ordered private hands `(h0, h1)`. Probability is proportional to the product of the range weights when the four private cards and the board are disjoint (`include/poker/range.hpp`).
2. If the street checks or calls through, the next board card, uniform over cards off the board and off both hands. A flop tree then deals the river the same way. A five-card tree has no later public card.

A fold ends the hand. Invested chips stay in the pot. The next street starts with no bet to call.

An infoset is the acting player's hand, the dealt cards, and the public line. It omits the opponent's hand. A hand that overlaps the board, or that has no legal opponent hand left, has no infoset. A supported hand with zero strategic reach still has a slot and still gets a counterfactual value.

| Board | Production | Reference |
| --- | --- | --- |
| 3, 4, or 5 cards | `StreetBatchSolver` | `StreetGame` + `CfrTrainer` via `--reference` |

`river_solver` and new explorer solves send five-card boards through `StreetBatchSolver`. `RiverGame` (`include/game/river_game.hpp`) is the five-card oracle used by tests. `RiverBatchSolver` (`src/legacy/river_batch.cpp`) opens legacy river-kind `.psol` files. `poker_solver` does not link it. Kuhn and Leduc use `CfrTrainer` only.

## Bet sizes

The CLI prints `abstraction: fixed bet sizes, not every legal chip amount`. Tokens in `street-config 1` and on `street_solver` (`include/game/size_spec.hpp`, `docs/STREETS.md`):

| Token | Meaning |
| --- | --- |
| `0.5` | Half pot. An open bet is `round(fraction * pot)` tenths. A raise fraction uses the pot after the call. |
| `75%` | 75 percent of the pot. |
| `20c` | 20 chips. A negative config size is the same. |
| `2.5x` | Raise-to 2.5 times the opponent's street total. Raise lists only. |
| `e`, `2e`, `3e` | Split the stack still behind into that many equal pot-fraction bets over the streets left, including this one. With one street left, `e` is all-in. |
| `a` | All-in, including a short all-in when the all-in switch is off. |
| `-` | Explicit empty. Check-only. Does not inherit the shared list. |

A missing per-street list uses the shared list. A zero-length list also uses the shared list. `-` does not. Raise lists are separate from bet lists. The engine does not copy bets into an explicit-empty raise list. On the CLI, an omitted raise list copies that seat's bet sizes when raise multiples are also empty (`src/cli/street_main.cpp`).

Other limits:

- At most 8 actions per decision (`kMaxStreetActions`). Trainer scratch limit.
- `max_raises` counts facing raises. `0` allows a bet and forbids raises. `--no-three-bet` allows a bet and one raise.
- `--pot-cap 1` cuts a larger increment down to the pot. `0` leaves the size.
- `--all-in-threshold` is a fraction of the starting stack. A larger size becomes all-in when all-ins are allowed.
- Two amounts that round to the same tenth of a chip are one action. A later raise must add at least the previous full bet or raise. Minimum open is 0.1 chip.
- OOP donk sizes apply when IP bet or raised the previous street and OOP acts first. The first street has no donk.
- `merge-threshold` collapses amounts within that fraction of the larger one. `0`, the default, keeps each amount.

`TreeEditSet` (`include/solver/tree_edit.hpp`) then applies, in order, on matching public paths: force, remove, or add one size. Paths take display labels (`Check`, `Bet 50`) and compact tokens (`c`, `b50`, `r100`).

`StreetGame` rejects a reference walk above 200,000 terminals. `StreetBatchSolver` uses `memory_mib` instead. Default 1024. Zero is rejected.

## Pipeline

1. **Parse.** `street_solver` fills `StreetConfig`. `--config` reads `street-config 1` via `parse_street_config` (`include/game/street_config_text.hpp`). `river_solver` maps JSON or flags with `street_config_from_river`.
2. **Tree.** `src/solver/postflop/tree.cpp` builds betting nodes, chance nodes, terminals, and deals. `--plan-memory` stops after `plan_street_memory` (`include/solver/memory_plan.hpp`) records `estimated_peak_bytes`, before deals, slots, and regret tables.
3. **Slots.** `src/solver/postflop/tables.cpp` keys rows by public node, legal runout (off-board card or ordered pair), and supported hand. A one-action decision has probability 1, counts as an infoset, and stores no regret row. A stored slot is 12 bytes.
4. **Showdown cache.** `src/solver/postflop/showdown.cpp` fills rank and blocker tables before the first pass. The CLI prints `phase: cache_init`. The cache is allocated before training.
5. **Train.** `src/solver/postflop/schedules.cpp` calls one header under `src/solver/postflop/algorithms/`. The walk is `frozen_walk` or per-deal `cfr_deal` (`src/solver/postflop/traversal.cpp`). Current strategy comes from `src/solver/regret_matching.cpp`. If `SolveConfig::locks` is set, `apply_lock_to_strategy` replaces the matched row after regret matching (`include/solver/node_lock.hpp`).
6. **Evaluate.** `src/solver/postflop/evaluation.cpp` evaluates the average strategy, then an exact best response for each player. Best response starts at the deepest infoset. Ties keep the lower action index (`include/solver/best_response.hpp`).
7. **Inspect or save.** `src/solver/postflop/inspection.cpp` returns node strategy, reaches, action values, and runouts. Explorer writes `.psol`: config text plus regret and strategy-sum tables (`include/explorer/checkpoint.hpp`).

Regret, strategy-sum, and one sigma workspace are `float` (`TableScalar`, `include/solver/table_scalar.hpp`). During a pass the sigma buffer holds the frozen strategy. During evaluation it holds the normalized average. Counterfactual values and NashConv stay `double`. `CfrTrainer` (Kuhn, Leduc, `--reference`) and `RiverBatchSolver` use `double` tables.

## Algorithms

`Algorithm` is in `include/solver/solve_types.hpp`. Default is CFR+ on `street_solver`, `river_solver`, and explorer.

| CLI name | Where | Update |
| --- | --- | --- |
| `cfr_plus` | `street_solver`, `river_solver`, `kuhn_solver`, `leduc_solver` | Alternating passes. Freeze, add one player's counterfactual regret, floor that player's cumulative regret at 0. The other table stays. Average weight is iteration index times the acting player's reach. `src/solver/postflop/algorithms/cfr_plus.hpp`. |
| `vanilla` | same CLIs | One traversal updates both players. Regrets stay signed. Average weight is reach. |
| `dcfr` | `street_solver --frozen`, or `--reference` | Alternating frozen passes. Signed regrets, discounted after the updating player's pass. Default DCFR(1.5, 0, 2): positives times `t^1.5/(t^1.5+1)`, non-positives times `1/2`, average weight `t^2` (`include/solver/dcfr.hpp`). `--dcfr-alpha`, `--dcfr-beta`, `--dcfr-gamma` require `--algorithm dcfr`. |
| `pcfr_plus` | `street_solver --frozen`, or `--reference` | Regret matching uses cumulative regret plus `m`, the previous pass's instantaneous counterfactual regret. Cold start `m = 0`. Floor after the pass. Average uses the iteration index. `include/solver/pcfr.hpp`. |
| `linear` or `linear_cfr` | `kuhn_solver` | New regret and the average contribution are both multiplied by the iteration index. Regrets stay signed. Both players update in one traversal. Street schedules do not implement it. |

`src/solver/postflop/schedules.cpp`: without `--frozen`, the public tree runs vanilla CFR and CFR+. DCFR and PCFR+ throw unless the pass is frozen, or the run is `--reference` (`CfrTrainer`). The frozen pass runs vanilla, CFR+, DCFR, and PCFR+.

Frozen CFR+ (`train_frozen_cfr_plus_iterations`): increment the iteration, freeze, walk player 0, floor player 0 and freeze, walk player 1, floor player 1. The non-frozen CFR+ loop does the same two passes over the deal list.

Explorer offers CFR+ (default), vanilla, and DCFR. DCFR requires the frozen pass. The server rejects DCFR with frozen off. River-kind `.psol` files reopen on `RiverBatchSolver` and cannot store DCFR (`docs/EXPLORER.md`).

### Threads

`--frozen` is one public-tree pass per player. A child is reached at the frozen strategy's probability. The average uses the acting player's reach.

`--threads N` counts the caller. Default 1. Range 1 through 64. `N > 1` requires `--frozen`. Workers split the first future public card: rivers on a turn, turns on a flop. The worker that takes a turn card deals that card's rivers. Betting before the chance node stays on the caller. Workers write disjoint slots. The caller adds card values in ascending card order. Evaluation stays on the caller.

Cold flop action values use that same first-card split (`ad323d5`). Nested chance stays on one thread.

## Stopping

`SolveConfig` in `include/solver/solve_types.hpp`:

- `max_iterations`. `street_solver` default 400. `river_solver` default 500.
- `accuracy_threshold`. Stop when Accuracy, in chips, is at or below this value. Negative means off. `street_solver --accuracy 0.05` means Accuracy / pot ≤ 0.05. Trailing `chips` uses absolute chips. With accuracy set and no `--eval-every`, the street CLI checks every 20 iterations. Library default for `eval_every` is 1.
- `max_wall_seconds`. `--time-limit SECONDS` stops after the next finished iteration. The solvers print `time_limit_reached: 1` when the clock stopped the run. If both limits are set, the first one ends the run.

`solve` runtime includes the regret loop and the accuracy checks that stop it.

## Checked values

From repo docs and tests.

- `Kh Kd 7c 4s`, `AhAd` vs `2c3d`, both check: OOP +50. One pot-sized all-in and no raises, CFR+ at 400 iterations: utility `50.0016209123`, Nash gap `0.00187032418952` (`docs/STREETS.md`). No-argument `street_solver` uses this board and these hands with `max_raises` 1, so raises are legal.
- Flop `Ah Kd 7c`, queens vs jacks, check-only: `41.6161616162` over 1,980 runouts, Nash gap 0 (`docs/STREETS.md`).
- `docs/RIVER.md` and `tests/unit/test_river.cpp`: pot 100, stack 100, one all-in, no raises, OOP `AcAd` or `5c5d` vs IP `KsKc`, board `Ah Kd 7c 4s 2h`. Aces always bet, fives bet 1/2, kings call 1/2, OOP value +25.
- Kuhn, `CfrTrainer` only: first-player equilibrium value `-1/18` (`docs/MATHEMATICS.md`).

## Action values and equity

A finished solve can force one action and then follow the stored average. The value is defined when some compatible opponent reach remains. Zero compatible mass does not get a uniform opponent filled in. Hero reach can be 0 while the counterfactual value is still defined. Formula: `docs/MATHEMATICS.md`. Root-centered fold value includes chips already invested. Study defaults to a local display (fold shows 0) and can switch to the root-centered number.

Equity is the expected fraction of the pot won at showdown. A tie is worth one half.

- `equity_calculator` and `poker::holdem::showdown_equity` enumerate completions per pair (`include/poker/equity.hpp`).
- Study node `/equity` calls `StreetBatchSolver::checkdown_equity` with the node's reaching weights and the cached rank tables. On a flop it uses one representative per unordered completion. `docs/EQUITY.md` says this matches `showdown_equity` on those reaches.

## Memory

The budget is bytes `StreetBatchSolver` requests from its allocator, checked before the call. A growing container is charged for the old block and the new block while both exist. Construction throws if a request would pass `memory_mib`, and frees the partial tree.

`StreetMemoryReport` in `include/solver/street_batch.hpp`:

| Field | Meaning |
| --- | --- |
| `estimated_peak_bytes` | Plan from the dry run |
| `allocated_bytes`, `peak_allocated_bytes` | Measured charges after a full build |
| `process_peak_working_set_bytes` | Process working set, when the OS reports it |

`regret_strategy_sum_bytes` is the regret array plus the strategy-sum array. `sigma_workspace_bytes` is the shared frozen/average buffer. Those three tables are 12 bytes per stored hand-action. PCFR+ can allocate another float table on first use. Process RSS, thread stacks, and a later strategy export are outside the budget.

## Checkpoint

`.psol` stores the config text and the regret and strategy-sum tables (`include/explorer/checkpoint.hpp`). Kind 1 is a street tree. Kind 2 is a legacy river tree. Algorithm tags: `0` vanilla, `1` CFR+, `2` linear, `3` DCFR, `4` PCFR+. Payload version 2 adds locks. Version 3 also stores DCFR parameters and the PCFR+ vector `m`. Version 1 opens with empty locks. Version 2 opens PCFR+ with `m = 0`. Save and Open reject payloads over 2 GiB. Strategy edits stay in the session and are not written to the file.
